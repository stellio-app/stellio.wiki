> 🇩🇪 [Startseite](de-Home) · [Installation](de-Installation) · [Erste Schritte](de-Getting-Started) · [Schritt-für-Schritt-Anleitung](de-How-To) · [Bibliothek](de-Library) · [Drucker](de-Printers) · [Filament](de-Filament) · [Downloads](de-Downloads) · [Künstliche Intelligenz](de-AI) · [Kosten und Verwaltung](de-Costs-and-Management) · [Fern- und mobiler Zugriff](de-Remote-Access) · **Server-Edition** · [Einstellungen und Daten](de-Settings-and-Data) · [Fehlerbehebung](de-Troubleshooting) · [Mitwirken](de-Contributing) · [Neuigkeiten](de-Changelog)

# Server-Edition

Die **Server-Edition** wird unter Linux (Raspberry Pi, VM, LXC, Docker) oder mit `STELLIO_HEADLESS=1` aktiv. Windows und macOS behalten die Desktop-App. Stellio läuft im Hintergrund und wird über einen Browser bedient: `http://<ip>:5000`.

## Raspberry Pi / Linux
Voraussetzungen: Raspberry Pi 4 oder 5 empfohlen, **64-Bit**-Raspberry-Pi-OS.

`install-pi.sh` installiert die Systemabhängigkeiten (`ffmpeg`, `unrar`, 3D-Render-Bibliotheken), eine eigene Python-Umgebung und einen **systemd-Dienst** `stellio`, der beim Booten startet und nach einem Absturz neu startet.

```bash
sudo systemctl status stellio
sudo systemctl restart stellio
sudo journalctl -u stellio -f
```
Wenig RAM? Erhöhen Sie den Swap, falls die Installation der Python-Abhängigkeiten scheitert, und starten Sie das Skript erneut.

## Proxmox VE (LXC-Container)
Das Skript `stellio-lxc.sh` bietet **Standard-** oder **erweiterte** Einstellungen (CTID, Kerne, RAM, Festplatte, Bridge, VLAN, DHCP oder feste IP, Speicher, einzubindender Host-Ordner) und dann:
- erstellt es einen **unprivilegierten Debian-12**-Container (2 Kerne, 2 GB RAM, 32 GB Festplatte, Start beim Booten);
- installiert darin Stellio mit `install-pi.sh`;
- zeigt die Adresse `http://<container-ip>:5000` und das Root-Passwort an.

```bash
pct exec <CTID> -- update-stellio              # aktualisieren
pct exec <CTID> -- journalctl -u stellio -f    # Logs
```
- **Nicht interaktiver Modus**: Variablen `var_mode=default var_cpu=4 var_ram=4096 var_disk=16 var_ip=192.168.1.50/24 var_gw=192.168.1.1` (Liste am Anfang des Skripts).
- **Speicher**: `var_choose_storage=1`, `var_storage`, `var_template_storage`.
- **Sprache** des Skripts: `var_lang=de` (fr, en, de, es, pt, it, zh, ja).
- **Quellen**: In diesem Container werden nur **SMB/NFS**-Freigaben angeboten. Mit `var_mount=/host:/mnt/models` ist auch „Lokaler Ordner" erlaubt. Einstellung: `/etc/systemd/system/stellio.service.d/sources.conf` (`STELLIO_ALLOWED_SOURCE_TYPES`).

## Schutzmechanismen (1.0.7)
`install-pi.sh` richtet ein:
- eine **minütliche Prüfung** (`stellio-watchdog`): startet Stellio neu, wenn es nicht mehr antwortet (3 fehlgeschlagene Prüfungen, 3 Minuten Schonfrist nach einem Start), startet es, wenn es gestoppt ist, startet das Netzwerk neu, wenn die IP-Adresse verloren geht, und bereinigt Logs und apt-Cache, wenn weniger als 300 MB Speicher frei sind;
- einen Dienst, der **nie aufgibt**, neu zu starten;
- Obergrenzen **CPU 75 %**, **RAM 75 % (Verlangsamung) / 85 % (harte Grenze)**, niedrige Priorität, und Stellio wird bei Speichermangel zuerst beendet;
- auf **100 MB** begrenzte Logs.

Eingriffe der Prüfung: `journalctl -t stellio-watchdog`. Bestehende Container erhalten all das mit `update-stellio`.

## Besonderheiten der Server-Edition
- ☁️ Optionale **Online-KI** (siehe [Künstliche Intelligenz](de-AI)).
- 📥 **Slicer-Profile**: Stellio sieht die Slicer auf Ihrem PC nicht und verbindet sich nicht mit Slicer-Clouds (Orca Cloud, Bambu Cloud …). Exportieren Sie Ihre Profile (OrcaSlicer: Datei → Exportieren → Preset-Bundle exportieren) und importieren Sie sie unter *Einstellungen → Meine Slicer-Profile*, oder nutzen Sie einen **überwachten Profilordner** (Syncthing, Netzwerkfreigabe, scp …).
- 🐯 **TigerTag**: offizielle Anmeldung mit E-Mail und Passwort; Google-Konto? Legen Sie zuerst über „Passwort vergessen" in der TigerTag-App ein Passwort fest. Ersatz: den Datenordner von TigerTag Studio auf den Server kopieren.
- Nach einer Aktualisierung lädt der Browser automatisch neu.

## Umgebungsvariablen
| Variable | Zweck |
|---|---|
| `STELLIO_HEADLESS` | Erzwingt den Servermodus |
| `STELLIO_PORT` | Port (Standard 5000) |
| `STELLIO_SERVER_URL` | Öffentliche Adresse des Servers |
| `STELLIO_DATA_DIR` | Datenordner |
| `STELLIO_ALLOWED_SOURCE_TYPES` | Erlaubte Quellentypen (`folder,smb,nfs`) |
| `STELLIO_START_MINIMIZED` | Minimiert starten |
| `STELLIO_NO_AUTO_INSTALL` | Deaktiviert die automatische Modulinstallation |

---
<sub>🌍 [🇫🇷 Français](fr-Server-Edition) · [🇬🇧 English](en-Server-Edition) · [🇪🇸 Español](es-Server-Edition) · [🇵🇹 Português](pt-Server-Edition) · [🇮🇹 Italiano](it-Server-Edition) · [🇨🇳 中文](zh-Server-Edition) · [🇯🇵 日本語](ja-Server-Edition) · [Alle Sprachen](Home)</sub>
