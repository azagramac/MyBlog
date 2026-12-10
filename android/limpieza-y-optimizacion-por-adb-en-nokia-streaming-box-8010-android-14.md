---
description: >-
  El objetivo es retirar telemetría, rastreadores, filas patrocinadas y apps
  preinstaladas no deseadas manteniendo intactos el mando, HDMI-CEC, audio/DRM y
  el sintonizador TDT StreamView.
---

# 📺 Limpieza y optimización por ADB en Nokia Streaming Box 8010 (Android 14)

<figure><img src="../.gitbook/assets/image (226).png" alt=""><figcaption></figcaption></figure>

### 🚀 1. Estrategia de arranque y cambio de cuenta

En el arranque inicial por Ethernet, el asistente exige iniciar sesión con una cuenta de Google:

1. 👤 **Cuenta puente:** Completar la configuración inicial con una cuenta secundaria temporal.
2. ⚙️ **Depuración ADB:** Ir a **Ajustes → Sistema → Acerca de**, pulsar 7 veces en **Compilación**, activar la depuración por red/ADB en **Opciones para desarrolladores**\
   ![](../.gitbook/assets/captura02.png)  ![](../.gitbook/assets/captura03.png)\
   y anotar la IP (`10.10.1.145:5555`).
3. 🧹 **Limpieza y reinicio:** Ejecutar el script en modo `--dry`, revisar la lista, confirmar, verificar que los paquetes quedan fuera del usuario `0` sin PID activo y dejar que la cuenta atrás de 5 segundos reinicie el equipo (`adb reboot`).
4. 🔑 **Cuenta definitiva:** Tras el reinicio, añadir la cuenta principal en **Ajustes → Cuentas e inicio de sesión**, quitar la secundaria y **evitar un Factory Reset** (restablecer de fábrica volvería a instalar los paquetes eliminados del perfil `0`).

### 📦 2. Paquetes eliminados del perfil de usuario 0

De **139 paquetes** iniciales en usuario `0`, se eliminaron **20 paquetes** mediante `pm uninstall -k --user 0`, quedando **119 paquetes** tras el reinicio:

#### 🕵️ Publicidad, telemetría y rastreadores (9)

* 📡 `com.hoppr.androidtv.thumper.prodtv` — Servicio de telemetría y anuncios Hoppr (OEM).
* 📊 `com.google.android.feedback` — Envío de informes de errores y telemetría a Google.
* 📋 `com.android.tv.feedbackconsent` — Consentimiento y diagnósticos en Android TV.
* 🔗 `com.google.android.partnersetup` — Rastreo de atribución de socios (RLZ).
* 🛡️ `com.android.adservices.api` — APIs de publicidad y medición (Privacy Sandbox).
* 🎯 `com.android.ondevicepersonalization.services` — Motor local de personalización de anuncios.
* 🧠 `com.android.federatedcompute.services` — Entrenamiento federado sobre patrones de uso.
* 🐛 `com.nes.bugreportsender` — Enviador de registros de fallos del fabricante (NES).
* 🌐 `com.nes.skywayclient` — Cliente de diagnóstico y soporte remoto (SEI/NES).

#### 🏭 Spam de inicio, recomendaciones y auto-instalaciones (4)

* 📥 `android.autoinstalls.config.sei` — Descarga automática de apps patrocinadas (SEI).
* 🖼️ `com.nes.leanbacklauncher.partnercustomizer` — Inyección de filas y banners patrocinados (NES).
* 📺 `com.nes.seilivetv` — Canales promocionales de TV del fabricante.
* 💡 `com.google.android.tvrecommendations` — Motor de filas de recomendaciones en Android TV.

#### 🛠️ Utilidades de fábrica y servicios innecesarios (3)

* 🧪 `com.utsmta.app` — Utilidad interna de diagnóstico de fábrica.
* 🖨️ `com.android.printspooler` — Cola de impresión del sistema.
* 🗣️ `com.google.android.marvin.talkback` — Lector de pantalla de accesibilidad (TalkBack).

#### 🎬 Aplicaciones de terceros preinstaladas (4)

