> 🇩🇪 [Startseite](de-Home) · **Installation** · [Erste Schritte](de-Getting-Started) · [Schritt-für-Schritt-Anleitung](de-How-To) · [Bibliothek](de-Library) · [Drucker](de-Printers) · [Filament](de-Filament) · [Downloads](de-Downloads) · [Künstliche Intelligenz](de-AI) · [Kosten und Verwaltung](de-Costs-and-Management) · [Fern- und mobiler Zugriff](de-Remote-Access) · [Server-Edition](de-Server-Edition) · [Einstellungen und Daten](de-Settings-and-Data) · [Fehlerbehebung](de-Troubleshooting) · [Mitwirken](de-Contributing) · [Neuigkeiten](de-Changelog)

# Installation

| Plattform | Datei / Methode | Modus |
|---|---|---|
| 🪟 Windows | `Stellio-Setup-<version>.exe` | Desktop-App |
| 🪟 Windows portabel | `Stellio-v<version>-portable-win64.zip` | Desktop-App, ohne Installation |
| 🍎 macOS | `.dmg` (Apple Silicon `arm64` oder Intel `x86_64`) | Desktop-App |
| 🐧 Linux | `Stellio-v<version>-x86_64.AppImage` | Desktop-App |
| 🍓 Raspberry Pi / Linux | `install-pi.sh` | Server (Browser) |
| 🖥️ Proxmox VE | `stellio-lxc.sh` | LXC-Container mit einem Befehl |
| 📲 Android | Begleit-APK | Siehe [Fern- und mobiler Zugriff](de-Remote-Access) |

Alle Dateien finden Sie auf der Seite [Releases](https://github.com/stellio-app/stellio/releases), jeweils mit einer `.sha256`-Prüfsumme.

## Windows

1. Laden Sie das Installationsprogramm von den Releases herunter.
2. Starten Sie `Stellio-Setup-<version>.exe`.
3. Fertig.

**Portable Version**: an beliebiger Stelle entpacken (Festplatte, USB-Stick) und `Stellio.exe` starten. Ihre Daten bleiben im Ordner `data` neben der ausführbaren Datei (behalten Sie die Datei `portable.flag`).

> ⚠️ Das Installationsprogramm ist **nicht signiert**: Windows SmartScreen kann eine Warnung anzeigen. Prüfen Sie bei Bedarf die `.sha256`; die integrierte Aktualisierung kontrolliert sie vor der Installation.

## macOS

Öffnen Sie die `.dmg` und ziehen Sie Stellio nach „Programme". Wählen Sie die zu Ihrem Mac passende Datei: `arm64` (M1, M2, M3 …) oder `x86_64` (Intel). Die Builds sind nicht notariell beglaubigt: Beim ersten Start Rechtsklick → **Öffnen**.

> Bleibt der Bildschirm weiß: Port 5000 ist möglicherweise vom macOS-„AirPlay-Empfänger" belegt. Stellio wählt dann automatisch einen anderen freien Port. Siehe [Fehlerbehebung](de-Troubleshooting).

## Linux (AppImage)

```bash
chmod +x Stellio-v*-x86_64.AppImage
./Stellio-v*-x86_64.AppImage
```
Das AppImage enthält seine Update-Informationen (`.zsync`).

## Raspberry Pi / Linux-Server

Modus **Server ohne Oberfläche**: Stellio läuft im Hintergrund und wird über einen Browser bedient. Details unter [Server-Edition](de-Server-Edition).

```bash
curl -O https://raw.githubusercontent.com/stellio-app/stellio/main/install-pi.sh
chmod +x install-pi.sh
./install-pi.sh
```

## Proxmox VE

In der **Shell des Proxmox-Hosts**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/stellio-app/stellio/main/stellio-lxc.sh)"
```
Details unter [Server-Edition](de-Server-Edition).

## Aktualisierungen

- **Desktop**: Stellio erkennt neue Versionen auf GitHub und spielt einen `.zip`-Patch ein (gleicher Mechanismus unter Windows, macOS und Linux). Das Dashboard-Widget „Update" öffnet das Update-Fenster.
- **Server**: dieselbe automatische Aktualisierung oder `update-stellio` (LXC-Container) / `./install-pi.sh` (Raspberry Pi).
- Beim ersten Start jeder Version werden fehlende Module (PDF-Angebote, Tabellenimport, Benachrichtigungen …) automatisch heruntergeladen.

---
<sub>🌍 [🇫🇷 Français](fr-Installation) · [🇬🇧 English](en-Installation) · [🇪🇸 Español](es-Installation) · [🇵🇹 Português](pt-Installation) · [🇮🇹 Italiano](it-Installation) · [🇨🇳 中文](zh-Installation) · [🇯🇵 日本語](ja-Installation) · [Alle Sprachen](Home)</sub>
