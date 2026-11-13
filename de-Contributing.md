> 🇩🇪 [Startseite](de-Home) · [Installation](de-Installation) · [Erste Schritte](de-Getting-Started) · [Schritt-für-Schritt-Anleitung](de-How-To) · [Bibliothek](de-Library) · [Drucker](de-Printers) · [Filament](de-Filament) · [Downloads](de-Downloads) · [Künstliche Intelligenz](de-AI) · [Kosten und Verwaltung](de-Costs-and-Management) · [Fern- und mobiler Zugriff](de-Remote-Access) · [Server-Edition](de-Server-Edition) · [Einstellungen und Daten](de-Settings-and-Data) · [Fehlerbehebung](de-Troubleshooting) · **Mitwirken** · [Neuigkeiten](de-Changelog)

# Mitwirken

Beiträge sind willkommen. 🎉

1. **Forken** Sie das Repository.
2. Erstellen Sie Ihren Branch: `git checkout -b feature/MeineFunktion`.
3. Committen Sie: `git commit -m "Füge MeineFunktion hinzu"`.
4. Pushen Sie: `git push origin feature/MeineFunktion`.
5. Öffnen Sie einen **Pull Request**.

Regeln: bestehenden Stil beachten, auf Französisch oder Englisch kommentieren, wenn möglich unter Windows testen, Dokumentation aktualisieren. Jeder neue Oberflächentext muss in **allen 8 Sprachdateien** ergänzt werden.

## Technologien
| Komponente | Technologie |
|---|---|
| Backend | Python 3.8+, Flask, Waitress |
| Frontend | HTML5, CSS3, reines JavaScript (ohne Build-Schritt) |
| Datenbank | SQLite (WAL-Modus) |
| Desktop | pywebview (Windows, macOS) / Browser (Server) |
| 3D | PyRender, numpy-CPU-Rasterizer, Three.js |
| Mesh | trimesh, pymeshfix, shapely, rectpack |
| KI | Ollama (lokal) |
| Netzwerk | paho-mqtt, smbclient, requests |
| Verschlüsselung | cryptography (AES) |

## Repository-Struktur
```
stellio/
├── main.py            Flask-Kern: Datenbank, Auth, Bibliothek, Drucker, KI, Start
├── modules/           Aus main.py ausgelagerte Funktionen (print_session, timelapse, quote_portal …)
├── interface/         index.html, script.js, style.css, management.js (reines JavaScript)
├── packaging/         launcher.py, Windows-Installer (.iss), macOS-Berechtigungen
├── languages/         Übersetzungen (8 Sprachen) und changelog.json
├── tests/  tools/     pytest-Tests, Wartungswerkzeuge
├── release-notes/     notes_version_X.Y.Z.txt
├── install-pi.sh      Installation Raspberry Pi / Linux
└── stellio-lxc.sh     Installation Proxmox-LXC
```
Ein Modul deklariert die genutzten `main.py`-Dienste (`_REQUIRED`), seine Routen (`_ROUTES`) und eine `init`-Funktion. Prüfung vor der Veröffentlichung: `python -m pytest tests -q`.

## Sicherheit und Datenschutz
- Stellio ist **local-first**: Standardmäßig wird nichts erfasst oder gesendet. Einzige Ausnahme, wenn Sie sie aktivieren: die Online-KI der Server-Edition.
- Code- und Konfigurationsdateien sind vom Browser aus nicht erreichbar; die API ist durch Sitzung und CSRF geschützt; Gäste haben nur Lesezugriff; Geheimnisse sind verschlüsselt.
- Jede Version wird mit einer `.sha256`-Prüfsumme veröffentlicht, die die integrierte Aktualisierung prüft.

## Lizenz
**GNU AGPL v3**: Sie dürfen Stellio kopieren, ändern und verbreiten; wenn Sie es ändern oder als Netzwerkdienst anbieten, müssen Sie den Quellcode unter derselben Lizenz veröffentlichen.

## Partnerschaft und Dank
Stellio ist offizieller Integrationspartner von **TigerTag** ([tigersystem.io](https://tigersystem.io)). Dank an Ollama, Flask, Three.js, trimesh, Spoolman und die Maker-Community. ☕ Unterstützen: [Ko-fi](https://ko-fi.com/E6J828RYVD).

---
<sub>🌍 [🇫🇷 Français](fr-Contributing) · [🇬🇧 English](en-Contributing) · [🇪🇸 Español](es-Contributing) · [🇵🇹 Português](pt-Contributing) · [🇮🇹 Italiano](it-Contributing) · [🇨🇳 中文](zh-Contributing) · [🇯🇵 日本語](ja-Contributing) · [Alle Sprachen](Home)</sub>
