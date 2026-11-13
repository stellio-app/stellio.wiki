> 🇬🇧 [Home](en-Home) · [Installation](en-Installation) · [Getting started](en-Getting-Started) · [Step-by-step guide](en-How-To) · [Library](en-Library) · [Printers](en-Printers) · [Filament](en-Filament) · [Downloads](en-Downloads) · [Artificial intelligence](en-AI) · [Costs and management](en-Costs-and-Management) · [Remote and mobile access](en-Remote-Access) · **Server edition** · [Settings and data](en-Settings-and-Data) · [Troubleshooting](en-Troubleshooting) · [Contributing](en-Contributing) · [What's new](en-Changelog)

# Server edition

The **server edition** turns on for Linux (Raspberry Pi, VM, LXC, Docker) or with `STELLIO_HEADLESS=1`. Windows and macOS keep the desktop app. Stellio runs in the background and is used from a browser: `http://<ip>:5000`.

## Raspberry Pi / Linux
Requirements: Raspberry Pi 4 or 5 recommended, **64-bit** Raspberry Pi OS.

`install-pi.sh` installs system dependencies (`ffmpeg`, `unrar`, 3D rendering libraries), a dedicated Python environment and a `stellio` **systemd service** that starts at boot and restarts on crash.

```bash
sudo systemctl status stellio
sudo systemctl restart stellio
sudo journalctl -u stellio -f
```
Low on RAM? Increase swap if installing the Python dependencies fails, then rerun the script.

## Proxmox VE (LXC container)
The `stellio-lxc.sh` script offers **default** or **advanced** settings (CTID, cores, RAM, disk, bridge, VLAN, DHCP or static IP, storage, host folder to mount), then:
- creates an **unprivileged Debian 12** container (2 cores, 2 GB RAM, 32 GB disk, start on boot);
- installs Stellio in it with `install-pi.sh`;
- prints the address `http://<container-ip>:5000` and the root password.

```bash
pct exec <CTID> -- update-stellio              # update
pct exec <CTID> -- journalctl -u stellio -f    # logs
```
- **Non-interactive mode**: variables `var_mode=default var_cpu=4 var_ram=4096 var_disk=16 var_ip=192.168.1.50/24 var_gw=192.168.1.1` (list at the top of the script).
- **Storage**: `var_choose_storage=1`, `var_storage`, `var_template_storage`.
- Script **language**: `var_lang=en` (fr, en, de, es, pt, it, zh, ja).
- **Sources**: in this container, only **SMB/NFS** shares are offered. With `var_mount=/host:/mnt/models`, "Local folder" is allowed too. Setting: `/etc/systemd/system/stellio.service.d/sources.conf` (`STELLIO_ALLOWED_SOURCE_TYPES`).

## Safeguards (1.0.7)
`install-pi.sh` sets up:
- a **check every minute** (`stellio-watchdog`): restarts Stellio if it stops responding (3 failed checks, 3 minutes of grace after a start), starts it if it is stopped, restarts the network if the IP address is lost, cleans logs and the apt cache if the disk has under 300 MB free;
- a service that **never gives up** restarting;
- **CPU 75%**, **RAM 75% (slowdown) / 85% (hard limit)** caps, low priority, and Stellio sacrificed first when memory runs out;
- logs limited to **100 MB**.

Watchdog interventions: `journalctl -t stellio-watchdog`. Existing containers get all of this with `update-stellio`.

## Server edition specifics
- ☁️ Optional **online AI** (see [Artificial intelligence](en-AI)).
- 📥 **Slicer profiles**: Stellio cannot see the slicers on your PC and does not connect to slicer clouds (Orca Cloud, Bambu Cloud…). Export your profiles (OrcaSlicer: File → Export → Export Preset Bundle), then import them in *Settings → My slicer profiles*, or use a **watched profiles folder** (Syncthing, network share, scp…).
- 🐯 **TigerTag**: official sign-in with email and password; Google account? First set a password with "Forgot password" in the TigerTag app. Fallback: copy the TigerTag Studio data folder to the server.
- After an update, the browser reloads automatically.

## Environment variables
| Variable | Purpose |
|---|---|
| `STELLIO_HEADLESS` | Forces server mode |
| `STELLIO_PORT` | Port (default 5000) |
| `STELLIO_SERVER_URL` | Public address of the server |
| `STELLIO_DATA_DIR` | Data folder |
| `STELLIO_ALLOWED_SOURCE_TYPES` | Allowed source types (`folder,smb,nfs`) |
| `STELLIO_START_MINIMIZED` | Start minimized |
| `STELLIO_NO_AUTO_INSTALL` | Disables automatic module installation |

---
<sub>🌍 [🇫🇷 Français](fr-Server-Edition) · [🇩🇪 Deutsch](de-Server-Edition) · [🇪🇸 Español](es-Server-Edition) · [🇵🇹 Português](pt-Server-Edition) · [🇮🇹 Italiano](it-Server-Edition) · [🇨🇳 中文](zh-Server-Edition) · [🇯🇵 日本語](ja-Server-Edition) · [All languages](Home)</sub>
