> 🇩🇪 [Startseite](de-Home) · [Installation](de-Installation) · [Erste Schritte](de-Getting-Started) · [Schritt-für-Schritt-Anleitung](de-How-To) · [Bibliothek](de-Library) · [Drucker](de-Printers) · [Filament](de-Filament) · [Downloads](de-Downloads) · [Künstliche Intelligenz](de-AI) · [Kosten und Verwaltung](de-Costs-and-Management) · [Fern- und mobiler Zugriff](de-Remote-Access) · [Server-Edition](de-Server-Edition) · **Einstellungen und Daten** · [Fehlerbehebung](de-Troubleshooting) · [Mitwirken](de-Contributing) · [Neuigkeiten](de-Changelog)

# Einstellungen und Daten

## Darstellung
- **Design**: Dunkel / Hell / System. Standardmäßig **hell**; dunkel nur, wenn das System (oder Sie) es wünscht.
- **Markendesigns**: Stellio, Bambu, Prusa, Voron, Creality; 33 Farbpaletten, eigene Akzentfarbe, einstellbares Hintergrundbild.
- **Barrierefreiheit**: hoher Kontrast, reduzierte Animationen, sichtbarer Tastaturfokus, Textgröße, Farbenblindmodus.
- **8 Sprachen**: fr, en, de, es, it, pt, ja, zh.
- Navigation per Drag & Drop umsortierbar; **letzte geänderte Einstellung rückgängig machen**.

[![Einstellungen](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/de/settings.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/de/settings.png)

## Tastenkürzel
| Kürzel | Aktion |
|---|---|
| `Strg+K` | Befehlspalette |
| `Strg+F` | Suche |
| `Strg+N` | Neuer Download |
| `Strg+,` | Einstellungen |
| `Strg+Z` | Letztes Löschen rückgängig machen |
| `Alt+1-8` | Schnellnavigation |
| `Umschalt+Klick` | Bereich auswählen |
| `↑ ↓ ← →` + `Enter` | Navigieren und öffnen |
| `F` | Favoriten |
| `T` | Tag-Verwaltung |
| `?` | Hilfe zu Tastenkürzeln |
| `Esc` | Schließen / Suche leeren |

## Wo liegen meine Daten?
| System | Ordner |
|---|---|
| Windows | `%APPDATA%\Stellio` |
| macOS / Linux | `~/.stellio` |
| Windows portabel | `data` neben `Stellio.exe` |
| Benutzerdefiniert | Variable `STELLIO_DATA_DIR` |

Inhalt: Datenbank `stellio.db` (SQLite), Einstellungen `app_settings.json`, Protokoll `stellio.log`, heruntergeladene Module `extra_libs`. Der Code bleibt von den Daten getrennt und wird von einer Aktualisierung nie angetastet.

## Sicherung
- **Vollständiger Export / Import** (.zip) Ihrer Daten.
- Planbare **automatische Sicherungen**.
- 5-Minuten-**Papierkorb**, Vorgangsprotokoll mit Rückgängig.
- Aktualisierungen verlieren nie Daten.

## Protokolle und Diagnose
- Die Standard-Protokollstufe ist **Warnung**; die Datei `stellio.log` wird bei jedem Start neu angelegt.
- **Debug-Modus**: in den Einstellungen aktivieren; er gilt ab dem nächsten Start.
- **Diagnose exportieren** (Einstellungen → Diagnose): Geheimnisse maskiert, integrierte Drucker aufgelistet (Typ, Modell, Status — ohne Name, Adresse oder Schlüssel).
- Block **Stellio-Zustand**: Gesamtzustand der App.

## Vorschläge und Fehler
In der App: **Vorschläge & Fehler** in der Seitenleiste. Die Nachricht wird zu einem GitHub-Issue (anonym, über eine GitHub App), mit einem Badge „Neue Antwort".

---
<sub>🌍 [🇫🇷 Français](fr-Settings-and-Data) · [🇬🇧 English](en-Settings-and-Data) · [🇪🇸 Español](es-Settings-and-Data) · [🇵🇹 Português](pt-Settings-and-Data) · [🇮🇹 Italiano](it-Settings-and-Data) · [🇨🇳 中文](zh-Settings-and-Data) · [🇯🇵 日本語](ja-Settings-and-Data) · [Alle Sprachen](Home)</sub>
