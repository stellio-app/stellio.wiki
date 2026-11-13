> 🇫🇷 [Accueil](fr-Home) · [Installation](fr-Installation) · [Premiers pas](fr-Getting-Started) · [Guide pas à pas](fr-How-To) · [Bibliothèque](fr-Library) · [Imprimantes](fr-Printers) · **Filament** · [Téléchargements](fr-Downloads) · [Intelligence artificielle](fr-AI) · [Coûts et gestion](fr-Costs-and-Management) · [Accès distant et mobile](fr-Remote-Access) · [Édition serveur](fr-Server-Edition) · [Réglages et données](fr-Settings-and-Data) · [Dépannage](fr-Troubleshooting) · [Contribuer](fr-Contributing) · [Nouveautés](fr-Changelog)

# Filament

## Sources d'inventaire
| Source | Détails |
|---|---|
| **Spoolman** | Détection automatique sur le réseau. Stellio **ne lui écrit plus** la consommation (évite un double décompte). |
| **Manuel** | Bobines saisies à la main, import Excel/CSV. |
| **TigerTag** | Identification NFC/RFID. Connexion par e-mail et mot de passe (seul un jeton chiffré est conservé) ou reprise d'une session TigerTag Studio. **Lecture seule.** |
| **OpenPrintTag** | Standard ouvert d'étiquettes NFC : import/export de fichiers `.bin`, lecture/écriture depuis l'app Android, poids consommé tenu à jour. |
| **Bambu AMS / Creality CFS** | Lecture des emplacements. |

**Open Filament Database** : cherchez une bobine par marque, matière et couleur, puis créez-la en un clic (poids, diamètre et densité préremplis).

## Au quotidien
- **Consommation automatique** à l'envoi au slicer, avec contrôle de compatibilité (assez de matière ?).
- **Alertes de stock bas** au démarrage, seuil réglable, case « À commander » et lien d'achat.
- **Racheter une bobine** : boutique du fabricant en tête (Arianeplast, Bambu Lab, Polymaker, eSUN, Sunlu…), puis boutiques générales ; stock vérifié automatiquement quand le site le permet.
- **Séchage** : journal, état (sec / à sécher) selon la matière, température et durée suggérées, rappels.
- **Fiche bobine** : impressions, grammes, coût et écart non suivi.

## Pesée et prévision
Le bloc **Pesée et prévision de filament** estime la **date de rupture** de chaque bobine d'après sa consommation par jour.
- Le poids restant vient d'une pesée manuelle ou de TigerTag.
- Les poids TigerTag alimentent **uniquement la prévision** : ils ne s'affichent ici que pour une bobine **bientôt à court** (14 jours ou moins). Le reste est dans l'inventaire.
- Formulaire de pesée manuelle toujours disponible.

[![L'inventaire de filament et le bloc « Pesée et prévision »](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/fr/filament.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/fr/filament.png)

## Prévision de consommation
La bibliothèque peut afficher un **avertissement de réassort** quand le stock ne suffit pas pour vos favoris.

---
<sub>🌍 [🇬🇧 English](en-Filament) · [🇩🇪 Deutsch](de-Filament) · [🇪🇸 Español](es-Filament) · [🇵🇹 Português](pt-Filament) · [🇮🇹 Italiano](it-Filament) · [🇨🇳 中文](zh-Filament) · [🇯🇵 日本語](ja-Filament) · [Toutes les langues](Home)</sub>
