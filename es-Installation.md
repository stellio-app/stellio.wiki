> 🇪🇸 [Inicio](es-Home) · **Instalación** · [Primeros pasos](es-Getting-Started) · [Guía paso a paso](es-How-To) · [Biblioteca](es-Library) · [Impresoras](es-Printers) · [Filamento](es-Filament) · [Descargas](es-Downloads) · [Inteligencia artificial](es-AI) · [Costes y gestión](es-Costs-and-Management) · [Acceso remoto y móvil](es-Remote-Access) · [Edición servidor](es-Server-Edition) · [Ajustes y datos](es-Settings-and-Data) · [Solución de problemas](es-Troubleshooting) · [Contribuir](es-Contributing) · [Novedades](es-Changelog)

# Instalación

| Plataforma | Archivo / método | Modo |
|---|---|---|
| 🪟 Windows | `Stellio-Setup-<version>.exe` | Aplicación de escritorio |
| 🪟 Windows portátil | `Stellio-v<version>-portable-win64.zip` | Aplicación de escritorio, sin instalación |
| 🍎 macOS | `.dmg` (Apple Silicon `arm64` o Intel `x86_64`) | Aplicación de escritorio |
| 🐧 Linux | `Stellio-v<version>-x86_64.AppImage` | Aplicación de escritorio |
| 🍓 Raspberry Pi / Linux | `install-pi.sh` | Servidor (navegador) |
| 🖥️ Proxmox VE | `stellio-lxc.sh` | Contenedor LXC con un solo comando |
| 📲 Android | APK complementario | Ver [Acceso remoto y móvil](es-Remote-Access) |

Todos los archivos están en la página [Releases](https://github.com/stellio-app/stellio/releases), cada uno con una suma de verificación `.sha256`.

## Windows

1. Descargue el instalador desde las Releases.
2. Ejecute `Stellio-Setup-<version>.exe`.
3. Listo.

**Versión portátil**: descomprima en cualquier lugar (disco, memoria USB) y ejecute `Stellio.exe`. Sus datos permanecen en la carpeta `data` junto al ejecutable (conserve el archivo `portable.flag`).

> ⚠️ El instalador **no está firmado**: Windows SmartScreen puede mostrar una advertencia. Compruebe el `.sha256` si lo desea; la actualización integrada lo verifica antes de instalar.

## macOS

Abra el `.dmg` y arrastre Stellio a Aplicaciones. Elija el archivo adecuado para su Mac: `arm64` (M1, M2, M3…) o `x86_64` (Intel). Las compilaciones no están notarizadas: en el primer inicio, clic derecho → **Abrir**.

> Si la pantalla queda en blanco: el puerto 5000 puede estar ocupado por el «Receptor AirPlay» de macOS. Stellio elige entonces automáticamente otro puerto libre. Ver [Solución de problemas](es-Troubleshooting).

## Linux (AppImage)

```bash
chmod +x Stellio-v*-x86_64.AppImage
./Stellio-v*-x86_64.AppImage
```
El AppImage incluye su información de actualización (`.zsync`).

## Raspberry Pi / servidor Linux

Modo **servidor sin interfaz**: Stellio funciona en segundo plano y se usa desde un navegador. Más detalles en [Edición servidor](es-Server-Edition).

```bash
curl -O https://raw.githubusercontent.com/stellio-app/stellio/main/install-pi.sh
chmod +x install-pi.sh
./install-pi.sh
```

## Proxmox VE

En el **Shell del host Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/stellio-app/stellio/main/stellio-lxc.sh)"
```
Detalles en [Edición servidor](es-Server-Edition).

## Actualizaciones

- **Escritorio**: Stellio detecta las nuevas versiones en GitHub y aplica un parche `.zip` (mismo mecanismo en Windows, macOS y Linux). El widget «Actualización» del panel abre la ventana de actualización.
- **Servidor**: la misma actualización automática, o `update-stellio` (contenedor LXC) / `./install-pi.sh` (Raspberry Pi).
- En el primer inicio de cada versión, los módulos que falten (presupuestos PDF, importación de hojas de cálculo, notificaciones…) se descargan automáticamente.

---
<sub>🌍 [🇫🇷 Français](fr-Installation) · [🇬🇧 English](en-Installation) · [🇩🇪 Deutsch](de-Installation) · [🇵🇹 Português](pt-Installation) · [🇮🇹 Italiano](it-Installation) · [🇨🇳 中文](zh-Installation) · [🇯🇵 日本語](ja-Installation) · [Todos los idiomas](Home)</sub>
