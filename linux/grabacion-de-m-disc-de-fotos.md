---
icon: compact-disc
---

# Grabación de M-Disc de Fotos

Esta documentación detalla el proceso para organizar miles de imágenes a través de sus metadatos lógicos, estructurarlas en un formato compatible con reproductores de salón y masterizarlas en piedra sintética (**M-Disc**) mediante una conexión nativa SATA utilizando un búfer masivo en memoria RAM.

***

#### 📂 Paso 1: Organizar las fotos automáticamente por fechas

Este comando interroga los metadatos internos **EXIF** (la fecha real de captura de la lente) de cada archivo `.jpg` y los copia organizados cronológicamente sin alterar las propiedades lógicas del archivo.\
\
Instalar la herramienta de extracción de metadatos

```shellscript
sudo apt install -y exiftool
```

Copiar y estructurar las fotos en un árbol plano apto para reproductores de salón

```shellscript
exiftool -r '-Directory<CreateDate' -d M_DISC_FOTOS/%Y_%m_%d_Fotos -ext jpg .
```

* **Regla de compatibilidad:** Estructura carpetas llanas (`Año_Mes_Día_Fotos`) para evitar que el chip de los reproductores de televisión se sature al explorar subdirectorios profundos.

***

#### 💿 Paso 2: Generar la imagen híbrida compatible (ISO)

Para asegurar que las imágenes mantengan su ordenamiento, metadatos y puedan ser decodificadas tanto por sistemas modernos (UEFI/Sistemas operativos) como por electrodomésticos de salón, se genera una imagen con sistemas de archivos combinados **UDF** e **ISO9660**

```shellscript
genisoimage -o fotos_mdisc.iso -R -J -allow-limited-size -udf M_DISC_FOTOS/
```

Usa el código con precaución.

* **`-R -J`**: Extensiones Rock Ridge y Joliet. Mantienen los nombres largos legibles y los atributos intactos.
* **`-udf`**: Sistema de archivos universal obligatorio para la compatibilidad con lectoras de televisión modernas.

***

#### 🚀 Paso 3: Masterización en M-Disc con Búfer en RAM.

Dado que el M-Disc graba esculpiendo físicamente una capa de piedra sintética, el láser requiere energía constante y un flujo de datos ininterrumpido. Elevamos el colchón de seguridad a **1 Gigabyte real en la memoria RAM**.\
\
Lanzar la grabación de alta precisión bit a bit

```shellscript
pv -B 1g fotos_mdisc.iso | growisofs -use-the-force-luke=bufsize:1024m -dvd-compat -speed=2 -Z /dev/sr0=/dev/stdin
```

Usa el código con precaución.

* **`pv -B 1g`**: Reserva el primer escudo de 1 GB de memoria RAM para la precarga del archivo de imagen.
* **`bufsize:1024m`**: Fuerza al motor de grabación a reservar un segundo escudo de 1 GB de RAM exclusivo para la interfaz de la unidad `/dev/sr0`.
* **`-speed=2`**: Fuerza una velocidad baja y constante. Es crucial en M-Disc para que el láser queme la piedra de forma ultra-precisa y sin errores de refracción.
* **`-dvd-compat`**: Cierra y finaliza el disco de forma definitiva emulando un DVD-ROM de fábrica.

***

#### 🛡️ Paso 4: Verificación Física Bit a Bit (Post-Grabación)

Una vez finalizada la grabación, la bandeja se abrirá automáticamente. Introduce de nuevo el disco para comprobar que la consistencia criptográfica del M-Disc es idéntica a la fuente original.

```shellscript
dd if=/dev/sr0 bs=2048 count=$(echo "$(stat -c "%s" fotos_mdisc.iso) / 2048" | bc) | sha256sum && sha256sum fotos_mdisc.iso
```

Usa el código con precaución.

* Si ambas cadenas de texto alfanuméricas coinciden, tus recuerdos han quedado inmortalizados para los próximos 1000 años.
