> 🇫🇷 [Accueil](fr-Home) · [Installation](fr-Installation) · [Premiers pas](fr-Getting-Started) · [Guide pas à pas](fr-How-To) · [Bibliothèque](fr-Library) · [Imprimantes](fr-Printers) · [Filament](fr-Filament) · [Téléchargements](fr-Downloads) · [Intelligence artificielle](fr-AI) · [Coûts et gestion](fr-Costs-and-Management) · [Accès distant et mobile](fr-Remote-Access) · [Édition serveur](fr-Server-Edition) · [Réglages et données](fr-Settings-and-Data) · **Dépannage** · [Contribuer](fr-Contributing) · [Nouveautés](fr-Changelog)

# Dépannage

Avant tout : exportez le **diagnostic** (Réglages → Diagnostics) et gardez-le pour un signalement.

## L'écran reste blanc au lancement (macOS)
Le port **5000** est souvent pris par le *Récepteur AirPlay* (réponse 403 dans Safari). Stellio choisit désormais **automatiquement** un port libre (5001–5030). Sinon : Réglages Système → Général → AirDrop et Handoff → désactivez *Récepteur AirPlay*. Journal : `~/.stellio/stellio.log` (vide en niveau normal : activez le mode debug).

## Le conteneur LXC devient injoignable
Depuis le shell Proxmox :
1. `pct status <CTID>` puis `pct start <CTID>` s'il est arrêté.
2. `pvesm status` : **stockage plein** ? C'est la cause la plus fréquente si le stockage est partagé.
3. `pct exec <CTID> -- free -m` et `dmesg -T | grep -i "oom\|killed process"` : manque de mémoire.
4. `pct exec <CTID> -- ip -4 a` : l'IP DHCP a-t-elle changé ? Réservez-la sur le routeur.
5. `pct exec <CTID> -- systemctl status stellio` et `journalctl -u stellio -n 100`.

Depuis la 1.0.7, la surveillance automatique traite les cas courants ; voir `journalctl -t stellio-watchdog`.

## Les miniatures sont lentes ou ne s'affichent pas
- Choisissez *Réglages → Performance des miniatures* : **Éco** sur une petite machine.
- Les fichiers très lourds gardent une miniature de remplacement après un dépassement de délai.
- La génération se met en pause quand vous utilisez l'application : c'est normal.

## Mon imprimante n'est pas détectée
- Vérifiez qu'elle est sur le même réseau (VLAN, Wi-Fi invité).
- Ajoutez-la à la main avec son adresse IP et sa clé.
- Bambu Lab : activez le mode LAN ; Klipper : l'API Moonraker doit être joignable.

## La photo de fin d'impression manque
Activez la case *Photo de fin d'impression* sur l'imprimante (comme la surveillance IA et la prise connectée) et vérifiez que la caméra répond.

## « Module manquant »
Au premier lancement de chaque version, Stellio télécharge les modules manquants. Vérifiez la connexion internet ; ne définissez pas `STELLIO_NO_AUTO_INSTALL` sauf besoin.

## Windows SmartScreen / macOS bloque l'application
Les installateurs ne sont pas signés. Vérifiez le `.sha256`, puis *Informations complémentaires → Exécuter quand même* (Windows) ou clic droit → *Ouvrir* (macOS).

## Obtenir de l'aide
[GitHub Issues](https://github.com/stellio-app/stellio/issues), [Discord](https://discord.gg/ySxpHvS6bd), ou **Suggestions & bugs** dans l'application. Indiquez : version de Stellio, système, étapes pour reproduire, journal exporté.

---
<sub>🌍 [🇬🇧 English](en-Troubleshooting) · [🇩🇪 Deutsch](de-Troubleshooting) · [🇪🇸 Español](es-Troubleshooting) · [🇵🇹 Português](pt-Troubleshooting) · [🇮🇹 Italiano](it-Troubleshooting) · [🇨🇳 中文](zh-Troubleshooting) · [🇯🇵 日本語](ja-Troubleshooting) · [Toutes les langues](Home)</sub>
