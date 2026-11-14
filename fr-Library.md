> 🇫🇷 [Accueil](fr-Home) · [Installation](fr-Installation) · [Premiers pas](fr-Getting-Started) · [Guide pas à pas](fr-How-To) · **Bibliothèque** · [Imprimantes](fr-Printers) · [Filament](fr-Filament) · [Téléchargements](fr-Downloads) · [Intelligence artificielle](fr-AI) · [Coûts et gestion](fr-Costs-and-Management) · [Accès distant et mobile](fr-Remote-Access) · [Édition serveur](fr-Server-Edition) · [Réglages et données](fr-Settings-and-Data) · [Dépannage](fr-Troubleshooting) · [Contribuer](fr-Contributing) · [Nouveautés](fr-Changelog)

# Bibliothèque

[![La bibliothèque](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/fr/library.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/fr/library.png)

## Sources et miniatures
- Sources multiples : dossiers locaux, fichiers, partages SMB/NFS.
- **Miniatures 3D automatiques** (PyRender, ou rendu CPU de repli) avec aperçu agrandi au survol.
- La génération se met **en pause dès que vous utilisez l'application** et reprend ensuite.
- Réglage **Performance des miniatures** : Automatique / Éco / Normal / Rapide.
- Formats : STL, 3MF (y compris multi-plateaux et PrusaSlicer), OBJ, STEP/STP, PLY, AMF (convertis en STL pour les slicers qui ne les lisent pas), et archives (ZIP, RAR, 7z, TAR) explorables directement.

## Organiser
- **Étiquettes** colorées, avec étiquetage automatique par IA ; étiquetage de plusieurs fichiers en un clic.
- **Favoris**, filtres avancés (type, taille, poids, statut d'impression), **filtres enregistrés**.
- Filtres de statut : « Envoyé au slicer », « Déjà imprimé », « Déjà réussi », « Déjà raté ».
- **Filtre « Stock de filament »** : ne garde que les fichiers imprimables avec les bobines que vous possédez.
- Tri, recherche et filtres **mémorisés** à la réouverture.
- **File « À imprimer bientôt »**, réordonnable, envoyable au slicer.
- **Renommage en masse** (rechercher/remplacer, préfixe, suffixe, numérotation) avec aperçu.
- **Annuler une suppression** (`Ctrl+Z`) grâce à une corbeille temporaire de 5 minutes ; vaut aussi pour étiquettes, projets et sources.
- **Halo vert / rouge** autour de la miniature : vert pour un fichier déjà imprimé avec succès, rouge pour une impression ratée (vues galerie et détails).
- **Déjà imprimé** (menu ⋯ d'un fichier) : notez à la main une impression faite ailleurs — choisissez l'imprimante, les réglages (profil du slicer), la bobine, puis **Réussi** ou **Raté**. Le fichier rejoint les filtres « Déjà réussi » / « Déjà raté » et sa fiche (clic droit) affiche l'imprimante, les réglages et la bobine.
- Sélection rapide : `Maj+clic` pour une plage, flèches + `Entrée`.
- **Détection de doublons** (exacts et de géométrie proche).
- **Origine du modèle** : lien source, auteur, licence, notes, date de téléchargement.
- **Glisser-déposer** de fichiers 3D depuis l'explorateur, y compris via navigateur.

[![Halo vert (réussi) et rouge (raté) sur les miniatures](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/fr/library-halo.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/fr/library-halo.png)

[![« Déjà imprimé » : imprimante, réglages, bobine](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/fr/already-printed.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/fr/already-printed.png)

## Recherche
- Recherche classique et **recherche sémantique par IA** (« je cherche un support pour… »), avec recherches récentes mémorisées.
- **Collections intelligentes**.

## Projets / assemblages
Regroupez plusieurs fichiers pour un même objet.
- 3MF **multi-plateaux** : l'ajout à un projet le découpe en un 3MF par plateau (6 plateaux = 6 fichiers), rangés dans un dossier caché.
- Action **« Découper les plateaux »** dans le menu ⋯ d'un fichier.
- Carte de projet : clic sur la miniature = visionneuse 3D ; filtre « Tous / En cours / Terminés » mémorisé ; **Coût du projet** en un bouton.

[![Les projets](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/fr/projects.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/fr/projects.png)

## Visionneuse 3D et outils
- **Visionneuse 3D** (Three.js, fonctionne hors ligne), navigation entre plateaux.
- **Placement automatique** sur le plateau (rectpack, ou silhouette réelle avec shapely).
- **Réparation de maillage** (trimesh + pymeshfix) avec comparaison avant/après.
- **Convertisseur** STL ↔ 3MF ↔ OBJ.
- **Analyse d'imprimabilité** (surplombs) et **orientations suggérées**.
- **Contrôle d'intégrité** (fichiers corrompus ou manquants).
- **Statistiques** détaillées (formats, plateformes, fiabilité des profils).

[![La visionneuse 3D](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/fr/viewer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/fr/viewer.png)

## Historique et photos
- **Historique** paginé par semaine, avec notation réussi/raté (qui nourrit l'IA), boutons **Voir le fichier** et **Réimprimer**, filtres par plateforme, résultat et dates.
- **Galerie de photos** d'impression. La photo de fin d'impression se choisit ensuite *Réussi* ou *Raté* d'un clic.
- **Mes G-codes** : G-codes liés à un fichier, téléchargement, et bouton **Ouvrir dans le slicer**.
- **Sauvegarde** de la bibliothèque : voir [Réglages et données](fr-Settings-and-Data).

---
<sub>🌍 [🇬🇧 English](en-Library) · [🇩🇪 Deutsch](de-Library) · [🇪🇸 Español](es-Library) · [🇵🇹 Português](pt-Library) · [🇮🇹 Italiano](it-Library) · [🇨🇳 中文](zh-Library) · [🇯🇵 日本語](ja-Library) · [Toutes les langues](Home)</sub>
