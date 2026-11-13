> 🇬🇧 [Home](en-Home) · [Installation](en-Installation) · [Getting started](en-Getting-Started) · [Step-by-step guide](en-How-To) · [Library](en-Library) · [Printers](en-Printers) · [Filament](en-Filament) · [Downloads](en-Downloads) · [Artificial intelligence](en-AI) · [Costs and management](en-Costs-and-Management) · [Remote and mobile access](en-Remote-Access) · [Server edition](en-Server-Edition) · [Settings and data](en-Settings-and-Data) · **Troubleshooting** · [Contributing](en-Contributing) · [What's new](en-Changelog)

# Troubleshooting

First of all: export the **diagnostics** (Settings → Diagnostics) and keep them for a report.

## The screen stays white at launch (macOS)
Port **5000** is often taken by the *AirPlay Receiver* (a 403 in Safari). Stellio now picks a free port **automatically** (5001–5030). Otherwise: System Settings → General → AirDrop & Handoff → turn off *AirPlay Receiver*. Log: `~/.stellio/stellio.log` (empty at the normal level: turn on debug mode).

## The LXC container becomes unreachable
From the Proxmox shell:
1. `pct status <CTID>`, then `pct start <CTID>` if it is stopped.
2. `pvesm status`: **storage full**? This is the most frequent cause when the storage is shared.
3. `pct exec <CTID> -- free -m` and `dmesg -T | grep -i "oom\|killed process"`: out of memory.
4. `pct exec <CTID> -- ip -4 a`: did the DHCP IP change? Reserve it on the router.
5. `pct exec <CTID> -- systemctl status stellio` and `journalctl -u stellio -n 100`.

Since 1.0.7, the automatic watchdog handles the common cases; see `journalctl -t stellio-watchdog`.

## Thumbnails are slow or missing
- Choose *Settings → Thumbnail performance*: **Eco** on a small machine.
- Very heavy files keep a placeholder thumbnail after a timeout.
- Generation pauses while you use the app: this is normal.

## My printer is not detected
- Check that it is on the same network (VLAN, guest Wi-Fi).
- Add it by hand with its IP address and key.
- Bambu Lab: enable LAN mode; Klipper: the Moonraker API must be reachable.

## The end-of-print photo is missing
Turn on the *End-of-print photo* checkbox on the printer (like AI watch and smart plug) and check that the camera responds.

## "Missing module"
On the first launch of each version, Stellio downloads missing modules. Check your internet connection; do not set `STELLIO_NO_AUTO_INSTALL` unless needed.

## Windows SmartScreen / macOS blocks the app
The installers are not signed. Check the `.sha256`, then *More info → Run anyway* (Windows) or right-click → *Open* (macOS).

## Getting help
[GitHub Issues](https://github.com/stellio-app/stellio/issues), [Discord](https://discord.gg/ySxpHvS6bd), or **Suggestions & bugs** in the app. Include: Stellio version, system, steps to reproduce, exported log.

---
<sub>🌍 [🇫🇷 Français](fr-Troubleshooting) · [🇩🇪 Deutsch](de-Troubleshooting) · [🇪🇸 Español](es-Troubleshooting) · [🇵🇹 Português](pt-Troubleshooting) · [🇮🇹 Italiano](it-Troubleshooting) · [🇨🇳 中文](zh-Troubleshooting) · [🇯🇵 日本語](ja-Troubleshooting) · [All languages](Home)</sub>
