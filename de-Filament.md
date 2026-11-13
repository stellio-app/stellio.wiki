> 🇩🇪 [Startseite](de-Home) · [Installation](de-Installation) · [Erste Schritte](de-Getting-Started) · [Schritt-für-Schritt-Anleitung](de-How-To) · [Bibliothek](de-Library) · [Drucker](de-Printers) · **Filament** · [Downloads](de-Downloads) · [Künstliche Intelligenz](de-AI) · [Kosten und Verwaltung](de-Costs-and-Management) · [Fern- und mobiler Zugriff](de-Remote-Access) · [Server-Edition](de-Server-Edition) · [Einstellungen und Daten](de-Settings-and-Data) · [Fehlerbehebung](de-Troubleshooting) · [Mitwirken](de-Contributing) · [Neuigkeiten](de-Changelog)

# Filament

## Bestandsquellen
| Quelle | Details |
|---|---|
| **Spoolman** | Automatische Erkennung im Netzwerk. Stellio **schreibt den Verbrauch nicht mehr** dorthin (vermeidet doppelte Zählung). |
| **Manuell** | Von Hand erfasste Spulen, Excel-/CSV-Import. |
| **TigerTag** | NFC-/RFID-Identifikation. Anmeldung mit E-Mail und Passwort (nur ein verschlüsseltes Token wird gespeichert) oder Übernahme einer TigerTag-Studio-Sitzung. **Nur Lesezugriff.** |
| **OpenPrintTag** | Offener NFC-Tag-Standard: Import/Export von `.bin`-Dateien, Lesen/Schreiben über die Android-App, verbrauchtes Gewicht bleibt aktuell. |
| **Bambu AMS / Creality CFS** | Auslesen der Slots. |

**Open Filament Database**: Spule nach Marke, Material und Farbe suchen und mit einem Klick anlegen (Gewicht, Durchmesser und Dichte vorausgefüllt).

## Im Alltag
- **Automatischer Verbrauch** beim Senden an den Slicer, mit Kompatibilitätsprüfung (genug Material?).
- **Warnungen bei niedrigem Bestand** beim Start, einstellbare Schwelle, Kästchen „Zu bestellen" und Kauflink.
- **Spule nachkaufen**: zuerst der Shop des Herstellers (Arianeplast, Bambu Lab, Polymaker, eSUN, Sunlu …), dann allgemeine Shops; Lagerbestand wird automatisch geprüft, wenn die Seite es zulässt.
- **Trocknung**: Protokoll, Status (trocken / muss getrocknet werden) je nach Material, empfohlene Temperatur und Dauer, Erinnerungen.
- **Spulenblatt**: Drucke, Gramm, Kosten und nicht erfasste Differenz.

## Wiegen und Prognose
Der Block **Filament wiegen und Prognose** schätzt das **Aufbrauchdatum** jeder Spule anhand des Tagesverbrauchs.
- Das Restgewicht stammt aus einer manuellen Wägung oder von TigerTag.
- TigerTag-Gewichte speisen **nur die Prognose**: Sie erscheinen hier nur für eine Spule, die **bald leer ist** (14 Tage oder weniger). Der Rest steht im Bestand.
- Ein Formular für die manuelle Wägung ist immer verfügbar.

[![Der Filamentbestand und der Block „Wiegen und Prognose"](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/de/filament.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/de/filament.png)

## Verbrauchsprognose
Die Bibliothek kann eine **Nachbestell-Warnung** anzeigen, wenn der Bestand für Ihre Favoriten nicht reicht.

---
<sub>🌍 [🇫🇷 Français](fr-Filament) · [🇬🇧 English](en-Filament) · [🇪🇸 Español](es-Filament) · [🇵🇹 Português](pt-Filament) · [🇮🇹 Italiano](it-Filament) · [🇨🇳 中文](zh-Filament) · [🇯🇵 日本語](ja-Filament) · [Alle Sprachen](Home)</sub>
