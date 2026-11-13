> 🇩🇪 [Startseite](de-Home) · [Installation](de-Installation) · [Erste Schritte](de-Getting-Started) · [Schritt-für-Schritt-Anleitung](de-How-To) · [Bibliothek](de-Library) · [Drucker](de-Printers) · [Filament](de-Filament) · [Downloads](de-Downloads) · [Künstliche Intelligenz](de-AI) · [Kosten und Verwaltung](de-Costs-and-Management) · [Fern- und mobiler Zugriff](de-Remote-Access) · [Server-Edition](de-Server-Edition) · [Einstellungen und Daten](de-Settings-and-Data) · **Fehlerbehebung** · [Mitwirken](de-Contributing) · [Neuigkeiten](de-Changelog)

# Fehlerbehebung

Zuerst: Exportieren Sie die **Diagnose** (Einstellungen → Diagnose) und heben Sie sie für eine Meldung auf.

## Der Bildschirm bleibt beim Start weiß (macOS)
Port **5000** ist oft vom *AirPlay-Empfänger* belegt (ein 403 in Safari). Stellio wählt jetzt **automatisch** einen freien Port (5001–5030). Andernfalls: Systemeinstellungen → Allgemein → AirDrop & Handoff → *AirPlay-Empfänger* ausschalten. Protokoll: `~/.stellio/stellio.log` (auf normaler Stufe leer: Debug-Modus aktivieren).

## Der LXC-Container ist nicht mehr erreichbar
In der Proxmox-Shell:
1. `pct status <CTID>`, dann `pct start <CTID>`, falls er gestoppt ist.
2. `pvesm status`: **Speicher voll**? Das ist bei geteiltem Speicher die häufigste Ursache.
3. `pct exec <CTID> -- free -m` und `dmesg -T | grep -i "oom\|killed process"`: Speichermangel.
4. `pct exec <CTID> -- ip -4 a`: Hat sich die DHCP-IP geändert? Reservieren Sie sie im Router.
5. `pct exec <CTID> -- systemctl status stellio` und `journalctl -u stellio -n 100`.

Seit 1.0.7 behandelt die automatische Überwachung die häufigen Fälle; siehe `journalctl -t stellio-watchdog`.

## Vorschaubilder sind langsam oder fehlen
- Wählen Sie *Einstellungen → Vorschaubild-Leistung*: **Eco** auf einem kleinen Rechner.
- Sehr schwere Dateien behalten nach einer Zeitüberschreitung ein Ersatz-Vorschaubild.
- Die Erzeugung pausiert, während Sie die App benutzen: Das ist normal.

## Mein Drucker wird nicht erkannt
- Prüfen Sie, ob er im selben Netzwerk ist (VLAN, Gast-WLAN).
- Fügen Sie ihn von Hand mit IP-Adresse und Schlüssel hinzu.
- Bambu Lab: LAN-Modus aktivieren; Klipper: Die Moonraker-API muss erreichbar sein.

## Das Foto am Druckende fehlt
Aktivieren Sie am Drucker das Kästchen *Foto am Druckende* (wie KI-Überwachung und smarte Steckdose) und prüfen Sie, ob die Kamera antwortet.

## „Modul fehlt"
Beim ersten Start jeder Version lädt Stellio fehlende Module herunter. Prüfen Sie Ihre Internetverbindung; setzen Sie `STELLIO_NO_AUTO_INSTALL` nur bei Bedarf.

## Windows SmartScreen / macOS blockiert die App
Die Installationsprogramme sind nicht signiert. Prüfen Sie die `.sha256`, dann *Weitere Informationen → Trotzdem ausführen* (Windows) oder Rechtsklick → *Öffnen* (macOS).

## Hilfe erhalten
[GitHub Issues](https://github.com/stellio-app/stellio/issues), [Discord](https://discord.gg/ySxpHvS6bd) oder **Vorschläge & Fehler** in der App. Geben Sie an: Stellio-Version, System, Schritte zur Reproduktion, exportiertes Protokoll.

---
<sub>🌍 [🇫🇷 Français](fr-Troubleshooting) · [🇬🇧 English](en-Troubleshooting) · [🇪🇸 Español](es-Troubleshooting) · [🇵🇹 Português](pt-Troubleshooting) · [🇮🇹 Italiano](it-Troubleshooting) · [🇨🇳 中文](zh-Troubleshooting) · [🇯🇵 日本語](ja-Troubleshooting) · [Alle Sprachen](Home)</sub>
