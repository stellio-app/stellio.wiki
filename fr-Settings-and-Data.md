> 🇫🇷 [Accueil](fr-Home) · [Installation](fr-Installation) · [Premiers pas](fr-Getting-Started) · [Guide pas à pas](fr-How-To) · [Bibliothèque](fr-Library) · [Imprimantes](fr-Printers) · [Filament](fr-Filament) · [Téléchargements](fr-Downloads) · [Intelligence artificielle](fr-AI) · [Coûts et gestion](fr-Costs-and-Management) · [Accès distant et mobile](fr-Remote-Access) · [Édition serveur](fr-Server-Edition) · **Réglages et données** · [Dépannage](fr-Troubleshooting) · [Contribuer](fr-Contributing) · [Nouveautés](fr-Changelog)

# Réglages et données

## Apparence
- **Thème** : Sombre / Clair / Système. Par défaut, **clair** ; sombre seulement si le système (ou vous) le demande.
- **Thèmes de marque** : Stellio, Bambu, Prusa, Voron, Creality ; 33 palettes, couleur d'accent personnalisée, image de fond réglable.
- **Accessibilité** : contraste élevé, animations réduites, focus clavier visible, taille du texte, mode daltonien.
- **8 langues** : fr, en, de, es, it, pt, ja, zh.
- Navigation réordonnable par glisser-déposer ; **annuler le dernier réglage modifié**.

[![Les réglages](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/fr/settings.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/fr/settings.png)

## Raccourcis clavier
| Raccourci | Action |
|---|---|
| `Ctrl+K` | Palette de commandes |
| `Ctrl+F` | Recherche |
| `Ctrl+N` | Nouveau téléchargement |
| `Ctrl+,` | Réglages |
| `Ctrl+Z` | Annuler la dernière suppression |
| `Alt+1-8` | Navigation rapide |
| `Maj+clic` | Sélectionner une plage |
| `↑ ↓ ← →` + `Entrée` | Naviguer et ouvrir |
| `F` | Favoris |
| `T` | Gestionnaire d'étiquettes |
| `?` | Aide des raccourcis |
| `Échap` | Fermer / effacer la recherche |

## Où sont mes données ?
| Système | Dossier |
|---|---|
| Windows | `%APPDATA%\Stellio` |
| macOS / Linux | `~/.stellio` |
| Windows portable | `data` à côté de `Stellio.exe` |
| Personnalisé | variable `STELLIO_DATA_DIR` |

Contenu : base `stellio.db` (SQLite), réglages `app_settings.json`, journal `stellio.log`, modules téléchargés `extra_libs`. Le code reste séparé des données et n'est jamais touché par une mise à jour.

## Sauvegarde
- **Export / import complet** (.zip) des données.
- **Sauvegardes automatiques** programmables.
- **Corbeille** de 5 minutes, journal des opérations avec annulation.
- Mise à jour : jamais de perte de données.

## Journaux et diagnostic
- Le niveau de journal par défaut est **avertissement** ; le fichier `stellio.log` est recréé à chaque démarrage.
- **Mode debug** : activez-le dans les Réglages ; il s'applique au prochain démarrage.
- **Exporter le diagnostic** (Réglages → Diagnostics) : secrets masqués, imprimantes intégrées listées (type, modèle, état — sans nom, adresse ni clé).
- Bloc **Santé de Stellio** : état général de l'application.

## Suggestions et bugs
Depuis l'application : **Suggestions & bugs** dans la barre latérale. Le message devient un ticket GitHub (anonyme, via une GitHub App), avec un badge « Nouvelle réponse ».

---
<sub>🌍 [🇬🇧 English](en-Settings-and-Data) · [🇩🇪 Deutsch](de-Settings-and-Data) · [🇪🇸 Español](es-Settings-and-Data) · [🇵🇹 Português](pt-Settings-and-Data) · [🇮🇹 Italiano](it-Settings-and-Data) · [🇨🇳 中文](zh-Settings-and-Data) · [🇯🇵 日本語](ja-Settings-and-Data) · [Toutes les langues](Home)</sub>
