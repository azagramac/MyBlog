---
icon: bolt-lightning
---

# Error ata9 en dispositivo SATA

#### 🛠️ Solución al Error de Enlace SATA (ataX) en Linux

En kernels superiores al **5.13**, ciertas unidades SATA (SSDs, HDDs o unidades ópticas como grabadora de DVD y Blu-ray) sufren microcortes y reinicios cíclicos debido a las políticas agresivas de ahorro de energía del sistema operativo.

#### 🔍 Síntomas del problema en el `dmesg`

El registro del kernel muestra un bucle infinito de caídas y reconfiguraciones de velocidad similares a estas

```bash
[  176.012197] ata9: SATA link up 1.5 Gbps (SStatus 113 SControl 300)
[  176.030125] ata9.00: configured for UDMA/133
[  186.473202] ata9.00: limiting speed to UDMA/100:PIO4
[  187.352274] ata9: SATA link up 1.5 Gbps (SStatus 113 SControl 300)
[  187.386497] ata9.00: configured for UDMA/100
```

***

#### 📋 Paso 1: Diagnóstico inicial

Antes de aplicar cualquier cambio, consulta la política de energía activa en tus controladores SATA.

```bash
cat /sys/class/scsi_host/host*/link_power_management_policy
```

* Si la salida muestra valores como `med_power_with_dipm` o `keep_firmware_settings`, el puerto está intentando suspender la unidad de forma agresiva.
* Si el valor **NO** es `max_performance`, es necesario aplicar una solución.

***

#### ⏱️ Opción A: Solución temporal (pruebas)

Aplica el modo de máximo rendimiento en caliente para comprobar si los ruidos mecánicos o los errores del `dmesg` cesan de inmediato.

```
echo "max_performance" | sudo tee /sys/class/scsi_host/host*/link_power_management_policy
```

{% hint style="info" %}
Al reiniciar el equipo, este cambio se perderá
{% endhint %}

***

#### 🚀 Opción B: Solución definitiva mediante GRUB (Recomendada)

Esta es la opción más limpia y directa. Fuerza al controlador AHCI del kernel a iniciar todos los puertos SATA en modo de alto rendimiento desde el primer segundo del arranque, anulando los valores por defecto de la compilación.

1.  📝 Abre el archivo de configuración de GRUB

    ```bash
    sudo vim /etc/default/grub
    ```


2.  ✍️ Añade el parámetro `ahci.mobile_lpm_policy=1` dentro de la línea `GRUB_CMDLINE_LINUX_DEFAULT`:text

    ```bash
    GRUB_CMDLINE_LINUX_DEFAULT="quiet splash ahci.mobile_lpm_policy=1"
    ```


3.  🔄 Actualiza el cargador de arranque para asentar los cambios:bash

    ```bash
    sudo update-grub
    ```



***

#### 📑 Opción C: Solución permanente mediante Reglas de Udev

Si prefieres mantener los parámetros de arranque limpios, puedes delegar el cambio al gestor de dispositivos **Udev** para que aplique la política cada vez que detecte un puerto SCSI/SATA.

1.  📁 Muévete al directorio de reglas del sistema

    ```bash
    cd /etc/udev/rules.d/
    ```


2.  📄 Crea un nuevo archivo de configuración:bash

    ```bash
    sudo vim 50-power-save.rules
    ```


3.  💾 Pega el siguiente contenido y guarda el archivo:text

    ```bash
    ACTION=="add", SUBSYSTEM=="scsi_host", KERNEL=="host*", ATTR{link_power_management_policy}="max_performance"
    ```



***

#### 🏁 Verificación final

Tras aplicar la **Opción B** o la **Opción C**, reinicia la máquina y comprueba que el bus SATA se mantiene estable y libre de excepciones lógicas

```bash
sudo dmesg | grep -iE "ata[0-9]|link down|exception"
```
