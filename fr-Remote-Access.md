> 🇫🇷 [Accueil](fr-Home) · [Installation](fr-Installation) · [Premiers pas](fr-Getting-Started) · [Guide pas à pas](fr-How-To) · [Bibliothèque](fr-Library) · [Imprimantes](fr-Printers) · [Filament](fr-Filament) · [Téléchargements](fr-Downloads) · [Intelligence artificielle](fr-AI) · [Coûts et gestion](fr-Costs-and-Management) · **Accès distant et mobile** · [Édition serveur](fr-Server-Edition) · [Réglages et données](fr-Settings-and-Data) · [Dépannage](fr-Troubleshooting) · [Contribuer](fr-Contributing) · [Nouveautés](fr-Changelog)

# Accès distant et mobile

## Téléphone et tablette
- **QR code** d'accès mobile à la bibliothèque (**PWA installable**).
- **Application Android compagnon** : un QR code dédié (Réglages → accès mobile) permet de télécharger l'APK. Elle gère adresse interne et externe avec bascule automatique, liaison par QR, photos directement depuis une impression, et lecture/écriture d'étiquettes NFC OpenPrintTag.
- **Mise à jour de l'application Android** : à l'ouverture, une fenêtre signale la nouvelle version publiée sur GitHub et propose de la télécharger et de l'installer en un geste (somme de contrôle vérifiée).
- **Mode atelier** plein écran pour tablette/téléphone.

[![Mise à jour de l'application Android](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/fr/android-update.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/fr/android-update.png)

## Accès à distance
- **Cloudflare Tunnel** (gratuit, adresse aléatoire ou fixe), ou **adresse personnalisée** (nom de domaine, DynDNS, VPN, Tailscale…) pour éviter Cloudflare, avec retour à Cloudflare en un clic.
- **Liens de partage** temporaires (24 h, usage unique).

## Comptes
- **Comptes locaux** avec code de récupération et question secrète.
- **Confirmation de session** : à l'ouverture avec une session enregistrée, Stellio demande de confirmer le compte.
- **Comptes invités en lecture seule** : partagez bibliothèque, imprimantes et stock sans risque.
- Sur PC, l'accès par navigateur à l'application Windows est bloqué (jeton interne) : utilisez la fenêtre de l'application.

## Plusieurs instances Stellio
- Les autres installations du réseau local sont **détectées** et s'ajoutent en un clic (saisissez leur clé locale).
- **Envoyer un fichier** à une autre instance, dans le dossier de votre choix.
- Widget d'état des instances sur le tableau de bord.

## Notifications
- Notifications **Windows** natives, notifications **navigateur** (Pi, mobile).
- **Push** : ntfy, Telegram, Discord ou webhook, même fenêtre fermée (fin d'impression, échec, maintenance, stock).

## Domotique
- **MQTT / Home Assistant** : publication d'état et découverte automatique ; appareil MQTT « Stellio » et capteurs.

---
<sub>🌍 [🇬🇧 English](en-Remote-Access) · [🇩🇪 Deutsch](de-Remote-Access) · [🇪🇸 Español](es-Remote-Access) · [🇵🇹 Português](pt-Remote-Access) · [🇮🇹 Italiano](it-Remote-Access) · [🇨🇳 中文](zh-Remote-Access) · [🇯🇵 日本語](ja-Remote-Access) · [Toutes les langues](Home)</sub>
