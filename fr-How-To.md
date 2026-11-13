> 🇫🇷 [Accueil](fr-Home) · [Installation](fr-Installation) · [Premiers pas](fr-Getting-Started) · **Guide pas à pas** · [Bibliothèque](fr-Library) · [Imprimantes](fr-Printers) · [Filament](fr-Filament) · [Téléchargements](fr-Downloads) · [Intelligence artificielle](fr-AI) · [Coûts et gestion](fr-Costs-and-Management) · [Accès distant et mobile](fr-Remote-Access) · [Édition serveur](fr-Server-Edition) · [Réglages et données](fr-Settings-and-Data) · [Dépannage](fr-Troubleshooting) · [Contribuer](fr-Contributing) · [Nouveautés](fr-Changelog)

# Guide pas à pas

Chaque fonction de Stellio, **à quoi elle sert et comment s'en servir**. Les détails techniques sont dans les autres pages ; ici, on fait.

> 💡 Dans toute l'application : `Ctrl+K` ouvre la **palette de commandes** (aller quelque part, lancer une action, retrouver un fichier, une étiquette, une bobine) et `?` affiche les raccourcis.

## Se repérer dans Stellio

| Menu | À quoi ça sert |
|---|---|
| **Tableau de bord** | Impressions en cours, stock bas, fichiers récents ; widgets réorganisables. |
| **Bibliothèque** | Tous vos modèles 3D, avec miniatures, étiquettes, filtres et recherche. |
| **Favoris** | Vos modèles préférés, un clic. |
| **À imprimer bientôt** | Votre liste d'attente d'impressions, réordonnable. |
| **Projets** | Plusieurs fichiers regroupés pour un même objet. |
| **Imprimantes** | Suivi en direct, envoi, maintenance, pièces d'usure. |
| **Inventaire filament** | Vos bobines, la prévision de rupture, le séchage. |
| **Historique** | Chaque impression envoyée, notée réussie ou ratée. |
| **Galerie** | Les photos de vos impressions. |
| **Statistiques** | Fiabilité, consommation, formats, rapports. |
| **Gestion** | Coûts, devis clients, commandes, comptabilité. |
| **Mode atelier** | Affichage plein écran pour tablette ou téléphone. |
| **S.O.S Print** | Diagnostic guidé d'un échec d'impression. |
| **Télécharger** | Récupérer des modèles depuis Printables, MakerWorld, Thingiverse… |
| **Réparation** | Trouver et réparer les maillages abîmés. |
| **Convertisseur** | Passer d'un format 3D à un autre. |
| **Doublons** | Repérer les fichiers en double. |
| **Corbeille** | Restaurer ce que vous avez supprimé. |
| **Paramètres** | Apparence, slicer, IA, sauvegardes, accès à distance. |

## Ajouter et retrouver mes fichiers

1. Cliquez **Ajouter une source** (ou `Ctrl+K` puis « Ajouter une source ») et choisissez un **dossier**, un fichier isolé ou un partage **SMB / NFS**. Les dossiers 3D trouvés sur votre ordinateur sont suggérés.
2. Stellio scanne et crée les **miniatures 3D** en arrière-plan ; la génération se met en pause quand vous utilisez l'application.
3. Pour retrouver un modèle : tapez dans la barre de **recherche**, ou décrivez-le en langage naturel (« un support pour casque ») avec la recherche par IA.
4. Glissez-déposez des fichiers 3D depuis l'explorateur pour les ajouter directement.

💡 Les archives (ZIP, RAR, 7z, TAR) s'explorent sans les extraire.

## Organiser avec étiquettes, favoris et filtres

