> 🇫🇷 [Accueil](fr-Home) · [Installation](fr-Installation) · [Premiers pas](fr-Getting-Started) · [Guide pas à pas](fr-How-To) · [Bibliothèque](fr-Library) · **Imprimantes** · [Filament](fr-Filament) · [Téléchargements](fr-Downloads) · [Intelligence artificielle](fr-AI) · [Coûts et gestion](fr-Costs-and-Management) · [Accès distant et mobile](fr-Remote-Access) · [Édition serveur](fr-Server-Edition) · [Réglages et données](fr-Settings-and-Data) · [Dépannage](fr-Troubleshooting) · [Contribuer](fr-Contributing) · [Nouveautés](fr-Changelog)

# Imprimantes

[![Les imprimantes](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/fr/printers.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/fr/printers.png)

## Marques prises en charge

| Marque | Modèles | Connexion |
|---|---|---|
| **Bambu Lab** | X1/X1C/X1E, X2D, P1P/P1S, P2S, A1/A1 mini, H2D/H2S/H2C | MQTT (LAN + cloud) : suivi, AMS, caméra, découverte SSDP |
| **Prusa** | MK4, MK3.9, MK3.5, MINI+, XL, CORE One | PrusaLink (HTTP) |
| **Creality** | Séries K1/K2, Ender-3 V3, Hi | WebSocket : suivi, CFS, découverte UDP |
| **Elegoo** | Centauri Carbon 1 & 2, séries résine Saturn/Mars | SDCP (WebSocket) |
| **FlashForge** | Adventurer 5M/5M Pro, AD5X | API propriétaire |
| **Klipper / Moonraker** | Toute machine Klipper (Voron…) | HTTP : suivi, envoi, caméra, heures exactes |
| **OctoPrint** | Toute imprimante pilotée par OctoPrint | HTTP |

Les autres modèles qui parlent le même protocole fonctionnent en général. Dites-nous sur GitHub si le vôtre marche.

## Ajouter une imprimante
- **Découverte automatique** du réseau local (SSDP, diffusion UDP, sondes ciblées) : les imprimantes détectées s'ajoutent en un clic.
- Sinon, saisie manuelle (type, modèle, adresse, clé d'accès).
- Indiquez le **volume d'impression** (X, Y, Z) : Stellio avertit avant l'envoi si la pièce est trop grande.

## Suivi
- Température, progression, caméra en temps réel ; miniature et nom du fichier en cours sur la carte.
- Compteur automatique des heures d'impression.
- **Widget flottant** de progression ; il se place à gauche de la flèche « haut de page » quand elle s'affiche.

## Envoyer au slicer / à l'imprimante
- Fenêtre d'envoi avec **aperçu rapide** (poids, temps estimé), **choix de la bobine** et calibrations rappelées.
- **Vérification avant impression** : bobine à sécher, filament abrasif (buse en acier trempé conseillée), absence de calibration, volume d'impression, matière suffisante.
- **Réimprimer comme la dernière fois** depuis l'historique.
- **Mode collaboratif léger** : prévient si un autre appareil regarde le fichier ou avant un double envoi.
- **Ouvrir dans le slicer** depuis « Mes G-codes ».
- **Slicer par imprimante** : chaque imprimante peut avoir son propre slicer par défaut (OrcaSlicer, QIDIStudio, Bambu Studio…). L'envoi l'utilise avec les profils (réglages, filament) rattachés à cette imprimante, et la liste des profils s'adapte.

[![Un slicer par imprimante](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/fr/printer-slicer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/fr/printer-slicer.png)

## Pendant l'impression
- **Prise connectée** (Shelly, Tasmota, Home Assistant) : Stellio lit les watts, enregistre la consommation réelle (kWh) et le coût.
- **Consommation réelle de filament** relevée après l'impression.
- **Photo de fin d'impression** prise quand l'impression atteint **100 %** (la pièce est encore sur le plateau), une seule photo à classer *Réussi/Raté*.
- **Surveillance IA des échecs** (Ollama avec vision, 100 % local) : alerte en cas de spaghetti ou de pièce décollée, **jamais d'arrêt automatique**.
- **Timelapse** automatique (caméra → vidéo MP4, nécessite ffmpeg).
- **Liens de partage d'état** en lecture seule.

## Maintenance
- **Maintenance prédictive** avec tâches propres à chaque marque.
- **Pièces d'usure** (buses, plaques, courroies…) avec alertes de stock, liées aux tâches de maintenance.
- **Calibrations** (débit, pressure advance, températures) par filament et imprimante.

---
<sub>🌍 [🇬🇧 English](en-Printers) · [🇩🇪 Deutsch](de-Printers) · [🇪🇸 Español](es-Printers) · [🇵🇹 Português](pt-Printers) · [🇮🇹 Italiano](it-Printers) · [🇨🇳 中文](zh-Printers) · [🇯🇵 日本語](ja-Printers) · [Toutes les langues](Home)</sub>
