> 🇮🇹 [Home](it-Home) · [Installazione](it-Installation) · [Primi passi](it-Getting-Started) · [Guida passo passo](it-How-To) · [Libreria](it-Library) · [Stampanti](it-Printers) · [Filamento](it-Filament) · [Download](it-Downloads) · [Intelligenza artificiale](it-AI) · [Costi e gestione](it-Costs-and-Management) · [Accesso remoto e mobile](it-Remote-Access) · **Edizione server** · [Impostazioni e dati](it-Settings-and-Data) · [Risoluzione dei problemi](it-Troubleshooting) · [Contribuire](it-Contributing) · [Novità](it-Changelog)

# Edizione server

L'**edizione server** si attiva su Linux (Raspberry Pi, VM, LXC, Docker) o con `STELLIO_HEADLESS=1`. Windows e macOS mantengono l'app desktop. Stellio gira in background e si usa da un browser: `http://<ip>:5000`.

## Raspberry Pi / Linux
Requisiti: consigliato Raspberry Pi 4 o 5, Raspberry Pi OS a **64 bit**.

`install-pi.sh` installa le dipendenze di sistema (`ffmpeg`, `unrar`, librerie di rendering 3D), un ambiente Python dedicato e un **servizio systemd** `stellio` che parte all'avvio e riparte in caso di crash.

```bash
sudo systemctl status stellio
sudo systemctl restart stellio
sudo journalctl -u stellio -f
```
Poca RAM? Aumenta lo swap se l'installazione delle dipendenze Python fallisce e rilancia lo script.

## Proxmox VE (container LXC)
Lo script `stellio-lxc.sh` propone impostazioni **predefinite** o **avanzate** (CTID, core, RAM, disco, bridge, VLAN, DHCP o IP fisso, storage, cartella dell'host da montare), poi:
- crea un container **Debian 12 non privilegiato** (2 core, 2 GB di RAM, 32 GB di disco, avvio automatico);
- vi installa Stellio con `install-pi.sh`;
- mostra l'indirizzo `http://<ip-del-container>:5000` e la password di root.

```bash
pct exec <CTID> -- update-stellio              # aggiornare
pct exec <CTID> -- journalctl -u stellio -f    # log
```
- **Modalità non interattiva**: variabili `var_mode=default var_cpu=4 var_ram=4096 var_disk=16 var_ip=192.168.1.50/24 var_gw=192.168.1.1` (elenco all'inizio dello script).
- **Storage**: `var_choose_storage=1`, `var_storage`, `var_template_storage`.
- **Lingua** dello script: `var_lang=it` (fr, en, de, es, pt, it, zh, ja).
- **Fonti**: in questo container vengono proposte solo le condivisioni **SMB/NFS**. Con `var_mount=/host:/mnt/models` è consentita anche la «Cartella locale». Impostazione: `/etc/systemd/system/stellio.service.d/sources.conf` (`STELLIO_ALLOWED_SOURCE_TYPES`).

## Salvaguardie (1.0.7)
`install-pi.sh` configura:
- una **sorveglianza ogni minuto** (`stellio-watchdog`): riavvia Stellio se non risponde più (3 controlli falliti, 3 minuti di tolleranza dopo un avvio), lo avvia se è fermo, riavvia la rete se l'indirizzo IP va perso e pulisce log e cache di apt se il disco ha meno di 300 MB liberi;
- un servizio che **non rinuncia mai** a riavviarsi;
- limiti **CPU 75 %**, **RAM 75 % (rallentamento) / 85 % (limite rigido)**, priorità bassa, e Stellio viene sacrificato per primo quando manca la memoria;
- log limitati a **100 MB**.

Interventi della sorveglianza: `journalctl -t stellio-watchdog`. I container esistenti ricevono tutto questo con `update-stellio`.

## Particolarità dell'edizione server
- ☁️ **IA online** facoltativa (vedi [Intelligenza artificiale](it-AI)).
- 📥 **Profili slicer**: Stellio non vede gli slicer sul tuo PC e non si collega ai cloud degli slicer (Orca Cloud, Bambu Cloud…). Esporta i tuoi profili (OrcaSlicer: File → Esporta → Esporta pacchetto preset) e importali in *Impostazioni → I miei profili slicer*, oppure usa una **cartella di profili sorvegliata** (Syncthing, condivisione di rete, scp…).
- 🐯 **TigerTag**: accesso ufficiale con e-mail e password; account Google? Imposta prima una password con «Password dimenticata» nell'app TigerTag. Alternativa: copiare la cartella dati di TigerTag Studio sul server.
- Dopo un aggiornamento, il browser si ricarica automaticamente.

## Variabili d'ambiente
| Variabile | Funzione |
|---|---|
| `STELLIO_HEADLESS` | Forza la modalità server |
| `STELLIO_PORT` | Porta (predefinita 5000) |
| `STELLIO_SERVER_URL` | Indirizzo pubblico del server |
| `STELLIO_DATA_DIR` | Cartella dei dati |
| `STELLIO_ALLOWED_SOURCE_TYPES` | Tipi di fonte consentiti (`folder,smb,nfs`) |
| `STELLIO_START_MINIMIZED` | Avvia ridotto a icona |
| `STELLIO_NO_AUTO_INSTALL` | Disattiva l'installazione automatica dei moduli |

---
<sub>🌍 [🇫🇷 Français](fr-Server-Edition) · [🇬🇧 English](en-Server-Edition) · [🇩🇪 Deutsch](de-Server-Edition) · [🇪🇸 Español](es-Server-Edition) · [🇵🇹 Português](pt-Server-Edition) · [🇨🇳 中文](zh-Server-Edition) · [🇯🇵 日本語](ja-Server-Edition) · [Tutte le lingue](Home)</sub>
