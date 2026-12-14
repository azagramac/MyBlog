# 🖥️ Instalar Termux

<img src="../.gitbook/assets/image (116).png" alt="Logo de Termux" data-size="line"> **Termux** es un emulador de terminal y entorno Linux completo para Android que no requiere acceso _root_. Aunque existen varias vías para instalarlo, la opción recomendada es hacerlo desde <img src="../.gitbook/assets/image (113).png" alt="Logo de F-Droid" data-size="line"> **F-Droid** (o desde su repositorio oficial en GitHub), ya que la versión de Google Play lleva años desactualizada y presenta errores con los repositorios de paquetes.

***

## 1. Instalación desde F-Droid

1. Descarga e instala la tienda de software libre **F-Droid** en tu dispositivo Android si aún no la tienes.
2. Accede a la ficha oficial de [Termux en F-Droid](https://f-droid.org/en/packages/com.termux/) o abre la aplicación directamente.

![Pantalla principal de F-Droid](../.gitbook/assets/Screenshot_20221115-152239_F-Droid.png)

3. Pulsa el icono de la **lupa** (esquina inferior derecha), busca **Termux** e instálalo.

![Búsqueda de Termux en F-Droid](../.gitbook/assets/Screenshot_20221115-152251_F-Droid.png)

***

## 2. Configuración inicial y actualización

Al abrir Termux por primera vez, actualiza tanto los índices como los paquetes base del sistema (`pkg` actúa como envoltorio de `apt` y gestiona automáticamente los _mirrors_ de Termux):

```shell
pkg update && pkg upgrade -y
```

Concede acceso al almacenamiento interno del dispositivo para poder compartir archivos entre Android y Termux (creará el directorio `~/storage`):

```shell
termux-setup-storage
```

***

## 3. Instalación de paquetes esenciales

Instala en un solo paso las utilidades básicas de administración, red, edición y desarrollo:

```shell
pkg install -y termux-api termux-tools iproute2 vim curl git wget neofetch bash-completion
```

| Paquete           | Función principal                                                                                                           |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `termux-api`      | Permite interactuar con el hardware y funciones de Android desde la terminal (portapapeles, batería, notificaciones, etc.). |
| `termux-tools`    | Utilidades propias de Termux (`termux-setup-storage`, `termux-wake-lock`, `termux-reload-settings`).                        |
| `iproute2`        | Herramientas modernas de red como `ip` para consultar interfaces y direcciones IP.                                          |
| `vim`             | Editor de texto en consola.                                                                                                 |
| `curl` / `wget`   | Descarga de archivos y peticiones HTTP/HTTPS desde terminal.                                                                |
| `git`             | Control de versiones y clonado de repositorios.                                                                             |
| `neofetch`        | Muestra información del sistema y hardware en pantalla (alternativa moderna: `fastfetch`).                                  |
| `bash-completion` | Autocompletado inteligente con la tecla `Tab` en Bash.                                                                      |

***

## 4. Configuración y acceso por SSH

Configurar un servidor SSH permite conectarte cómodamente a tu dispositivo Android desde el teclado de un ordenador en la misma red local.

### 4.1. Instalación del servidor y utilidades

```shell
pkg install -y openssh net-tools procps
```

* `openssh`: Proporciona el servidor (`sshd`) y el cliente `ssh`.
* `net-tools`: Añade comandos clásicos de diagnóstico de red como `ifconfig` y `netstat`.
* `procps`: Incluye utilidades de gestión de procesos como `ps`, `top` y `pkill`.

### 4.2. Verificar la autenticación por contraseña

Comprueba que el parámetro `PasswordAuthentication` esté habilitado (`yes`) en la configuración del demonio SSH:

```shell
grep -E "^#?PasswordAuthentication" $PREFIX/etc/ssh/sshd_config
```

Si aparece comentado o en `no`, edita `$PREFIX/etc/ssh/sshd_config` con `vim` y déjalo como `PasswordAuthentication yes`.

### 4.3. Usuario, contraseña e inicio del servicio

1. Consulta el nombre de usuario asignado por Termux (por ejemplo, `u0_a245`):

```shell
whoami
```

2. Establece una contraseña para ese usuario:

```shell
passwd
```

3. Inicia el demonio SSH en segundo plano (en Termux escucha por defecto en el puerto **8022**, ya que Android bloquea puertos inferiores a 1024 sin _root_):

```shell
sshd
```

> **Consejo:** Ejecuta `termux-wake-lock` antes de bloquear la pantalla del teléfono para evitar que Android suspenda la CPU y corte la sesión SSH. Para detener el servidor más adelante, usa `pkill sshd`.

### 4.4. Conexión desde otro equipo

1. Obtén la dirección IP local de tu Android (normalmente en la interfaz `wlan0`):

```shell
ip -4 addr show wlan0
```

2. Desde la terminal de tu ordenador, conéctate sustituyendo `usuario` por la salida de `whoami` e `ip` por la dirección obtenida:

```shell
ssh usuario@ip -p 8022
```

<figure><img src="../.gitbook/assets/image (97).png" alt="Conexión SSH activa hacia Termux"><figcaption><p>Sesión SSH conectada al entorno Termux en Android.</p></figcaption></figure>