* 🍿 `com.netflix.ninja` — Netflix (variante TV).
* 📦 `com.amazon.amazonvideo.livingroom` — Amazon Prime Video.
* ✨ `com.disney.disneyplus` — Disney+.
* 🎵 `com.google.android.youtube.tvmusic` — YouTube Music TV.

### 🛡️ 3. Componentes conservados

* 📡 **TDT StreamView y DVB:** `com.nes.dvb.playtest`, `org.dtvkit.inputsource`, `com.droidlogic.tvinput` y `com.nes.seiserialportrouter`.
* 📅 **Sincronización de calendario:** `com.google.android.syncadapters.calendar`.
* 🧩 **Apps y launcher:** `com.netflix.tokenmanager`, `com.google.android.youtube.tv`, `com.google.android.play.games`, `com.google.android.tvlauncher` y `com.google.android.katniss`.
* 🎮 **Mando, audio y HDMI-CEC:** `com.nes.blerc`, `com.nes.coreservice`, `com.nes.recents`, `com.nes.remoteota.one`, `com.nes.remoteota.six`, `com.nes.remoteota.two`, `com.nes.sound.daemon`, `com.nes.tvglobalkeyhandler`, `com.sei.hdmi.services`, `com.standard.irtvcontrol`, `com.google.android.tv.remote.service` y `com.dolby.android.audio.service`.

### 💻 4. Script

