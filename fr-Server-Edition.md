> 🇫🇷 [Accueil](fr-Home) · [Installation](fr-Installation) · [Premiers pas](fr-Getting-Started) · [Guide pas à pas](fr-How-To) · [Bibliothèque](fr-Library) · [Imprimantes](fr-Printers) · [Filament](fr-Filament) · [Téléchargements](fr-Downloads) · [Intelligence artificielle](fr-AI) · [Coûts et gestion](fr-Costs-and-Management) · [Accès distant et mobile](fr-Remote-Access) · **Édition serveur** · [Réglages et données](fr-Settings-and-Data) · [Dépannage](fr-Troubleshooting) · [Contribuer](fr-Contributing) · [Nouveautés](fr-Changelog)

# Édition serveur

L'**édition serveur** s'active sur Linux (Raspberry Pi, VM, LXC, Docker) ou avec `STELLIO_HEADLESS=1`. Windows et macOS gardent l'application de bureau. Stellio tourne en arrière-plan et s'utilise depuis un navigateur : `http://<ip>:5000`.

## Raspberry Pi / Linux
Prérequis : Raspberry Pi 4 ou 5 recommandé, Raspberry Pi OS **64 bits**.

`install-pi.sh` installe les dépendances système (`ffmpeg`, `unrar`, bibliothèques de rendu 3D), un environnement Python dédié et un **service systemd** `stellio` qui démarre au boot et redémarre en cas de plantage.

```bash
sudo systemctl status stellio
sudo systemctl restart stellio
sudo journalctl -u stellio -f
```
Peu de RAM ? Augmentez le swap si l'installation des dépendances Python échoue, puis relancez le script.

## Proxmox VE (conteneur LXC)
Le script `stellio-lxc.sh` propose des réglages **par défaut** ou **avancés** (CTID, cœurs, RAM, disque, pont, VLAN, DHCP ou IP fixe, stockage, dossier hôte à monter), puis :
- crée un conteneur **Debian 12 non privilégié** (2 cœurs, 2 Go de RAM, 32 Go de disque, démarrage automatique) ;
- y installe Stellio avec `install-pi.sh` ;
- affiche l'adresse `http://<ip-du-conteneur>:5000` et le mot de passe root.

```bash
pct exec <CTID> -- update-stellio              # mettre à jour
pct exec <CTID> -- journalctl -u stellio -f    # logs
```
- **Mode non interactif** : variables `var_mode=default var_cpu=4 var_ram=4096 var_disk=16 var_ip=192.168.1.50/24 var_gw=192.168.1.1` (liste en tête du script).
- **Stockage** : `var_choose_storage=1`, `var_storage`, `var_template_storage`.
- **Langue** du script : `var_lang=fr` (fr, en, de, es, pt, it, zh, ja).
- **Sources** : dans ce conteneur, seuls les partages **SMB/NFS** sont proposés. Avec `var_mount=/hote:/mnt/modeles`, « Dossier local » est autorisé aussi. Réglage : `/etc/systemd/system/stellio.service.d/sources.conf` (`STELLIO_ALLOWED_SOURCE_TYPES`).

## Garde-fous (1.0.7)
`install-pi.sh` met en place :
- une **surveillance chaque minute** (`stellio-watchdog`) : redémarre Stellio s'il ne répond plus (3 contrôles ratés, 3 minutes de grâce après un démarrage), le relance s'il est arrêté, relance le réseau si l'adresse IP est perdue, nettoie journaux et cache apt si le disque a moins de 300 Mo libres ;
- un service qui **ne renonce jamais** à redémarrer ;
- des plafonds **CPU 75 %**, **RAM 75 % (ralentissement) / 85 % (limite dure)**, priorité basse, et Stellio sacrifié en premier en cas de manque de mémoire ;
- des journaux limités à **100 Mo**.

Interventions de la surveillance : `journalctl -t stellio-watchdog`. Les conteneurs existants reçoivent tout cela avec `update-stellio`.

## Spécificités de l'édition serveur
- ☁️ **IA en ligne** facultative (voir [Intelligence artificielle](fr-AI)).
- 📥 **Profils de slicer** : Stellio ne voit pas les slicers de votre PC et ne se connecte pas aux clouds (Orca Cloud, Bambu Cloud…). Exportez vos profils (OrcaSlicer : Fichier → Exporter → Exporter le lot de préréglages) puis importez-les dans *Réglages → Mes profils de slicer*, ou utilisez un **dossier de profils surveillé** (Syncthing, partage réseau, scp…).
- 🐯 **TigerTag** : connexion officielle par e-mail et mot de passe ; compte Google ? définissez d'abord un mot de passe via « Mot de passe oublié » dans l'app TigerTag. Repli : copier le dossier de données de TigerTag Studio sur le serveur.
- Après une mise à jour, le navigateur se recharge automatiquement.

## Variables d'environnement
| Variable | Rôle |
|---|---|
| `STELLIO_HEADLESS` | Force le mode serveur |
| `STELLIO_PORT` | Port (défaut 5000) |
| `STELLIO_SERVER_URL` | Adresse publique du serveur |
| `STELLIO_DATA_DIR` | Dossier de données |
| `STELLIO_ALLOWED_SOURCE_TYPES` | Types de sources autorisés (`folder,smb,nfs`) |
| `STELLIO_START_MINIMIZED` | Démarrer réduit |
| `STELLIO_NO_AUTO_INSTALL` | Désactive l'installation automatique de modules |

---
<sub>🌍 [🇬🇧 English](en-Server-Edition) · [🇩🇪 Deutsch](de-Server-Edition) · [🇪🇸 Español](es-Server-Edition) · [🇵🇹 Português](pt-Server-Edition) · [🇮🇹 Italiano](it-Server-Edition) · [🇨🇳 中文](zh-Server-Edition) · [🇯🇵 日本語](ja-Server-Edition) · [Toutes les langues](Home)</sub>
