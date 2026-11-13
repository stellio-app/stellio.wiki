> 🇮🇹 [Home](it-Home) · [Installazione](it-Installation) · [Primi passi](it-Getting-Started) · [Libreria](it-Library) · [Stampanti](it-Printers) · [Filamento](it-Filament) · [Download](it-Downloads) · [Intelligenza artificiale](it-AI) · [Costi e gestione](it-Costs-and-Management) · [Accesso remoto e mobile](it-Remote-Access) · [Edizione server](it-Server-Edition) · [Impostazioni e dati](it-Settings-and-Data) · [Risoluzione dei problemi](it-Troubleshooting) · [Contribuire](it-Contributing) · **Novità**

# Novità

Le novità di ogni versione di Stellio (pagina generata automaticamente dal changelog).

## v1.0.7

- Badge di avanzamento delle stampanti nascosto nella pagina Stampanti e nella finestra di una stampante
- App Android rifatta: indirizzo interno (rete locale) ed esterno con passaggio automatico dall'uno all'altro, associazione tramite QR code, fotocamera per le foto dei file completati e S.O.S Print
- L'APK viene compilato automaticamente da GitHub a ogni release quando è cambiato
- Foto a fine stampa: scattata quando la stampa raggiunge il 100 % (il pezzo è ancora sul piatto), su tutte le stampanti, invece di qualche secondo dopo l'arresto
- Il badge di avanzamento stampa si posiziona subito a sinistra della freccia «torna su» quando è visibile, in tutte le pagine (nessuna sovrapposizione)
- Sezione «Pesatura e previsione»: il peso TigerTag serve solo a prevedere l'esaurimento; sono mostrate solo le bobine in esaurimento (le altre sono nell'inventario)
- macOS: se la porta 5000 è occupata («Ricevitore AirPlay»), Stellio sceglie automaticamente un'altra porta libera invece di mostrare una finestra bianca
- Foto a fine stampa: una sola foto (niente più duplicato con il rilevamento IA) e mai segnata «Fallita» in automatico; un clic sul badge della galleria permette di scegliere il risultato
- Le stampanti aggiunte (tipo, modello, stato — mai nome, indirizzo o chiave) compaiono sempre nell'esportazione dei log e nelle issue GitHub inviate da Stellio
- «I miei G-code»: nuovo pulsante per inviare un G-code direttamente allo slicer predefinito (nell'elenco e nella scheda)
- AppImage Linux: compilata su una base più vecchia (Ubuntu 22.04, glibc più vecchia) per funzionare su più macchine, e distribuita con file .zsync / informazioni di aggiornamento integrate (tracciamento versioni, aggiornamenti delta)
- AppImage: nome semplificato senza «linux» (Stellio-vX.Y.Z-x86_64.AppImage)
- Tema: ora segue il sistema e parte chiaro per impostazione predefinita (scuro solo se lo chiede il sistema o l'utente)
- Server / LXC di Proxmox: aggiunte protezioni (applicate anche ai container esistenti tramite update-stellio): controllo automatico ogni minuto (riavvia Stellio se non risponde più, riavvia la rete se l'indirizzo IP va perso, libera i log se il disco è quasi pieno), servizio che non smette mai di riavviarsi, limiti di CPU/RAM, log limitati a 100 MB

## v1.0.6

- Nuova schermata «Gestione» per la parte finanziaria (preventivi clienti, contabilità, magazzino pezzi), visibile solo quando le funzioni di costo, preventivi e fatturazione sono attive; le altre novità sono in «Da stampare presto», nell'inventario filamento e nelle Impostazioni (Notifiche push, Slicer)
- Link di tracciamento per il cliente: consulta il preventivo e lo accetta o rifiuta online; l'accettazione crea il lavoro di stampa e mostra i dati dell'acconto (Stellio non elabora pagamenti)
- Esportazione contabile mensile: un file ZIP con il CSV dei documenti, i PDF delle fatture e il riepilogo dei totali per mese
- Magazzino di pezzi finiti con soglia di avviso e rifornimento (lavoro di stampa manuale o automatico)
- Ripartizione intelligente: Stellio propone la stampante migliore per ogni lavoro in attesa (libera, materiale caricato, coda) e non avvia mai una stampa
- Riepilogo giornaliero o settimanale tramite notifica e push (lavori finiti, ritardi, energia, bobine, fatture, scorte)
- Pesata delle bobine: peso residuo TigerTag o pesata manuale, consumo giornaliero e data stimata di esaurimento
- Condivisione dei profili slicer: invio a un'altra istanza Stellio associata o download del file originale
- Correzione: il pulsante «Scarica» di un G-code collegato a un file ora funziona anche nell'app Windows
- Correzione: la casella «Foto a fine stampa» (come la sorveglianza IA e la presa smart) viene di nuovo salvata per le stampanti Klipper, OctoPrint e PrusaLink
- Correzione: timelapse più affidabile (immagine ottenuta anche senza URL di istantanea o ffmpeg, brevi interruzioni di rete tollerate); lo scalo della bobina legge il peso dal G-code e avvisa quando il peso del file è sconosciuto
- «I miei mi piace / Le mie creazioni»: verifica automatica degli account collegati a ogni avvio dell'app desktop e ogni 24 ore nelle edizioni server
- Link dei preventivi: sempre esterni (mai un indirizzo locale); se l'accesso remoto è disattivato, la schermata «Gestione» propone di attivarlo con un clic

## v1.0.5

- Architettura: main.py è suddiviso in 14 moduli nella cartella modules/ (stampa, presa smart, timelapse, MQTT, notifiche, condivisione, tracciamento clienti, backup, segnalazioni, istanze remote, profili slicer, clienti, cestino, TigerTag, S.O.S Print), senza cambiamenti di funzionamento
- Sicurezza: i file di codice e configurazione (.py, .sh, .yml, .db…) non sono più raggiungibili dal browser
- Correzione: icona della presa mal posizionata nella scheda della stampante
- Spoolman: Stellio non scrive più il consumo in Spoolman (la bobina veniva scalata due volte: all'invio allo slicer e dopo la stampa da Spoolman)

## v1.0.4

- Presa smart (Shelly, Tasmota, Home Assistant): Stellio legge i watt durante la stampa e registra il consumo reale (kWh) e il suo costo nella cronologia; la potenza misurata sostituisce poi la stima nei preventivi. Nuova finestra «Consumi» (per stampante, per periodo) e watt in tempo reale sulla scheda della stampante
- Telecamera: foto automatica al termine di ogni stampa, aggiunta alla galleria del file
- Sorveglianza IA dei fallimenti (Ollama con visione, 100 % locale): avviso in caso di spaghetti o pezzo staccato, senza mai fermare automaticamente la stampa. I token delle prese sono cifrati e mai restituiti al browser

## v1.0.3

- Dashboard: il widget «Account esterni» funziona ora anche per gli account ospite (solo connesso / non connesso, mai credenziali)
- I miei like: i modelli di Creality Cloud mostrano ora titolo e immagine senza dover fare il test nelle impostazioni; un errore parziale (creazioni non trovate) non viene più mostrato se esistono modelli

## v1.0.2

- Finestra «Scegli la destinazione» di «I miei like» e «Le mie creazioni»: stessa presentazione della finestra Scarica (elenco cartelle, pulsante Crea cartella, pulsante Sfoglia)
- Nuova modalità daltonici (Impostazioni > Accessibilità): rosso-verde o blu-giallo, per distinguere facilmente successo / avviso / errore
- Nuova dimensione del testo (Impostazioni > Accessibilità): Normale, Grande o Molto grande per chi ha problemi di vista
- 8 nuove palette di colori (rosso, giallo, lime, grigio…) e l'elenco delle palette ora si può comprimere
- Immagine di sfondo: scegli la visualizzazione (riempi, immagine intera, mosaico) e regola dimensione e posizione
- 9 palette in più (nero e rosso, nero e giallo, grigio e rosso, argento…) e elenco palette scorrevole
- 4 palette in più: nero e viola, nero e arancione, grigio e arancione, grigio e viola
- Aggiornamento automatico: una versione pubblicata da meno di 10 minuti non viene proposta (tranne con «Verifica aggiornamenti»)
- Miniature: per impostazione predefinita usano il colore del tema; l'opzione «Colore miniature manuale» dà priorità al colore scelto. Palette nere più scure, nero e rosso più vivace
- Widget «Scorta filamento bassa» e «Da ordinare»: i filamenti neri o bianchi sono ora ben visibili
- La schermata di avvio usa i colori della palette scelta
- Miniature in pausa: l'effetto onda sui riquadri in attesa si ferma
- Pausa delle miniature: la generazione si ferma davvero (anche per le schede visibili) e le animazioni di attesa vengono disattivate
- Dashboard: il testo dei widget non tocca più la barra di scorrimento

## v1.0.1

- Demo e account ospite: «Verifica aggiornamenti» e «Informazioni» mostrano ora la versione installata (invece di «{{version}}» o «Caricamento…»)
- Demo: i widget di amministrazione della dashboard (MQTT / Home Assistant, aggiornamenti, istanze, backup) sono nascosti
- Finestra «Scegli la destinazione» (I miei like / Le mie creazioni): corretta la visualizzazione di pulsanti e icone
- Download: il file compare subito nella libreria, senza attendere la scansione completa delle sorgenti (utile con una condivisione di rete), e la barra di avanzamento mostra a che punto è la generazione della miniatura

## v1.0.0

- «I miei like» e «Le mie creazioni»: il pulsante Scarica ora apre una finestra per scegliere la destinazione (cartella sorgente esistente, nuova cartella o aggiunta di una cartella sorgente), invece di un messaggio che chiedeva di sceglierne una prima. Lo stesso per «Scarica tutto»
- MakerWorld: quando la sessione è scaduta o viene rifiutata, il messaggio lo indica chiaramente (con il codice HTTP) e chiede di accedere di nuovo, invece di un semplice «nessun file 3D trovato»
- Visualizzatore 3D: i volumi modificatori, le parti negative e i supporti forzati/bloccati dei file 3MF di Bambu Studio / Orca non vengono più mostrati come parti (niente più scatole o cilindri allungati attorno al modello)
- Account ospite: il messaggio «sola lettura» compare solo subito dopo un clic, non più a causa di una richiesta automatica in background

## v0.9.9

- Generazione delle miniature più veloce: il rendering software (senza GPU) è ora vettorizzato con numpy, fino a 12× più veloce sui modelli grandi (330.000 facce), con risultato identico
- Nuovo blocco «Salute di Stellio» in Impostazioni → Diagnostica: memoria, coda delle miniature, attività in corso, database, disco, errori recenti, con avvisi e copia con un clic
- Annullamento esteso: la coda delle miniature e il controllo di integrità ora possono essere fermati, con spiegazioni nelle finestre interessate
- Nuovo registro delle operazioni (tasto J, palette dei comandi o Impostazioni → Diagnostica): aggiunta, spostamento, rinomina, eliminazione, conversione e divisione, con annullamento di una rinomina, spostamento o eliminazione (dal cestino)
- Tre nuovi widget nella dashboard: Salute di Stellio, Cestino (ripristina gli elementi eliminati) e Novità (testo nella lingua dell'interfaccia)
- Nuovi «I miei Mi piace» e «Le mie creazioni»: ritrova i modelli che hai messo tra i Mi piace o pubblicato su MakerWorld e Thingiverse, con miniatura, autore e link al modello. Una sezione per piattaforma, visibile solo se l'account è collegato e contiene modelli; download con un clic o di tutto ciò che manca nella libreria
- Cestino completo: preventivi, fatture, clienti, ordini, progetti, bobine e file eliminati non vengono più cancellati subito. Finiscono nel cestino (30 giorni di default, regolabile), da cui puoi ripristinarli o eliminarli definitivamente; dopo ogni eliminazione compare un pulsante Annulla
- Aspetto: 12 nuove palette di colori (Mezzanotte, Oceano, Foresta, Crepuscolo, Rosa, Brace, Nord, Carta, Menta, Cielo, Lavanda, Ciliegio), un editor per personalizzare ogni colore dell'interfaccia (sfondi, testo, bordi, stati) ed esportazione/importazione dei temi
- Immagine di sfondo personalizzabile (Impostazioni → Aspetto): scegli un'immagine e regola oscuramento, sfocatura e opacità dei pannelli; le finestre restano opache
- Scorciatoie da tastiera: J (registro), frecce per scorrere la griglia della libreria, Invio per aprire il file selezionato
- Suite di test automatici aggiunta al repository (cartella tests/, eseguita da GitHub Actions)

## v0.9.8

- Divisione dei piatti di un 3MF: la finestra ora mostra l'avanzamento (barra di avanzamento e «piatto 3 di 6»); la divisione avviene in background ed è sempre tutto o niente
- Avanzamento aggiunto alle operazioni lunghe che non lo avevano: conversione di più file (barra di avanzamento e «2 / 5», sul pulsante e in una notifica), aggiunta di file con trascinamento e importazione di un backup (percentuale di invio, poi «Elaborazione sul server…»)
- File con più piatti: il numero di piatti è ora mostrato sulla miniatura (accanto all'icona)
- La divisione dei piatti (nessun file viene conservato) e la conversione in blocco (i file già convertiti restano) ora si possono annullare con un pulsante «Annulla»

## v0.9.7

- Miniature: un file il cui rendering supera il tempo limite non viene più ritentato in ciclo (manteneva la miniatura provvisoria, ma il controllo di copertura lo rimetteva in coda a ogni passaggio, con lo stesso fallimento); i file da 20 MB in su vengono renderizzati uno alla volta così una grande libreria non esaurisce più la memoria
- Miniature: il rendering su CPU (quando OpenGL non è disponibile) ora viene eseguito uno alla volta, perché più rendering simultanei si rallentavano a vicenda (una mesh grande: 6 s da sola, 109 s ciascuna con sei insieme) e superavano il tempo limite; la correzione delle normali, inutile per questo rendering, viene saltata (12 s risparmiati su una mesh grande, immagine identica)

## v0.9.6

- Memoria: le miniature il cui rendering supera il tempo limite non si accumulano più in background (continuavano a usare CPU e memoria mentre partivano le successive, fino a saturare la RAM su librerie molto grandi di file pesanti): ora vengono contate, si fermano da sole appena possibile e la generazione attende che finiscano prima di continuare

## v0.9.5

- Tema: ora segue per impostazione predefinita la modalità chiaro/scuro del sistema (anche nella schermata di creazione account e accesso) e cambia in tempo reale con il sistema; la scelta Scuro/Chiaro resta nelle impostazioni
- Lingua: su Windows/macOS, Stellio si avvia nella lingua del sistema (o in quella scelta nell'installer); il selettore di lingua scompare dalla pagina di accesso e resta nelle impostazioni. Anche l'installer di Windows segue la lingua del sistema (EN, FR, DE, ES, IT, PT, JA)
- Demo pubblica in sola lettura: STELLIO_DEMO=1 genera 12 modelli liberi e apre l'interfaccia come ospite con un clic (guida docs/DEMO.md); README con GIF dimostrativa e schermate per funzione

## v0.9.4

- Dashboard: la rotellina del mouse ora scorre la pagina anche quando il cursore è sopra un widget (prima, nell'edizione server/browser, bisognava puntare altrove nella pagina per poter scorrere)
- Testi mancanti tradotti: il campo «Indirizzo esterno» delle stampanti e i messaggi di invio allo slicer del PC ora compaiono nella lingua scelta, su Windows e nell'edizione server (LXC)
- Tracciamento per il cliente: un link pubblico per ordine (in coda, in stampa, pronto per il ritiro) da inviare al cliente, con messaggio facoltativo; nessun prezzo né dettaglio interno è esposto e il link si revoca con un clic (pulsante link nella coda ordini); se l'accesso remoto non è attivo, la finestra propone di creare il link Cloudflare con un clic invece di un link con indirizzo IP
- Nuovo filtro «Stampabile da me adesso» nella libreria: mantiene solo i file che entrano nel piatto di almeno una delle tue stampanti e il cui peso rientra nelle bobine in magazzino o nell'AMS
- Ricerca per foto (pulsante fotocamera nella barra di ricerca): trova nella tua libreria i modelli simili a una foto, con un modello di visione Ollama 100% locale; indicizzazione in background, un'immagine alla volta, in pausa e sospesa se la memoria scarseggia; modalità leggera predefinita (in pausa mentre usi Stellio o la CPU è occupata, metà dei core, modello scaricato dalla memoria al termine), con opzione «più veloce»
- Inventario filamento: la sezione inventario manuale viene nascosta se disattivata nelle impostazioni
- Informazioni: logo TigerTag e pulsanti di partnership coerenti con lo stile globale
- Convertitore: nuovi formati di uscita (STL ASCII, PLY, OFF, GLB) e sorgenti STEP/STP/PLY/AMF ora accettate davvero
- Pagina Riparazione ridisegnata (riepilogo, strumenti, scheda di analisi con avanzamento)
- Difetti non-manifold rilevati durante la generazione delle miniature e l'analisi in background
- Finestra dei filtri più larga su più colonne: tutto visibile senza scorrere

## v0.9.3

- Schede stampante: quando una stampante è offline, un logo sostituisce il quadrato nero della fotocamera, i pulsanti live (monitoraggio, aggiorna) sono nascosti e la scheda non si apre più al clic; modifica, manutenzione ed eliminazione restano disponibili
- Impostazioni delle stampanti Klipper, OctoPrint e PrusaLink: nuovo campo «Indirizzo esterno» (es. https://stampante.miodominio.com); Stellio usa l'indirizzo locale quando risponde e passa automaticamente a quello esterno altrimenti (stato, cronologia, fotocamera)
- Stampanti Klipper: il tempo rimanente e il totale stimato all'inizio di una stampa sono ora realistici (es. 15 h per una stampa di 4 h 20): Stellio parte dalla stima dello slicer e si adatta gradualmente all'avanzamento reale
- Windows e tutte le edizioni: la generazione delle miniature si adatta dinamicamente al computer senza bloccare il resto: meno rendering in parallelo quando la memoria scarseggia, pausa quando resta meno del 10 % di RAM libera (minimo 1 GB), un limite di memoria proprio per Stellio (25 % della RAM, da 1,5 a 6 GB) e rilascio della memoria inutilizzata dopo ogni rendering
- Miniature: nuovo pulsante pausa / riprendi accanto alla barra di avanzamento per fermare o riavviare la generazione in qualsiasi momento (i rendering già avviati terminano; aprendo un file la sua miniatura viene comunque generata)
- Rimosso il pulsante «Esci dall'applicazione» dall'intestazione: Stellio si chiude con la X della finestra

## v0.9.2

- Stampanti Klipper / Moonraker: l'avanzamento mostrato ora coincide con Mainsail (posizione nel file G-code) invece di quello basato sul tempo (M73); la differenza poteva arrivare a diversi punti (es. 27 % in Stellio contro 19 % in Mainsail)
- Edizione server / LXC: una scansione grande (es. una sorgente SMB di ~2000 file) non può più saturare la macchina: vengono rilevati i core realmente assegnati al container (non quelli dell'host Proxmox), il rendering delle miniature è limitato di conseguenza e scende a 1 se la memoria libera è quasi esaurita, e Stellio gira con priorità bassa di CPU e disco
- Edizione Proxmox (LXC): lo script di installazione limita ora il servizio Stellio al 75 % della RAM (rallentamento progressivo, arresto all'85 %) e al 75 % della CPU del container; le miniature si mettono anche in pausa quando la memoria del container è quasi esaurita, invece di essere terminate ripetutamente dal kernel (OOM)

## v0.9.1

- Script Proxmox: corretto l'errore «storage_type: command not found» nella scelta dello storage del container
- Prima installazione: la finestra «Novità» non appare più sopra il tour guidato; compare dopo il tour (e per niente con una libreria vuota, dove la sostituisce l'invito ad aggiungere una sorgente)
- Edizione server (Proxmox, Docker, Raspberry Pi…): l'impostazione «Avvio» (avviare Stellio con Windows) non viene più mostrata, perché riguarda solo la versione Windows
- Edizione server: «Invia allo slicer» ora apre il file nello slicer installato sul tuo PC (OrcaSlicer, Bambu Studio, PrusaSlicer), anche per i file di una sorgente di rete (SMB); con altri slicer il file viene scaricato

## v0.9.0

- Progetti: un clic sull'immagine di un pezzo nell'elenco file del progetto lo apre nel visualizzatore 3D
- MQTT / Home Assistant: i sensori delle bobine usano l'icona di Spoolman (ugello della stampante 3D) e viene corretta un'icona inesistente
- Script Proxmox: il disco del container passa da 8 a 32 GB di default (evita il disco pieno con miniature e backup)
- Libreria: quando la sorgente di un file non è disponibile, la miniatura resta visibile ma molto più scura (fin dal caricamento dell'elenco)
- Primo avvio: dopo il tour guidato, se la libreria è vuota, una finestra invita ad aggiungere una sorgente o dei file, con un pulsante «Aggiungi» che apre la finestra di aggiunta sorgente
- Sorgenti: la disponibilità viene ora verificata in due fasi, prima la rete e poi la sorgente (server, poi condivisione), con reazione immediata a disconnessioni e riconnessioni e ultimo stato noto mostrato all'avvio, così le miniature si scuriscono senza attendere una scansione
- Visualizzatore: se la rete è assente o la sorgente non è disponibile, cliccando sulla miniatura compare una finestra con il motivo invece di aprire il visualizzatore con un errore, e il pulsante «Apri nel visualizzatore» è nascosto nella finestra dei dettagli (clic destro)
- Libreria: quando una sorgente non è raggiungibile durante la scansione automatica (rete assente, disco scollegato, connessione persa durante l'analisi), i suoi file e le sue miniature restano nella libreria invece di essere rimossi
- Dettagli del file (clic destro): se la sorgente non è disponibile, il file non viene più analizzato; viene mostrato il motivo
- Novità: archivio G-code in ogni progetto (suggerimento GitHub). Conservate G-code con impostazioni precise, ad esempio per parti tecniche o prototipi in filamenti tecnici: materiale, ugello, altezza dello strato, temperature, tempo e peso vengono letti dal file, con note libere, download ed eliminazione
- Novità: menu Azioni di un file > «I miei G-code» per caricare i vostri G-code associati a quel file (impostazioni lette dal file, note, download, eliminazione), conservati anche se la sorgente non è disponibile
- Nuovo widget «G-code» nella dashboard: i G-code archiviati (di progetti e file) con le loro impostazioni; un clic apre il dettaglio con la stessa presentazione del clic destro su un file, con la miniatura del file e il G-code

## v0.8.9

- Novità: MQTT / Home Assistant crea anche un dispositivo «Stellio» (oltre alle stampanti) con una quarantina di sensori: numero di file (totale, STL, 3MF, G-code, nuovi del mese), dimensione della libreria, preferiti, progetti, sorgenti, stampe (totale, oggi, 7 e 30 giorni, fallimenti, tasso di successo, ore), stampanti online o in stampa, bobine, manutenzioni da fare, notifiche non lette, costi, preventivi in attesa, fatture non pagate e scadute, clienti, ordini, versione, tempo di attività e dimensione del database. I sensori di costi, preventivi e ordini seguono l'interruttore «Costi, preventivi e fatturazione»
- Novità: MQTT / Home Assistant aggiunge altri sensori. Per stampante: temperatura della camera, strato attuale e totale, ore di stampa cumulate, giorni alla prossima manutenzione, avvisi «bobina quasi vuota» e «deriva di stampa». Dispositivo Stellio: gli stessi avvisi come sensori binari, un'entità per ogni bobina Spoolman, TigerTag o manuale (peso residuo), prossima consegna, pezzi ancora da stampare, margine previsto e reale, data dell'ultimo backup, aggiornamento disponibile (verificato ogni 6 h) e ultima versione

## v0.8.8

- Novità: sezione «Costi, preventivi e fatturazione» nelle impostazioni, che raggruppa tariffe di stampa, preventivi e SMTP, con un interruttore generale: disattivato, tutto ciò che riguarda costi, preventivi, fatture, clienti e ordini viene nascosto (menu azioni, schede, progetti, cronologia, statistiche, dashboard). I dati vengono conservati
- Novità: controllo e scelta della bobina all'invio allo slicer. La finestra di invio elenca tutto l'inventario (Spoolman, TigerTag, manuale, AMS) con la quantità residua e un indicatore sufficiente / insufficiente; la bobina scelta viene assegnata al file e, se non basta, l'invio chiede conferma indicando quanto manca; anche l'invio multiplo permette di scegliere la bobina file per file, con controllo della quantità cumulata
- Novità: margine reale sugli ordini. Ogni ordine creato da un preventivo confronta il margine previsto con quello reale finora (ore di stampa misurate, pezzi falliti come scarto, materiale), con un totale nella coda ordini
- Novità: coda ordini. Un preventivo impostato su «accettato» crea automaticamente un'attività di stampa (pezzo, quantità, materiale) assegnata alla stampante meno carica, con data di consegna prevista, conteggio dei pezzi stampati e segnalazione dei ritardi; avanzamento automatico opzionale a ogni stampa completata
- Novità: avvisi proattivi. Notifica (e push) quando una bobina è quasi vuota (soglia regolabile), quando la temperatura devia dal valore impostato o quando l'avanzamento di una stampa si blocca
- Novità: manutenzione predittiva. Ogni attività mostra la data stimata in base al tuo ritmo reale di stampa (ore al giorno su 30 giorni) e una notifica arriva 3 giorni prima
- Novo: monitoraggio dei pagamenti. Ogni preventivo e fattura ha uno stato (bozza, inviato, accettato, pagato, scaduto) e una scadenza; la dashboard segnala le fatture scadute con l'importo da incassare (notifica push facoltativa «Fatture scadute»)
- Novità: rubrica clienti. Schede (contatti, P. IVA, note), cronologia e totali fatturato / incassato / da incassare per cliente, importazione dalla cronologia dei preventivi, completamento automatico e dati del cliente nei preventivi e nelle fatture
- Novità: invio di preventivi e fatture via e-mail (server SMTP configurabile nelle impostazioni, e-mail di prova) ed esportazione contabile CSV (periodo e tipi di documento a scelta, compatibile con Excel)
- Novità: fatture di acconto e note di credito. Da un preventivo si può emettere una fattura di acconto (in % o importo); la fattura finale detrae gli acconti già fatturati; su ogni fattura si può emettere una nota di credito totale o parziale (numerazione NC-AAAA-NNNN)
- MQTT: il pulsante di test ora pubblica le entità su Home Assistant, prefisso di discovery configurabile e avviso se MQTT non è attivato/salvato

## v0.8.7

- Novità: stampanti Bambuddy. Aggiungi una stampante Bambu Lab gestita dal tuo server Bambuddy (indirizzo, chiave API, scegli la stampante dall'elenco): stato, avanzamento, temperature, nome del file, fotocamera e timelapse disponibili in Stellio
- Novità: previsione del consumo di filamento. L'inventario stima quanti giorni durerà ogni bobina al ritmo delle tue stampe recenti e il widget «Da ordinare» avvisa prima che finisca (soglia in giorni regolabile nelle impostazioni di scorta bassa)
- Novità: integrazione MQTT / Home Assistant. Stellio pubblica lo stato delle tue stampanti (stato, avanzamento, tempo rimanente, temperature, file) sul tuo broker MQTT e dichiara automaticamente le entità in Home Assistant; inclusi gli eventi di stampa terminata e fallita (Impostazioni › MQTT / Home Assistant) (edizione server: Raspberry Pi, Proxmox, Linux)
- Novità: raccolte intelligenti nella libreria. Chip con contatore in tempo reale (aggiunti questa settimana, mai stampati, già riusciti, da riprovare, veloci, grandi progetti) filtrano la libreria con un clic, accanto ai filtri salvati
- Miglioramento: le finestre che contengono un modulo non si chiudono più cliccando all'esterno, così non perdi quello che stavi scrivendo (la croce, Annulla ed Esc funzionano ancora)
- Correzione: nella finestra di calcolo dei costi, l'etichetta «Prezzo elettricità» non mostra più l'unità due volte e i campi prezzo e potenza sono allineati alla stessa altezza
- Miglioramento: cliccando su un preventivo (dashboard o cronologia dei preventivi) si apre direttamente il suo PDF in una finestra di anteprima, con un pulsante per scaricarlo
- Miglioramento: le due colonne della pagina Impostazioni sono bilanciate, con lo stesso numero di sezioni a sinistra e a destra
- Novità: due widget nella dashboard. «Timelapse» elenca gli ultimi timelapse (un clic apre il video) e «MQTT / Home Assistant» (edizione server) mostra lo stato della connessione al broker; cliccando si vede l'elenco delle entità visibili in Home Assistant con valori e topic
- Preventivi: sconto (in % o importo), modifica dei preventivi esistenti e creazione di una fattura definitiva numerata da un preventivo
- Preventivi: PDF protetto da modifiche, casella «Per accettazione» e riquadro per la firma del cliente
- Preventivi: copia del testo disattivata nel PDF, condizioni generali a pagina 2 (testo predefinito in 8 lingue, modificabile nelle Impostazioni)
- Preventivi: aprire un preventivo dalla dashboard non richiede più alcun codice (anteprima non cifrata; il PDF scaricato resta protetto)

## v0.8.6

- Novità: timelapse automatico. Attivalo nelle impostazioni di una stampante: Stellio scatta foto con la sua fotocamera durante la stampa e crea un video MP4 alla fine (elenco, riproduzione, download ed eliminazione dalla pagina Stampanti; intervallo regolabile, richiede ffmpeg)
- Novità: link di condivisione in sola lettura. Dalla modalità officina, crea un link segreto a una pagina senza account che mostra lo stato delle stampanti (avanzamento, tempo rimanente, temperature, nomi dei file facoltativi), revocabile in qualsiasi momento
- Novità: avvisi di deriva della qualità. La dashboard segnala quando il tasso di fallimento di una stampante, materiale o profilo aumenta nettamente negli ultimi 30 giorni
- Correzione: il modello Bambu Lab scelto all'aggiunta di una stampante ora viene salvato correttamente (la fotocamera di X1/X2/P2/H2 usava per errore la modalità dell'A1)

## v0.8.5

- Dashboard: facendo clic su «Aggiornamento disponibile» si apre direttamente la finestra di aggiornamento (invece delle Impostazioni)
- Invio allo slicer: il controllo prima della stampa indica ora se il pezzo sta sul piatto (e su quali altre stampanti sta, se è troppo grande) oppure segnala che il volume di stampa non è indicato
- Stampanti: il volume di stampa viene suggerito automaticamente in base al modello (Bambu, Creality, Prusa, Elegoo, FlashForge…) e resta modificabile
- Cronologia: nuovo pulsante per creare un rapporto di stampa condivisibile (immagine PNG con miniatura, durata, filamento, stampante e costo facoltativo) da scaricare o copiare
- Nuova «Modalità officina»: visualizzazione a schermo intero delle stampanti (avanzamento, tempo rimanente, temperature) pensata per tablet e smartphone, mantiene lo schermo acceso e si apre anche con #workshop

## v0.8.4

- Aggiunta stampante: il controllo di compatibilità è aggiornato (Bambu X2D/P2S/H2, Elegoo Centauri Carbon 1 e 2 e resina Saturn/Mars, FlashForge 5M/5M Pro/AD5X, Creality K1/K2/Ender-3 V3/Hi sono riconosciute come compatibili e scelgono il tipo giusto)
- Aggiunta stampante: l'etichetta Bambu Lab nel selettore del tipo elenca ora tutte le famiglie supportate (X1, X2D, P1, P2S, A1, H2)
- Libreria: il badge «Nuovo» dei file recenti è ora tradotto in tutte le lingue
- Documentazione: i README (8 lingue) mostrano più screenshot delle funzioni chiave ed elencano marche e modelli di stampanti supportati
- Inventari (Spoolman / manuale / TigerTag): ogni sezione si può comprimere come nelle Impostazioni e lo stato viene ricordato

## v0.8.3

- Impostazioni: nuova opzione «Prestazioni delle miniature» (Automatico / Economico / Normale / Veloce) per scegliere quante miniature vengono disegnate contemporaneamente; in automatico un computer modesto ne disegna una alla volta e una grande rigenerazione viene distribuita nel tempo
- Miniature: l'indicatore di avanzamento è tradotto («Miniature: 120/800 · in attesa: 680»), mostra il numero di render simultanei e riparte a ogni aggiornamento
- Miniature dei 3MF multicolore: lettura più rapida dei colori dipinti
- Miniature: i modelli molto dettagliati (fiocchi di neve, pezzi forati o piatti, fino a 400 000 triangoli) non vengono più ridotti a schegge; i 3MF enormi (decine di MB di mesh) usano le anteprime dei piatti dello slicer, istantanee e fedeli; le miniature interessate vengono rigenerate automaticamente
- Correzione: durante la generazione delle miniature, la libreria non scompare più con «Errore di connessione» (lettura protetta della cache, elenco mantenuto a schermo, nuovo tentativo automatico)
- Miniature in rete (SMB): copia molto più veloce a blocchi grandi, al massimo 2 letture simultanee per non saturare il NAS, pausa automatica di un server irraggiungibile e un messaggio di errore chiaro (invece di «expected str, bytes or os.PathLike object, not NoneType»)
- Miniature 3MF: lo sfondo bianco delle anteprime dello slicer viene rimosso (oggetto ritagliato sullo sfondo scuro) e le anteprime che mostrano il piatto a griglia vengono scartate a favore del rendering 3D con i colori del file; le miniature interessate, anche in rete, vengono rigenerate automaticamente
- Miniature 3MF di PrusaSlicer: l'anteprima dello slicer con il piatto a griglia non viene più usata; il pezzo è reso in 3D come un STL (mesh completa, colore del filamento del file); le miniature interessate vengono rigenerate automaticamente
- Miniature 3MF di PrusaSlicer: un file i cui filamenti hanno tutti lo stesso colore viene renderizzato come pezzo monocolore (mesh completa) invece di un render multicolore semplificato; i 3MF multicolore mantengono più triangoli. Console: avvisi di rete SMB innocui nascosti, costanti delle finestre di dialogo pywebview aggiornate
- Impostazioni › Tariffe di stampa: il margine di prezzo (%) è di nuovo impostabile una volta per tutte; è il valore predefinito del calcolatore dei costi e dei preventivi
- Cronologia di stampa: il prezzo di vendita (costo + margine) è mostrato accanto al costo quando è impostato un margine; statistiche e rapporti restano basati sul costo effettivo
- Windows: un'icona di Stellio compare accanto all'orologio finché Stellio è in esecuzione (clic = apri, clic destro = Apri / Esci); versione portatile: la cartella del browser integrato viene verificata prima dell'apertura e i dettagli dell'errore vengono scritti nei log se la finestra non si apre

🔗 [GitHub Releases](https://github.com/stellio-app/stellio/releases)

---
<sub>🌍 [🇫🇷 Français](fr-Changelog) · [🇬🇧 English](en-Changelog) · [🇩🇪 Deutsch](de-Changelog) · [🇪🇸 Español](es-Changelog) · [🇵🇹 Português](pt-Changelog) · [🇨🇳 中文](zh-Changelog) · [🇯🇵 日本語](ja-Changelog) · [Tutte le lingue](Home)</sub>