```shellscript
#!/usr/bin/env bash
set -euo pipefail

MODE="inspect"    # inspect (default, read-only) | clean (--dry, prompts confirmation, removes, verifies, and reboots)
DRY_FILE=""
MANUAL_TARGET=""
FORCE=0
ASSUME_YES=0

while [ "$#" -gt 0 ]; do
  case "$1" in
    --dry)
      MODE="clean"
      if [ "${2:-}" != "" ] && [[ "${2:-}" != -* ]]; then
        DRY_FILE="$2"
        shift 2
      else
        shift
      fi
      ;;
    --dry=*)
      MODE="clean"
      DRY_FILE="${1#--dry=}"
      shift
      ;;
    --force)
      FORCE=1
      shift
      ;;
    -y|--yes)
      ASSUME_YES=1
      shift
      ;;
    -h|--help)
      echo "Usage:"
      echo "  $0 [<ip:port|serial>]                     -> Read-only mode: checks connection and lists packages"
      echo "  $0 [<ip:port|serial>] --dry               -> Uninstalls default list, verifies, and reboots"
      echo "  $0 [<ip:port|serial>] --dry <file>        -> Uninstalls list from <file>, verifies, and reboots"
      echo "  Extra options: --force (ignores model warning) | -y / --yes (skips interactive confirmation)"
      exit 0
      ;;
    *)
      MANUAL_TARGET="$1"
      shift
      ;;
  esac
done

if [ -t 1 ]; then
  C_RESET=$'\033[0m'
  C_BOLD=$'\033[1m'
  C_DIM=$'\033[2m'
  C_RED=$'\033[31m'
  C_GREEN=$'\033[32m'
  C_YELLOW=$'\033[33m'
  C_BLUE=$'\033[34m'
  C_CYAN=$'\033[36m'
else
  C_RESET="" C_BOLD="" C_DIM="" C_RED="" C_GREEN="" C_YELLOW="" C_BLUE="" C_CYAN=""
fi

print_banner() {
  echo "${C_CYAN}${C_BOLD}"
  echo "╔══════════════════════════════════════════════════════════════╗"
  echo "║        📺 NOKIA STREAMING BOX 8010 — ADB DEBLOAT TOOL        ║"
  echo "║             Safe cleanup for user profile (0)                ║"
  echo "╚══════════════════════════════════════════════════════════════╝"
  echo "${C_RESET}"
}

print_section() {
  local icon="$1"
  local title="$2"
  echo ""
  echo "${C_BLUE}${C_BOLD}${icon}  ${title}${C_RESET}"
  echo "${C_DIM}──────────────────────────────────────────────────────────────${C_RESET}"
}

die() {
  echo ""
  echo "${C_RED}${C_BOLD}❌ Error:${C_RESET} $1" >&2
  exit 1
}

print_banner

if ! command -v adb >/dev/null 2>&1; then
  die "'adb' is not installed or not in PATH."
fi

if [ -n "$MANUAL_TARGET" ]; then
  if ! adb devices | awk 'NR>1 && $2=="device" {print $1}' | grep -Fxq "$MANUAL_TARGET"; then
    die "Device '${MANUAL_TARGET}' is not connected in 'device' state."
  fi
  TARGET="$MANUAL_TARGET"
else
  CONNECTED_DEVICES=$(adb devices | awk 'NR>1 && $2=="device" {print $1}')
  DEVICE_COUNT=$(printf '%s\n' "$CONNECTED_DEVICES" | sed '/^$/d' | wc -l)

  if [ "$DEVICE_COUNT" -eq 0 ]; then
    die "No ADB device detected in 'device' state. Check 'adb devices'."
  elif [ "$DEVICE_COUNT" -gt 1 ]; then
    echo "${C_YELLOW}${C_BOLD}⚠️  Multiple devices are connected:${C_RESET}"
    printf '   • %s\n' $CONNECTED_DEVICES
    die "Specify a target: $0 <ip:port|serial> [--dry [<file>]]"
  fi
  TARGET=$(printf '%s' "$CONNECTED_DEVICES" | tr -d '[:space:]')
fi

MODEL=$(adb -s "$TARGET" shell -n getprop ro.product.model 2>/dev/null | tr -d '\r' || true)
ANDROID_VER=$(adb -s "$TARGET" shell -n getprop ro.build.version.release 2>/dev/null | tr -d '\r' || true)

echo "🔌 Target   : ${C_BOLD}${TARGET}${C_RESET}"
echo "📦 Model    : ${C_BOLD}${MODEL:-unknown}${C_RESET}"
echo "🤖 Android  : ${C_BOLD}${ANDROID_VER:-unknown}${C_RESET}"

IS_NOKIA_8010=0
if [[ "${MODEL,,}" == *"8010"* || "${MODEL,,}" == *"nokia"* || "${MODEL,,}" == *"streaming box"* ]]; then
  IS_NOKIA_8010=1
fi

if [ "$MODE" = "clean" ] && [ "$IS_NOKIA_8010" -eq 0 ] && [ "$FORCE" -ne 1 ]; then
  die "Model '${MODEL:-unknown}' does not match Nokia Streaming Box 8010. Use --force if intentional."
elif [ "$IS_NOKIA_8010" -eq 0 ]; then
  echo "${C_YELLOW}⚠️  Warning: Model ('${MODEL:-unknown}') does not match Nokia 8010.${C_RESET}"
fi

CUSTOM_PKGS=()
if [ "$MODE" = "clean" ] && [ -n "$DRY_FILE" ]; then
  [ -f "$DRY_FILE" ] || die "File '${DRY_FILE}' does not exist."
  [ -r "$DRY_FILE" ] || die "No read permissions for '${DRY_FILE}'."

  while IFS= read -r line || [ -n "$line" ]; do
    clean_line=$(printf '%s' "$line" | sed 's/#.*//; s/^[[:space:]]*//; s/[[:space:]]*$//; s/\r$//')
    [ -n "$clean_line" ] && CUSTOM_PKGS+=("$clean_line")
  done < "$DRY_FILE"

  [ "${#CUSTOM_PKGS[@]}" -gt 0 ] || die "File '${DRY_FILE}' contains no valid packages."
fi

INSTALLED_PKGS=$(adb -s "$TARGET" shell -n pm list packages --user 0 2>/dev/null | tr -d '\r' | sed 's/^package://')
TOTAL_INSTALLED=$(printf '%s\n' "$INSTALLED_PKGS" | sed '/^$/d' | wc -l)

CANDIDATES=(
  "com.hoppr.tv|🕵️  1. Ads, telemetry, and trackers|Hoppr core ad engine / client"
  "com.hoppr.androidtv.thumper.prodtv|🕵️  1. Ads, telemetry, and trackers|Hoppr telemetry and ad service (OEM)"
  "com.google.android.feedback|🕵️  1. Ads, telemetry, and trackers|Google crash reporting and telemetry sender"
  "com.android.tv.feedbackconsent|🕵️  1. Ads, telemetry, and trackers|Android TV diagnostics consent and reporting"
  "com.google.android.partnersetup|🕵️  1. Ads, telemetry, and trackers|Partner attribution tracking (RLZ)"
  "com.android.adservices.api|🕵️  1. Ads, telemetry, and trackers|Advertising and measurement APIs (Privacy Sandbox)"
  "com.android.ondevicepersonalization.services|🕵️  1. Ads, telemetry, and trackers|On-device ad personalization engine"
  "com.android.federatedcompute.services|🕵️  1. Ads, telemetry, and trackers|Federated learning on usage patterns"
  "com.nes.bugreportsender|🕵️  1. Ads, telemetry, and trackers|Manufacturer crash log sender (NES)"
  "com.nes.skywayclient|🕵️  1. Ads, telemetry, and trackers|Remote diagnostics and support client (SEI/NES)"

  "android.autoinstalls.config.sei|🏭  2. Home screen spam, recommendations, and auto-installs|Automatic download of sponsored apps (SEI)"
  "com.nes.leanbacklauncher.partnercustomizer|🏭  2. Home screen spam, recommendations, and auto-installs|Sponsored rows and banner injection (NES)"
  "com.nes.seilivetv|🏭  2. Home screen spam, recommendations, and auto-installs|Manufacturer promotional live TV channels"
  "com.google.android.tvrecommendations|🏭  2. Home screen spam, recommendations, and auto-installs|Android TV recommendation rows engine"

  "com.utsmta.app|🛠️  3. Factory utilities and unnecessary TV services|Internal factory diagnostic utility"
  "com.android.printspooler|🛠️  3. Factory utilities and unnecessary TV services|System print spooler"
  "com.google.android.marvin.talkback|🛠️  3. Factory utilities and unnecessary TV services|Accessibility screen reader (TalkBack)"

  "com.netflix.ninja|🎬  4. Pre-installed third-party apps|Netflix (TV variant)"
  "com.netflix.mediaclient|🎬  4. Pre-installed third-party apps|Netflix (standard variant)"
  "com.amazon.amazonvideo.livingroom|🎬  4. Pre-installed third-party apps|Amazon Prime Video"
  "com.disney.disneyplus|🎬  4. Pre-installed third-party apps|Disney+"
  "com.spotify.tv.android|🎬  4. Pre-installed third-party apps|Spotify TV"
  "com.google.android.youtube.tvmusic|🎬  4. Pre-installed third-party apps|YouTube Music TV"
  "com.rtve.play.tv|🎬  4. Pre-installed third-party apps|RTVE Play TV"
  "rtve.asb.es|🎬  4. Pre-installed third-party apps|RTVE (alternative package)"
  "es.rtve.infantil|🎬  4. Pre-installed third-party apps|Clan RTVE"
  "clan.asb.es|🎬  4. Pre-installed third-party apps|Clan RTVE (alternative package)"
)

if [ "$MODE" = "clean" ] && [ -n "$DRY_FILE" ]; then
  SOURCE_LIST=()
  for pkg in "${CUSTOM_PKGS[@]}"; do
    SOURCE_LIST+=("${pkg}|📄  List from file (${DRY_FILE})|External list package")
  done
else
  SOURCE_LIST=("${CANDIDATES[@]}")
fi

TO_REMOVE=()
SKIPPED=0

for entry in "${SOURCE_LIST[@]}"; do
  IFS='|' read -r pkg sec desc <<< "$entry"
  if printf '%s\n' "$INSTALLED_PKGS" | grep -Fxq "$pkg"; then
    TO_REMOVE+=("$entry")
  else
    SKIPPED=$((SKIPPED + 1))
  fi
done

LOG_FILE="debloat_nokia8010_$(date +%Y%m%d_%H%M%S).log"
REMOVED=0
FAILED=0
REMOVED_LIST=()
VERIFIED_OK=0
VERIFIED_WARN=0

if [ "$MODE" = "inspect" ]; then
  echo "🔍 Mode     : ${C_CYAN}${C_BOLD}READ-ONLY (no arguments)${C_RESET} — no changes will be made"

  print_section "📦" "Packages installed in user 0 (${TOTAL_INSTALLED})"
  printf '%s\n' "$INSTALLED_PKGS" | sed '/^$/d' | sort | while IFS= read -r pkg; do
    printf "  ${C_DIM}•${C_RESET} %s\n" "$pkg"
  done

  print_section "🎯" "Cleanup candidates detected on this device (${#TO_REMOVE[@]})"
  if [ "${#TO_REMOVE[@]}" -eq 0 ]; then
    echo "  ${C_DIM}No packages from the default list are installed.${C_RESET}"
  else
    for entry in "${TO_REMOVE[@]}"; do
      IFS='|' read -r pkg sec desc <<< "$entry"
      printf "  ${C_YELLOW}•${C_RESET} ${C_BOLD}%-42s${C_RESET} ${C_DIM}%s${C_RESET}\n" "$pkg" "$desc"
    done
  fi
else
  echo "🧹 Mode     : ${C_YELLOW}${C_BOLD}CLEANUP, VERIFICATION, AND REBOOT (--dry)${C_RESET}"
  [ -n "$DRY_FILE" ] && echo "📄 Source   : ${C_BOLD}${DRY_FILE}${C_RESET}"
  echo "📝 Log file : ${C_CYAN}${LOG_FILE}${C_RESET}"

  if [ "${#TO_REMOVE[@]}" -eq 0 ]; then
    echo ""
    echo "${C_YELLOW}ℹ️  No matching packages are present on this device to uninstall.${C_RESET}"
  else
    print_section "📋" "Packages to be removed (${#TO_REMOVE[@]})"
    for entry in "${TO_REMOVE[@]}"; do
      IFS='|' read -r pkg sec desc <<< "$entry"
      printf "  ${C_YELLOW}•${C_RESET} ${C_BOLD}%-42s${C_RESET} ${C_DIM}%s${C_RESET}\n" "$pkg" "$desc"
    done

    if [ "$ASSUME_YES" -ne 1 ]; then
      echo ""
      echo "${C_YELLOW}${C_BOLD}⚠️  Confirmation required:${C_RESET}${#TO_REMOVE[@]} packages will be uninstalled from user profile 0 on ${TARGET}."
      read -r -p "Do you confirm uninstalling these packages? [y/N]: " CONFIRM_UNINSTALL
      if [[ "${CONFIRM_UNINSTALL,,}" != "y" ]]; then
        die "Operation canceled by user. No changes were made."
      fi
    fi

    last_sec=""
    for entry in "${TO_REMOVE[@]}"; do
      IFS='|' read -r pkg sec desc <<< "$entry"
      if [ "$sec" != "$last_sec" ]; then
        print_section "${sec%%  *}" "${sec#*  }"
        last_sec="$sec"
      fi

      output=$(adb -s "$TARGET" shell -n pm uninstall -k --user 0 "$pkg" 2>&1 | tr -d '\r')
      if [[ "$output" == *"Success"* ]]; then
        REMOVED=$((REMOVED + 1))
        REMOVED_LIST+=("$pkg")
        printf '%s\n' "$pkg" >> "$LOG_FILE"
        printf "  ${C_GREEN}✅ removed${C_RESET}    ${C_BOLD}%-42s${C_RESET} %s\n" "$pkg" "$desc"
      else
        FAILED=$((FAILED + 1))
        printf "  ${C_RED}❌ failed${C_RESET}     ${C_BOLD}%-42s${C_RESET} %s\n" "$pkg" "$output"
      fi
    done

    if [ "${#REMOVED_LIST[@]}" -gt 0 ]; then
      print_section "🔎" "Post-cleanup status verification (${#REMOVED_LIST[@]} packages)"
      POST_PKGS=$(adb -s "$TARGET" shell -n pm list packages --user 0 2>/dev/null | tr -d '\r' | sed 's/^package://')

      for pkg in "${REMOVED_LIST[@]}"; do
        in_user0=0
        running_pid=""

        if printf '%s\n' "$POST_PKGS" | grep -Fxq "$pkg"; then
          in_user0=1
        fi
        running_pid=$(adb -s "$TARGET" shell -n pidof "$pkg" 2>/dev/null | tr -d '\r' || true)

        if [ "$in_user0" -eq 0 ] && [ -z "$running_pid" ]; then
          VERIFIED_OK=$((VERIFIED_OK + 1))
          printf "  ${C_GREEN}✔️  clean${C_RESET}      ${C_BOLD}%-42s${C_RESET} absent from user 0 and no running process\n" "$pkg"
        else
          VERIFIED_WARN=$((VERIFIED_WARN + 1))
          printf "  ${C_RED}⚠️  warning${C_RESET}    ${C_BOLD}%-42s${C_RESET} present=%s pid=%s\n" "$pkg" "$in_user0" "${running_pid:-none}"
        fi
      done
    fi
  fi
fi

echo ""
echo "${C_CYAN}${C_BOLD}╔══════════════════════════════════════════════════════════════╗"
echo "║                       📊 FINAL SUMMARY                       ║"
echo "╠══════════════════════════════════════════════════════════════╣"
if [ "$MODE" = "inspect" ]; then
  printf "║  ${C_CYAN}🔌 ADB Status                : %-31s${C_CYAN}║\n" "Connected ($TARGET)"
  printf "║  ${C_CYAN}📦 Total user 0 packages     : %-31s${C_CYAN}║\n" "$TOTAL_INSTALLED"
  printf "║  ${C_YELLOW}🎯 Detected candidates       : %-31s${C_CYAN}║\n" "${#TO_REMOVE[@]}"
  printf "║  ${C_DIM}🔒 Changes made              : %-31s${C_CYAN}║\n" "0 (read-only)"
else
  printf "║  ${C_GREEN}✅ Removed                   : %-31s${C_CYAN}║\n" "$REMOVED"
  printf "║  ${C_DIM}⏭️  Not present in build      : %-31s${C_CYAN}║\n" "$SKIPPED"
  printf "║  ${C_RED}❌ Failed                    : %-31s${C_CYAN}║\n" "$FAILED"
  if [ "$REMOVED" -gt 0 ]; then
    printf "║  ${C_CYAN}🔎 Verified clean            : %-31s${C_CYAN}║\n" "${VERIFIED_OK} OK / ${VERIFIED_WARN} warn"
  fi
fi
echo "╚══════════════════════════════════════════════════════════════╝${C_RESET}"

if [ "$MODE" = "clean" ] && [ "$REMOVED" -gt 0 ]; then
  echo "💾 Removed packages saved to: ${C_BOLD}${LOG_FILE}${C_RESET}"

  if [ "$FAILED" -eq 0 ] && [ "$VERIFIED_WARN" -eq 0 ]; then
    echo ""
    echo "${C_GREEN}${C_BOLD}✨ Verification passed successfully.${C_RESET} The device will reboot automatically (press Ctrl+C to cancel)."
    for i in 5 4 3 2 1; do
      printf "\r${C_YELLOW}🔄 Rebooting %s in %s second(s)... ${C_RESET}" "$TARGET" "$i"
      sleep 1
    done
    printf "\r${C_CYAN}${C_BOLD}🚀 Sending reboot command to %s...          ${C_RESET}\n" "$TARGET"
    adb -s "$TARGET" reboot
  else
    echo ""
    echo "${C_YELLOW}⚠️  Automatic reboot skipped due to failures or verification warnings.${C_RESET}"
  fi
fi
```

