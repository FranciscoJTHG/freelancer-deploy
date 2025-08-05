# Plan de Mejoras para el Proyecto de Despliegue

## 1. Visión General

El proyecto actual busca automatizar la creación de un entorno de desarrollo local para un sitio web estático utilizando Vagrant y Ansible. La base es sólida, pero existen fallos críticos en la configuración de SSL y SSH que impiden su funcionamiento y comprometen las buenas prácticas.

Este plan detalla las acciones recomendadas para hacer el proyecto funcional, seguro y mantenible.

## 2. Análisis de Problemas y Soluciones

### Problema 1: Configuración de SSL/TLS (Crítico)

- **Descripción:** El `playbook.yml` intenta obtener un certificado SSL de Let's Encrypt para un dominio público (`pruebafreelancer.com`) y desplegarlo en una VM con IP privada. Esto es conceptualmente incorrecto y **causará que el aprovisionamiento falle siempre**, ya que Let's Encrypt no puede validar un dominio que no resuelve a una IP pública.
- **Solución:** Implementar un **certificado autofirmado (self-signed)**, que es la práctica estándar para habilitar HTTPS en entornos de desarrollo local.
- **Acciones:**
    1.  **Eliminar** por completo las tareas de instalación y ejecución de `certbot` del `playbook.yml`.
    2.  **Añadir** nuevas tareas para generar una clave privada y un certificado autofirmado usando los módulos `openssl_privatekey` y `openssl_certificate` de Ansible.
    3.  **Actualizar** la plantilla `files/nginx.conf` para escuchar en el puerto `443` y usar el certificado y la clave generados.
    4.  **Añadir** el reenvío del puerto `443` en el `Vagrantfile` para acceder al sitio vía `https://...`.

### Problema 2: Configuración de SSH (Seguridad y Simplicidad)

- **Descripción:** El playbook habilita la autenticación por contraseña en SSH y genera un nuevo par de claves dentro de la VM. Esto es:
    - **Inseguro:** La autenticación por contraseña es vulnerable.
    - **Redundante:** Vagrant gestiona de forma automática y segura un par de claves para el acceso SSH.
- **Solución:** Eliminar la configuración SSH personalizada y utilizar el mecanismo nativo de Vagrant.
- **Acciones:**
    1.  **Eliminar** la tarea que modifica `sshd_config` para permitir `PasswordAuthentication yes`.
    2.  **Eliminar** las tareas que generan un par de claves (`ssh-keygen`), leen la clave pública (`slurp`) y la añaden a `authorized_keys`.
    3.  **Corregir** la tarea que crea `vs_code_ssh_info.txt`. En lugar de mostrar una contraseña, debe instruir al usuario para que ejecute `vagrant ssh-config` en su máquina **host**. Este comando imprime la configuración SSH correcta que se puede añadir al archivo `~/.ssh/config`, incluyendo la `IdentityFile` correcta gestionada por Vagrant.

### Problema 3: Robustez y Idempotencia en Ansible

- **Descripción:** El playbook utiliza `shell: cp -r ...` para mover los archivos del sitio web. Los comandos `shell` deben evitarse cuando existe un módulo de Ansible específico, ya que pueden no ser idempotentes.
- **Solución:** Usar el módulo `copy` de Ansible.
- **Acciones:**
    1.  Reemplazar la tarea `shell` por el módulo `copy` con el parámetro `remote_src: yes` para copiar el contenido desde la carpeta temporal al `web_root`.

### Problema 4: Documentación del Proyecto

- **Descripción:** No hay un archivo `README.md` en la raíz que guíe a los usuarios.
- **Solución:** Crear un `README.md` completo.
- **Acciones:**
    1.  Crear un archivo `README.md` que explique:
        - El propósito del proyecto.
        - Los requisitos (Vagrant, VirtualBox).
        - Cómo levantarlo (`vagrant up`).
        - Cómo acceder a la VM (`vagrant ssh`).
        - Cómo acceder al sitio web (URLs `http` y `https` con la IP privada).
        - Cómo limpiarlo (`vagrant destroy`).

## 3. Plan de Implementación Sugerido

1.  **Crear el `README.md`** con la documentación básica.
2.  **Refactorizar el `playbook.yml`**:
    - Eliminar las tareas de Certbot y SSH.
    - Añadir las tareas para el certificado autofirmado.
    - Reemplazar el comando `shell` por el módulo `copy`.
3.  **Actualizar `files/nginx.conf`** para la configuración HTTPS.
4.  **Actualizar el `Vagrantfile`** con el reenvío del puerto 443.
5.  **Probar** la nueva configuración con `vagrant destroy -f && vagrant up`.
