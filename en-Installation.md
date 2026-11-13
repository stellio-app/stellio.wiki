> 🇬🇧 [Home](en-Home) · **Installation** · [Getting started](en-Getting-Started) · [Step-by-step guide](en-How-To) · [Library](en-Library) · [Printers](en-Printers) · [Filament](en-Filament) · [Downloads](en-Downloads) · [Artificial intelligence](en-AI) · [Costs and management](en-Costs-and-Management) · [Remote and mobile access](en-Remote-Access) · [Server edition](en-Server-Edition) · [Settings and data](en-Settings-and-Data) · [Troubleshooting](en-Troubleshooting) · [Contributing](en-Contributing) · [What's new](en-Changelog)

# Installation

| Platform | File / method | Mode |
|---|---|---|
| 🪟 Windows | `Stellio-Setup-<version>.exe` | Desktop app |
| 🪟 Windows portable | `Stellio-v<version>-portable-win64.zip` | Desktop app, no installation |
| 🍎 macOS | `.dmg` (Apple Silicon `arm64` or Intel `x86_64`) | Desktop app |
| 🐧 Linux | `Stellio-v<version>-x86_64.AppImage` | Desktop app |
| 🍓 Raspberry Pi / Linux | `install-pi.sh` | Server (browser) |
| 🖥️ Proxmox VE | `stellio-lxc.sh` | One-command LXC container |
| 📲 Android | Companion APK | See [Remote and mobile access](en-Remote-Access) |

All files are on the [Releases](https://github.com/stellio-app/stellio/releases) page, each with a `.sha256` checksum.

## Windows

1. Download the installer from the Releases.
2. Run `Stellio-Setup-<version>.exe`.
3. Done.

**Portable version**: unzip anywhere (disk, USB drive) and run `Stellio.exe`. Your data stays in the `data` folder next to the executable (keep the `portable.flag` file).

> ⚠️ The installer is **not code-signed**: Windows SmartScreen may show a warning. Check the `.sha256` if you wish; the built-in updater verifies it before installing.

## macOS

Open the `.dmg` and drag Stellio to Applications. Pick the file that matches your Mac: `arm64` (M1, M2, M3…) or `x86_64` (Intel). Builds are not notarized: on first launch, right-click → **Open**.

> If the screen stays white: port 5000 may be taken by macOS "AirPlay Receiver". Stellio then automatically picks another free port. See [Troubleshooting](en-Troubleshooting).

## Linux (AppImage)

```bash
chmod +x Stellio-v*-x86_64.AppImage
./Stellio-v*-x86_64.AppImage
```
The AppImage embeds its update information (`.zsync`).

## Raspberry Pi / Linux server

**Headless server** mode: Stellio runs in the background and is used from a browser. See [Server edition](en-Server-Edition) for details.

```bash
curl -O https://raw.githubusercontent.com/stellio-app/stellio/main/install-pi.sh
chmod +x install-pi.sh
./install-pi.sh
```

## Proxmox VE

In the **Proxmox host Shell**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/stellio-app/stellio/main/stellio-lxc.sh)"
```
Details in [Server edition](en-Server-Edition).

## Updates

- **Desktop**: Stellio detects new versions from GitHub and applies a `.zip` patch (same mechanism on Windows, macOS and Linux). The dashboard "Update" widget opens the update window.
- **Server**: same automatic update, or `update-stellio` (LXC container) / `./install-pi.sh` (Raspberry Pi).
- On the first launch of each version, missing modules (PDF quotes, spreadsheet import, notifications…) are downloaded automatically.

---
<sub>🌍 [🇫🇷 Français](fr-Installation) · [🇩🇪 Deutsch](de-Installation) · [🇪🇸 Español](es-Installation) · [🇵🇹 Português](pt-Installation) · [🇮🇹 Italiano](it-Installation) · [🇨🇳 中文](zh-Installation) · [🇯🇵 日本語](ja-Installation) · [All languages](Home)</sub>