output esperado:

```
jose@ryzen:~$ ./clean-nokia8010.sh 10.10.1.145:5555 --dry

╔══════════════════════════════════════════════════════════════╗
║        📺 NOKIA STREAMING BOX 8010 — ADB DEBLOAT TOOL        ║
║          Limpieza segura del perfil de usuario (0)           ║
╚══════════════════════════════════════════════════════════════╝

🔌 Destino  : 10.10.1.145:5555
📦 Modelo   : Nokia Streaming Box 8010
🤖 Android  : 14
🧹 Modo     : LIMPIEZA, VERIFICACIÓN Y REINICIO (--dry)
📝 Registro : debloat_nokia8010_20261210_115149.log

📋  Paquetes que se van a eliminar (20)
──────────────────────────────────────────────────────────────
  • com.hoppr.androidtv.thumper.prodtv         Servicio de telemetría y anuncios Hoppr (OEM)
  • com.google.android.feedback                Envío de informes de errores y telemetría a Google
  • com.android.tv.feedbackconsent             Consentimiento y envío de diagnósticos en Android TV
  • com.google.android.partnersetup            Rastreo de atribución de socios (RLZ)
  • com.android.adservices.api                 APIs de publicidad y medición (Privacy Sandbox)
  • com.android.ondevicepersonalization.services Motor local de personalización de anuncios
  • com.android.federatedcompute.services      Entrenamiento federado sobre patrones de uso
  • com.nes.bugreportsender                    Enviador de registros de fallos del fabricante (NES)
  • com.nes.skywayclient                       Cliente de diagnóstico y soporte remoto (SEI/NES)
  • android.autoinstalls.config.sei            Descarga automática de apps patrocinadas (SEI)
  • com.nes.leanbacklauncher.partnercustomizer Inyección de filas y banners patrocinados (NES)
  • com.nes.seilivetv                          Canales promocionales de TV del fabricante
  • com.google.android.tvrecommendations       Motor de filas de recomendaciones en Android TV
  • com.utsmta.app                             Utilidad interna de diagnóstico de fábrica
  • com.android.printspooler                   Cola de impresión del sistema
  • com.google.android.marvin.talkback         Lector de pantalla de accesibilidad (TalkBack)
  • com.netflix.ninja                          Netflix (variante TV)
  • com.amazon.amazonvideo.livingroom          Amazon Prime Video
  • com.disney.disneyplus                      Disney+
  • com.google.android.youtube.tvmusic         YouTube Music TV

⚠️  Confirmación requerida: Se desinstalarán 20 paquetes del perfil de usuario 0 en 10.10.1.145:5555.
¿Confirmas la desinstalación de estos paquetes? [s/N]: s

🕵️  1. Publicidad, telemetría y rastreadores
──────────────────────────────────────────────────────────────
  ✅ eliminado  com.hoppr.androidtv.thumper.prodtv         Servicio de telemetría y anuncios Hoppr (OEM)
  ✅ eliminado  com.google.android.feedback                Envío de informes de errores y telemetría a Google
  ✅ eliminado  com.android.tv.feedbackconsent             Consentimiento y envío de diagnósticos en Android TV
  ✅ eliminado  com.google.android.partnersetup            Rastreo de atribución de socios (RLZ)
  ✅ eliminado  com.android.adservices.api                 APIs de publicidad y medición (Privacy Sandbox)
  ✅ eliminado  com.android.ondevicepersonalization.services Motor local de personalización de anuncios
  ✅ eliminado  com.android.federatedcompute.services      Entrenamiento federado sobre patrones de uso
  ✅ eliminado  com.nes.bugreportsender                    Enviador de registros de fallos del fabricante (NES)
  ✅ eliminado  com.nes.skywayclient                       Cliente de diagnóstico y soporte remoto (SEI/NES)

🏭  2. Spam de inicio, recomendaciones y auto-instalaciones
──────────────────────────────────────────────────────────────
  ✅ eliminado  android.autoinstalls.config.sei            Descarga automática de apps patrocinadas (SEI)
  ✅ eliminado  com.nes.leanbacklauncher.partnercustomizer Inyección de filas y banners patrocinados (NES)
  ✅ eliminado  com.nes.seilivetv                          Canales promocionales de TV del fabricante
  ✅ eliminado  com.google.android.tvrecommendations       Motor de filas de recomendaciones en Android TV

🛠️  3. Utilidades de fábrica y servicios innecesarios
──────────────────────────────────────────────────────────────
  ✅ eliminado  com.utsmta.app                             Utilidad interna de diagnóstico de fábrica
  ✅ eliminado  com.android.printspooler                   Cola de impresión del sistema
  ✅ eliminado  com.google.android.marvin.talkback         Lector de pantalla de accesibilidad (TalkBack)

🎬  4. Apps de terceros preinstaladas
──────────────────────────────────────────────────────────────
  ✅ eliminado  com.netflix.ninja                          Netflix (variante TV)
  ✅ eliminado  com.amazon.amazonvideo.livingroom          Amazon Prime Video
  ✅ eliminado  com.disney.disneyplus                      Disney+
  ✅ eliminado  com.google.android.youtube.tvmusic         YouTube Music TV

🔎  Verificación de estado post-limpieza (20 paquetes)
──────────────────────────────────────────────────────────────
  ✔️  limpio     com.hoppr.androidtv.thumper.prodtv         ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.google.android.feedback                ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.android.tv.feedbackconsent             ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.google.android.partnersetup            ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.android.adservices.api                 ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.android.ondevicepersonalization.services ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.android.federatedcompute.services      ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.nes.bugreportsender                    ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.nes.skywayclient                       ausente en usuario 0 y sin proceso activo
  ✔️  limpio     android.autoinstalls.config.sei            ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.nes.leanbacklauncher.partnercustomizer ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.nes.seilivetv                          ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.google.android.tvrecommendations       ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.utsmta.app                             ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.android.printspooler                   ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.google.android.marvin.talkback         ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.netflix.ninja                          ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.amazon.amazonvideo.livingroom          ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.disney.disneyplus                      ausente en usuario 0 y sin proceso activo
  ✔️  limpio     com.google.android.youtube.tvmusic         ausente en usuario 0 y sin proceso activo

╔══════════════════════════════════════════════════════════════╗
║                       📊 RESUMEN FINAL                       ║
╠══════════════════════════════════════════════════════════════╣
║  ✅ Eliminados               : 20                            ║
║  ⏭️  No presentes en build   : 7                             ║
║  ❌ Fallos                    : 0                             ║
║  🔎 Verificados limpios      : 20 OK / 0 alerta              ║
╚══════════════════════════════════════════════════════════════╝
💾 Paquetes guardados en: debloat_nokia8010_20261210_115149.log

✨ Verificación superada con éxito. El dispositivo se reiniciará automáticamente (pulsa Ctrl+C para cancelar).
🚀 Reiniciando Nokia Streaming Box 8010 ...
```

