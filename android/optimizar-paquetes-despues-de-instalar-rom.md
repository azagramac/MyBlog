# 📦 Optimizar paquetes

<img src="../.gitbook/assets/image (107).png" alt="" data-size="line"> [Información oficial sobre rendimiento y perfiles en Android](https://developer.android.com/training/wearables/compose/performance?hl=es-419)

***

## ⚙️ ¿Qué es la optimización de paquetes y en qué influye?

Las aplicaciones de Android se distribuyen en bytecode (`.dex`). Para ejecutarlas, Android Runtime (**ART**) combina interpretación, compilación sobre la marcha (**JIT**, _Just-In-Time_) y compilación anticipada a código máquina nativo (**AOT**, _Ahead-Of-Time_, generando archivos `.odex` y `.vdex`).

De forma nativa, Android solo ejecuta esta optimización en segundo plano cuando el teléfono está **inactivo, conectado al cargador y con la pantalla apagada**. Forzar este proceso manualmente tras instalar una ROM o restaurar tus aplicaciones aporta mejoras directas en:

* **Consumo de batería:** Al estar el código ya traducido a lenguaje máquina nativo, el procesador no tiene que compilar instrucciones constantemente cada vez que abres o utilizas una app, reduciendo picos de CPU y temperatura.
* **Arranque más rápido:** Las aplicaciones abren mucho antes en frío al evitar la fase de interpretación inicial.
* **Fluidez de interfaz:** Elimina microcortes (_stuttering_) al hacer _scroll_, cargar pantallas complejas o cambiar entre aplicaciones.
* **Almacenamiento interno:** Según el perfil elegido, los binarios compilados ocuparán más o menos espacio en `/data/app`.

<figure><img src="../.gitbook/assets/1796757017067.jpg" alt=""><figcaption></figcaption></figure>

***

## 📋 Requisitos

Puedes realizar la optimización desde el propio teléfono (si tienes root) o desde un ordenador mediante ADB (sin necesidad de root):

**Opción A: Desde el teléfono (con Root)**

* Custom ROM (o ROM stock rooteada)
* Permisos **root** (Magisk, KernelSU o APatch)
* [Termux](instalar-termux.md)

**Opción B: Desde PC (sin Root)**

* Ordenador con **ADB** (_Android Debug Bridge_) instalado
* **Depuración USB** activada en _Ajustes > Opciones para desarrolladores_

***

## 📊 Perfiles y modos de compilación disponibles

El comando `cmd package compile` permite indicar el nivel de compilación mediante el parámetro `-m <modo>`:

| Perfil / Modo       | Qué compila                                                                                                                             | Uso de almacenamiento | Rendimiento                                             |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------- | ------------------------------------------------------- |
| **`verify`**        | Solo verifica el bytecode `.dex` sin generar código máquina nativo.                                                                     | Mínimo                | Bajo (depende totalmente de JIT en ejecución).          |
| **`quicken`**       | Verifica e incorpora optimizaciones básicas de bytecode. _(Obsoleto en versiones recientes de Android)_.                                | Bajo                  | Medio-bajo.                                             |
| **`speed-profile`** | Compila en AOT **únicamente** los métodos y clases registrados en el perfil de uso de cada app (y los perfiles base del desarrollador). | Equilibrado           | Alto (prácticamente idéntico a `speed` en el uso real). |
| **`speed`**         | Compila en AOT **todo** el código de la aplicación a código máquina nativo, se use o no.                                                | Alto                  | Máximo desde el primer arranque.                        |
| **`everything`**    | Compila absolutamente todo el código, incluidas rutas raramente ejecutadas o de inicialización.                                         | Muy alto              | Máximo, pero sin mejora perceptible frente a `speed`.   |

### ¿Cuáles son los perfiles más equilibrados?

* **`speed-profile` (El más equilibrado para todo el sistema):** Es el estándar recomendado para la mayoría de aplicaciones. Ofrece casi la misma fluidez y ahorro energético que `speed` en las pantallas y funciones que realmente utilizas, pero ocupa mucho menos espacio y tarda menos en compilar.
* **`speed` (Para apps críticas o recién instaladas):** Compila la aplicación al 100 % sin depender de su historial de uso. Es ideal para aplicar de forma selectiva a las 10–20 apps que abres a diario (mensajería, navegador, mapas, cámara, banca o multimedia).
* **Estrategia híbrida (La más óptima):** Aplicar `speed` a tus aplicaciones principales de uso diario y `speed-profile` al resto de aplicaciones instaladas.

***

## 🚀 Métodos de ejecución

### 1. Optimización automática estándar del sistema (`bg-dexopt-job`)

Este comando lanza la tarea de mantenimiento oficial de Android de forma inmediata, aplicando `speed-profile` según las reglas internas del sistema.

Abrimos [Termux](instalar-termux.md) y ejecutamos:

```bash
su -c "cmd package bg-dexopt-job"
```

_(Si lo haces desde PC sin root, ejecuta `adb shell cmd package bg-dexopt-job`)._

En función de la potencia del dispositivo y de los paquetes instalados, tardará entre unos segundos y varios minutos en responder. Cuando finalice, devolverá `Success`:

![](<../.gitbook/assets/image (108).png>)

***

### 2. Compilación manual por perfiles (`cmd package compile`)

Si quieres forzar la recompilación (`-f`) inmediatamente tras instalar tus apps sin esperar a que Android genere estadísticas de uso:

**Compilar todas las apps instaladas por el usuario (`-3`) con `speed-profile`:**

*   **Desde Termux (con root):**

    ```bash
    su -c 'for pkg in $(pm list packages -3 | cut -d: -f2); do echo "Compilando $pkg..."; cmd package compile -m speed-profile -f "$pkg"; done'
    ```
*   **Desde PC (ADB):**

    ```bash
    adb shell 'for pkg in $(pm list packages -3 | cut -d: -f2); do echo "Compilando $pkg..."; cmd package compile -m speed-profile -f "$pkg"; done'
    ```

**Compilar apps concretas de uso intensivo en modo `speed`:**

```bash
adb shell 'for pkg in org.telegram.messenger.web com.android.chrome com.google.android.apps.maps; do echo "Compilando $pkg..."; cmd package compile -m speed -f "$pkg"; done'
```

_(Sustituye o añade los nombres de paquete que prefieras; puedes obtener la lista completa de tus apps instaladas ejecutando `pm list packages -3 | cut -d: -f2 | sort`)._

**Compilar absolutamente todos los paquetes (usuario + sistema) con `speed-profile`:**

```bash
su -c "cmd package compile -m speed-profile -f -a"
```

***

## ✅ Verificación y recomendaciones posteriores

*   **Comprobar el estado de una app:** Puedes verificar qué perfil tiene aplicado cualquier paquete ejecutando:

    ```bash
    adb shell dumpsys package <nombre.del.paquete> | grep -m1 "status="
    ```

    El resultado mostrará `status=speed-profile` o `status=speed`.
* **¿Es necesario reiniciar?** **No.** Los nuevos binarios compilados se enlazan automáticamente al instante. Las apps cerradas usarán el código optimizado en su próxima apertura; si alguna app principal ya estaba abierta en segundo plano, basta con cerrarla desde la vista de recientes y volver a abrirla.
* **Cuándo repetir el proceso:** Ejecuta este mantenimiento después de instalar todas tus apps tras flashear una ROM, después de una actualización grande del sistema (OTA) o tras actualizar un lote grande de aplicaciones en Google Play o F-Droid (ya que al actualizar una app se sobrescribe su compilación anterior).
