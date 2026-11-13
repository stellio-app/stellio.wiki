> 🇮🇹 [Home](it-Home) · [Installazione](it-Installation) · [Primi passi](it-Getting-Started) · [Guida passo passo](it-How-To) · [Libreria](it-Library) · [Stampanti](it-Printers) · **Filamento** · [Download](it-Downloads) · [Intelligenza artificiale](it-AI) · [Costi e gestione](it-Costs-and-Management) · [Accesso remoto e mobile](it-Remote-Access) · [Edizione server](it-Server-Edition) · [Impostazioni e dati](it-Settings-and-Data) · [Risoluzione dei problemi](it-Troubleshooting) · [Contribuire](it-Contributing) · [Novità](it-Changelog)

# Filamento

## Fonti di inventario
| Fonte | Dettagli |
|---|---|
| **Spoolman** | Rilevamento automatico in rete. Stellio **non vi scrive più** il consumo (evita il doppio conteggio). |
| **Manuale** | Bobine inserite a mano, importazione Excel/CSV. |
| **TigerTag** | Identificazione NFC/RFID. Accesso con e-mail e password (viene conservato solo un token cifrato) o riuso di una sessione TigerTag Studio. **Sola lettura.** |
| **OpenPrintTag** | Standard aperto di etichette NFC: importazione/esportazione di file `.bin`, lettura/scrittura dall'app Android, peso consumato sempre aggiornato. |
| **Bambu AMS / Creality CFS** | Lettura degli slot. |

**Open Filament Database**: cerca una bobina per marchio, materiale e colore e creala con un clic (peso, diametro e densità precompilati).

## Ogni giorno
- **Consumo automatico** all'invio allo slicer, con controllo di compatibilità (c'è abbastanza materiale?).
- **Avvisi di scorta bassa** all'avvio, soglia regolabile, casella «Da ordinare» e link di acquisto.
- **Ricomprare una bobina**: prima il negozio del produttore (Arianeplast, Bambu Lab, Polymaker, eSUN, Sunlu…), poi i negozi generici; la disponibilità viene verificata automaticamente quando il sito lo consente.
- **Essiccazione**: registro, stato (asciutta / da essiccare) secondo il materiale, temperatura e durata suggerite, promemoria.
- **Scheda bobina**: stampe, grammi, costo e differenza non tracciata.

## Pesatura e previsione
Il blocco **Pesatura e previsione del filamento** stima la **data di esaurimento** di ogni bobina in base al consumo giornaliero.
- Il peso residuo proviene da una pesatura manuale o da TigerTag.
- I pesi TigerTag alimentano **solo la previsione**: compaiono qui solo per una bobina **in esaurimento** (14 giorni o meno). Il resto è nell'inventario.
- Un modulo di pesatura manuale è sempre disponibile.

[![L'inventario dei filamenti e il blocco «Pesatura e previsione»](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/it/filament.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/it/filament.png)

## Previsione dei consumi
La libreria può mostrare un **avviso di rifornimento** quando le scorte non bastano per i tuoi preferiti.

---
<sub>🌍 [🇫🇷 Français](fr-Filament) · [🇬🇧 English](en-Filament) · [🇩🇪 Deutsch](de-Filament) · [🇪🇸 Español](es-Filament) · [🇵🇹 Português](pt-Filament) · [🇨🇳 中文](zh-Filament) · [🇯🇵 日本語](ja-Filament) · [Tutte le lingue](Home)</sub>
