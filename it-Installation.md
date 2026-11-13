> 🇮🇹 [Home](it-Home) · **Installazione** · [Primi passi](it-Getting-Started) · [Guida passo passo](it-How-To) · [Libreria](it-Library) · [Stampanti](it-Printers) · [Filamento](it-Filament) · [Download](it-Downloads) · [Intelligenza artificiale](it-AI) · [Costi e gestione](it-Costs-and-Management) · [Accesso remoto e mobile](it-Remote-Access) · [Edizione server](it-Server-Edition) · [Impostazioni e dati](it-Settings-and-Data) · [Risoluzione dei problemi](it-Troubleshooting) · [Contribuire](it-Contributing) · [Novità](it-Changelog)

# Installazione

| Piattaforma | File / metodo | Modalità |
|---|---|---|
| 🪟 Windows | `Stellio-Setup-<version>.exe` | App desktop |
| 🪟 Windows portatile | `Stellio-v<version>-portable-win64.zip` | App desktop, senza installazione |
| 🍎 macOS | `.dmg` (Apple Silicon `arm64` o Intel `x86_64`) | App desktop |
| 🐧 Linux | `Stellio-v<version>-x86_64.AppImage` | App desktop |
| 🍓 Raspberry Pi / Linux | `install-pi.sh` | Server (browser) |
| 🖥️ Proxmox VE | `stellio-lxc.sh` | Container LXC con un solo comando |
| 📲 Android | APK companion | Vedi [Accesso remoto e mobile](it-Remote-Access) |

Tutti i file sono nella pagina [Releases](https://github.com/stellio-app/stellio/releases), ognuno con un checksum `.sha256`.

## Windows

1. Scarica il programma di installazione dalle Releases.
2. Avvia `Stellio-Setup-<version>.exe`.
3. Fatto.

**Versione portatile**: decomprimi dove vuoi (disco, chiavetta USB) e avvia `Stellio.exe`. I tuoi dati restano nella cartella `data` accanto all'eseguibile (conserva il file `portable.flag`).

> ⚠️ Il programma di installazione **non è firmato**: Windows SmartScreen può mostrare un avviso. Controlla il `.sha256` se vuoi; l'aggiornamento integrato lo verifica prima di installare.

## macOS

Apri il `.dmg` e trascina Stellio in Applicazioni. Scegli il file adatto al tuo Mac: `arm64` (M1, M2, M3…) o `x86_64` (Intel). Le build non sono notarizzate: al primo avvio, clic destro → **Apri**.

> Se la schermata resta bianca: la porta 5000 potrebbe essere occupata dal «Ricevitore AirPlay» di macOS. Stellio sceglie allora automaticamente un'altra porta libera. Vedi [Risoluzione dei problemi](it-Troubleshooting).

## Linux (AppImage)

```bash
chmod +x Stellio-v*-x86_64.AppImage
./Stellio-v*-x86_64.AppImage
```
L'AppImage include le sue informazioni di aggiornamento (`.zsync`).

## Raspberry Pi / server Linux

Modalità **server senza interfaccia**: Stellio gira in background e si usa da un browser. Dettagli in [Edizione server](it-Server-Edition).

```bash
curl -O https://raw.githubusercontent.com/stellio-app/stellio/main/install-pi.sh
chmod +x install-pi.sh
./install-pi.sh
```

## Proxmox VE

Nella **Shell dell'host Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/stellio-app/stellio/main/stellio-lxc.sh)"
```
Dettagli in [Edizione server](it-Server-Edition).

## Aggiornamenti

- **Desktop**: Stellio rileva le nuove versioni su GitHub e applica una patch `.zip` (stesso meccanismo su Windows, macOS e Linux). Il widget «Aggiornamento» della dashboard apre la finestra di aggiornamento.
- **Server**: lo stesso aggiornamento automatico, oppure `update-stellio` (container LXC) / `./install-pi.sh` (Raspberry Pi).
- Al primo avvio di ogni versione, i moduli mancanti (preventivi PDF, importazione di fogli di calcolo, notifiche…) vengono scaricati automaticamente.

---
<sub>🌍 [🇫🇷 Français](fr-Installation) · [🇬🇧 English](en-Installation) · [🇩🇪 Deutsch](de-Installation) · [🇪🇸 Español](es-Installation) · [🇵🇹 Português](pt-Installation) · [🇨🇳 中文](zh-Installation) · [🇯🇵 日本語](ja-Installation) · [Tutte le lingue](Home)</sub>
