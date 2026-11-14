> 🇮🇹 [Home](it-Home) · [Installazione](it-Installation) · [Primi passi](it-Getting-Started) · [Guida passo passo](it-How-To) · [Libreria](it-Library) · **Stampanti** · [Filamento](it-Filament) · [Download](it-Downloads) · [Intelligenza artificiale](it-AI) · [Costi e gestione](it-Costs-and-Management) · [Accesso remoto e mobile](it-Remote-Access) · [Edizione server](it-Server-Edition) · [Impostazioni e dati](it-Settings-and-Data) · [Risoluzione dei problemi](it-Troubleshooting) · [Contribuire](it-Contributing) · [Novità](it-Changelog)

# Stampanti

[![Stampanti](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/it/printers.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/it/printers.png)

## Marchi supportati

| Marchio | Modelli | Connessione |
|---|---|---|
| **Bambu Lab** | X1/X1C/X1E, X2D, P1P/P1S, P2S, A1/A1 mini, H2D/H2S/H2C | MQTT (LAN + cloud): monitoraggio, AMS, camera, rilevamento SSDP |
| **Prusa** | MK4, MK3.9, MK3.5, MINI+, XL, CORE One | PrusaLink (HTTP) |
| **Creality** | Serie K1/K2, Ender-3 V3, Hi | WebSocket: monitoraggio, CFS, rilevamento UDP |
| **Elegoo** | Centauri Carbon 1 e 2, serie resina Saturn/Mars | SDCP (WebSocket) |
| **FlashForge** | Adventurer 5M/5M Pro, AD5X | API proprietaria |
| **Klipper / Moonraker** | Qualsiasi macchina Klipper (Voron…) | HTTP: monitoraggio, invio, camera, ore esatte |
| **OctoPrint** | Qualsiasi stampante controllata da OctoPrint | HTTP |

Gli altri modelli che parlano lo stesso protocollo di solito funzionano. Dicci su GitHub se il tuo funziona.

## Aggiungere una stampante
- **Rilevamento automatico** della rete locale (SSDP, broadcast UDP, sonde mirate): le stampanti trovate si aggiungono con un clic.
- Altrimenti, inserimento manuale (tipo, modello, indirizzo, chiave di accesso).
- Indica il **volume di stampa** (X, Y, Z): Stellio avvisa prima dell'invio se il pezzo è troppo grande.

## Monitoraggio
- Temperatura, avanzamento, camera in diretta; miniatura e nome del file in corso sulla scheda.
- Contatore automatico delle ore di stampa.
- **Widget mobile** di avanzamento; si posiziona a sinistra della freccia «torna su» quando questa compare.

## Inviare allo slicer / alla stampante
- Finestra di invio con **anteprima rapida** (peso, tempo stimato), **scelta della bobina** e calibrazioni richiamate.
- **Controllo prima della stampa**: bobina da essiccare, filamento abrasivo (si consiglia l'ugello in acciaio temprato), calibrazione assente, volume di stampa, materiale sufficiente.
- **Ristampa come l'ultima volta** dalla cronologia.
- **Modalità collaborativa leggera**: avvisa se un altro dispositivo sta guardando il file o prima di un doppio invio.
- **Apri nello slicer** da «I miei G-code».
- **Slicer per stampante**: ogni stampante può avere il proprio slicer predefinito (OrcaSlicer, QIDIStudio, Bambu Studio…). L'invio lo usa con i profili (impostazioni, filamento) associati a quella stampante e l'elenco dei profili si adatta.

[![Uno slicer per stampante](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/it/printer-slicer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/it/printer-slicer.png)

## Durante la stampa
- **Presa smart** (Shelly, Tasmota, Home Assistant): Stellio legge i watt e registra il consumo reale (kWh) e il costo.
- **Consumo reale di filamento**, registrato dopo la stampa.
- **Foto di fine stampa** scattata quando la stampa raggiunge il **100 %** (il pezzo è ancora sul piatto), una sola foto da valutare *Riuscito/Fallito*.
- **Sorveglianza dei guasti con IA** (Ollama con visione, 100 % locale): avviso in caso di spaghetti o pezzo staccato, **mai un arresto automatico**.
- **Timelapse** automatico (camera → video MP4, richiede ffmpeg).
- **Link di condivisione dello stato**, in sola lettura.

## Manutenzione
- **Manutenzione predittiva** con attività specifiche per ogni marchio.
- **Parti di usura** (ugelli, piatti, cinghie…) con avvisi di scorta, collegate alle attività di manutenzione.
- **Calibrazioni** (flusso, pressure advance, temperature) per filamento e stampante.

---
<sub>🌍 [🇫🇷 Français](fr-Printers) · [🇬🇧 English](en-Printers) · [🇩🇪 Deutsch](de-Printers) · [🇪🇸 Español](es-Printers) · [🇵🇹 Português](pt-Printers) · [🇨🇳 中文](zh-Printers) · [🇯🇵 日本語](ja-Printers) · [Tutte le lingue](Home)</sub>
