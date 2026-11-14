> 🇬🇧 [Home](en-Home) · [Installation](en-Installation) · [Getting started](en-Getting-Started) · [Step-by-step guide](en-How-To) · [Library](en-Library) · **Printers** · [Filament](en-Filament) · [Downloads](en-Downloads) · [Artificial intelligence](en-AI) · [Costs and management](en-Costs-and-Management) · [Remote and mobile access](en-Remote-Access) · [Server edition](en-Server-Edition) · [Settings and data](en-Settings-and-Data) · [Troubleshooting](en-Troubleshooting) · [Contributing](en-Contributing) · [What's new](en-Changelog)

# Printers

[![Printers](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/en/printers.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/en/printers.png)

## Supported brands

| Brand | Models | Connection |
|---|---|---|
| **Bambu Lab** | X1/X1C/X1E, X2D, P1P/P1S, P2S, A1/A1 mini, H2D/H2S/H2C | MQTT (LAN + cloud): monitoring, AMS, camera, SSDP discovery |
| **Prusa** | MK4, MK3.9, MK3.5, MINI+, XL, CORE One | PrusaLink (HTTP) |
| **Creality** | K1/K2 series, Ender-3 V3, Hi | WebSocket: monitoring, CFS, UDP discovery |
| **Elegoo** | Centauri Carbon 1 & 2, Saturn/Mars resin series | SDCP (WebSocket) |
| **FlashForge** | Adventurer 5M/5M Pro, AD5X | Proprietary API |
| **Klipper / Moonraker** | Any Klipper machine (Voron…) | HTTP: monitoring, upload, camera, exact hours |
| **OctoPrint** | Any printer driven by OctoPrint | HTTP |

Other models that speak the same protocol usually work. Tell us on GitHub if yours does.

## Add a printer
- **Automatic discovery** of the local network (SSDP, UDP broadcast, targeted probes): detected printers are added in one click.
- Otherwise, manual entry (type, model, address, access key).
- Set the **build volume** (X, Y, Z): Stellio warns before sending if the part is too large.

## Monitoring
- Temperature, progress, live camera; thumbnail and name of the current file on the card.
- Automatic print-hour counter.
- **Floating progress widget**; it sits to the left of the "back to top" arrow when that arrow is shown.

## Send to slicer / printer
- Send window with **quick preview** (weight, estimated time), **spool selection** and recalled calibrations.
- **Pre-print check**: spool needs drying, abrasive filament (hardened steel nozzle advised), missing calibration, build volume, enough material.
- **Reprint like last time** from the history.
- **Light collaborative mode**: warns if another device is viewing the file or before a double send.
- **Open in slicer** from "My G-codes".
- **Slicer per printer**: each printer can have its own default slicer (OrcaSlicer, QIDIStudio, Bambu Studio…). Sending uses it with the profiles (settings, filament) attached to that printer, and the profile list adapts.

[![One slicer per printer](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/en/printer-slicer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/en/printer-slicer.png)

## During the print
- **Smart plug** (Shelly, Tasmota, Home Assistant): Stellio reads the watts and records real consumption (kWh) and cost.
- **Real filament consumption** recorded after the print.
- **End-of-print photo** taken when the print reaches **100%** (the part is still on the bed), a single photo to rate *Success/Failed*.
- **AI failure watch** (Ollama with vision, 100% local): alert on spaghetti or a detached part, **never an automatic stop**.
- Automatic **timelapse** (camera → MP4 video, needs ffmpeg).
- Read-only **status share links**.

## Maintenance
- **Predictive maintenance** with brand-specific tasks.
- **Wear parts** (nozzles, plates, belts…) with stock alerts, linked to maintenance tasks.
- **Calibrations** (flow, pressure advance, temperatures) per filament and printer.

---
<sub>🌍 [🇫🇷 Français](fr-Printers) · [🇩🇪 Deutsch](de-Printers) · [🇪🇸 Español](es-Printers) · [🇵🇹 Português](pt-Printers) · [🇮🇹 Italiano](it-Printers) · [🇨🇳 中文](zh-Printers) · [🇯🇵 日本語](ja-Printers) · [All languages](Home)</sub>