1. Ouvrez le menu **⋯** d'un fichier, ou sélectionnez-en plusieurs (`Maj+clic` pour une plage) pour agir en masse.
2. Ajoutez des **étiquettes** colorées à la main, ou laissez l'IA les proposer ; `T` ouvre le gestionnaire d'étiquettes.
3. Cliquez l'étoile pour passer un modèle en **favori** (`F` ouvre les favoris).
4. Combinez les **filtres** (type, taille, poids, statut d'impression, « Stock de filament ») puis **enregistrez** le filtre pour le réutiliser.
5. Pour renommer beaucoup de fichiers : **Renommage en masse** (rechercher/remplacer, préfixe, suffixe, numérotation), avec aperçu avant validation.

## Regarder et préparer un modèle en 3D

1. Cliquez la miniature d'un fichier : la **visionneuse 3D** s'ouvre (elle fonctionne hors ligne).
2. Tournez, zoomez ; pour un 3MF multi-plateaux, passez d'un plateau à l'autre.
3. Lancez l'**analyse d'imprimabilité** (surplombs) : Stellio propose des **orientations** conseillées.
4. Utilisez le **placement automatique** pour disposer plusieurs pièces sur le plateau de votre imprimante.
5. Envoyez le résultat au slicer depuis la visionneuse.

## Réparer un maillage abîmé

1. Ouvrez **Réparation** : Stellio liste les fichiers avec des trous ou des arêtes ouvertes (analyse aussi faite en arrière-plan à la création des miniatures).
2. Choisissez un fichier et lancez la **réparation** ; comparez l'**avant / après**.
3. Le fichier est réparé sur place ; une copie de sécurité `.bak` est conservée au cas où.

## Convertir des fichiers

1. Ouvrez **Convertisseur** et choisissez un ou plusieurs fichiers (STL, 3MF, OBJ, PLY, AMF, STEP).
2. Sélectionnez le format de sortie : STL, 3MF, OBJ, PLY, OFF ou GLB.
3. Cochez au besoin **Réparer automatiquement le maillage** et **Supprimer le fichier d'origine**.
4. Lancez. Une conversion en lot peut être annulée à tout moment : les fichiers déjà convertis sont conservés.

## Faire le ménage : doublons et corbeille

1. Ouvrez **Doublons** : les fichiers identiques, et ceux de **géométrie proche** (même modèle renommé ou ré-exporté), sont regroupés.
2. Gardez celui que vous voulez et supprimez les autres.
3. Une suppression par erreur ? `Ctrl+Z` l'annule pendant 5 minutes ; la **Corbeille** garde les éléments plus longtemps et permet de les restaurer ou de les supprimer définitivement.

## Regrouper des fichiers en projets

1. Ouvrez **Projets** et créez un projet ; ajoutez-y les fichiers d'un même objet (corps, couvercle, supports…).
2. Un 3MF **multi-plateaux** ajouté à un projet est découpé en un 3MF par plateau (action aussi disponible : **Découper les plateaux**, dans le menu ⋯).
3. Suivez l'avancement (« En cours » / « Terminés ») et cliquez **Coût du projet** pour chiffrer tout l'ensemble.

## Télécharger des modèles

1. Ouvrez **Télécharger** (ou `Ctrl+N`) et collez le lien d'un modèle (Printables, MakerWorld, Thingiverse, Nexprint, Creality Cloud, Snapmaker Space).
2. Connectez le compte demandé une fois (voir [Téléchargements](fr-Downloads)).
3. Choisissez la **source** de destination : le fichier arrive avec son **origine** (lien, auteur, licence).
4. Stellio vérifie chaque jour si une **nouvelle version** du modèle existe ; **Mes likes** et **Mes créations** retrouvent vos modèles sur les comptes connectés.

## Connecter une imprimante

1. Ouvrez **Imprimantes → Ajouter** : la **détection réseau** propose les machines trouvées ; sinon saisissez type, adresse et clé d'accès.
2. Indiquez le **volume d'impression** (X, Y, Z) : Stellio vous avertit avant l'envoi si une pièce est trop grande.
3. Choisissez, si vous le souhaitez, le **slicer de cette imprimante** (1.0.8) : c'est lui qui s'ouvrira pour cette machine.
4. Activez les options utiles : **timelapse**, **photo de fin d'impression**, **surveillance IA**, **prise connectée** (consommation réelle).

## Envoyer un fichier au slicer

1. Depuis la bibliothèque ou la visionneuse, cliquez **Envoyer au slicer**.
2. Dans la fenêtre : regardez l'**estimation** (poids, temps), choisissez l'**imprimante**, la **bobine** et le **profil de réglages** — ou laissez « Automatique ».
3. Lisez les **vérifications avant impression** : bobine à sécher, filament abrasif, volume dépassé, matière insuffisante.
4. Cliquez **Envoyer** : le fichier s'ouvre dans le slicer de l'imprimante (ou celui des Paramètres), avec les profils rattachés à la machine. La bobine est décomptée si vous l'avez demandé.

💡 Pour rattacher des profils à une imprimante, importez-les depuis les Paramètres → Slicer.

## Préparer la suite : « À imprimer bientôt »

1. Dans le menu **⋯** d'un fichier, choisissez **Ajouter à imprimer bientôt**.
2. Ouvrez **À imprimer bientôt** : glissez pour **réordonner**.
3. Envoyez directement un élément au slicer ou retirez-le de la file.

## Suivre une impression

1. Sur la carte de l'imprimante : température, progression, **caméra en direct** et nom du fichier en cours.
2. Un **widget flottant** montre l'avancement sur toutes les pages.
3. La **cloche** vous prévient (fin, échec, maintenance, stock bas) ; activez les **notifications push** (ntfy, Telegram, Discord, webhook) pour être prévenu fenêtre fermée.
4. À 100 %, Stellio prend la **photo de fin** : classez-la *Réussi* ou *Raté* d'un clic. Le **timelapse** est monté automatiquement.

## Noter, réimprimer, retrouver ses photos

1. Ouvrez **Historique** : filtrez par plateforme, résultat ou dates.
2. Notez chaque impression **réussie** ou **ratée** : cela nourrit les recommandations et les statistiques.
3. **Voir le fichier** ou **Réimprimer** comme la dernière fois (mêmes réglages).
4. Retrouvez vos photos dans la **Galerie** ; **Mes G-codes** garde les G-codes liés à un fichier avec le bouton **Ouvrir dans le slicer**.

## Suivre mes bobines

1. Ouvrez **Inventaire filament** : ajoutez vos bobines à la main (ou import Excel/CSV), reliez **Spoolman**, **TigerTag** ou **OpenPrintTag**, ou cherchez une bobine dans l'**Open Filament Database**.
2. À l'envoi au slicer, choisissez la bobine : Stellio **décompte** la consommation et vérifie qu'il en reste assez.
3. Dans **Pesée et prévision**, pesez une bobine : Stellio estime sa **date de rupture** et vous alerte quand elle approche.
4. Marquez le **séchage** d'une bobine pour suivre son état ; utilisez **Racheter** pour ouvrir la boutique du fabricant.

## Calculer un coût et faire un devis

1. Ouvrez le calculateur depuis un fichier (**Coût**) ou un projet (**Coût du projet**).
2. Vérifiez matière, électricité, **usure machine**, **frais fixes**, **marge** et **quantité** : prix unitaire et total s'affichent.
3. Cliquez **Générer le devis (PDF)** : renseignez client et désignation. Le PDF est conservé et retrouvable dans le widget **Devis**.
4. Réglez la marge par défaut dans **Paramètres → Tarification d'impression**.

## Gérer commandes, clients et factures

1. Activez *Activer les fonctions de coût, devis et facturation* dans les Paramètres : l'écran **Gestion** apparaît.
2. Envoyez un devis au client avec son **lien de suivi** : il peut l'accepter ou le refuser en ligne ; l'acceptation crée la tâche d'impression. **Stellio ne traite aucun paiement.**
3. Suivez la **file de commandes**, les paiements, les factures d'acompte et les avoirs ; la **répartition intelligente** propose l'imprimante adaptée sans jamais lancer d'impression.
4. Chaque mois, exportez la **comptabilité** (ZIP avec CSV et PDF).

## Entretenir mes imprimantes

1. Sur la carte d'une imprimante, ouvrez **Maintenance** et choisissez la **marque** : des tâches recommandées sont proposées.
2. Ajoutez-les à votre suivi : elles passent « à faire » selon les heures d'impression et les jours écoulés.
3. Enregistrez vos **pièces d'usure** (buses, plaques, courroies) avec seuil d'alerte, et vos **calibrations** par filament.

## Diagnostiquer un échec : S.O.S Print et IA

1. Ouvrez **S.O.S Print** et décrivez le problème (photo possible).
2. Répondez aux questions, une à la fois (4 au maximum) : Stellio réduit les hypothèses et rend un **diagnostic final**.
3. Pour l'IA locale, installez [Ollama](https://ollama.com/) puis réglez-le dans **Paramètres → Intelligence artificielle**. La **surveillance des échecs** vous alerte sans jamais arrêter l'impression.

## Utiliser Stellio sur téléphone et à distance

1. Dans **Paramètres → Accès mobile**, scannez le **QR code** : la bibliothèque s'ouvre sur votre téléphone (installable comme une application).
2. Pour l'application **Android**, scannez le QR code dédié.
3. Hors de chez vous : activez l'**accès à distance** (Cloudflare Tunnel ou adresse personnalisée), ou créez un **lien de partage** temporaire.
4. Partagez en lecture seule avec un **compte invité**.

## Sauvegarder et restaurer

1. Ouvrez **Paramètres → Sauvegarde et données** et **exportez** vos données (.zip).
2. Programmez des **sauvegardes automatiques**.
3. Pour restaurer, **importez** le fichier .zip. Une mise à jour de Stellio ne touche jamais à vos données.

## Raccourcis à connaître

| Raccourci | Action |
|---|---|
| `Ctrl+K` | Palette de commandes |
| `Ctrl+N` | Nouveau téléchargement |
| `Ctrl+Z` | Annuler la dernière suppression |
| `F` · `T` | Favoris · gestionnaire d'étiquettes |
| `?` | Aide des raccourcis |

Liste complète : [Réglages et données](fr-Settings-and-Data).

---
<sub>🌍 [🇬🇧 English](en-How-To) · [🇩🇪 Deutsch](de-How-To) · [🇪🇸 Español](es-How-To) · [🇵🇹 Português](pt-How-To) · [🇮🇹 Italiano](it-How-To) · [🇨🇳 中文](zh-How-To) · [🇯🇵 日本語](ja-How-To) · [Toutes les langues](Home)</sub>
