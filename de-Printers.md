> 🇩🇪 [Startseite](de-Home) · [Installation](de-Installation) · [Erste Schritte](de-Getting-Started) · [Schritt-für-Schritt-Anleitung](de-How-To) · [Bibliothek](de-Library) · **Drucker** · [Filament](de-Filament) · [Downloads](de-Downloads) · [Künstliche Intelligenz](de-AI) · [Kosten und Verwaltung](de-Costs-and-Management) · [Fern- und mobiler Zugriff](de-Remote-Access) · [Server-Edition](de-Server-Edition) · [Einstellungen und Daten](de-Settings-and-Data) · [Fehlerbehebung](de-Troubleshooting) · [Mitwirken](de-Contributing) · [Neuigkeiten](de-Changelog)

# Drucker

[![Drucker](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/de/printers.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/de/printers.png)

## Unterstützte Marken

| Marke | Modelle | Verbindung |
|---|---|---|
| **Bambu Lab** | X1/X1C/X1E, X2D, P1P/P1S, P2S, A1/A1 mini, H2D/H2S/H2C | MQTT (LAN + Cloud): Überwachung, AMS, Kamera, SSDP-Erkennung |
| **Prusa** | MK4, MK3.9, MK3.5, MINI+, XL, CORE One | PrusaLink (HTTP) |
| **Creality** | Serien K1/K2, Ender-3 V3, Hi | WebSocket: Überwachung, CFS, UDP-Erkennung |
| **Elegoo** | Centauri Carbon 1 & 2, Resin-Serien Saturn/Mars | SDCP (WebSocket) |
| **FlashForge** | Adventurer 5M/5M Pro, AD5X | Proprietäre API |
| **Klipper / Moonraker** | Jede Klipper-Maschine (Voron …) | HTTP: Überwachung, Upload, Kamera, genaue Stunden |
| **OctoPrint** | Jeder über OctoPrint gesteuerte Drucker | HTTP |

Andere Modelle mit demselben Protokoll funktionieren in der Regel. Sagen Sie uns auf GitHub, ob Ihres läuft.

## Drucker hinzufügen
- **Automatische Erkennung** im lokalen Netzwerk (SSDP, UDP-Broadcast, gezielte Abfragen): erkannte Drucker werden mit einem Klick hinzugefügt.
- Andernfalls manuelle Eingabe (Typ, Modell, Adresse, Zugangsschlüssel).
- Geben Sie das **Bauvolumen** (X, Y, Z) an: Stellio warnt vor dem Senden, wenn das Teil zu groß ist.

## Überwachung
- Temperatur, Fortschritt, Live-Kamera; Vorschaubild und Name der aktuellen Datei auf der Karte.
- Automatischer Druckstundenzähler.
- **Schwebendes Fortschritts-Widget**; es sitzt links neben dem Pfeil „nach oben", wenn dieser angezeigt wird.

## An Slicer / Drucker senden
- Sendefenster mit **Schnellvorschau** (Gewicht, geschätzte Zeit), **Spulenauswahl** und abgerufenen Kalibrierungen.
- **Prüfung vor dem Druck**: Spule muss getrocknet werden, abrasives Filament (gehärtete Stahldüse empfohlen), fehlende Kalibrierung, Bauvolumen, genug Material.
- **Erneut drucken wie beim letzten Mal** aus dem Verlauf.
- **Leichter Mehrbenutzermodus**: warnt, wenn ein anderes Gerät die Datei ansieht oder vor einem doppelten Senden.
- **Im Slicer öffnen** aus „Meine G-Codes".
- **Slicer pro Drucker**: Jeder Drucker kann seinen eigenen Standard-Slicer haben (OrcaSlicer, QIDIStudio, Bambu Studio…). Das Senden nutzt ihn mit den diesem Drucker zugeordneten Profilen (Einstellungen, Filament), die Profilliste passt sich an.

[![Ein Slicer pro Drucker](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/de/printer-slicer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/de/printer-slicer.png)

## Während des Drucks
- **Smarte Steckdose** (Shelly, Tasmota, Home Assistant): Stellio liest die Watt und speichert den realen Verbrauch (kWh) und die Kosten.
- **Realer Filamentverbrauch**, nach dem Druck erfasst.
- **Foto am Druckende**, aufgenommen bei **100 %** (das Teil liegt noch auf dem Bett), ein einziges Foto zur Bewertung *Erfolgreich/Fehlgeschlagen*.
- **KI-Fehlerüberwachung** (Ollama mit Bildmodell, 100 % lokal): Alarm bei Spaghetti oder abgelöstem Teil, **nie ein automatischer Stopp**.
- Automatischer **Zeitraffer** (Kamera → MP4-Video, benötigt ffmpeg).
- **Statuslinks zum Teilen** (nur Lesezugriff).

## Wartung
- **Vorausschauende Wartung** mit markenspezifischen Aufgaben.
- **Verschleißteile** (Düsen, Platten, Riemen …) mit Bestandswarnungen, verknüpft mit Wartungsaufgaben.
- **Kalibrierungen** (Fluss, Pressure Advance, Temperaturen) pro Filament und Drucker.

---
<sub>🌍 [🇫🇷 Français](fr-Printers) · [🇬🇧 English](en-Printers) · [🇪🇸 Español](es-Printers) · [🇵🇹 Português](pt-Printers) · [🇮🇹 Italiano](it-Printers) · [🇨🇳 中文](zh-Printers) · [🇯🇵 日本語](ja-Printers) · [Alle Sprachen](Home)</sub>
