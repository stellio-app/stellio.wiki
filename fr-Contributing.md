> 🇫🇷 [Accueil](fr-Home) · [Installation](fr-Installation) · [Premiers pas](fr-Getting-Started) · [Guide pas à pas](fr-How-To) · [Bibliothèque](fr-Library) · [Imprimantes](fr-Printers) · [Filament](fr-Filament) · [Téléchargements](fr-Downloads) · [Intelligence artificielle](fr-AI) · [Coûts et gestion](fr-Costs-and-Management) · [Accès distant et mobile](fr-Remote-Access) · [Édition serveur](fr-Server-Edition) · [Réglages et données](fr-Settings-and-Data) · [Dépannage](fr-Troubleshooting) · **Contribuer** · [Nouveautés](fr-Changelog)

# Contribuer

Les contributions sont les bienvenues. 🎉

1. **Forkez** le dépôt.
2. Créez votre branche : `git checkout -b feature/MaFonction`.
3. Commitez : `git commit -m "Ajoute MaFonction"`.
4. Poussez : `git push origin feature/MaFonction`.
5. Ouvrez une **Pull Request**.

Règles : respecter le style existant, commenter en français ou en anglais, tester si possible sous Windows, mettre la documentation à jour. Toute nouvelle chaîne d'interface doit être ajoutée dans les **8 fichiers de langue**.

## Technologies
| Composant | Technologie |
|---|---|
| Backend | Python 3.8+, Flask, Waitress |
| Frontend | HTML5, CSS3, JavaScript pur (sans compilation) |
| Base de données | SQLite (mode WAL) |
| Bureau | pywebview (Windows, macOS) / navigateur (serveur) |
| 3D | PyRender, rendu CPU numpy, Three.js |
| Maillage | trimesh, pymeshfix, shapely, rectpack |
| IA | Ollama (local) |
| Réseau | paho-mqtt, smbclient, requests |
| Chiffrement | cryptography (AES) |

## Structure du dépôt
```
stellio/
├── main.py            Noyau Flask : base, auth, bibliothèque, imprimantes, IA, démarrage
├── modules/           Fonctions séparées de main.py (print_session, timelapse, quote_portal…)
├── interface/         index.html, script.js, style.css, management.js (JavaScript pur)
├── packaging/         launcher.py, installateur Windows (.iss), droits macOS
├── languages/         Traductions (8 langues) et changelog.json
├── tests/  tools/     Tests pytest, outils de maintenance
├── release-notes/     notes_version_X.Y.Z.txt
├── install-pi.sh      Installation Raspberry Pi / Linux
└── stellio-lxc.sh     Installation Proxmox LXC
```
Un module déclare les services de `main.py` qu'il utilise (`_REQUIRED`), ses routes (`_ROUTES`) et une fonction `init`. Contrôle avant publication : `python -m pytest tests -q`.

## Sécurité et confidentialité
- Stellio est **local-first** : rien n'est collecté ni envoyé par défaut. Seule exception, si vous l'activez : l'IA en ligne de l'édition serveur.
- Les fichiers de code et de configuration ne sont pas accessibles depuis le navigateur ; API protégée par session et CSRF ; invités en lecture seule ; secrets chiffrés.
- Chaque version est publiée avec une somme `.sha256` vérifiée par la mise à jour intégrée.

## Licence
**GNU AGPL v3** : vous pouvez copier, modifier et distribuer Stellio ; si vous le modifiez ou l'offrez comme service réseau, vous devez publier le code source sous la même licence.

## Partenariat et remerciements
Stellio est partenaire d'intégration officiel de **TigerTag** ([tigersystem.io](https://tigersystem.io)). Merci à Ollama, Flask, Three.js, trimesh, Spoolman et à la communauté des makers. ☕ Soutenir : [Ko-fi](https://ko-fi.com/E6J828RYVD).

---
<sub>🌍 [🇬🇧 English](en-Contributing) · [🇩🇪 Deutsch](de-Contributing) · [🇪🇸 Español](es-Contributing) · [🇵🇹 Português](pt-Contributing) · [🇮🇹 Italiano](it-Contributing) · [🇨🇳 中文](zh-Contributing) · [🇯🇵 日本語](ja-Contributing) · [Toutes les langues](Home)</sub>
