> 🇩🇪 [Startseite](de-Home) · [Installation](de-Installation) · [Erste Schritte](de-Getting-Started) · [Schritt-für-Schritt-Anleitung](de-How-To) · [Bibliothek](de-Library) · [Drucker](de-Printers) · [Filament](de-Filament) · [Downloads](de-Downloads) · **Künstliche Intelligenz** · [Kosten und Verwaltung](de-Costs-and-Management) · [Fern- und mobiler Zugriff](de-Remote-Access) · [Server-Edition](de-Server-Edition) · [Einstellungen und Daten](de-Settings-and-Data) · [Fehlerbehebung](de-Troubleshooting) · [Mitwirken](de-Contributing) · [Neuigkeiten](de-Changelog)

# Künstliche Intelligenz

## Lokale KI (Ollama)
Standardmäßig läuft die KI **zu 100 % lokal** mit [Ollama](https://ollama.com/). Sie lässt sich deaktivieren.

Funktionen:
- **Automatisches Taggen** und **Beschreibung** von Modellen;
- **Semantische Suche** in natürlicher Sprache;
- **Druckbarkeitsanalyse** und **vorgeschlagene Ausrichtungen**;
- **Slicer-Profilempfehlung** (Geometrie + Erfolgshistorie);
- **Druckzeitschätzung** vor dem Slicen;
- **Fehlerüberwachung** (Bildmodell).

Die Adresse des Ollama-Servers wird in den Einstellungen festgelegt (`ollama_url`): Sie können auf einen leistungsfähigeren entfernten Rechner verweisen (nützlich auf einem Raspberry Pi).

## Online-KI (Server-Edition, optional)
Statt Ollama nutzen Sie **Claude** (Anthropic), **ChatGPT** (OpenAI) oder **Gemini** (Google) mit **Ihrem eigenen API-Schlüssel** (Einstellungen → Künstliche Intelligenz).
- Der Schlüssel wird auf dem Server verschlüsselt und nie an den Browser zurückgesendet.
- Anfragen (Dateinamen, Tags, Beschreibungen, S.O.S-Print-Fotos) gehen an den gewählten Anbieter und werden über Ihren Schlüssel abgerechnet.
- Ollama bleibt die Voreinstellung.

## S.O.S Print
**Adaptive** Diagnose eines Druckfehlers:
1. Sie beschreiben das Problem (bei jedem Schritt ist ein Foto möglich) und, wenn Sie möchten, die verwendeten Einstellungen (Temperaturen, Geschwindigkeiten, Rückzug …).
2. Stellio stellt **eine Frage nach der anderen** (höchstens 4) und grenzt eine Liste von Hypothesen live ein.
3. Es liefert eine **endgültige Diagnose**.

Unterhaltungen werden gespeichert: erneut öffnen oder als gelöst markieren.

> ℹ️ Die Ergebnisse „Erfolgreich / Fehlgeschlagen", die Sie im Verlauf bewerten, verbessern die Empfehlungen.

---
<sub>🌍 [🇫🇷 Français](fr-AI) · [🇬🇧 English](en-AI) · [🇪🇸 Español](es-AI) · [🇵🇹 Português](pt-AI) · [🇮🇹 Italiano](it-AI) · [🇨🇳 中文](zh-AI) · [🇯🇵 日本語](ja-AI) · [Alle Sprachen](Home)</sub>
