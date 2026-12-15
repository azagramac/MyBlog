---
icon: speaker
---

# Audio en Android: Por qué el códec Bluetooth o tus auriculares no bastan

## 🎧 Diferencias: `MediaPlayer` vs. `AndroidX Media3 ExoPlayer`

Cuando hablamos de calidad de sonido en Android, casi toda la conversación suele centrarse en el último eslabón de la cadena: **códecs Bluetooth** (`LDAC`, `aptX HD`, `aptX Lossless`, `LC3` o el modo `SBC Dual Channel` frente a `Joint Stereo`) y **DACs USB externos**.

Sin embargo, en la arquitectura de audio de Android existe un cuello de botella previo mucho más determinante: **el motor de reproducción que utiliza la aplicación**. De poco sirve contar con un enlace inalámbrico de alta tasa de bits o unos auriculares de referencia si la aplicación entrega al sistema operativo una señal limitada, remuestreada o recortada antes siquiera de llegar al mezclador de Android (`AudioFlinger`).

Este artículo analiza, basándose exclusivamente en la **documentación oficial de Android Developers y Android Open Source Project (AOSP)**, las diferencias reales entre el motor histórico del sistema (`android.media.MediaPlayer`) y la arquitectura modular moderna (**`AndroidX Media3 ExoPlayer`** + **`AudioTrack`**), e incluye una **guía práctica reproducible sin&#x20;**_**root**_ para auditar qué hace realmente cualquier app de música en tu móvil.

***

### 🧩 1. El falso mito: ¿Es `ExoPlayer` una extensión de `MediaPlayer`?

**No.** `AndroidX Media3 ExoPlayer` **no hereda, no envuelve ni utiliza `android.media.MediaPlayer`** en ningún punto de su ejecución. Son dos arquitecturas completamente distintas:

* 📦 **`android.media.MediaPlayer` (API 1, Android 1.0):** Es una máquina de estados monolítica ("caja negra") integrada en el propio sistema operativo. La aplicación solo entrega una URI o descriptor de fichero y delega todo el flujo —lectura del contenedor, decodificación y envío al hardware— en procesos nativos del sistema.
* 🛠️ **`AndroidX Media3 ExoPlayer` (Jetpack):** Es un motor modular a nivel de aplicación que **sustituye por completo a `MediaPlayer`**, construyendo su propia cadena multimedia directamente sobre las primitivas de bajo nivel del SDK de Android: **`MediaCodec`** (para decodificación) y **`android.media.AudioTrack`** (para escritura directa de buffers PCM hacia el subsistema de audio).

{% hint style="info" %}
En Jetpack Media3 existe la interfaz común `androidx.media3.common.Player` (que estandariza métodos de transporte como `play()`, `pause()` o `seekTo()` para integrarse con `MediaSession` y Android Auto), pero internamente `ExoPlayer` jamás invoca a `android.media.MediaPlayer`.
{% endhint %}

***

### 🏗️ 2. Comparativa de arquitectura: Caja Negra vs. Cadena Modular

El siguiente diagrama resume cómo viaja una pista de audio desde el archivo o _stream_ hasta el hardware en ambos motores según la especificación de AOSP y Jetpack Media3:

```mermaid
flowchart TD
    subgraph Legacy["📦 Ruta Clásica: android.media.MediaPlayer"]
        L1["Archivo / Stream"] --> L2["MediaPlayer (Caja negra del SO / OEM)"]
        L2 --> L3["AudioFlinger MixerThread (habitualmente PCM 16-bit / 48 kHz)"]
        L3 --> L4["Salida: Bluetooth A2DP / Altavoz / USB"]
    end

    subgraph Modern["🚀 Ruta Moderna: AndroidX Media3 ExoPlayer"]
        M1["Archivo / Stream (DataSource / Extractor)"] --> M2["Renderer: MediaCodec o Decodificador en App (ej. FFmpeg / FLAC)"]
        M2 --> M3["Cadena AudioProcessor (DSP sobre buffers PCM crudos en RAM)"]
        M3 --> M4["AudioSink / DefaultAudioSink"]
        M4 --> M5["android.media.AudioTrack (PCM 32-bit Float / Direct / Offload)"]
        M5 --> M6["AudioFlinger: Mixer Float32 o Direct Bit-Perfect (Android 14+)"]
        M6 --> M7["Salida: DAC USB / Cable / Bluetooth A2DP"]
    end
```

