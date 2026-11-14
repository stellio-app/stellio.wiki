> 🇩🇪 [Startseite](de-Home) · [Installation](de-Installation) · [Erste Schritte](de-Getting-Started) · [Schritt-für-Schritt-Anleitung](de-How-To) · [Bibliothek](de-Library) · [Drucker](de-Printers) · [Filament](de-Filament) · [Downloads](de-Downloads) · [Künstliche Intelligenz](de-AI) · [Kosten und Verwaltung](de-Costs-and-Management) · **Fern- und mobiler Zugriff** · [Server-Edition](de-Server-Edition) · [Einstellungen und Daten](de-Settings-and-Data) · [Fehlerbehebung](de-Troubleshooting) · [Mitwirken](de-Contributing) · [Neuigkeiten](de-Changelog)

# Fern- und mobiler Zugriff

## Smartphone und Tablet
- **QR-Code** für den mobilen Zugriff auf die Bibliothek (**installierbare PWA**).
- **Android-Begleit-App**: Ein eigener QR-Code (Einstellungen → Mobiler Zugriff) lädt die APK herunter. Sie verwaltet interne und externe Adresse mit automatischem Wechsel, Kopplung per QR, Fotos direkt von einem Druck sowie Lesen/Schreiben von OpenPrintTag-NFC-Tags.
- **Update der Android-App**: Beim Start meldet ein Dialog die neue, auf GitHub veröffentlichte Version und bietet an, sie mit einem Tipp herunterzuladen und zu installieren (Prüfsumme wird kontrolliert).
- **Werkstattmodus** im Vollbild für Tablet/Smartphone.

[![Update der Android-App](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/de/android-update.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/de/android-update.png)

## Fernzugriff
- **Cloudflare Tunnel** (kostenlos, zufällige oder feste Adresse) oder eine **eigene Adresse** (Domainname, DynDNS, VPN, Tailscale …), um Cloudflare zu umgehen, mit Rückkehr zu Cloudflare per Klick.
- Temporäre **Freigabelinks** (24 h, einmalige Nutzung).

## Konten
- **Lokale Konten** mit Wiederherstellungscode und Geheimfrage.
- **Sitzungsbestätigung**: Wird die App mit gespeicherter Sitzung geöffnet, bittet Stellio um Bestätigung des Kontos.
- **Gastkonten mit Lesezugriff**: Bibliothek, Drucker und Bestand risikolos teilen.
- Am PC ist der Browserzugriff auf die Windows-App gesperrt (internes Token): Nutzen Sie das App-Fenster.

## Mehrere Stellio-Instanzen
- Andere Installationen im lokalen Netzwerk werden **erkannt** und mit einem Klick hinzugefügt (lokalen Schlüssel eingeben).
- **Datei senden** an eine andere Instanz, in den Ordner Ihrer Wahl.
- Statuswidget der Instanzen im Dashboard.

## Benachrichtigungen
- Native **Windows**-Benachrichtigungen, **Browser**-Benachrichtigungen (Pi, Smartphone).
- **Push**: ntfy, Telegram, Discord oder Webhook, auch bei geschlossenem Fenster (Druck beendet, Fehler, Wartung, Bestand).

## Hausautomation
- **MQTT / Home Assistant**: Zustandsveröffentlichung und automatische Erkennung; MQTT-Gerät „Stellio" und Sensoren.

---
<sub>🌍 [🇫🇷 Français](fr-Remote-Access) · [🇬🇧 English](en-Remote-Access) · [🇪🇸 Español](es-Remote-Access) · [🇵🇹 Português](pt-Remote-Access) · [🇮🇹 Italiano](it-Remote-Access) · [🇨🇳 中文](zh-Remote-Access) · [🇯🇵 日本語](ja-Remote-Access) · [Alle Sprachen](Home)</sub>
