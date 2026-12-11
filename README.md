# Framework de Automatización Ansible: Migración Red Hat JBoss EAP 7.4 a EAP 8.x

Este repositorio contiene un framework de automatización enterprise desarrollado en **Ansible Core (>= 2.15)** para ejecutar migraciones automatizadas, no interactivas y con cero tiempo de inactividad (**Zero-Downtime / Rolling Upgrade**) de **Red Hat JBoss Enterprise Application Platform (EAP) 7.4 hacia JBoss EAP 8.0.x** sobre Red Hat Enterprise Linux (RHEL 8 / 9).

---

## 1. Características Arquitectónicas

- **Despliegue Side-by-Side (Sin In-Place Upgrade):** Instalación limpia de binarios en `/opt/jboss-eap-8.0` manteniendo intacto el entorno `/opt/jboss-eap-7.4`.
- **Colección Oficial Certificada:** Uso de `redhat.eap` (`redhat.eap.eap_install`) para instalación binaria y aplicación acumulativa de parches (Cumulative Patches).
- **Herramienta Oficial de Migración Integrada:** Ejecución automatizada y no interactiva de `jboss-server-migration.sh` configurado mediante propiedades (`eap7-to-eap8.properties`) para migrar perfiles de configuración, actualizar subsistemas obsoletos y realizar la transición automática de Legacy Security / PicketLink hacia **WildFly Elytron**.
- **Soporte de Topologías:**
  - **Standalone HA:** Despliegue en clúster serial (`serial: 1`) con drenado y reincorporación de nodos en Load Balancer (HAProxy, F5 BIG-IP).
  - **Managed Domain:** Orquestación en fases jerárquicas (Fase 1: Domain Controller; Fase 2: Host Controllers en secuencia).
- **Seguridad Transaccional y Auto-Rollback:** Pipeline protegido mediante bloques `block / rescue / always`. Si cualquier comprobación, despliegue o health check falla, el nodo revierte automáticamente el servicio a EAP 7 y se reincorpora al balanceador de carga.
- **Preparado para Jakarta EE 10:** Automatiza la limpieza de despliegues Java EE 8 legados y el despliegue de artefactos refactorizados al namespace `jakarta.*`.

---

## 2. Estructura del Repositorio

```text
ansible-eap7-to-eap8/
├── ansible.cfg                               # Configuración local de Ansible y resolución de paths
├── collections/
│   └── requirements.yml                      # Colecciones requeridas (redhat.eap, ansible.posix, community.general)
├── inventories/
│   └── prod/
│       ├── hosts.yml                         # Inventario de producción (grupos: standalone, DC, HCs)
│       └── group_vars/
│           ├── all.yml                       # Parámetros globales: rutas, versiones, flags JVM, puertos
│           └── vault.yml                     # Credenciales encriptadas con Ansible Vault
├── playbooks/
│   ├── migrate_eap7_to_eap8.yml              # Playbook principal para clúster Standalone HA
│   └── migrate_domain_eap7_to_eap8.yml       # Playbook multi-fase para Managed Domain
└── roles/
    └── eap8_migration/                       # Rol unificado de migración
        ├── defaults/main.yml                 # Variables por defecto del rol
        ├── handlers/main.yml                 # Notificadores para recarga de systemd
        ├── tasks/
        │   ├── main.yml                      # Pipeline maestro (block / rescue / rollback)
        │   ├── 01_prechecks.yml              # Validación JDK 17, versión 7.4.x, espacio en disco
        │   ├── 02_backup.yml                 # Backup comprimido de EAP 7 y configuraciones
        │   ├── 03_install_eap8.yml           # Instalación side-by-side con redhat.eap
        │   ├── 04_migrate_config.yml         # Ejecución no interactiva de jboss-server-migration
        │   ├── 05_cutover_deploy.yml         # Cutover de systemd, despliegue Jakarta y health checks
        │   └── rollback.yml                  # Procedimiento de contingencia y restauración
        └── templates/
            ├── jboss-eap-8.service.j2        # Unit file systemd para Standalone con flags Java 17
            ├── jboss-eap-8-domain.service.j2 # Unit file systemd para DC y HCs
            └── migration.properties.j2       # Configuración no interactiva de jboss-server-migration
```

---

## 3. Requisitos Previos

### En el Nodo de Control (Ansible Control Node)
- Ansible Core >= 2.15.0
- Python 3.9+ con librería `jmespath` instalada (`pip install jmespath`)

### En los Nodos Destino (Target Hosts)
- RHEL 8 / 9 con acceso a repositorios Red Hat base y AppStream.
- JBoss EAP origen en versión **7.4.x**.
- OpenJDK 17 (`java-17-openjdk-headless`) instalado o accesible vía paquetes RPM.
- Acceso de red saliente hacia el repositorio de artefactos (`eap8_zip_url`, `jakarta_deployments`).
- Mínimo 4 GB de espacio disponible en `/opt` (o partición destino) y 3 GB en `/var` para backups.

---

## 4. Instalación de Dependencias

Antes de ejecutar los playbooks, instale las colecciones certificadas declaradas en `collections/requirements.yml`:

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

---

## 5. Configuración de Variables y Secretos

### A. Variables Globales (`inventories/prod/group_vars/all.yml`)
Configure las rutas de instalación, versiones de Java y endpoints de su entorno:

