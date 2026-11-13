> 🇮🇹 [Home](it-Home) · [Installazione](it-Installation) · [Primi passi](it-Getting-Started) · [Guida passo passo](it-How-To) · [Libreria](it-Library) · [Stampanti](it-Printers) · [Filamento](it-Filament) · [Download](it-Downloads) · **Intelligenza artificiale** · [Costi e gestione](it-Costs-and-Management) · [Accesso remoto e mobile](it-Remote-Access) · [Edizione server](it-Server-Edition) · [Impostazioni e dati](it-Settings-and-Data) · [Risoluzione dei problemi](it-Troubleshooting) · [Contribuire](it-Contributing) · [Novità](it-Changelog)

# Intelligenza artificiale

## IA locale (Ollama)
Per impostazione predefinita l'IA funziona **al 100 % in locale** con [Ollama](https://ollama.com/). Può essere disattivata.

Funzioni:
- **Etichettatura automatica** e **descrizione** dei modelli;
- **Ricerca semantica** in linguaggio naturale;
- **Analisi di stampabilità** e **orientamenti suggeriti**;
- **Raccomandazione del profilo slicer** (geometria + storico dei successi);
- **Stima del tempo di stampa** prima dello slicing;
- **Sorveglianza dei guasti** (modello di visione).

L'indirizzo del server Ollama si imposta nelle Impostazioni (`ollama_url`): puoi puntare a una macchina remota più potente (utile su un Raspberry Pi).

## IA online (edizione server, facoltativa)
Al posto di Ollama usa **Claude** (Anthropic), **ChatGPT** (OpenAI) o **Gemini** (Google) con la **tua chiave API** (Impostazioni → Intelligenza artificiale).
- La chiave è cifrata sul server e non viene mai rimandata al browser.
- Le richieste (nomi di file, etichette, descrizioni, foto di S.O.S Print) vanno al fornitore scelto e sono fatturate sulla tua chiave.
- Ollama resta la scelta predefinita.

## S.O.S Print
Diagnosi **adattiva** di un guasto di stampa:
1. Descrivi il problema (foto possibile a ogni passaggio) e, se vuoi, le impostazioni usate (temperature, velocità, retrazione…).
2. Stellio pone **una domanda alla volta** (al massimo 4) e restringe in diretta una lista di ipotesi.
3. Fornisce una **diagnosi finale**.

Le conversazioni vengono salvate: riaprile o segnale come risolte.

> ℹ️ I risultati «Riuscito / Fallito» che valuti nella cronologia migliorano le raccomandazioni.

---
<sub>🌍 [🇫🇷 Français](fr-AI) · [🇬🇧 English](en-AI) · [🇩🇪 Deutsch](de-AI) · [🇪🇸 Español](es-AI) · [🇵🇹 Português](pt-AI) · [🇨🇳 中文](zh-AI) · [🇯🇵 日本語](ja-AI) · [Tutte le lingue](Home)</sub>
