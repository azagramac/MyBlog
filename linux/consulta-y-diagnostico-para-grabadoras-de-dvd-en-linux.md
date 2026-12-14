---
icon: disc-drive
---

# Consulta y diagnóstico para grabadoras de DVD en Linux

📑 Guía documenta el procedimiento para interrogar al subsistema de almacenamiento óptico a bajo nivel. Permite identificar el controlador físico, auditar las capacidades asignadas por el kernel y verificar las restricciones de firmware regionales.

***

#### 🔍 1: Identificación y Perfilado del Hardware

Para determinar el fabricante OEM, la interfaz de bus y la revisión de microcódigo (firmware) integrada en la unidad, se realiza una introspección del árbol de dispositivos SCSI del sistema.

```shellscript
sudo lshw -class disk | grep -A 8 cdrom
```

output:

```shellscript
$ sudo lshw -class disk | grep -A 8 cdrom
  *-cdrom
       description: DVD-RAM writer
       product: DVDRAM GTC0N
       vendor: HL-DT-ST
       physical id: 0
       bus info: scsi@4:0.0.0
       logical name: /dev/cdrom
       logical name: /dev/sr0
       version: 1.00
       capabilities: removable audio cd-r cd-rw dvd dvd-r dvd-ram
       configuration: ansiversion=5 status=ready
     *-medium
          physical id: 0
          logical name: /dev/cdrom
          capabilities: partitioned partitioned:dos
          configuration: signature=5f26e954
```

#### 📋 Salida de Referencia e Interpretación (HL-DT-ST GTC0N)

* **Identificador de Entrada:** `*-cdrom` ➔ Indica un dispositivo de almacenamiento de tipo óptico secuencial.
* **Vendor / Product:** `HL-DT-ST` / `DVDRAM GTC0N` ➔ Unidad de integración fabricada por _Hitachi-LG Data Storage_.
* **Versión (Firmware):** `1.00` ➔ Microcódigo inicial de fábrica grabado en la memoria EEPROM.
* **Bus Info:** `scsi@4:0.0.0` ➔ Mapeo en el bus SCSI/SATA (Canal 4, ID 0).
* **Logical Names:** `/dev/cdrom` y `/dev/sr0` ➔ Nombres de bloque lógicos asignados por el subsistema `udev`.
* **Capabilities / Configuration:** `removable audio cd-r cd-rw dvd dvd-r dvd-ram` / `status=ready` ➔ El subsistema detecta la unidad en estado operativo óptimo y expone sus banderas primitivas de hardware.

***

#### 📊 2: Interrogación y Desglose de Parámetros del Kernel (`procfs`)

El archivo `/proc/sys/dev/cdrom/info` actúa como una interfaz directa con el driver `cdrom.c` del Kernel de Linux. Expone variables de estado binarias (`1` para activo/soportado, `0` para inactivo/no soportado) y propiedades del subsistema de almacenamiento.

```shellscript
cat /proc/sys/dev/cdrom/info
```

📋 Glosario y Diccionario Técnico de Parámetros