```yaml
eap_user: "jboss"
eap_group: "jboss"
eap7_home: "/opt/jboss-eap-7.4"
eap8_home: "/opt/jboss-eap-8.0"
eap_java_home: "/usr/lib/jvm/java-17-openjdk"

# Parámetros de memoria JVM para Java 17
eap_jvm_xms: "2048m"
eap_jvm_xmx: "4096m"

# Binarios de EAP 8
eap8_zip_url: "https://artifacts.corp.local/repository/redhat/jboss-eap-8.0.0.zip"
eap8_apply_cp: false

# Balanceador de carga para drenado automático
lb_api_endpoint: "https://lb.corp.local:8443/api/v1"
```

### B. Secretos Encriptados (`inventories/prod/group_vars/vault.yml`)
Cree o edite el archivo protegido por Ansible Vault:

```bash
ansible-vault create inventories/prod/group_vars/vault.yml
```

Debe contener los parámetros administrativos sensibles:
```yaml
vault_eap_admin_user: "admin"
vault_eap_admin_password: "SuperSecretPassword123!"
vault_lb_user: "api_operator"
vault_lb_password: "LBSecretPassword123!"
```

---

## 6. Procedimiento de Ejecución

### 1. Validación de Sintaxis (Dry-Run / Syntax Check)
Verifique que los playbooks y sus roles resuelvan correctamente:

```bash
# Validar playbook Standalone HA
ansible-playbook -i inventories/prod/hosts.yml playbooks/migrate_eap7_to_eap8.yml --syntax-check

# Validar playbook Managed Domain
ansible-playbook -i inventories/prod/hosts.yml playbooks/migrate_domain_eap7_to_eap8.yml --syntax-check
```

### 2. Ejecución en Clúster Standalone HA (Rolling Update)
El playbook aplica la migración nodo a nodo (`serial: 1`), drenando tráfico antes de iniciar el corte y reincorporando el nodo tras verificar el estado operativo:

```bash
ansible-playbook -i inventories/prod/hosts.yml playbooks/migrate_eap7_to_eap8.yml --ask-vault-pass
```

### 3. Ejecución en Topología Managed Domain
El playbook `migrate_domain_eap7_to_eap8.yml` migra primero el **Domain Controller (DC)**, valida su arranque y subsequently actualiza los **Host Controllers (HC)** secuencialmente:

```bash
ansible-playbook -i inventories/prod/hosts.yml playbooks/migrate_domain_eap7_to_eap8.yml --ask-vault-pass
```

---

## 7. Pipeline de Ejecución Detallado

```mermaid
flowchart TD
    A[Pre-checks: JDK 17, Version 7.4.x, Disk Space] --> B[Drenar Nodo en Load Balancer]
    B --> C[Backup EAP 7 en /var/backups/]
    C --> D[Instalar EAP 8 Side-by-Side redhat.eap]
    D --> E[Ejecutar jboss-server-migration.sh]
    E --> F[Configurar systemd & Deprecar EAP 7]
    F --> G[Iniciar EAP 8 & Verificar Liberación Puertos]
    G --> H{Health Checks: /management server-state}
    H -->|OK| I[Desplegar Apps Jakarta EE 10]
    I --> J[Reincorporar Nodo al Load Balancer]
    H -->|FAIL| K[Rescue / Rollback: Stop EAP 8, Start EAP 7, Re-enable LB]
```

---

## 8. Gestión de Fallos y Rollback

### Rollback Automático
Si ocurre un error en cualquier tarea del bloque principal (fallo en la herramienta de migración, error de inicio de JVM, colisión de puertos o healthcheck no satisfactorio):
1. El bloque `rescue` detiene y deshabilita `jboss-eap-8.service`.
2. Reactiva y arranca `jboss-eap-7.service`.
3. Valida que el puerto de gestión (9990) vuelva a responder en EAP 7.
4. Reincorpora el nodo al balanceador de carga (`lb_api_endpoint`).

### Rollback Manual (Si se requiere intervención manual)
```bash
# 1. Detener EAP 8
sudo systemctl stop jboss-eap-8
sudo systemctl disable jboss-eap-8

# 2. Reanudar EAP 7
sudo systemctl enable jboss-eap-7
sudo systemctl start jboss-eap-7

# 3. Comprobar estado operativo
/opt/jboss-eap-7.4/bin/jboss-cli.sh --connect --controller=127.0.0.1:9990 ":read-attribute(name=server-state)"
```

---

## 9. Consideraciones Post-Migración

1. **Namespace Jakarta EE 10:** Todo artefacto (`.war`, `.ear`) debe estar refactorizado de `javax.*` a `jakarta.*`.
2. **WildFly Elytron:** Los dominios de seguridad legados (`legacy security-realm`) han sido reemplazados por Elytron. Verifique que los almacenes de certificados (keystores) y roles sigan vigentes en `standalone-ha.xml` o `domain.xml`.
3. **Módulos JDBC y Drivers:** Verifique que los módulos en `modules/` cuenten con controladores compatibles con JDK 17 y JDBC 4.2+ (ejemplo: `ojdbc11.jar` en Oracle o PostgreSQL 42.6+).
4. **Encapsulación Fuerte en Java 17:** Los unit files de systemd ya incorporan las directivas `--add-opens` requeridas para librerías con introspección profunda o frameworks ORM.
