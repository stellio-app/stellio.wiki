> 🇬🇧 [Home](en-Home) · [Installation](en-Installation) · [Getting started](en-Getting-Started) · [Step-by-step guide](en-How-To) · [Library](en-Library) · [Printers](en-Printers) · [Filament](en-Filament) · [Downloads](en-Downloads) · [Artificial intelligence](en-AI) · [Costs and management](en-Costs-and-Management) · [Remote and mobile access](en-Remote-Access) · [Server edition](en-Server-Edition) · [Settings and data](en-Settings-and-Data) · [Troubleshooting](en-Troubleshooting) · **Contributing** · [What's new](en-Changelog)

# Contributing

Contributions are welcome. 🎉

1. **Fork** the repository.
2. Create your branch: `git checkout -b feature/MyFeature`.
3. Commit: `git commit -m "Add MyFeature"`.
4. Push: `git push origin feature/MyFeature`.
5. Open a **Pull Request**.

Rules: follow the existing style, comment in French or English, test on Windows if possible, update the documentation. Every new UI string must be added to **all 8 language files**.

## Technologies
| Component | Technology |
|---|---|
| Backend | Python 3.8+, Flask, Waitress |
| Frontend | HTML5, CSS3, vanilla JavaScript (no build step) |
| Database | SQLite (WAL mode) |
| Desktop | pywebview (Windows, macOS) / browser (server) |
| 3D | PyRender, numpy CPU rasterizer, Three.js |
| Mesh | trimesh, pymeshfix, shapely, rectpack |
| AI | Ollama (local) |
| Network | paho-mqtt, smbclient, requests |
| Encryption | cryptography (AES) |

## Repository structure
```
stellio/
├── main.py            Flask core: database, auth, library, printers, AI, startup
├── modules/           Functions split out of main.py (print_session, timelapse, quote_portal…)
├── interface/         index.html, script.js, style.css, management.js (vanilla JavaScript)
├── packaging/         launcher.py, Windows installer (.iss), macOS entitlements
├── languages/         Translations (8 languages) and changelog.json
├── tests/  tools/     pytest tests, maintenance tools
├── release-notes/     notes_version_X.Y.Z.txt
├── install-pi.sh      Raspberry Pi / Linux install
└── stellio-lxc.sh     Proxmox LXC install
```
A module declares the `main.py` services it uses (`_REQUIRED`), its routes (`_ROUTES`) and an `init` function. Check before publishing: `python -m pytest tests -q`.

## Security and privacy
- Stellio is **local-first**: nothing is collected or sent by default. The only exception, if you enable it: the server edition's online AI.
- Code and configuration files are not reachable from the browser; the API is protected by session and CSRF; guests are read-only; secrets are encrypted.
- Every release ships with a `.sha256` checksum verified by the built-in updater.

## License
**GNU AGPL v3**: you may copy, modify and distribute Stellio; if you modify it or offer it as a network service, you must publish the source code under the same license.

## Partnership and thanks
Stellio is an official integration partner of **TigerTag** ([tigersystem.io](https://tigersystem.io)). Thanks to Ollama, Flask, Three.js, trimesh, Spoolman and the maker community. ☕ Support: [Ko-fi](https://ko-fi.com/E6J828RYVD).

---
<sub>🌍 [🇫🇷 Français](fr-Contributing) · [🇩🇪 Deutsch](de-Contributing) · [🇪🇸 Español](es-Contributing) · [🇵🇹 Português](pt-Contributing) · [🇮🇹 Italiano](it-Contributing) · [🇨🇳 中文](zh-Contributing) · [🇯🇵 日本語](ja-Contributing) · [All languages](Home)</sub>