<table data-header-hidden><thead><tr><th width="204"></th><th width="66"></th><th width="88"></th><th></th></tr></thead><tbody><tr><td><strong>Parámetro del Kernel</strong></td><td><strong>Valor</strong></td><td><strong>Soporte</strong></td><td><strong>Significado y Comportamiento Técnico</strong></td></tr><tr><td><strong><code>drive name</code></strong></td><td><code>sr0</code></td><td>—</td><td><strong>Identificador del dispositivo:</strong> Nombre de bloque lógico asignado por el subsistema <code>SCSI</code> (<code>sr</code> proviene de <em>SCSI Read-only</em>).</td></tr><tr><td><strong><code>drive speed</code></strong></td><td><code>24</code></td><td>—</td><td><strong>Velocidad máxima de reloj:</strong> Capacidad de transferencia de datos pico en unidades CD (24x equivale a ~3,600 KB/s).</td></tr><tr><td><strong><code>drive # of slots</code></strong></td><td><code>1</code></td><td>—</td><td><strong>Ranuras físicas:</strong> Indica si el dispositivo es una lectora de un solo disco (<code>1</code>) o un cargador/carrusel de múltiples discos (Cambiador/Jukebox).</td></tr><tr><td>💽 <strong><code>Can close tray</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>Cierre motorizado:</strong> El motor del actuador de la bandeja acepta comandos de cierre mediante la llamada al sistema <code>ioctl(CDROMCLOSETRAY)</code>.</td></tr><tr><td>💽 <strong><code>Can open tray</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>Apertura por software:</strong> Permite expulsar la bandeja de forma remota o mediante comandos de consola como <code>eject</code>.</td></tr><tr><td>🔒 <strong><code>Can lock tray</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>Bloqueo de seguridad:</strong> Permite que el sistema operativo bloquee físicamente la bandeja para evitar que el usuario la abra a mitad de una grabación.</td></tr><tr><td>🎚️ <strong><code>Can change speed</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>Velocidad dinámica:</strong> El controlador puede reducir o aumentar la velocidad de rotación para mitigar el ruido de vibración o corregir errores de lectura.</td></tr><tr><td>🔀 <strong><code>Can select disk</code></strong></td><td><code>0</code></td><td>No ❌</td><td><strong>Selección de ranura:</strong> Reservado para cargadores de múltiples discos. Al ser una unidad con una sola ranura, su valor es nulo.</td></tr><tr><td>📑 <strong><code>Can read multisession</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>Multisesión:</strong> Capacidad de enlazar y leer múltiples tablas de contenido (<code>TOC</code>) creadas en un disco óptico en diferentes sesiones de grabación.</td></tr><tr><td>🪪 <strong><code>Can read MCN</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>Lectura de catálogo MCN:</strong> Capacidad de leer el <em>Media Catalog Number</em> (código de barras / código EAN) embebido en la pista cero de los discos comerciales.</td></tr><tr><td>🔔 <strong><code>Reports media changed</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>Notificación de cambio:</strong> Envía una interrupción de hardware directa al demonio de almacenamiento para avisar inmediatamente si se ha sacado o introducido un disco.</td></tr><tr><td>🎵 <strong><code>Can play audio</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>CD de audio analógico:</strong> Decodificación nativa de pistas de audio <em>Red Book</em> (CDDA) a través de llamadas de control de audio directas.</td></tr><tr><td>💿 <strong><code>Can write CD-R</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>Grabación CD-R:</strong> Modulación de potencia del láser optimizada para quemar el tinte orgánico de discos compactos grabables de un solo uso.</td></tr><tr><td>🔄 <strong><code>Can write CD-RW</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>Grabación CD-RW:</strong> Modulación del láser capaz de invertir la fase del material del disco (cristalino a amorfo) para reescritura.</td></tr><tr><td>📀 <strong><code>Can read DVD</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>Lectura DVD:</strong> Capacidad óptica del hardware para enfocar el haz láser de menor longitud de onda (650 nm) requerido para leer las pistas compactas de un DVD.</td></tr><tr><td>🎞️ <strong><code>Can write DVD-R</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>Grabación DVD-R / DVD+R:</strong> Soporte para la modulación y quemado de capas de DVD comunes, y por extensión de la aleación mineral de los discos de archivo <strong>M-DISC DVD</strong>.</td></tr><tr><td>🐏 <strong><code>Can write DVD-RAM</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>Grabación DVD-RAM:</strong> Soporte completo de bajo nivel para el formato físico de disco duro óptico de acceso aleatorio.</td></tr><tr><td>⛰️ <strong><code>Can read MRW</code></strong></td><td><code>0</code></td><td>No ❌</td><td><strong>Lectura Mount Rainier:</strong> Carece de la lógica de firmware para leer el sistema de gestión de defectos <em>CD-MRW</em> en segundo plano.</td></tr><tr><td>⛰️ <strong><code>Can write MRW</code></strong></td><td><code>0</code></td><td>No ❌</td><td><strong>Escritura Mount Rainier:</strong> No soporta el formateado ni empaquetado de datos a bajo nivel bajo este estándar heredado de los años 2000.</td></tr><tr><td>💾 <strong><code>Can write RAM</code></strong></td><td><code>1</code></td><td>Sí ✅</td><td><strong>Escritura en bloques RAM:</strong> Vinculado estrechamente al parámetro <code>DVD-RAM</code>. Indica que el kernel tiene permiso para montar el medio óptico como un sistema de archivos de escritura directa sincrónica.</td></tr></tbody></table>

***

#### 🌐 3: Auditoría del Esquema RPC (Regional Playback Control)

Las grabadoras modernas implementan el estándar **RPC Phase II**, donde la lógica del contador y bloqueo regional reside de manera estricta en el firmware de la unidad. Para volcar estos registros binarios con la herramienta `regionset`, es imperativo insertar un medio óptico previo a la ejecución.

