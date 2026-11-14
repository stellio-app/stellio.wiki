> 🇮🇹 [Home](it-Home) · [Installazione](it-Installation) · [Primi passi](it-Getting-Started) · [Guida passo passo](it-How-To) · **Libreria** · [Stampanti](it-Printers) · [Filamento](it-Filament) · [Download](it-Downloads) · [Intelligenza artificiale](it-AI) · [Costi e gestione](it-Costs-and-Management) · [Accesso remoto e mobile](it-Remote-Access) · [Edizione server](it-Server-Edition) · [Impostazioni e dati](it-Settings-and-Data) · [Risoluzione dei problemi](it-Troubleshooting) · [Contribuire](it-Contributing) · [Novità](it-Changelog)

# Libreria

[![La libreria](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/it/library.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/it/library.png)

## Fonti e miniature
- Più fonti: cartelle locali, file, condivisioni SMB/NFS.
- **Miniature 3D automatiche** (PyRender, o un renderer CPU di riserva) con anteprima ingrandita al passaggio del mouse.
- La generazione **si mette in pausa appena usi l'app** e riprende dopo.
- Impostazione **Prestazioni delle miniature**: Automatico / Eco / Normale / Veloce.
- Formati: STL, 3MF (anche multipiatto e PrusaSlicer), OBJ, STEP/STP, PLY, AMF (convertiti in STL per gli slicer che non li leggono) e archivi (ZIP, RAR, 7z, TAR) esplorabili direttamente.

## Organizzare
- **Etichette** colorate, con etichettatura automatica tramite IA; etichetta più file con un clic.
- **Preferiti**, filtri avanzati (tipo, dimensione, peso, stato di stampa), **filtri salvati**.
- Filtri di stato: «Inviato allo slicer», «Già stampato», «Già riuscito», «Già fallito».
- **Filtro «Scorte di filamento»**: tiene solo i file stampabili con le bobine che possiedi.
- Ordinamento, ricerca e filtri vengono **memorizzati** alla riapertura dell'app.
- Coda **«Da stampare presto»**, riordinabile e inviabile allo slicer.
- **Rinomina di massa** (trova/sostituisci, prefisso, suffisso, numerazione) con anteprima.
- **Annulla eliminazioni** (`Ctrl+Z`) grazie a un cestino temporaneo di 5 minuti; vale anche per etichette, progetti e fonti.
- **Alone verde / rosso** attorno alla miniatura: verde per un file già stampato con successo, rosso per una stampa fallita (viste galleria e dettagli).
- **Già stampato** (menu ⋯ di un file): registra a mano una stampa fatta altrove — scegli stampante, impostazioni (profilo dello slicer) e bobina, poi **Riuscita** o **Fallita**. Il file entra nei filtri «Già riuscito» / «Già fallito» e la sua scheda (clic destro) mostra stampante, impostazioni e bobina.
- Selezione rapida: `Maiusc+clic` per un intervallo, frecce + `Invio`.
- **Rilevamento dei duplicati** (esatti e di geometria simile).
- **Origine del modello**: link di origine, autore, licenza, note, data di download.
- **Trascinamento** dei file 3D da Esplora risorse, anche tramite browser.

[![Alone verde (riuscita) e rosso (fallita) sulle miniature](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/it/library-halo.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/it/library-halo.png)

[![«Già stampato»: stampante, impostazioni, bobina](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/it/already-printed.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/it/already-printed.png)

## Ricerca
- Ricerca classica e **ricerca semantica con IA** («cerco un supporto per…»), con le ricerche recenti memorizzate.
- **Raccolte intelligenti**.

## Progetti / assiemi
Raggruppa più file per un singolo oggetto.
- 3MF **multipiatto**: aggiungendolo a un progetto viene diviso in un 3MF per piatto (6 piatti = 6 file), archiviati in una cartella nascosta.
- Azione **«Dividi i piatti»** nel menu ⋯ di un file.
- Scheda del progetto: clic sulla miniatura = visualizzatore 3D; il filtro «Tutti / In corso / Completati» viene memorizzato; **Costo del progetto** con un pulsante.

[![Progetti](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/it/projects.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/it/projects.png)

## Visualizzatore 3D e strumenti
- **Visualizzatore 3D** (Three.js, funziona offline), navigazione tra i piatti.
- **Disposizione automatica** sul piatto (rectpack, o sagoma reale con shapely).
- **Riparazione della mesh** (trimesh + pymeshfix) con confronto prima/dopo.
- **Convertitore** STL ↔ 3MF ↔ OBJ.
- **Analisi di stampabilità** (sporgenze) e **orientamenti suggeriti**.
- **Controllo di integrità** (file danneggiati o mancanti).
- **Statistiche** dettagliate (formati, piattaforme, affidabilità dei profili).

[![Il visualizzatore 3D](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/it/viewer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/it/viewer.png)

## Cronologia e foto
- **Cronologia** paginata per settimana, con valutazione riuscito/fallito (che alimenta l'IA), pulsanti **Vedi file** e **Ristampa**, filtri per piattaforma, risultato e date.
- **Galleria di foto** di stampa. La foto di fine stampa si imposta poi come *Riuscito* o *Fallito* con un clic.
- **I miei G-code**: G-code collegati a un file, download e pulsante **Apri nello slicer**.
- **Backup** della libreria: vedi [Impostazioni e dati](it-Settings-and-Data).

---
<sub>🌍 [🇫🇷 Français](fr-Library) · [🇬🇧 English](en-Library) · [🇩🇪 Deutsch](de-Library) · [🇪🇸 Español](es-Library) · [🇵🇹 Português](pt-Library) · [🇨🇳 中文](zh-Library) · [🇯🇵 日本語](ja-Library) · [Tutte le lingue](Home)</sub>