### ⚡ 5. Estado post-reinicio y ajustes opcionales

Tras el reinicio y en reposo, el sistema registra `375%idle` sobre `400%cpu`, `2.01 GB` de `MemAvailable` (\~3,5 GB útiles) y `25 GB` libres en `/data/user/0` (95 % libre).

```bash
TARGET="IP_ADDRESS_NOKIA_8010:5555"

# Escalas de animación más ágiles (0.5x)
adb -s "$TARGET" shell settings put global window_animation_scale 0.5
adb -s "$TARGET" shell settings put global transition_animation_scale 0.5
adb -s "$TARGET" shell settings put global animator_duration_scale 0.5

# Diagnósticos y limitación de seguimiento publicitario
adb -s "$TARGET" shell settings put global multi_cb 0
adb -s "$TARGET" shell settings put secure limit_ad_tracking 1

# Retirada opcional de asistentes iniciales tras completar la configuración
adb -s "$TARGET" shell pm uninstall -k --user 0 com.google.android.tungsten.setupwraith
adb -s "$TARGET" shell pm uninstall -k --user 0 com.google.android.onetimeinitializer
```

### 🔒 6. Seguridad, reversibilidad y resumen de resultados

#### 🛡️ Cerrar el acceso ADB al terminar

🔌 Desactiva **Depuración por USB / red** en **Ajustes → Sistema → Opciones para desarrolladores** cuando termines para no dejar el puerto `5555` expuesto en la red local.

