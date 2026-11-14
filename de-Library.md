> 🇩🇪 [Startseite](de-Home) · [Installation](de-Installation) · [Erste Schritte](de-Getting-Started) · [Schritt-für-Schritt-Anleitung](de-How-To) · **Bibliothek** · [Drucker](de-Printers) · [Filament](de-Filament) · [Downloads](de-Downloads) · [Künstliche Intelligenz](de-AI) · [Kosten und Verwaltung](de-Costs-and-Management) · [Fern- und mobiler Zugriff](de-Remote-Access) · [Server-Edition](de-Server-Edition) · [Einstellungen und Daten](de-Settings-and-Data) · [Fehlerbehebung](de-Troubleshooting) · [Mitwirken](de-Contributing) · [Neuigkeiten](de-Changelog)

# Bibliothek

[![Die Bibliothek](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/de/library.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/de/library.png)

## Quellen und Vorschaubilder
- Mehrere Quellen: lokale Ordner, Dateien, SMB-/NFS-Freigaben.
- **Automatische 3D-Vorschaubilder** (PyRender oder CPU-Ersatzrenderer) mit vergrößerter Vorschau beim Überfahren.
- Die Erzeugung **pausiert, sobald Sie die App benutzen**, und läuft danach weiter.
- Einstellung **Vorschaubild-Leistung**: Automatisch / Eco / Normal / Schnell.
- Formate: STL, 3MF (auch Mehrplatten und PrusaSlicer), OBJ, STEP/STP, PLY, AMF (für Slicer, die sie nicht lesen können, in STL umgewandelt) sowie direkt durchsuchbare Archive (ZIP, RAR, 7z, TAR).

## Organisieren
- Farbige **Tags** mit automatischer KI-Vergabe; mehrere Dateien mit einem Klick taggen.
- **Favoriten**, erweiterte Filter (Typ, Größe, Gewicht, Druckstatus), **gespeicherte Filter**.
- Statusfilter: „An Slicer gesendet", „Bereits gedruckt", „Bereits erfolgreich", „Bereits fehlgeschlagen".
- **Filter „Filamentbestand"**: zeigt nur Dateien, die mit Ihren vorhandenen Spulen druckbar sind.
- Sortierung, Suche und Filter werden beim erneuten Öffnen **gemerkt**.
- Warteschlange **„Bald drucken"**, umsortierbar, an den Slicer sendbar.
- **Mehrfach umbenennen** (Suchen/Ersetzen, Präfix, Suffix, Nummerierung) mit Vorschau.
- **Löschen rückgängig machen** (`Strg+Z`) dank 5-Minuten-Papierkorb; gilt auch für Tags, Projekte und Quellen.
- **Grüner / roter Schimmer** um die Vorschau: grün für erfolgreich gedruckte Dateien, rot für fehlgeschlagene Drucke (Galerie- und Detailansicht).
- **Schon gedruckt** (⋯-Menü einer Datei): einen anderswo gemachten Druck von Hand erfassen — Drucker, Einstellungen (Slicer-Profil) und Spule wählen, dann **Erfolgreich** oder **Fehlgeschlagen**. Die Datei erscheint in den Filtern „Erfolgreich gedruckt“ / „Fehlgeschlagen“, ihr Detailblatt (Rechtsklick) zeigt Drucker, Einstellungen und Spule.
- Schnelle Auswahl: `Umschalt+Klick` für einen Bereich, Pfeiltasten + `Enter`.
- **Duplikaterkennung** (exakt und ähnliche Geometrie).
- **Modellherkunft**: Quelllink, Autor, Lizenz, Notizen, Download-Datum.
- **Drag & Drop** von 3D-Dateien aus dem Datei-Explorer, auch im Browser.

[![Grüner (Erfolg) und roter (Fehlschlag) Schimmer um die Vorschau](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/de/library-halo.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/de/library-halo.png)

[![„Schon gedruckt“: Drucker, Einstellungen, Spule](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/de/already-printed.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/de/already-printed.png)

## Suche
- Klassische Suche und **semantische KI-Suche** („Ich suche eine Halterung für …") mit gemerkten letzten Suchen.
- **Intelligente Sammlungen**.

## Projekte / Baugruppen
Mehrere Dateien für ein Objekt gruppieren.
- **Mehrplatten**-3MF: Beim Hinzufügen zu einem Projekt wird es in ein 3MF pro Platte aufgeteilt (6 Platten = 6 Dateien), abgelegt in einem versteckten Ordner.
- Aktion **„Platten aufteilen"** im ⋯-Menü einer Datei.
- Projektkarte: Klick auf das Vorschaubild = 3D-Viewer; Filter „Alle / Laufend / Abgeschlossen" wird gemerkt; **Projektkosten** mit einer Schaltfläche.

[![Projekte](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/de/projects.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/de/projects.png)

## 3D-Viewer und Werkzeuge
- **3D-Viewer** (Three.js, funktioniert offline), Navigation zwischen Platten.
- **Automatische Bauplatten-Anordnung** (rectpack oder echte Silhouette mit shapely).
- **Netzreparatur** (trimesh + pymeshfix) mit Vorher-Nachher-Vergleich.
- **Konverter** STL ↔ 3MF ↔ OBJ.
- **Druckbarkeitsanalyse** (Überhänge) und **vorgeschlagene Ausrichtungen**.
- **Integritätsprüfung** (beschädigte oder fehlende Dateien).
- Detaillierte **Statistiken** (Formate, Plattformen, Profilzuverlässigkeit).

[![Der 3D-Viewer](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/de/viewer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/de/viewer.png)

## Verlauf und Fotos
- **Verlauf** nach Wochen gegliedert, mit Bewertung Erfolg/Fehlschlag (speist die KI), Schaltflächen **Datei anzeigen** und **Erneut drucken**, Filter nach Plattform, Ergebnis und Datum.
- **Druckfoto-Galerie**. Das Foto am Druckende wird danach mit einem Klick auf *Erfolgreich* oder *Fehlgeschlagen* gesetzt.
- **Meine G-Codes**: mit einer Datei verknüpfte G-Codes, Download und Schaltfläche **Im Slicer öffnen**.
- **Sicherung** der Bibliothek: siehe [Einstellungen und Daten](de-Settings-and-Data).

---
<sub>🌍 [🇫🇷 Français](fr-Library) · [🇬🇧 English](en-Library) · [🇪🇸 Español](es-Library) · [🇵🇹 Português](pt-Library) · [🇮🇹 Italiano](it-Library) · [🇨🇳 中文](zh-Library) · [🇯🇵 日本語](ja-Library) · [Alle Sprachen](Home)</sub>
