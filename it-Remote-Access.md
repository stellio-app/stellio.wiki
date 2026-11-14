> 🇮🇹 [Home](it-Home) · [Installazione](it-Installation) · [Primi passi](it-Getting-Started) · [Guida passo passo](it-How-To) · [Libreria](it-Library) · [Stampanti](it-Printers) · [Filamento](it-Filament) · [Download](it-Downloads) · [Intelligenza artificiale](it-AI) · [Costi e gestione](it-Costs-and-Management) · **Accesso remoto e mobile** · [Edizione server](it-Server-Edition) · [Impostazioni e dati](it-Settings-and-Data) · [Risoluzione dei problemi](it-Troubleshooting) · [Contribuire](it-Contributing) · [Novità](it-Changelog)

# Accesso remoto e mobile

## Telefono e tablet
- **Codice QR** per l'accesso mobile alla libreria (**PWA installabile**).
- **App Android companion**: un codice QR dedicato (Impostazioni → accesso mobile) scarica l'APK. Gestisce indirizzo interno ed esterno con passaggio automatico, associazione tramite QR, foto direttamente da una stampa e lettura/scrittura di etichette NFC OpenPrintTag.
- **Aggiornamento dell'app Android**: all'apertura, una finestra segnala la nuova versione pubblicata su GitHub e propone di scaricarla e installarla con un tocco (checksum verificato).
- **Modalità officina** a schermo intero per tablet/telefono.

[![Aggiornamento dell'app Android](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/it/android-update.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/it/android-update.png)

## Accesso remoto
- **Cloudflare Tunnel** (gratuito, indirizzo casuale o fisso), oppure un **indirizzo personalizzato** (nome di dominio, DynDNS, VPN, Tailscale…) per evitare Cloudflare, con ritorno a Cloudflare con un clic.
- **Link di condivisione** temporanei (24 h, uso singolo).

## Account
- **Account locali** con codice di recupero e domanda segreta.
- **Conferma della sessione**: aprendo l'app con una sessione salvata, Stellio chiede di confermare l'account.
- **Account ospite in sola lettura**: condividi libreria, stampanti e scorte senza rischi.
- Su PC, l'accesso via browser all'app Windows è bloccato (token interno): usa la finestra dell'applicazione.

## Più istanze di Stellio
- Le altre installazioni della rete locale vengono **rilevate** e si aggiungono con un clic (inserisci la loro chiave locale).
- **Inviare un file** a un'altra istanza, nella cartella che scegli.
- Widget di stato delle istanze sulla dashboard.

## Notifiche
- Notifiche native di **Windows**, notifiche del **browser** (Pi, telefono).
- **Push**: ntfy, Telegram, Discord o webhook, anche a finestra chiusa (fine stampa, guasto, manutenzione, scorte).

## Domotica
- **MQTT / Home Assistant**: pubblicazione dello stato e rilevamento automatico; dispositivo MQTT «Stellio» e sensori.

---
<sub>🌍 [🇫🇷 Français](fr-Remote-Access) · [🇬🇧 English](en-Remote-Access) · [🇩🇪 Deutsch](de-Remote-Access) · [🇪🇸 Español](es-Remote-Access) · [🇵🇹 Português](pt-Remote-Access) · [🇨🇳 中文](zh-Remote-Access) · [🇯🇵 日本語](ja-Remote-Access) · [Tutte le lingue](Home)</sub>