```bash
sudo regionset /dev/sr0
```

{% hint style="warning" %}
Para evitar la mutación de los registros de la EEPROM, responder `n` ante el prompt de modificación
{% endhint %}

output:

```shellscript
$ sudo regionset /dev/sr0
Current drive parameters for /dev/sr0:
  RPC Type: Phase II (Hardware)
  RPC Status: no region code set (bitmask=0xFF)
  Vendor may reset the RPC 4 times
  User is allowed change the region setting 5 times
Would you like to change the region setting for this drive? [y/n]: n
```

🔓 Diagnóstico del Bloqueo por Hardware

* **RPC Type:** `Phase II (Hardware)` ➔ El control geográfico está delegado al firmware y no al sistema operativo del host.
* **RPC Status:** `no region code set (bitmask=0xFF)` ➔ La máscara de bits hexadecimal indica que la unidad está en estado _Virgin/Unset_. No se ha fijado ninguna máscara de bits regional en el controlador.
* **Vendor Resets Available:** `4` ➔ El firmware permite reiniciar la configuración regional un máximo de 4 veces mediante herramientas autorizadas de servicio técnico.
* **User Changes Available:** `5` ➔ Contador decreciente de intentos. El primer medio comercial con cifrado regional insertado forzará la inicialización de la máscara de bits y restará un intento del contador (`5 -> 4`).
* **Mitigación en GNU/Linux:** Utilizando la biblioteca de descifrado dinámico `libdvdcss2`, el reproductor simula las claves de autenticación en el espacio de usuario (RAM), eludiendo la necesidad de invocar las llamadas de cambio de región a la controladora SCSI.

***

#### 💿 4: Análisis de Estructura y Capas de Medios Optimizados (`MMC`)

Para extraer la telemetría avanzada de un disco montado, se envían comandos MMC (Multimedia Commands) directamente al controlador óptico para leer la zona del _Lead-In_, lo que expone los metadatos reales del fabricante del sustrato óptico.💻 Comando de Ejecución.

```bash
dvd+rw-mediainfo /dev/sr0
```

output de ejemplo:

```shellscript
$ dvd+rw-mediainfo /dev/sr0
INQUIRY:                [HL-DT-ST][DVDRAM GTC0N    ][1.00]
GET [CURRENT] CONFIGURATION:
 Mounted Media:         10h, DVD-ROM
 Media ID:              CMC MAG. AM3
 Current Write Speed:   8.0x1385=11080KB/s
 Write Speed #0:        4.0x1385=5540KB/s
 Speed Descriptor#0:    00/1935823 R@8.0x1385=11080KB/s W@4.0x1385=5540KB/s
READ DVD STRUCTURE[#0h]:
 Media Book Type:       00h, DVD-ROM book [revision 0]
 Legacy lead-out at:    1935824*2KB=3964567552
READ DISC INFORMATION:
 Disc status:           complete
 Number of Sessions:    1
 State of Last Session: complete
 Number of Tracks:      1
READ TRACK INFORMATION[#1]:
 Track State:           complete
 Track Start Address:   0*2KB
 Free Blocks:           0*2KB
 Track Size:            1935824*2KB
 Last Recorded Address: 1935823*2KB
FABRICATED TOC:
 Track#1  :             14@0
 Track#AA :             14@1935824
 Multi-session Info:    #1@0
READ CAPACITY:          1935824*2048=3964567552
```

🔎 Inspección Analítica del Medio Montado

* **Mounted Media:** `10h, DVD-ROM` ➔ Tipo de medio lógico reportado por el lector según la especificación del estándar físico.
* **Media ID:** `CMC MAG. AM3` ➔ Identificador único del fabricante del disco físico (_CMC Magnetics Corporation_). Esto permite verificar la calidad real del medio (estratificación de calidad de la fábrica de origen), independientemente de la marca comercial impresa en el disco.
* **Media Book Type:** `00h, DVD-ROM book [revision 0]` ➔ Indica la compatibilidad lógica del formato del disco en lectores de salón antiguos.
* **Read Capacity:** `1935824*2048=3964567552` ➔ Geometría lógica del disco: número de sectores multiplicados por el tamaño de bloque estándar de un DVD (2048 bytes), lo que da un tamaño binario exacto de datos de \~3.69 GiB.
