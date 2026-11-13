> 🇮🇹 [Home](it-Home) · [Installazione](it-Installation) · [Primi passi](it-Getting-Started) · [Guida passo passo](it-How-To) · [Libreria](it-Library) · [Stampanti](it-Printers) · [Filamento](it-Filament) · [Download](it-Downloads) · [Intelligenza artificiale](it-AI) · [Costi e gestione](it-Costs-and-Management) · [Accesso remoto e mobile](it-Remote-Access) · [Edizione server](it-Server-Edition) · [Impostazioni e dati](it-Settings-and-Data) · [Risoluzione dei problemi](it-Troubleshooting) · **Contribuire** · [Novità](it-Changelog)

# Contribuire

I contributi sono benvenuti. 🎉

1. Fai un **fork** del repository.
2. Crea il tuo branch: `git checkout -b feature/MiaFunzione`.
3. Fai commit: `git commit -m "Aggiunge MiaFunzione"`.
4. Fai push: `git push origin feature/MiaFunzione`.
5. Apri una **Pull Request**.

Regole: rispettare lo stile esistente, commentare in francese o inglese, testare su Windows se possibile, aggiornare la documentazione. Ogni nuova stringa dell'interfaccia va aggiunta in **tutti gli 8 file di lingua**.

## Tecnologie
| Componente | Tecnologia |
|---|---|
| Backend | Python 3.8+, Flask, Waitress |
| Frontend | HTML5, CSS3, JavaScript puro (senza build) |
| Database | SQLite (modalità WAL) |
| Desktop | pywebview (Windows, macOS) / browser (server) |
| 3D | PyRender, rasterizzatore CPU numpy, Three.js |
| Mesh | trimesh, pymeshfix, shapely, rectpack |
| IA | Ollama (locale) |
| Rete | paho-mqtt, smbclient, requests |
| Cifratura | cryptography (AES) |

## Struttura del repository
```
stellio/
├── main.py            Nucleo Flask: database, auth, libreria, stampanti, IA, avvio
├── modules/           Funzioni separate da main.py (print_session, timelapse, quote_portal…)
├── interface/         index.html, script.js, style.css, management.js (JavaScript puro)
├── packaging/         launcher.py, installer Windows (.iss), permessi macOS
├── languages/         Traduzioni (8 lingue) e changelog.json
├── tests/  tools/     Test pytest, strumenti di manutenzione
├── release-notes/     notes_version_X.Y.Z.txt
├── install-pi.sh      Installazione Raspberry Pi / Linux
└── stellio-lxc.sh     Installazione Proxmox LXC
```
Un modulo dichiara i servizi di `main.py` che usa (`_REQUIRED`), le sue rotte (`_ROUTES`) e una funzione `init`. Controllo prima della pubblicazione: `python -m pytest tests -q`.

## Sicurezza e privacy
- Stellio è **local-first**: per impostazione predefinita nulla viene raccolto o inviato. Unica eccezione, se la attivi: l'IA online dell'edizione server.
- I file di codice e configurazione non sono raggiungibili dal browser; l'API è protetta da sessione e CSRF; gli ospiti sono in sola lettura; i segreti sono cifrati.
- Ogni versione è pubblicata con un checksum `.sha256` verificato dall'aggiornamento integrato.

## Licenza
**GNU AGPL v3**: puoi copiare, modificare e distribuire Stellio; se lo modifichi o lo offri come servizio di rete, devi pubblicare il codice sorgente con la stessa licenza.

## Partnership e ringraziamenti
Stellio è partner ufficiale di integrazione di **TigerTag** ([tigersystem.io](https://tigersystem.io)). Grazie a Ollama, Flask, Three.js, trimesh, Spoolman e alla community dei maker. ☕ Sostieni: [Ko-fi](https://ko-fi.com/E6J828RYVD).

---
<sub>🌍 [🇫🇷 Français](fr-Contributing) · [🇬🇧 English](en-Contributing) · [🇩🇪 Deutsch](de-Contributing) · [🇪🇸 Español](es-Contributing) · [🇵🇹 Português](pt-Contributing) · [🇨🇳 中文](zh-Contributing) · [🇯🇵 日本語](ja-Contributing) · [Tutte le lingue](Home)</sub>
