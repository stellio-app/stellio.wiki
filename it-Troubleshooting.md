> 🇮🇹 [Home](it-Home) · [Installazione](it-Installation) · [Primi passi](it-Getting-Started) · [Guida passo passo](it-How-To) · [Libreria](it-Library) · [Stampanti](it-Printers) · [Filamento](it-Filament) · [Download](it-Downloads) · [Intelligenza artificiale](it-AI) · [Costi e gestione](it-Costs-and-Management) · [Accesso remoto e mobile](it-Remote-Access) · [Edizione server](it-Server-Edition) · [Impostazioni e dati](it-Settings-and-Data) · **Risoluzione dei problemi** · [Contribuire](it-Contributing) · [Novità](it-Changelog)

# Risoluzione dei problemi

Prima di tutto: esporta la **diagnostica** (Impostazioni → Diagnostica) e conservala per una segnalazione.

## La schermata resta bianca all'avvio (macOS)
La porta **5000** è spesso occupata dal *Ricevitore AirPlay* (un 403 in Safari). Stellio sceglie ora **automaticamente** una porta libera (5001–5030). Altrimenti: Impostazioni di Sistema → Generali → AirDrop e Handoff → disattiva *Ricevitore AirPlay*. Log: `~/.stellio/stellio.log` (vuoto al livello normale: attiva la modalità debug).

## Il container LXC diventa irraggiungibile
Dalla shell di Proxmox:
1. `pct status <CTID>`, poi `pct start <CTID>` se è fermo.
2. `pvesm status`: **storage pieno**? È la causa più frequente quando lo storage è condiviso.
3. `pct exec <CTID> -- free -m` e `dmesg -T | grep -i "oom\|killed process"`: memoria esaurita.
4. `pct exec <CTID> -- ip -4 a`: l'IP DHCP è cambiato? Riservalo sul router.
5. `pct exec <CTID> -- systemctl status stellio` e `journalctl -u stellio -n 100`.

Dalla 1.0.7, la sorveglianza automatica gestisce i casi comuni; vedi `journalctl -t stellio-watchdog`.

## Le miniature sono lente o non compaiono
- Scegli *Impostazioni → Prestazioni delle miniature*: **Eco** su una macchina piccola.
- I file molto pesanti mantengono una miniatura sostitutiva dopo un timeout.
- La generazione si mette in pausa mentre usi l'app: è normale.

## La mia stampante non viene rilevata
- Verifica che sia sulla stessa rete (VLAN, Wi-Fi ospiti).
- Aggiungila a mano con il suo indirizzo IP e la sua chiave.
- Bambu Lab: attiva la modalità LAN; Klipper: l'API Moonraker deve essere raggiungibile.

## Manca la foto di fine stampa
Attiva la casella *Foto di fine stampa* sulla stampante (come la sorveglianza IA e la presa smart) e verifica che la camera risponda.

## «Modulo mancante»
Al primo avvio di ogni versione, Stellio scarica i moduli mancanti. Controlla la connessione a internet; non impostare `STELLIO_NO_AUTO_INSTALL` se non necessario.

## Windows SmartScreen / macOS blocca l'app
I programmi di installazione non sono firmati. Controlla il `.sha256`, poi *Ulteriori informazioni → Esegui comunque* (Windows) o clic destro → *Apri* (macOS).

## Ottenere aiuto
[GitHub Issues](https://github.com/stellio-app/stellio/issues), [Discord](https://discord.gg/ySxpHvS6bd) o **Suggerimenti e bug** nell'app. Indica: versione di Stellio, sistema, passaggi per riprodurre, log esportato.

---
<sub>🌍 [🇫🇷 Français](fr-Troubleshooting) · [🇬🇧 English](en-Troubleshooting) · [🇩🇪 Deutsch](de-Troubleshooting) · [🇪🇸 Español](es-Troubleshooting) · [🇵🇹 Português](pt-Troubleshooting) · [🇨🇳 中文](zh-Troubleshooting) · [🇯🇵 日本語](ja-Troubleshooting) · [Tutte le lingue](Home)</sub>
