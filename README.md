# Proyecto de Despliegue: Freelancer Dev Environment

Este proyecto automatiza la creación de un entorno de desarrollo local completo para un sitio web estático, utilizando **Vagrant** para la gestión de la máquina virtual y **Ansible** para el aprovisionamiento y la configuración.

El objetivo es proporcionar un entorno de desarrollo idéntico y reproducible con un solo comando, incluyendo un servidor web Nginx con soporte para HTTP y HTTPS (mediante un certificado autofirmado).

## Requisitos

Asegúrate de tener instalado el siguiente software en tu máquina local (host):

*   **Vagrant:** [Descargar Vagrant](https://www.vagrantup.com/downloads)
*   **VirtualBox:** [Descargar VirtualBox](https://www.virtualbox.org/wiki/Downloads) (o cualquier otro proveedor de virtualización compatible con Vagrant).
*   **Ansible:** [Instalar Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html) (generalmente solo se necesita en el host si no se usa el aprovisionador `ansible_local` de Vagrant).

## ¿Cómo Empezar?

1.  **Clona o descarga este repositorio** en tu máquina local.

2.  **Abre una terminal** en el directorio raíz del proyecto.

3.  **Levanta el entorno de desarrollo** con un único comando:
    ```bash
    vagrant up
    ```
    Este comando descargará la imagen de la máquina virtual (si es la primera vez), la iniciará y ejecutará el playbook de Ansible para instalar y configurar Nginx, descargar el sitio web de ejemplo y configurar todo lo necesario.

## Acceso al Entorno

Una vez que `vagrant up` haya finalizado con éxito:

*   **Acceso al Sitio Web:**
    *   **HTTP:** Abre tu navegador y ve a [http://192.168.56.10](http://192.168.56.10)
    *   **HTTPS:** Abre tu navegador y ve a [https://192.168.56.10](https://192.168.56.10)
        *   **Nota:** Tu navegador mostrará una advertencia de seguridad porque el certificado SSL es autofirmado. Esto es normal y seguro en un entorno de desarrollo. Simplemente acepta la advertencia para continuar.

*   **Acceso a la Máquina Virtual (SSH):**
    Para conectarte a la máquina virtual y explorar los archivos o ejecutar comandos, usa:
    ```bash
    vagrant ssh
    ```

*   **Conexión con VS Code (Remote - SSH):**
    Para una experiencia de desarrollo más integrada, puedes conectarte a la VM usando la extensión "Remote - SSH" de VS Code:
    1.  En tu máquina **host**, ejecuta el siguiente comando para obtener la configuración SSH:
        ```bash
        vagrant ssh-config
        ```
    2.  Copia la salida del comando.
    3.  En VS Code, abre tu archivo de configuración SSH (`Ctrl+Shift+P` -> "Remote-SSH: Open SSH Configuration File...") y pega la configuración.
    4.  Ahora podrás conectarte directamente al host `default` (o como lo hayas nombrado en la configuración).

## Desarrollo y Edición de Archivos

Para facilitar el desarrollo, el entorno está configurado de la siguiente manera:

*   **Propietario de los Archivos:** Los archivos en `/var/www/freelancer` pertenecen al usuario y grupo `www-data`, que es el usuario con el que se ejecuta el servidor Nginx.
*   **Permisos de Edición:** Tu usuario (`vagrant`) ha sido añadido automáticamente al grupo `www-data`. Esto te otorga permisos para editar los archivos del sitio web directamente, sin necesidad de usar `sudo` para cada cambio.

**Importante:** Después del primer `vagrant up` (o de un `vagrant provision` que aplique los cambios de grupo), debes **salir y volver a entrar** a la sesión de SSH para que la nueva membresía de grupo tenga efecto.
```bash
# Sales de la sesión actual
exit

# Vuelves a entrar
vagrant ssh
```
Una vez hecho esto, podrás editar los archivos sin problemas.

## Gestión del Entorno

*   **Detener la Máquina Virtual:**
    ```bash
    vagrant halt
    ```

*   **Destruir el Entorno (Eliminar la VM):**
    Si quieres eliminar completamente la máquina virtual y todos sus recursos, ejecuta:
    ```bash
    vagrant destroy -f
    ```

*   **Re-aprovisionar la VM:**
    Si realizas cambios en el `playbook.yml` y quieres aplicarlos sin destruir la VM, puedes ejecutar:
    ```bash
    vagrant provision
    ```

## Estructura del Proyecto

```
.
├── Vagrantfile         # Define la VM, la red y el aprovisionador Ansible.
├── playbook.yml        # Orquesta toda la configuración (instala software, configura Nginx, etc.).
├── files/              # Contiene archivos que se copiarán a la VM.
│   ├── nginx.conf      # Plantilla de configuración de Nginx.
│   └── vars.yml        # Variables usadas por el playbook de Ansible.
├── PLAN.md             # Documento con el análisis y plan de mejoras.
└── README.md           # Esta documentación.
```

## Solución de Problemas (Troubleshooting)

### Error 403 Forbidden al acceder al sitio web

*   **Causa:** Este error casi siempre es causado por permisos de archivo incorrectos en el servidor web. El usuario con el que se ejecuta Nginx (`www-data`) no tiene permiso para leer los archivos del sitio.

*   **Solución Automática:** El playbook de Ansible ha sido configurado para establecer los permisos correctos automáticamente durante el aprovisionamiento (`vagrant up` o `vagrant provision`).

*   **Solución Manual:** Si por alguna razón los permisos se alteran, puedes restaurarlos manualmente:
    1.  Conéctate a la VM:
        ```bash
        vagrant ssh
        ```
    2.  Ejecuta los siguientes comandos para reestablecer los permisos:
        ```bash
        # Para los directorios
        sudo find /var/www/freelancer -type d -exec chmod 755 {} \;
        # Para los archivos
        sudo find /var/www/freelancer -type f -exec chmod 644 {} \;
        ```
    3.  Refresca la página en tu navegador.
