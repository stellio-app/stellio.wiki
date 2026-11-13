> 🇬🇧 [Home](en-Home) · [Installation](en-Installation) · [Getting started](en-Getting-Started) · [Step-by-step guide](en-How-To) · [Library](en-Library) · [Printers](en-Printers) · **Filament** · [Downloads](en-Downloads) · [Artificial intelligence](en-AI) · [Costs and management](en-Costs-and-Management) · [Remote and mobile access](en-Remote-Access) · [Server edition](en-Server-Edition) · [Settings and data](en-Settings-and-Data) · [Troubleshooting](en-Troubleshooting) · [Contributing](en-Contributing) · [What's new](en-Changelog)

# Filament

## Inventory sources
| Source | Details |
|---|---|
| **Spoolman** | Automatic detection on the network. Stellio **no longer writes** consumption to it (avoids double counting). |
| **Manual** | Hand-entered spools, Excel/CSV import. |
| **TigerTag** | NFC/RFID identification. Sign in with email and password (only an encrypted token is kept) or reuse a TigerTag Studio session. **Read-only.** |
| **OpenPrintTag** | Open NFC tag standard: import/export `.bin` files, read/write from the Android app, consumed weight kept up to date. |
| **Bambu AMS / Creality CFS** | Slot reading. |

**Open Filament Database**: search a spool by brand, material and color, then create it in one click (weight, diameter and density prefilled).

## Day to day
- **Automatic consumption** on send-to-slicer, with a compatibility check (enough material?).
- **Low-stock alerts** at startup, adjustable threshold, "To order" checkbox and buy link.
- **Buy a spool again**: the manufacturer's shop first (Arianeplast, Bambu Lab, Polymaker, eSUN, Sunlu…), then general shops; stock checked automatically when the site allows it.
- **Drying**: log, status (dry / needs drying) by material, suggested temperature and duration, reminders.
- **Spool sheet**: prints, grams, cost and untracked difference.

## Weighing and forecast
The **Filament weighing and forecast** block estimates each spool's **run-out date** from its daily consumption.
- The remaining weight comes from a manual weighing or from TigerTag.
- TigerTag weights feed **the forecast only**: they appear here only for a spool **about to run out** (14 days or less). The rest is in the inventory.
- A manual weighing form is always available.

[![The filament inventory and the "Weighing and forecast" block](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/en/filament.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/en/filament.png)

## Consumption forecast
The library can show a **restock warning** when stock is not enough for your favorites.

---
<sub>🌍 [🇫🇷 Français](fr-Filament) · [🇩🇪 Deutsch](de-Filament) · [🇪🇸 Español](es-Filament) · [🇵🇹 Português](pt-Filament) · [🇮🇹 Italiano](it-Filament) · [🇨🇳 中文](zh-Filament) · [🇯🇵 日本語](ja-Filament) · [All languages](Home)</sub>
