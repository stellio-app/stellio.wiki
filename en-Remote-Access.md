> 🇬🇧 [Home](en-Home) · [Installation](en-Installation) · [Getting started](en-Getting-Started) · [Step-by-step guide](en-How-To) · [Library](en-Library) · [Printers](en-Printers) · [Filament](en-Filament) · [Downloads](en-Downloads) · [Artificial intelligence](en-AI) · [Costs and management](en-Costs-and-Management) · **Remote and mobile access** · [Server edition](en-Server-Edition) · [Settings and data](en-Settings-and-Data) · [Troubleshooting](en-Troubleshooting) · [Contributing](en-Contributing) · [What's new](en-Changelog)

# Remote and mobile access

## Phone and tablet
- **QR code** for mobile access to the library (**installable PWA**).
- **Android companion app**: a dedicated QR code (Settings → mobile access) downloads the APK. It handles internal and external addresses with automatic switching, QR pairing, photos straight from a print, and reading/writing OpenPrintTag NFC tags.
- **Android app update**: on launch, a dialog announces the new version published on GitHub and offers to download and install it in one tap (checksum verified).
- Full-screen **workshop mode** for tablet/phone.

[![Android app update](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/en/android-update.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/en/android-update.png)

## Remote access
- **Cloudflare Tunnel** (free, random or fixed address), or a **custom address** (domain name, DynDNS, VPN, Tailscale…) to avoid Cloudflare, with a one-click return to Cloudflare.
- Temporary **share links** (24 h, single use).

## Accounts
- **Local accounts** with a recovery code and secret question.
- **Session confirmation**: when the app opens with a saved session, Stellio asks you to confirm the account.
- **Read-only guest accounts**: share library, printers and stock without risk.
- On a PC, browser access to the Windows app is blocked (internal token): use the app window.

## Several Stellio instances
- Other installations on the local network are **detected** and added in one click (enter their local key).
- **Send a file** to another instance, into the folder of your choice.
- Instance status widget on the dashboard.

## Notifications
- Native **Windows** notifications, **browser** notifications (Pi, mobile).
- **Push**: ntfy, Telegram, Discord or webhook, even with the window closed (print finished, failure, maintenance, stock).

## Home automation
- **MQTT / Home Assistant**: state publishing and automatic discovery; "Stellio" MQTT device and sensors.

---
<sub>🌍 [🇫🇷 Français](fr-Remote-Access) · [🇩🇪 Deutsch](de-Remote-Access) · [🇪🇸 Español](es-Remote-Access) · [🇵🇹 Português](pt-Remote-Access) · [🇮🇹 Italiano](it-Remote-Access) · [🇨🇳 中文](zh-Remote-Access) · [🇯🇵 日本語](ja-Remote-Access) · [All languages](Home)</sub>