#### ♻️ Restaurar un paquete eliminado

📥 Al usar `pm uninstall -k --user 0`, los APK base permanecen en el sistema; si necesitas recuperar cualquier paquete del registro `debloat_nokia8010_*.log`, ejecútalo sin reiniciar:

```bash
adb -s 10.10.1.145:5555 shell cmd package install-existing <nombre_del_paquete>
```

#### 📊 Resumen antes y después

| **Métrica**                        | **Antes de limpiar**            | **Tras limpieza y reposo**  |
| ---------------------------------- | ------------------------------- | --------------------------- |
| 📦 Paquetes en usuario 0           | 139                             | 119 (-20 paquetes)          |
| ⚡ CPU en reposo (`top`)            | Picos de sincronización / fondo | 375 % idle (de 400 % total) |
| 📈 Carga media (`loadavg` 1m)      | Alta durante setup/sincro       | 1.11 (estable en reposo)    |
| 🧠 RAM disponible (`MemAvailable`) | \~1,51 GB                       | 2.01 GB (de 3,5 GB útiles)  |
| 🔄 Swap usada                      | \~288 MB                        | \~182 MB (de 819 MB)        |
| 💾 Espacio libre en `/data`        | 25 GB (95 % libre)              | 25 GB (95 % libre)          |

