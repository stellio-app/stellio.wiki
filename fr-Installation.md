> 🇫🇷 [Accueil](fr-Home) · **Installation** · [Premiers pas](fr-Getting-Started) · [Guide pas à pas](fr-How-To) · [Bibliothèque](fr-Library) · [Imprimantes](fr-Printers) · [Filament](fr-Filament) · [Téléchargements](fr-Downloads) · [Intelligence artificielle](fr-AI) · [Coûts et gestion](fr-Costs-and-Management) · [Accès distant et mobile](fr-Remote-Access) · [Édition serveur](fr-Server-Edition) · [Réglages et données](fr-Settings-and-Data) · [Dépannage](fr-Troubleshooting) · [Contribuer](fr-Contributing) · [Nouveautés](fr-Changelog)

# Installation

| Plateforme | Fichier / méthode | Mode |
|---|---|---|
| 🪟 Windows | `Stellio-Setup-<version>.exe` | Application de bureau |
| 🪟 Windows portable | `Stellio-v<version>-portable-win64.zip` | Application de bureau, sans installation |
| 🍎 macOS | `.dmg` (Apple Silicon `arm64` ou Intel `x86_64`) | Application de bureau |
| 🐧 Linux | `Stellio-v<version>-x86_64.AppImage` | Application de bureau |
| 🍓 Raspberry Pi / Linux | `install-pi.sh` | Serveur (navigateur) |
| 🖥️ Proxmox VE | `stellio-lxc.sh` | Conteneur LXC en une commande |
| 📲 Android | APK compagnon | Voir [Accès distant et mobile](fr-Remote-Access) |

Tous les fichiers sont sur la page [Releases](https://github.com/stellio-app/stellio/releases) et accompagnés d'une somme de contrôle `.sha256`.

## Windows

1. Téléchargez l'installateur depuis les Releases.
2. Lancez `Stellio-Setup-<version>.exe`.
3. Terminé.

**Version portable** : dézippez où vous voulez (disque, clé USB) et lancez `Stellio.exe`. Vos données restent dans le dossier `data` à côté de l'exécutable (gardez le fichier `portable.flag`).

> ⚠️ L'installateur n'est **pas signé** : Windows SmartScreen peut afficher un avertissement. Vérifiez le `.sha256` si vous le souhaitez ; la mise à jour intégrée le contrôle avant d'installer.

## macOS

Ouvrez le `.dmg` et glissez Stellio dans Applications. Choisissez le fichier adapté à votre Mac : `arm64` (M1, M2, M3…) ou `x86_64` (Intel). Les versions ne sont pas notariées : au premier lancement, clic droit → **Ouvrir**.

> Si l'écran reste blanc : le port 5000 est peut-être pris par le « Récepteur AirPlay » de macOS. Stellio choisit alors automatiquement un autre port libre. Voir [Dépannage](fr-Troubleshooting).

## Linux (AppImage)

```bash
chmod +x Stellio-v*-x86_64.AppImage
./Stellio-v*-x86_64.AppImage
```
L'AppImage embarque ses informations de mise à jour (`.zsync`).

## Raspberry Pi / serveur Linux

Mode **serveur sans interface** : Stellio tourne en arrière-plan et s'utilise depuis un navigateur. Voir [Édition serveur](fr-Server-Edition) pour le détail.

```bash
curl -O https://raw.githubusercontent.com/stellio-app/stellio/main/install-pi.sh
chmod +x install-pi.sh
./install-pi.sh
```

## Proxmox VE

Dans le **Shell de l'hôte Proxmox** :
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/stellio-app/stellio/main/stellio-lxc.sh)"
```
Détails dans [Édition serveur](fr-Server-Edition).

## Mises à jour

- **Bureau** : Stellio détecte les nouvelles versions depuis GitHub et applique un patch `.zip` (même mécanisme sur Windows, macOS et Linux). Le widget « Mise à jour » du tableau de bord ouvre la fenêtre de mise à jour.
- **Serveur** : même mise à jour automatique, ou `update-stellio` (conteneur LXC) / `./install-pi.sh` (Raspberry Pi).
- Au premier lancement de chaque version, les modules manquants (devis PDF, import de tableur, notifications…) sont téléchargés automatiquement.

---
<sub>🌍 [🇬🇧 English](en-Installation) · [🇩🇪 Deutsch](de-Installation) · [🇪🇸 Español](es-Installation) · [🇵🇹 Português](pt-Installation) · [🇮🇹 Italiano](it-Installation) · [🇨🇳 中文](zh-Installation) · [🇯🇵 日本語](ja-Installation) · [Toutes les langues](Home)</sub>
