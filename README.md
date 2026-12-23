# Laboratorio DVWA — "Banco Nacional"

![Asignatura](https://img.shields.io/badge/Asignatura-OCY1104-0A66C2)
![Entorno](https://img.shields.io/badge/Entorno-Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Docker](https://img.shields.io/badge/Contenedor-Docker-2496ED?logo=docker&logoColor=white)
![Objetivo](https://img.shields.io/badge/Objetivo-DVWA-B91C1C)

Contenedor Docker con [DVWA](https://github.com/digininja/DVWA) y servicio SSH, preparado para ejecutarse en **Kali Linux**. Material de práctica de la asignatura **OCY1104 Ciberseguridad Ofensiva**.

> [!WARNING]
> Este contenedor es **intencionalmente vulnerable**. Úselo exclusivamente con fines educativos, dentro de una máquina virtual conectada a una **red de laboratorio aislada** (por ejemplo, *Red NAT* en VirtualBox). **No** lo ejecute con la VM en modo puente (*Bridged*), en servidores ni en equipos expuestos a internet.

## Contenido

- [Requisitos](#requisitos)
- [Despliegue rápido](#despliegue-rápido)
- [Acceso al laboratorio](#acceso-al-laboratorio)
- [Comandos disponibles](#comandos-disponibles)
- [Variables de entorno](#variables-de-entorno)
- [Problemas frecuentes](#problemas-frecuentes)
- [Uso responsable](#uso-responsable)
- [Créditos](#créditos)

## Requisitos

- **Sistema operativo:** Kali Linux con una cuenta de usuario con privilegios `sudo`.
- **Conectividad:** acceso a internet en la primera ejecución (para construir la imagen).
- **Almacenamiento:** aproximadamente **5 GB** de espacio libre en disco.
- **Puertos libres en Kali:** `80` (HTTP) y `22` (SSH), salvo que defina puertos alternativos.

> [!NOTE]
> El script `lab.sh` instala Docker automáticamente si no está presente. En Kali Linux, el paquete correcto es **`docker.io`** (no `docker`).

<details>
<summary><b>Instalación manual de dependencias (opcional)</b></summary>

Si prefiere instalar Docker y las herramientas base antes de ejecutar el script:

```bash
sudo apt update
sudo apt install -y docker.io git curl
sudo systemctl enable --now docker
```

</details>

## Despliegue rápido

Clone el repositorio, ingrese al directorio y levante el entorno:

```bash
git clone https://github.com/USUARIO/REPOSITORIO.git
cd REPOSITORIO
bash lab.sh up
```

La primera ejecución construye la imagen Docker y puede tardar varios minutos según su conexión. Al finalizar, el script verifica el estado de los servicios y muestra en pantalla la dirección del objetivo.

## Acceso al laboratorio

| Servicio | Puerto | Dirección desde Kali |
| :--- | :---: | :--- |
| **Web (DVWA)** | `80` | <http://172.30.0.10/> |
| **SSH** | `22` | `172.30.0.10` |

**Credenciales por defecto de DVWA:**

- **Usuario:** `admin`
- **Contraseña:** `password`

> [!TIP]
> Por defecto, los puertos también se publican en la IP de Kali para que otras máquinas de la misma red de laboratorio puedan conectarse. Si desea restringir el acceso únicamente al propio Kali, cree el entorno así:
>
> ```bash
> BIND_IP=127.0.0.1 bash lab.sh up
> ```

## Comandos disponibles

| Comando | Descripción |
| :--- | :--- |
| `bash lab.sh up` | Crea o inicia el laboratorio |
| `bash lab.sh check` | Comprueba que los servicios respondan correctamente |
| `bash lab.sh down` | Detiene el laboratorio conservando los cambios |
| `bash lab.sh reset` | Recrea el laboratorio desde cero (borra los cambios) |
| `bash lab.sh logs` | Muestra los registros (*logs*) del contenedor |
| `bash lab.sh delete` | Elimina el contenedor, la red y la imagen |

## Variables de entorno

Permiten personalizar la exposición de red y los puertos en el equipo anfitrión (Kali):

| Variable | Comportamiento por defecto | Descripción |
| :--- | :--- | :--- |
| `BIND_IP` | IP de Kali (accesible en la red de laboratorio) | Interfaz en la que se publican los puertos. Use `127.0.0.1` para limitar el acceso a Kali. |
| `HTTP_PORT` | `80` | Puerto publicado en Kali para el servicio web (en `172.30.0.10` sigue siendo `80`). |
| `SSH_PORT` | `22` | Puerto publicado en Kali para SSH (en `172.30.0.10` sigue siendo `22`). |

> [!IMPORTANT]
> `BIND_IP`, `HTTP_PORT` y `SSH_PORT` **solo se aplican al crear el contenedor**. Si el laboratorio ya existe, use `reset` en lugar de `up` y vuelva a indicar las variables:
>
> ```bash
> BIND_IP=127.0.0.1 HTTP_PORT=8080 SSH_PORT=2222 bash lab.sh reset
> ```

## Problemas frecuentes

<details>
<summary><b>El puerto 80 o 22 ya está en uso</b></summary>

Kali suele tener activos sus propios servicios de Apache o SSH. Puede verificar qué proceso ocupa esos puertos con:

```bash
sudo ss -tlnp | grep -E ':(22|80)\b'
```

**Opción 1 — Detener los servicios locales de Kali:**

```bash
sudo systemctl stop apache2
sudo systemctl stop ssh
```

**Opción 2 — Publicar el laboratorio en puertos alternativos** (en `172.30.0.10` continúan siendo `80` y `22`):

```bash
HTTP_PORT=8080 SSH_PORT=2222 bash lab.sh up
```

</details>

<details>
<summary><b>Falla la construcción de la imagen</b></summary>

Por lo general se debe a un corte o restricción temporal de red. Verifique la conexión a internet desde la VM y vuelva a ejecutar:

```bash
bash lab.sh up
```

</details>

<details>
<summary><b>Docker no responde</b></summary>

Compruebe el estado del servicio con:

```bash
sudo systemctl status docker
```

Si figura detenido, inícielo con `sudo systemctl start docker`.

</details>

<details>
<summary><b>El laboratorio dejó de funcionar durante la práctica</b></summary