#### 🔍 Diferencias técnicas clave pieza a pieza

<table data-header-hidden><thead><tr><th width="249.4375"></th><th></th><th width="268.3359375"></th></tr></thead><tbody><tr><td>Característica</td><td>📦 <code>android.media.MediaPlayer</code></td><td>🚀 <code>AndroidX Media3 ExoPlayer</code></td></tr><tr><td><strong>Dónde vive el motor</strong></td><td>En el firmware del dispositivo (varía según versión de Android y fabricante/OEM).</td><td>Empaquetado dentro del APK de la app (comportamiento idéntico y actualizable).</td></tr><tr><td><strong>Formatos y contenedores</strong></td><td>Limitados a los que incluya de serie el fabricante del dispositivo.</td><td>Extensible por la app (<code>Extractors</code> propios + extensiones nativas como FLAC, Opus o FFmpeg).</td></tr><tr><td><strong>Acceso al audio crudo (DSP)</strong></td><td>❌ <strong>Sin acceso directo</strong> a los buffers PCM antes de reproducir (limitado a <code>android.media.audiofx</code> del sistema).</td><td>✅ <strong>Acceso total</strong> mediante la interfaz <code>AudioProcessor</code> (<code>ByteBuffer</code> PCM muestra a muestra antes del hardware).</td></tr><tr><td><strong>Salida en 32-bit Float</strong></td><td>⚠️ <strong>No controlable por la app</strong> (Android 10 habilitó precisión <code>float</code> interna en <code>NuPlayer</code> para WAV/FLAC, pero la app no puede exigirla ni inspeccionarla).</td><td>✅ <strong>Control explícito</strong> vía <code>DefaultAudioSink.Builder.setEnableFloatOutput(true)</code> (<code>AudioFormat.ENCODING_PCM_FLOAT</code>).</td></tr><tr><td><strong>Modo USB Bit-Perfect</strong></td><td>❌ Sin control sobre la ruta del mezclador desde el reproductor.</td><td>✅ Integrable con <code>AudioTrack</code> + <code>AudioMixerAttributes.MIXER_BEHAVIOR_BIT_PERFECT</code> (Android 14 / API 34+).</td></tr><tr><td><strong>Reproducción </strong><em><strong>Gapless</strong></em></td><td>Limitada (<code>setNextMediaPlayer</code>), propensa a microcortes según el dispositivo.</td><td>✅ <em>Gapless</em> exacto a nivel de muestra concatenando buffers PCM en el mismo <code>AudioTrack</code> y soporte de <code>Offload</code> con <em>gapless</em> (<code>OFFLOAD_MODE_ENABLED_GAPLESS_REQUIRED</code>).</td></tr></tbody></table>

***

### 🎚️ 3. Las 4 capas que marcan la diferencia en calidad sonora

#### 1️⃣ `AudioProcessor`: DSP antes de tocar el sistema operativo

En Media3, la interfaz `androidx.media3.common.audio.AudioProcessor` permite encadenar etapas de procesado digital de señal (ecualización paramétrica, control de ganancia ReplayGain, _crossfeed_, eliminación de silencios o conversión de frecuencia) **en el espacio de memoria de la aplicación** antes de enviar las muestras al sistema. Al controlar el buffer PCM crudo, una app puede operar internamente en precisión de coma flotante (32 o 64 bits) evitando errores de redondeo acumulativos y _clipping_ digital.

#### 2️⃣ `AudioSink` y `AudioTrack` con `ENCODING_PCM_FLOAT` (32-bit Float)

