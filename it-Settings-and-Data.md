> 🇮🇹 [Home](it-Home) · [Installazione](it-Installation) · [Primi passi](it-Getting-Started) · [Guida passo passo](it-How-To) · [Libreria](it-Library) · [Stampanti](it-Printers) · [Filamento](it-Filament) · [Download](it-Downloads) · [Intelligenza artificiale](it-AI) · [Costi e gestione](it-Costs-and-Management) · [Accesso remoto e mobile](it-Remote-Access) · [Edizione server](it-Server-Edition) · **Impostazioni e dati** · [Risoluzione dei problemi](it-Troubleshooting) · [Contribuire](it-Contributing) · [Novità](it-Changelog)

# Impostazioni e dati

## Aspetto
- **Tema**: Scuro / Chiaro / Sistema. Per impostazione predefinita **chiaro**; scuro solo se il sistema (o tu) lo richiede.
- **Temi di marca**: Stellio, Bambu, Prusa, Voron, Creality; 33 palette, colore di accento personalizzato, immagine di sfondo regolabile.
- **Accessibilità**: alto contrasto, animazioni ridotte, focus da tastiera visibile, dimensione del testo, modalità daltonici.
- **8 lingue**: fr, en, de, es, it, pt, ja, zh.
- Navigazione riordinabile con il trascinamento; **annulla l'ultima impostazione modificata**.

[![Impostazioni](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/it/settings.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/it/settings.png)

## Scorciatoie da tastiera
| Scorciatoia | Azione |
|---|---|
| `Ctrl+K` | Palette dei comandi |
| `Ctrl+F` | Ricerca |
| `Ctrl+N` | Nuovo download |
| `Ctrl+,` | Impostazioni |
| `Ctrl+Z` | Annulla l'ultima eliminazione |
| `Alt+1-8` | Navigazione rapida |
| `Maiusc+clic` | Seleziona un intervallo |
| `↑ ↓ ← →` + `Invio` | Navigare e aprire |
| `F` | Preferiti |
| `T` | Gestore etichette |
| `?` | Aiuto sulle scorciatoie |
| `Esc` | Chiudi / cancella la ricerca |

## Dove sono i miei dati?
| Sistema | Cartella |
|---|---|
| Windows | `%APPDATA%\Stellio` |
| macOS / Linux | `~/.stellio` |
| Windows portatile | `data` accanto a `Stellio.exe` |
| Personalizzato | variabile `STELLIO_DATA_DIR` |

Contenuto: database `stellio.db` (SQLite), impostazioni `app_settings.json`, registro `stellio.log`, moduli scaricati `extra_libs`. Il codice resta separato dai dati e un aggiornamento non lo tocca mai.

## Backup
- **Esportazione / importazione completa** (.zip) dei tuoi dati.
- **Backup automatici** programmabili.
- **Cestino** di 5 minuti, registro delle operazioni con annullamento.
- Gli aggiornamenti non fanno mai perdere dati.

## Log e diagnostica
- Il livello di log predefinito è **avviso**; il file `stellio.log` viene ricreato a ogni avvio.
- **Modalità debug**: attivala nelle Impostazioni; si applica al prossimo avvio.
- **Esporta la diagnostica** (Impostazioni → Diagnostica): segreti mascherati, stampanti integrate elencate (tipo, modello, stato — senza nome, indirizzo né chiave).
- Blocco **Salute di Stellio**: stato generale dell'app.

## Suggerimenti e bug
Dall'applicazione: **Suggerimenti e bug** nella barra laterale. Il messaggio diventa una issue GitHub (anonima, tramite una GitHub App), con un badge «Nuova risposta».

---
<sub>🌍 [🇫🇷 Français](fr-Settings-and-Data) · [🇬🇧 English](en-Settings-and-Data) · [🇩🇪 Deutsch](de-Settings-and-Data) · [🇪🇸 Español](es-Settings-and-Data) · [🇵🇹 Português](pt-Settings-and-Data) · [🇨🇳 中文](zh-Settings-and-Data) · [🇯🇵 日本語](ja-Settings-and-Data) · [Tutte le lingue](Home)</sub>
