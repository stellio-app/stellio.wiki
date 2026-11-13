> 🇫🇷 [Accueil](fr-Home) · [Installation](fr-Installation) · [Premiers pas](fr-Getting-Started) · [Bibliothèque](fr-Library) · [Imprimantes](fr-Printers) · [Filament](fr-Filament) · [Téléchargements](fr-Downloads) · [Intelligence artificielle](fr-AI) · [Coûts et gestion](fr-Costs-and-Management) · [Accès distant et mobile](fr-Remote-Access) · [Édition serveur](fr-Server-Edition) · [Réglages et données](fr-Settings-and-Data) · [Dépannage](fr-Troubleshooting) · [Contribuer](fr-Contributing) · **Nouveautés**

# Nouveautés

Les nouveautés de chaque version de Stellio (page générée automatiquement à partir du changelog).

## v1.0.7

- Badge de progression des imprimantes masqué sur la page Imprimantes et dans la fenêtre d'une imprimante
- Application Android refaite : adresse interne (réseau local) et adresse externe, bascule automatique de l'une à l'autre, liaison par QR code, appareil photo pour les photos des fichiers terminés et de S.O.S Print
- L'APK est compilé automatiquement par GitHub à chaque release lorsqu'il a changé
- Photo de fin d'impression : prise au moment où l'impression atteint 100 % (la pièce est encore sur le plateau), sur toutes les imprimantes, au lieu de quelques secondes après l'arrêt
- Le badge de progression d'impression se place juste à gauche de la flèche « haut de page » quand elle est affichée, sur toutes les pages (plus de chevauchement)
- Section « Pesée et prévision » : le poids TigerTag sert uniquement à prévoir la rupture de stock ; seules les bobines bientôt vides y sont affichées (les autres sont dans l'inventaire)
- macOS : si le port 5000 est occupé (« Récepteur AirPlay »), Stellio choisit automatiquement un autre port libre au lieu d'afficher une fenêtre blanche
- Photo de fin d'impression : une seule photo (plus de doublon avec la détection IA) et plus jamais marquée « Raté » d'office ; un clic sur le badge Raté/Réussi de la galerie permet de choisir le résultat
- Les imprimantes ajoutées (type, modèle, état — jamais le nom, l'adresse ni la clé) figurent toujours dans l'export des logs et dans les issues GitHub envoyées depuis Stellio
- « Mes G-codes » : nouveau bouton pour envoyer un G-code directement dans le slicer par défaut (liste et fiche du G-code)
- AppImage Linux : compilée sur une base plus ancienne (Ubuntu 22.04, glibc plus ancienne) pour fonctionner sur davantage de machines, et livrée avec un fichier .zsync / informations de mise à jour intégrées (suivi des versions, mises à jour delta)
- AppImage : nom simplifié, sans « linux » (Stellio-vX.Y.Z-x86_64.AppImage)
- Thème : suit désormais le système et démarre en clair par défaut (sombre uniquement si le système ou l'utilisateur le demande)
- Serveur / LXC Proxmox : garde-fous ajoutés (appliqués aussi aux conteneurs existants via update-stellio) : surveillance automatique chaque minute (redémarre Stellio s'il ne répond plus, relance le réseau si l'adresse IP est perdue, libère les journaux si le disque est presque plein), service qui ne renonce jamais à redémarrer, plafonds CPU/RAM, journaux limités à 100 Mo

## v1.0.6

- Nouvel écran « Gestion » pour le financier (devis clients, comptabilité, stock de pièces), visible uniquement quand les fonctions de coût, devis et facturation sont activées ; les autres nouveautés ci-dessous sont dans « À imprimer bientôt », l'inventaire filament et les Paramètres (Notifications push, Slicer)
- Lien de suivi client : votre client consulte le devis, l'accepte ou le refuse en ligne ; l'acceptation crée la tâche d'impression et affiche vos informations d'acompte (Stellio ne traite aucun paiement)
- Export comptable mensuel : un fichier ZIP avec le CSV des documents, les PDF des factures et le récapitulatif des totaux par mois
- Stock de pièces finies avec seuil d'alerte et réassort (tâche d'impression créée à la main ou automatiquement)
- Répartition intelligente : Stellio propose l'imprimante la plus adaptée à chaque tâche en attente (libre, matière chargée, file d'attente) sans jamais lancer d'impression
- Résumé quotidien ou hebdomadaire par notification et push (tâches terminées, retards, énergie, bobines, factures, stock)
- Pesée de bobines : poids restant TigerTag ou pesée manuelle, consommation par jour et date de rupture estimée
- Partage de profils de slicer : envoi à une autre instance Stellio appairée ou téléchargement du fichier d'origine
- Correctif : le bouton « Télécharger » d'un G-code lié à un fichier fonctionne maintenant aussi dans l'application Windows
- Correctif : la case « Photo de fin d'impression » (comme la surveillance IA et la prise connectée) est de nouveau enregistrée pour les imprimantes Klipper, OctoPrint et PrusaLink
- Correctif : timelapse plus fiable (image récupérée même sans instantané ni ffmpeg, micro-coupures réseau tolérées) ; le décompte de bobine lit le poids dans le G-code et prévient quand le poids du fichier est inconnu
- « Mes likes / Mes créations » : test automatique des comptes connectés à chaque lancement de l'application de bureau, et toutes les 24 h sur les éditions serveur
- Liens de devis : toujours des liens externes (jamais d'adresse locale) ; si l'accès à distance n'est pas actif, l'écran Gestion propose de l'activer en un clic

## v1.0.5

- Architecture : le code de main.py est réparti en 14 modules dans le dossier modules/ (impression, prise connectée, timelapse, MQTT, notifications, partage, suivi client, sauvegarde, signalements, instances distantes, profils de slicer, clients, corbeille, TigerTag, S.O.S Print), sans changement de fonctionnement
- Sécurité : les fichiers de code et de configuration (.py, .sh, .yml, .db…) ne sont plus accessibles depuis le navigateur
- Correction : icône de la prise mal placée dans la carte imprimante
- Spoolman : Stellio n'écrit plus la consommation dans Spoolman (elle était débitée deux fois : à l'envoi au slicer, puis après l'impression par Spoolman)

## v1.0.4

- Prise connectée (Shelly, Tasmota, Home Assistant) : Stellio lit les watts pendant l'impression et enregistre la consommation réelle (kWh) et son coût dans l'historique ; la puissance mesurée remplace ensuite l'estimation dans les devis. Nouvelle fenêtre « Consommation » (par imprimante, par période) et watts en direct sur la carte imprimante
- Caméra : photo automatique à la fin de chaque impression, ajoutée à la galerie du fichier
- Surveillance IA des échecs (Ollama de vision, 100 % local) : alerte en cas de spaghetti ou de pièce décollée, sans jamais arrêter l'impression automatiquement. Les jetons des prises sont chiffrés et jamais renvoyés au navigateur

## v1.0.3

- Tableau de bord : le widget « Comptes externes » s'affiche aussi pour les comptes invités (seulement connecté / non connecté, jamais d'identifiant)
- Mes likes : les modèles Creality Cloud s'affichent avec leur titre et leur image, sans avoir à tester dans les paramètres ; une erreur partielle (créations introuvables) n'est plus affichée quand des modèles existent

## v1.0.2

- Fenêtre « Choisir la destination » de « Mes likes » et « Mes créations » : même présentation que la fenêtre Télécharger (liste des dossiers, bouton Créer un dossier, bouton Parcourir)
- Nouveau mode daltonien (Réglages > Accessibilité) : rouge-vert ou bleu-jaune, les états succès / attention / erreur deviennent faciles à distinguer
- Nouvelle taille de texte (Réglages > Accessibilité) : Normale, Grande ou Très grande pour les personnes malvoyantes
- 8 nouvelles palettes de couleurs (rouge, jaune, vert clair, gris…) et la liste des palettes est maintenant dépliable
- Image de fond : choix de l'affichage (remplir, image entière, mosaïque), taille et position réglables
- 9 palettes supplémentaires (noir & rouge, noir & jaune, gris & rouge, argent…) et liste des palettes défilante
- 4 palettes de plus : noir & violet, noir & orange, gris & orange, gris & violet
- Mise à jour automatique : une release publiée depuis moins de 10 minutes n'est pas proposée (sauf avec « Vérifier les mises à jour »)
- Miniatures : par défaut elles prennent la couleur du thème ; l'option « Couleur des miniatures manuelle » rend la couleur choisie prioritaire. Palettes noires plus sombres, noir & rouge plus vif
- Widgets « Stock filament faible » et « À commander » : les filaments noirs ou blancs restent bien visibles
- Le splash de démarrage reprend les couleurs de la palette choisie
- Miniatures en pause : l'effet de vague des cadres en attente s'arrête
- Pause des miniatures : la génération s'arrête vraiment (y compris pour les cartes visibles) et les animations d'attente sont coupées
- Tableau de bord : le texte des widgets ne touche plus la barre de défilement

## v1.0.1

- Démo et comptes invités : « Vérifier les mises à jour » et « À propos » affichent maintenant la version installée (au lieu de « {{version}} » ou « Chargement… »)
- Démo : les widgets d'administration du tableau de bord (MQTT / Home Assistant, mises à jour, instances, sauvegardes) sont masqués
- Fenêtre « Choisir la destination » (Mes likes / Mes créations) : correction de l'affichage des boutons et des icônes
- Téléchargements : le fichier apparaît tout de suite dans la bibliothèque, sans attendre le scan complet des sources (utile avec un partage réseau), et la barre de progression indique l'avancement de la génération de sa miniature

## v1.0.0

- « Mes likes » et « Mes créations » : le bouton Télécharger ouvre maintenant une fenêtre pour choisir la destination (dossier source existant, nouveau dossier ou ajout d'un dossier source), au lieu d'un message demandant d'en choisir un d'abord. Même chose pour « Tout télécharger »
- MakerWorld : quand la session est expirée ou refusée, le message l'indique clairement (avec le code HTTP) et invite à se reconnecter, au lieu d'un simple « aucun fichier 3D trouvé »
- Visionneuse 3D : les volumes modificateurs, négatifs et supports forcés des fichiers 3MF Bambu Studio / Orca ne sont plus affichés comme des pièces (plus de boîtes ou cylindres étirés autour du modèle)
- Comptes invités : le message « lecture seule » n'apparaît plus que lorsque vous venez de cliquer, plus à cause d'une requête automatique en arrière-plan

## v0.9.9

- Génération des miniatures plus rapide : le rendu logiciel (sans GPU) est maintenant vectorisé avec numpy, jusqu'à 12× plus rapide sur les gros modèles (330 000 faces), pour un résultat identique
- Nouveau bloc « Santé de Stellio » dans Paramètres → Diagnostic : mémoire, file des miniatures, tâches en cours, base, disque, erreurs récentes, avec alertes et copie en un clic
- Annulation étendue : file de miniatures et vérification d'intégrité peuvent maintenant être arrêtées, avec des explications dans les fenêtres concernées
- Nouveau journal des opérations (touche J, palette de commandes ou Paramètres → Diagnostic) : ajout, déplacement, renommage, suppression, conversion et découpe, avec annulation d'un renommage, d'un déplacement ou d'une suppression (depuis la corbeille)
- Trois nouveaux widgets pour le tableau de bord : Santé de Stellio, Corbeille (éléments supprimés restaurables) et Nouveautés (texte dans la langue de l'interface)
- Nouveaux « Mes likes » et « Mes créations » : retrouve les modèles que tu as likés ou publiés sur MakerWorld, Thingiverse, Creality Cloud, Snapmaker Space, Nexprint et Printables, avec miniature, créateur et lien vers le modèle. Une section par plateforme, affichée seulement si le compte est connecté et contient des modèles ; téléchargement en un clic, ou de tout ce qui manque à la bibliothèque
- Corbeille complète : les devis, factures, clients, commandes, projets, bobines et fichiers supprimés ne sont plus effacés d'emblée. Ils vont dans la corbeille (30 jours par défaut, réglable), d'où vous pouvez les restaurer ou les supprimer définitivement ; un bouton Annuler apparaît juste après chaque suppression
- Apparence : 12 nouvelles palettes de couleurs (Minuit, Océan, Forêt, Crépuscule, Rose, Braise, Nord, Papier, Menthe, Ciel, Lavande, Cerisier), éditeur pour personnaliser chaque couleur de l'interface (fonds, textes, bordures, états) et export/import d'un thème
- Image de fond personnalisable (Paramètres → Apparence) : choix d'une image, assombrissement, flou et opacité des panneaux réglables ; les fenêtres restent opaques
- Raccourcis clavier : J (journal), flèches pour parcourir la grille de la bibliothèque, Entrée pour ouvrir le fichier sélectionné
- Suite de tests automatisés ajoutée au dépôt (dossier tests/, exécutée par GitHub Actions)

## v0.9.8

- Découpe des plateaux d'un 3MF : la fenêtre affiche maintenant l'avancement (barre de progression et « plateau 3 sur 6 »), la découpe se fait en tâche de fond et reste tout-ou-rien
- Avancement ajouté aux opérations longues qui n'en avaient pas : la conversion de plusieurs fichiers (barre de progression et « 2 / 5 », sur le bouton et dans une notification), l'ajout de fichiers par glisser-déposer et l'import d'une sauvegarde (pourcentage d'envoi, puis « Traitement par le serveur… »)
- Fichiers multi-plateaux : le nombre de plateaux s'affiche maintenant sur la miniature (à côté de l'icône)
- Annulation possible de la découpe des plateaux (aucun fichier n'est conservé) et de la conversion en lot (les fichiers déjà convertis restent), avec un bouton « Annuler » pendant l'opération

## v0.9.7

- Miniatures : un fichier dont le rendu dépasse le délai n'est plus relancé en boucle (il gardait sa miniature de remplacement, mais le contrôle de couverture le remettait en file à chaque passage, pour le même échec) ; les fichiers de 20 Mo et plus sont rendus un à la fois pour ne plus saturer la mémoire d'une grosse bibliothèque
- Miniatures : le rendu sur processeur (quand OpenGL n'est pas disponible) est désormais limité à un seul à la fois, car plusieurs rendus simultanés se ralentissaient mutuellement (un gros maillage : 6 s seul, 109 s chacun à six) et dépassaient leur délai ; la correction des normales, inutile pour ce rendu, est sautée (12 s gagnées sur un gros maillage, image identique)

## v0.9.6

- Mémoire : les miniatures dont le rendu dépasse le délai ne s'empilent plus en arrière-plan (elles occupaient CPU et mémoire pendant que les suivantes démarraient, jusqu'à saturer la RAM sur de très grosses bibliothèques de fichiers lourds) : elles sont comptées, s'arrêtent d'elles-mêmes dès que possible, et la génération attend qu'elles se terminent avant de continuer

## v0.9.5

- Thème : suit désormais le mode clair/sombre du système par défaut (y compris sur l'écran de création de compte et de connexion) et change en direct si le système bascule ; le choix Sombre/Clair reste disponible dans les paramètres
- Langue : sur Windows/macOS, Stellio démarre dans la langue du système (ou celle choisie dans l'installateur) ; le sélecteur de langue disparaît de la page de connexion et reste dans les paramètres. L'installateur Windows s'adapte aussi à la langue du système (EN, FR, DE, ES, IT, PT, JA)
- Démo publique en lecture seule : STELLIO_DEMO=1 génère 12 modèles libres et ouvre l'interface en invité en un clic (guide docs/DEMO.md) ; README enrichi d'un GIF de démonstration et de captures par fonction

## v0.9.4

- Tableau de bord : la molette de la souris défile maintenant la page même quand le curseur est au-dessus d'un widget (auparavant, sur la version serveur/navigateur, il fallait passer par un autre endroit de la page pour pouvoir défiler)
- Textes manquants traduits : le champ « Adresse externe » des imprimantes et les messages d'envoi vers le slicer du PC s'affichent maintenant dans la langue choisie, sous Windows comme sur la version serveur (LXC)
- Suivi client : un lien public par commande (en file, en cours, prête à retirer) à envoyer à votre client, avec un message optionnel ; aucun prix ni détail interne n'est exposé, et le lien se révoque en un clic (bouton lien dans la file de commandes) ; si l'accès à distance n'est pas actif, la fenêtre propose de créer le lien Cloudflare en un clic au lieu d'un lien en adresse IP
- Nouveau filtre « Imprimable chez moi maintenant » dans la bibliothèque : ne garde que les fichiers qui tiennent sur le plateau d'au moins une de vos imprimantes et dont le poids passe avec vos bobines en stock ou celles de l'AMS
- Recherche par photo (bouton appareil photo de la barre de recherche) : retrouvez dans votre bibliothèque les modèles qui ressemblent à une photo, avec un modèle de vision Ollama 100 % local ; indexation en arrière-plan, une image à la fois, pausable et suspendue si la mémoire manque ; mode doux par défaut (en pause tant que vous utilisez Stellio ou que le processeur est chargé, moitié des cœurs, modèle déchargé de la mémoire à la fin), option « aller plus vite »
- Inventaire filament : la section « inventaire manuel » est masquée quand elle est désactivée dans les paramètres
- À propos : logo TigerTag et boutons de partenariat harmonisés avec le style global
- Convertisseur : nouveaux formats de sortie (STL ASCII, PLY, OFF, GLB) et sources STEP/STP/PLY/AMF réellement acceptées
- Page Réparation redessinée (résumé, outils, carte d'analyse avec progression)
- Détection des défauts non-manifold pendant la génération des miniatures et l'analyse en arrière-plan
- Fenêtre des filtres élargie sur plusieurs colonnes : tout est visible sans défiler

## v0.9.3

- Cartes imprimantes : quand l'imprimante est hors ligne, un logo remplace le carré noir de la caméra, les boutons de suivi en direct (monitoring, actualiser) sont masqués et la carte ne s'ouvre plus au clic ; modification, maintenance et suppression restent disponibles
- Configuration des imprimantes Klipper, OctoPrint et PrusaLink : nouveau champ « Adresse externe » (ex. https://imprimante.mondomaine.fr) ; Stellio utilise l'adresse locale quand elle répond et bascule automatiquement sur l'adresse externe sinon (statut, historique, caméra)
- Imprimantes Klipper : le temps restant et le total estimé en début d'impression sont maintenant réalistes (ex. 15 h pour une impression de 4 h 20) : Stellio part de l'estimation du slicer, puis se cale peu à peu sur la progression réelle
- Windows et toutes les versions : la génération des miniatures s'adapte dynamiquement à la machine sans bloquer le reste : moins de rendus en parallèle quand la mémoire se resserre, pause quand il reste moins de 10 % de RAM libre (1 Go minimum), plafond de mémoire propre à Stellio (25 % de la RAM, 1,5 à 6 Go) et libération de la mémoire inutilisée après chaque rendu
- Miniatures : nouveau bouton pause / reprise à côté de la barre de progression pour arrêter ou relancer la génération à tout moment (les rendus déjà commencés vont jusqu'au bout ; ouvrir un fichier génère toujours sa miniature)
- Suppression du bouton « Quitter l'application » de l'en-tête : on ferme Stellio avec la croix de la fenêtre

## v0.9.2

- Imprimantes Klipper / Moonraker : la progression affichée est maintenant la même que celle de Mainsail (position dans le fichier G-code) au lieu de la progression basée sur le temps (M73) ; l'écart pouvait atteindre plusieurs points (ex. 27 % dans Stellio contre 19 % dans Mainsail)
- Version serveur / LXC : un gros scan (ex. une source SMB de ~2 000 fichiers) ne peut plus saturer la machine : les cœurs réellement alloués au conteneur sont détectés (et non ceux de l'hôte Proxmox), les rendus de miniatures sont limités en conséquence et mis à 1 si la mémoire libre est presque épuisée, et Stellio tourne en priorité basse (CPU et disque)
- Version Proxmox (LXC) : le script d'installation plafonne désormais le service Stellio à 75 % de la RAM (ralentissement progressif, arrêt net à 85 %) et à 75 % du CPU du conteneur ; les miniatures se mettent aussi en pause quand la mémoire du conteneur est presque épuisée au lieu d'être tuées en boucle par le noyau (OOM)

## v0.9.1

- Script Proxmox : correction de l'erreur « storage_type : command not found » au choix du stockage du conteneur
- Première installation : la fenêtre « Quoi de neuf » n'apparaît plus par-dessus la visite guidée ; elle s'affiche après la visite (et pas du tout sur une bibliothèque vide, où l'invite d'ajout de source la remplace)
- Version serveur (Proxmox, Docker, Raspberry Pi…) : le réglage « Démarrage » (lancer Stellio au démarrage de Windows) n'est plus affiché, car il ne sert qu'à la version Windows
- Version serveur : « Envoyer au slicer » ouvre maintenant le fichier dans le slicer installé sur votre PC (OrcaSlicer, Bambu Studio, PrusaSlicer), y compris pour les fichiers d'une source réseau (SMB) ; pour les autres slicers, le fichier est téléchargé

## v0.9.0

- Projets : un clic sur l'image d'une pièce de la liste des fichiers du projet l'ouvre dans le viewer 3D
- MQTT / Home Assistant : les capteurs de bobine utilisent l'icône de Spoolman (imprimante 3D et buse) et l'ancienne icône inexistante est corrigée
- Script Proxmox : le disque du conteneur passe de 8 à 32 Go par défaut (évite le disque plein avec les miniatures et les sauvegardes)
- Bibliothèque : quand la source d'un fichier est indisponible, sa miniature reste affichée mais nettement plus sombre (dès le chargement de la liste)
- Première utilisation : après la visite guidée, si la bibliothèque est vide, une fenêtre invite à ajouter une source ou des fichiers, avec un bouton « Ajouter » qui ouvre l'ajout de source
- Sources : l'état est surveillé en deux temps, d'abord le réseau puis la source (serveur, puis partage), avec réaction immédiate aux coupures et reconnexions et dernier état connu affiché dès l'ouverture, pour que les miniatures s'assombrissent sans attendre un scan
- Viewer : si le réseau est coupé ou la source indisponible, un clic sur la miniature affiche une fenêtre avec la raison au lieu d'ouvrir le viewer en erreur, et le bouton « Ouvrir dans le viewer » est masqué dans la fenêtre de détails (clic droit)
- Bibliothèque : quand une source est inaccessible pendant le scan automatique (réseau coupé, disque débranché, connexion perdue en cours d'analyse), ses fichiers et leurs miniatures restent dans la bibliothèque au lieu d'être retirés
- Détails du fichier (clic droit) : si la source est indisponible, le fichier n'est plus analysé ; la raison est affichée à la place
- Nouveau : archive G-code dans chaque projet (suggestion GitHub). Archivez les G-code aux réglages précis, par exemple pour des pièces techniques ou des prototypes en filaments techniques : matière, buse, hauteur de couche, températures, durée et poids sont lus dans le fichier, avec des notes libres, téléchargement et suppression
- Nouveau : menu Actions d'un fichier > « Mes G-code » pour importer vos propres G-code rattachés à ce fichier (réglages lus dans le fichier, notes, téléchargement, suppression), conservés même si la source est indisponible
- Nouveau widget « G-code » sur le tableau de bord : les G-code archivés (de projets et de fichiers) avec leurs réglages ; un clic ouvre le détail dans la même présentation que le clic droit sur un fichier, avec la miniature du fichier et le G-code

## v0.8.9

- Nouveau : MQTT / Home Assistant crée aussi un appareil « Stellio » (en plus des imprimantes) avec une quarantaine de capteurs : nombre de fichiers (total, STL, 3MF, G-code, nouveaux du mois), taille de la bibliothèque, favoris, projets, sources, impressions (total, jour, 7 et 30 jours, échecs, taux de réussite, heures), imprimantes en ligne ou en cours, bobines, maintenances à faire, notifications non lues, coûts, devis en attente, factures impayées et en retard, clients, commandes, version, durée de fonctionnement et taille de la base. Les capteurs de coût, devis et commandes suivent l'interrupteur « Coûts, devis et facturation »
- Nouveau : le MQTT / Home Assistant gagne de nouveaux capteurs. Par imprimante : température de la chambre, couche actuelle et totale, heures d'impression cumulées, jours avant la prochaine maintenance, alertes « bobine presque vide » et « dérive d'impression ». Appareil Stellio : mêmes alertes en binaire, une entité par bobine Spoolman, TigerTag ou manuelle (poids restant), prochaine livraison, pièces restantes à imprimer, marge prévue et réelle, date de la dernière sauvegarde, mise à jour disponible (vérifiée toutes les 6 h) et dernière version

## v0.8.8

- Nouveau : section « Coûts, devis et facturation » dans les paramètres, qui regroupe les tarifs d'impression, les devis et le SMTP, avec un interrupteur général : désactivé, tout ce qui touche au coût, aux devis, aux factures, aux clients et aux commandes est masqué (menus d'actions, fiches, projets, historique, statistiques, tableau de bord). Les données sont conservées
- Nouveau : contrôle et choix de la bobine à l'envoi au slicer. La fenêtre d'envoi liste tout l'inventaire (Spoolman, TigerTag, manuel, AMS) avec la quantité restante et un voyant suffisant / insuffisant ; la bobine choisie est assignée au fichier, et si elle ne suffit pas l'envoi demande confirmation en indiquant ce qu'il manque ; l'envoi groupé permet aussi de choisir la bobine fichier par fichier, avec contrôle de la quantité cumulée
- Nouveau : marge réelle sur les commandes. Chaque commande issue d'un devis compare la marge prévue à la marge réelle à ce jour (heures d'impression mesurées, pièces ratées comptées en rebut, matière), avec un total dans la file de commandes
- Nouveau : file de commandes. Un devis passé en « accepté » crée automatiquement une tâche d'impression (pièce, quantité, matière) assignée à l'imprimante la moins chargée, avec date de livraison prévue, suivi des pièces imprimées et retards signalés ; option d'avancement automatique à chaque impression terminée
- Nouveau : alertes proactives. Notification (et push) quand une bobine est presque vide (seuil réglable), quand la température dérive de la consigne ou quand l'avancement d'une impression est bloqué
- Nouveau : maintenance prédictive. Chaque tâche affiche la date d'échéance estimée d'après ton rythme réel d'impression (heures par jour sur 30 jours) et une notification arrive 3 jours avant
- Nouveau : suivi des paiements. Chaque devis et facture a un statut (brouillon, envoyé, accepté, payé, en retard), une échéance, et le tableau de bord signale les factures en retard avec le montant à encaisser (notification push « Factures en retard » en option)
- Nouveau : carnet de clients. Fiches (coordonnées, SIRET, notes), historique et totaux facturé / encaissé / reste dû par client, import depuis l'historique des devis, auto-complétion et pré-remplissage des coordonnées dans les devis et factures
- Nouveau : envoi des devis et factures par e-mail (serveur SMTP configurable dans les paramètres, e-mail de test) et export comptable CSV (période et types de documents au choix, compatible Excel)
- Nouveau : factures d'acompte et avoirs. Une facture d'acompte (en % ou en montant) peut être émise d'après un devis ; la facture finale déduit les acomptes déjà facturés ; un avoir total ou partiel peut être émis sur toute facture (numérotation AV-AAAA-NNNN)
- MQTT : le bouton Tester publie maintenant les entités vers Home Assistant, préfixe de découverte configurable et message si MQTT n'est pas activé/enregistré

## v0.8.7

- Nouveau : imprimantes Bambuddy. Ajoute une imprimante Bambu Lab gérée par ton serveur Bambuddy (adresse, clé API, choix de l'imprimante dans la liste) : état, progression, températures, nom du fichier, caméra et timelapse sont disponibles dans Stellio
- Nouveau : prévision de consommation du filament. L'inventaire estime pour chaque bobine combien de jours il reste au rythme de tes impressions récentes, et le widget « À commander » te prévient avant la rupture (seuil en jours réglable dans les paramètres de stock bas)
- Nouveau : intégration MQTT / Home Assistant. Stellio publie l'état de tes imprimantes (statut, progression, temps restant, températures, fichier) sur ton broker MQTT et déclare automatiquement les entités dans Home Assistant ; événements de fin et d'échec d'impression inclus (Paramètres › MQTT / Home Assistant) (édition serveur : Raspberry Pi, Proxmox, Linux)
- Nouveau : collections intelligentes dans la bibliothèque. Des pastilles avec compteur en direct (ajoutés cette semaine, jamais imprimés, déjà réussis, à retenter, rapides, gros projets) filtrent la bibliothèque en un clic, à côté de tes filtres sauvegardés
- Amélioration : les fenêtres qui contiennent un formulaire ne se ferment plus quand on clique à côté, pour ne plus perdre une saisie en cours (la croix, Annuler et Échap fonctionnent toujours)
- Correction : dans la fenêtre de calcul du coût, le libellé « Prix électricité » n'affiche plus l'unité en double et les champs prix et puissance sont alignés à la même hauteur
- Amélioration : un clic sur un devis (tableau de bord ou historique des devis) ouvre maintenant directement son PDF dans une fenêtre d'aperçu, avec un bouton pour le télécharger
- Amélioration : les deux colonnes de la page Paramètres sont équilibrées, avec le même nombre de sections à gauche et à droite
- Nouveau : deux widgets sur le tableau de bord. « Timelapses » liste les derniers timelapses (un clic ouvre la vidéo), et « MQTT / Home Assistant » (édition serveur) affiche l'état de la connexion au broker ; un clic montre la liste des entités visibles dans Home Assistant avec leurs valeurs et leurs topics
- Devis : remise (en % ou en montant), modification d'un devis existant et création d'une facture définitive numérotée d'après un devis
- Devis : PDF verrouillé contre la modification, case « Bon pour accord » à cocher et encadré de signature du client
- Devis : copie du texte désormais interdite dans le PDF, conditions générales de vente en page 2 (texte par défaut dans les 8 langues, modifiable dans Paramètres > Devis)
- Devis : l'ouverture depuis le tableau de bord ne demande plus de code (aperçu non chiffré ; le PDF téléchargé reste verrouillé)

## v0.8.6

- Nouveau : timelapse automatique. Active-le dans la fiche d'une imprimante : Stellio prend des photos avec sa caméra pendant l'impression et crée une vidéo MP4 à la fin (liste, lecture, téléchargement et suppression depuis la page Imprimantes ; intervalle réglable, ffmpeg requis)
- Nouveau : liens de partage en lecture seule. Depuis le mode atelier, crée un lien secret vers une page sans compte qui montre l'état des imprimantes (progression, temps restant, températures, noms de fichiers en option), révocable à tout moment
- Nouveau : alertes de dérive de qualité. Le tableau de bord signale quand le taux d'échec d'une imprimante, d'un matériau ou d'un profil augmente nettement sur les 30 derniers jours
- Correction : le modèle Bambu Lab choisi à l'ajout d'une imprimante est maintenant bien enregistré (la caméra des X1/X2/P2/H2 utilisait le mode de l'A1 par erreur)

## v0.8.5

- Tableau de bord : un clic sur « Mise à jour disponible » ouvre directement la fenêtre de mise à jour (au lieu des paramètres)
- Envoi au slicer : la vérification avant impression indique maintenant si la pièce tient sur le plateau (et sur quelles autres imprimantes elle tient si elle est trop grande), ou signale que le volume d'impression n'est pas renseigné
- Imprimantes : le volume d'impression est suggéré automatiquement d'après le modèle (Bambu, Creality, Prusa, Elegoo, FlashForge…), modifiable
- Historique : nouveau bouton pour créer un rapport d'impression partageable (image PNG avec miniature, durée, filament, imprimante et coût en option) à télécharger ou copier
- Nouveau « Mode atelier » : affichage plein écran des imprimantes (progression, temps restant, températures) pensé pour tablette et téléphone, écran maintenu allumé, accessible aussi via #workshop

## v0.8.4

- Ajout d'imprimante : la vérification de compatibilité est à jour (Bambu X2D/P2S/H2, Elegoo Centauri Carbon 1 et 2 et résines Saturn/Mars, FlashForge 5M/5M Pro/AD5X, Creality K1/K2/Ender-3 V3/Hi sont reconnues comme compatibles et sélectionnent le bon type)
- Ajout d'imprimante : le libellé Bambu Lab du sélecteur de type liste toutes les familles prises en charge (X1, X2D, P1, P2S, A1, H2)
- Bibliothèque : le badge « Nouveau » des fichiers récents est maintenant traduit dans toutes les langues
- Documentation : les README (8 langues) montrent davantage de captures d'écran des fonctions clés et listent les marques et modèles d'imprimantes pris en charge
- Inventaires (Spoolman / manuel / TigerTag) : chaque section est repliable comme dans les paramètres, l'état est mémorisé

## v0.8.3

- Paramètres : nouvelle option « Performance des miniatures » (Automatique / Économe / Normal / Rapide) pour choisir combien de miniatures sont dessinées en même temps ; en automatique, une machine modeste n'en dessine qu'une à la fois et une grosse régénération est étalée
- Miniatures : l'indicateur de progression est traduit (« Miniatures : 120/800 · en attente : 680 »), indique le nombre de rendus simultanés et se relance à chaque actualisation
- Miniatures 3MF multicolores : lecture des couleurs peintes plus rapide
- Miniatures : les modèles très détaillés (flocons, pièces ajourées ou plates, jusqu'à 400 000 triangles) ne sont plus déformés en éclats ; les 3MF énormes (plusieurs dizaines de Mo de maillage) utilisent les aperçus de plateaux du slicer, instantanés et fidèles ; les miniatures concernées sont refaites automatiquement
- Correction : pendant une génération de miniatures, la bibliothèque ne disparaît plus avec « Erreur de connexion » (lecture du cache protégée, liste conservée à l'écran, nouvelle tentative automatique)
- Miniatures sur réseau (SMB) : copie 20× plus rapide par gros blocs, 2 lectures simultanées maximum pour ne pas saturer le NAS, pause automatique d'un serveur injoignable, et message d'erreur clair (au lieu de « expected str, bytes or os.PathLike object, not NoneType »)
- Miniatures 3MF : le fond blanc des aperçus de slicer est supprimé (objet recadré sur le fond sombre) et les aperçus qui montrent le plateau quadrillé sont écartés au profit du rendu 3D aux couleurs du fichier ; les miniatures concernées, y compris sur le réseau, sont refaites automatiquement
- Miniatures 3MF PrusaSlicer : l'aperçu du slicer montrant le plateau quadrillé n'est plus utilisé ; la pièce est rendue en 3D comme un STL (maillage complet, couleur du filament du fichier) ; les miniatures concernées sont refaites automatiquement
- Miniatures 3MF PrusaSlicer : un fichier dont tous les filaments ont la même couleur est rendu en pièce unie (maillage complet) au lieu d'un rendu multicolore simplifié ; 3MF multicolores : davantage de triangles conservés. Console : avertissements réseau SMB inoffensifs masqués, constantes de dialogues pywebview mises à jour
- Paramètres › Tarifs d'impression : la marge tarifaire (%) est de nouveau réglable une fois pour toutes ; elle sert de valeur par défaut au calculateur de coût et aux devis
- Historique d'impression : le prix de vente (coût + marge) s'affiche à côté du coût quand une marge est réglée ; les statistiques et rapports restent calculés sur le coût de revient
- Windows : une icône Stellio apparaît à côté de l'horloge tant que Stellio tourne (clic = ouvrir, clic droit = Ouvrir / Quitter) ; version portable : dossier du navigateur intégré vérifié avant l'ouverture et détail de l'erreur écrit dans les journaux si la fenêtre ne s'ouvre pas

🔗 [GitHub Releases](https://github.com/stellio-app/stellio/releases)

---
<sub>🌍 [🇬🇧 English](en-Changelog) · [🇩🇪 Deutsch](de-Changelog) · [🇪🇸 Español](es-Changelog) · [🇵🇹 Português](pt-Changelog) · [🇮🇹 Italiano](it-Changelog) · [🇨🇳 中文](zh-Changelog) · [🇯🇵 日本語](ja-Changelog) · [Toutes les langues](Home)</sub>