La evolución del soporte en coma flotante dentro de Android siguió tres hitos documentados oficialmente en **Android Developers** y en la guía **High-Resolution Audio de AOSP** (`highres-effects`):

1. **Android 5.0 (API 21):** Introducción de **`AudioFormat.ENCODING_PCM_FLOAT`** en `AudioTrack` (muestras en coma flotante de precisión simple de 32 bits en el rango nominal `[-1.0, 1.0]`).
2. **Android 9 (Pie):** Migración de la **cadena de efectos de audio del sistema (**_**effect chains**_**)** desde el formato antiguo `int16` estéreo a **`float` multicanal**, eliminando la reconversión forzosa a 16 bits cuando intervenían efectos de audio.
3. **Android 10:** Actualización de los códecs y extractores nativos de **`WAV` y `FLAC`** para soportar salida en **`float`** (preservando `24+ bits` de precisión sin pérdidas) y ampliación de memoria compartida en `AudioFlinger` para múltiples pistas concurrentes de alta resolución.

En Media3, `DefaultAudioSink` envuelve y gestiona directamente una instancia de `android.media.AudioTrack`. Cuando la aplicación habilita `setEnableFloatOutput(true)`:

* El `AudioTrack` entrega muestras en formato **`AudioFormat.ENCODING_PCM_FLOAT`** en lugar de truncarlas a enteros de 16 bits (`ENCODING_PCM_16BIT`).
* Se preserva el rango dinámico superior a los `96 dB` del PCM de 16 bits (esencial para grabaciones de **24 bits** y para atenuaciones digitales o ReplayGain sin pérdida de resolución) y se evita el recorte (_hard clipping_) en picos inter-muestra (`> 0 dBFS`) antes del mezclador o del codificador Bluetooth.

```kotlin
// Configuración oficial en AndroidX Media3 para habilitar salida 32-bit Float en DefaultAudioSink
val renderersFactory = object : DefaultRenderersFactory(context) {
    override fun buildAudioSink(
        context: Context,
        enableFloatOutput: Boolean,
        enableAudioTrackPlaybackParams: Boolean,
        enableOffload: Boolean,
    ): AudioSink {
        return DefaultAudioSink.Builder(context)
            .setEnableFloatOutput(true) // Activa AudioFormat.ENCODING_PCM_FLOAT cuando el dispositivo lo soporta
            .setEnableAudioTrackPlaybackParams(enableAudioTrackPlaybackParams)
            .build()
    }
}
```

#### 3️⃣ `MIXER_BEHAVIOR_BIT_PERFECT` en Android 14+ (API 34) para DACs USB

Históricamente en Android, incluso enviando audio de alta resolución, `AudioFlinger` pasaba la señal por su mezclador software (`MixerThread`), aplicando escalado de volumen y conversión de frecuencia de muestreo (habitualmente a `48 kHz`).

A partir de **Android 14 (API 34)**, Google introdujo en el SDK oficial `AudioMixerAttributes.MIXER_BEHAVIOR_BIT_PERFECT` junto con `AudioManager.getSupportedMixerAttributes()` y `AudioManager.setPreferredMixerAttributes()`:

* Cuando este modo está activo sobre un dispositivo USB compatible (`AudioDeviceInfo.TYPE_USB_DEVICE` / `TYPE_USB_HEADSET`), **el framework de Android desactiva toda mezcla por software, todo remuestreo, todo escalado de volumen y todo efecto del sistema**.
* El flujo de audio atraviesa el framework y el HAL de audio **bit a bit intacto** hasta el DAC externo, respetando la frecuencia nativa de cada pista (`44.1 kHz`, `88.2 kHz`, `96 kHz`, `192 kHz`, etc.).

{% hint style="info" %}
**¿Qué ocurre cuando escuchas por Bluetooth?**\
El protocolo Bluetooth A2DP nunca es `bit-perfect` respecto a un máster de estudio sin comprimir (salvo perfiles específicos sin pérdida dentro de sus propios límites de frecuencia/tasa), ya que exige codificar la señal con un códec (SBC, AAC, aptX, LDAC). Precisamente por eso importa tanto el motor de la app: entregar a `AudioFlinger` una pista `PCM_FLOAT` limpia evita sumar cuantización previa a 16 bits o artefactos de procesado antes de que el codificador Bluetooth comprima la señal.
{% endhint %}

