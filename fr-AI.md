> 🇫🇷 [Accueil](fr-Home) · [Installation](fr-Installation) · [Premiers pas](fr-Getting-Started) · [Guide pas à pas](fr-How-To) · [Bibliothèque](fr-Library) · [Imprimantes](fr-Printers) · [Filament](fr-Filament) · [Téléchargements](fr-Downloads) · **Intelligence artificielle** · [Coûts et gestion](fr-Costs-and-Management) · [Accès distant et mobile](fr-Remote-Access) · [Édition serveur](fr-Server-Edition) · [Réglages et données](fr-Settings-and-Data) · [Dépannage](fr-Troubleshooting) · [Contribuer](fr-Contributing) · [Nouveautés](fr-Changelog)

# Intelligence artificielle

## IA locale (Ollama)
Par défaut, l'IA tourne **100 % en local** avec [Ollama](https://ollama.com/). Elle est désactivable.

Fonctions :
- **Étiquetage automatique** et **description** des modèles ;
- **Recherche sémantique** en langage naturel ;
- **Analyse d'imprimabilité** et **orientations suggérées** ;
- **Recommandation de profil de slicer** (géométrie + historique de réussite) ;
- **Estimation du temps d'impression** avant découpe ;
- **Surveillance des échecs** (modèle de vision).

L'adresse du serveur Ollama se règle dans les Réglages (`ollama_url`) : vous pouvez viser une machine distante plus puissante (utile sur Raspberry Pi).

## IA en ligne (édition serveur, facultatif)
Au lieu d'Ollama, utilisez **Claude** (Anthropic), **ChatGPT** (OpenAI) ou **Gemini** (Google) avec **votre propre clé d'API** (Réglages → Intelligence artificielle).
- La clé est chiffrée sur le serveur et jamais renvoyée au navigateur.
- Les requêtes (noms de fichiers, étiquettes, descriptions, photos S.O.S Print) partent chez le fournisseur choisi et sont facturées sur votre clé.
- Ollama reste le choix par défaut.

## S.O.S Print
Diagnostic **adaptatif** d'un échec d'impression :
1. Vous décrivez le problème (photo possible à chaque étape) et, si vous voulez, les réglages utilisés (températures, vitesses, rétraction…).
2. Stellio pose **une question à la fois** (4 au maximum) et réduit une liste d'hypothèses en direct.
3. Il rend un **diagnostic final**.

Les conversations sont enregistrées : rouvrez-les ou marquez-les comme résolues.

> ℹ️ Les résultats « Réussi / Raté » que vous notez dans l'historique améliorent les recommandations.

---
<sub>🌍 [🇬🇧 English](en-AI) · [🇩🇪 Deutsch](de-AI) · [🇪🇸 Español](es-AI) · [🇵🇹 Português](pt-AI) · [🇮🇹 Italiano](it-AI) · [🇨🇳 中文](zh-AI) · [🇯🇵 日本語](ja-AI) · [Toutes les langues](Home)</sub>