***

### 🧪 4. Laboratorio práctico: Comprueba tú mismo qué motor y formato usa cualquier app (sin _root_)

Cualquier usuario puede auditar en tiempo real qué formato exacto, qué frecuencia de muestreo y qué tipo de hilo de `AudioFlinger` está abriendo su aplicación de música favorita usando únicamente **ADB** (`Android Debug Bridge`) desde un ordenador, **sin necesidad de permisos&#x20;**_**root**_.

#### 📋 Requisitos previos

1. Tener instalado `adb` (`Android SDK Platform-Tools`) en tu PC/Mac/Linux.\
   [https://developer.android.com/tools/releases/platform-tools](https://developer.android.com/tools/releases/platform-tools)
2. Activar **Depuración por USB** (o **Depuración inalámbrica**) en _Ajustes → Opciones para desarrolladores_ de tu móvil Android.
3. Un archivo de prueba **FLAC de 24-bit / 96 kHz** (o **44.1 kHz**) guardado en el teléfono.

***

#### 🔬 Prueba 1: Inspeccionar la pista real en `AudioFlinger`&#x20;

(`16-bit` vs. `32-bit Float` y remuestreo)

1.  Conecta el móvil por ADB y comprueba que responde:

    ```bash
    adb devices
    ```
2. Abre la **App de musica que suelas usar** (por ejemplo, un reproductor básico basado en `MediaPlayer` o sin salida Float) y pon a reproducir el archivo FLAC.
3.  Con la música sonando, ejecuta:

    ```bash
    adb shell dumpsys media.audio_flinger
    ```
4. Repite el mismo comando reproduciendo **exactamente el mismo archivo FLAC** en una **App** basada en `Media3 ExoPlayer` con salida de alta resolución / `32-bit Float`.\
   [https://github.com/azagramac/music-app-android](https://github.com/azagramac/music-app-android)

##### 🧐 Cómo interpretar la salida oficial de `AudioFlinger`

Busca en la salida los bloques `Output thread` (`MixerThread` o `DirectOutputThread`) y la tabla **`Tracks of which ... are active`**:

* **Tipo de hilo (`Output thread`):**
  * `MixerThread`: La señal pasa por el mezclador software del sistema (ruta habitual para altavoces y Bluetooth).
  * `DirectOutput` / `Offload`: La señal evita el mezclador estándar de Android y va por ruta directa o _hardware offload_ al DSP/HAL.
* **Formato real del `AudioTrack` (`Format`):**
  * `0x1` (`AUDIO_FORMAT_PCM_16_BIT`): La app está entregando enteros de **16 bits** al sistema, aunque tu archivo original sea de 24 bits.
  * `0x5` (`AUDIO_FORMAT_PCM_FLOAT`): La app está entregando **coma flotante de 32 bits (`32-bit Float`)** a `AudioFlinger`, preservando todo el rango dinámico de los 24 bits y el margen de cabecera (_headroom_).
* **Frecuencia de muestreo (`Sample rate`):**
  * Compara la columna `SR` / `Sample rate` del _track_ de la aplicación con el `Sample rate` global del hilo de salida (`HAL format` / `Output thread`). Si reproduces un FLAC a `44100 Hz` o `96000 Hz` y el hilo de salida opera fijo a `48000 Hz`, verás en acción el remuestreador (`Resampler`) de Android.

Para filtrar directamente las líneas clave en Linux/macOS:

```bash
adb shell "dumpsys media.audio_flinger | grep -E 'Output thread|HAL format|Sample rate|Format|Active|BitPerfect'"
```

***

#### 🔌 Prueba 2: Verificar el modo USB Bit-Perfect en Android 14+

Si conectas un **DAC USB externo** a un dispositivo con Android 14 o superior:

1. Conecta el DAC USB e inicia la reproducción de una pista `44.1 kHz` y después otra de `96 kHz`.
2.  Inspecciona tanto `audio_flinger` como la política de rutas de audio (`audio_policy`):

    ```bash
    adb shell dumpsys media.audio_policy
    ```
3. En la sección de dispositivos de salida (`AUDIO_DEVICE_OUT_USB_DEVICE` / `USB_HEADSET`) y atributos de mezclador (`Preferred mixer attributes` / `MIXER_BEHAVIOR_BIT_PERFECT`), podrás comprobar:
   * Qué frecuencias y formatos nativos reporta el DAC USB a Android (`Dynamic profiles`).
   * Si la aplicación ha negociado `MIXER_BEHAVIOR_BIT_PERFECT` y si la frecuencia del hilo de salida cambia dinámicamente de `44100 Hz` a `96000 Hz` siguiendo al archivo original sin pasar por `48000 Hz`.

***

#### 📡 Prueba 3: Auditar el códec y modo de canal Bluetooth activo (`SBC`, `AAC`, `aptX`, `LDAC`)

Para comprobar qué códec, frecuencia, profundidad de bits y modo de canal (`JOINT_STEREO` vs. `DUAL_CHANNEL` / tasa de bits) está negociando realmente Android con tus auriculares o coche Bluetooth:

```bash
adb shell "dumpsys bluetooth_manager | grep -i -E 'a2dp|codec|sample|bits|channel|rate' -C 2"
```

Ahí podrás contrastar:

1. Qué está negociando el enlace Bluetooth (`dumpsys bluetooth_manager`: códec, `SampleRate`, `BitsPerSample`, `ChannelMode`).
2. Qué le está entregando realmente tu reproductor de música a Android antes del codificador Bluetooth (`dumpsys media.audio_flinger`: `AUDIO_FORMAT_PCM_16_BIT` frente a `AUDIO_FORMAT_PCM_FLOAT`).

***

### 📚 5. Fuentes oficiales de referencia

Toda la información técnica y los comandos de diagnóstico de este documento proceden exclusivamente de la documentación oficial de Google:

1. **Android Developers — Jetpack Media3 ExoPlayer Overview:**\
   https://developer.android.com/media/media3/exoplayer
2. **Android Developers — `AudioProcessor` (Media3 API Reference):**\
   https://developer.android.com/reference/androidx/media3/common/audio/AudioProcessor
3. **Android Developers — `AudioSink` & `DefaultAudioSink.Builder` (`setEnableFloatOutput`):**\
   https://developer.android.com/reference/androidx/media3/exoplayer/audio/DefaultAudioSink.Builder
4. **Android Developers — `android.media.MediaPlayer` (Platform API Reference):**\
   https://developer.android.com/reference/android/media/MediaPlayer
5. **Android Developers — `android.media.AudioTrack` & `AudioFormat.ENCODING_PCM_FLOAT`:**\
   https://developer.android.com/reference/android/media/AudioTrack\
   https://developer.android.com/reference/android/media/AudioFormat#ENCODING\_PCM\_FLOAT
6. **Android Developers — Android 14 Bit-Perfect USB Audio (`AudioMixerAttributes.MIXER_BEHAVIOR_BIT_PERFECT` & `AudioManager.setPreferredMixerAttributes`):**\
   https://developer.android.com/reference/android/media/AudioMixerAttributes#MIXER\_BEHAVIOR\_BIT\_PERFECT\
   https://developer.android.com/reference/android/media/AudioManager#setPreferredMixerAttributes(android.media.AudioAttributes,android.media.AudioDeviceInfo,android.media.AudioMixerAttributes)
7. **Android Open Source Project (AOSP) — High-Resolution Audio & Float Processing in `AudioFlinger`:**\
   https://source.android.com/docs/core/audio/highres-effects
8. **Android Open Source Project (AOSP) — Audio Debugging (`dumpsys media.audio_flinger`):**\
   https://source.android.com/docs/core/audio/debugging
