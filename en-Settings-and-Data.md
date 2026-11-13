> 🇬🇧 [Home](en-Home) · [Installation](en-Installation) · [Getting started](en-Getting-Started) · [Step-by-step guide](en-How-To) · [Library](en-Library) · [Printers](en-Printers) · [Filament](en-Filament) · [Downloads](en-Downloads) · [Artificial intelligence](en-AI) · [Costs and management](en-Costs-and-Management) · [Remote and mobile access](en-Remote-Access) · [Server edition](en-Server-Edition) · **Settings and data** · [Troubleshooting](en-Troubleshooting) · [Contributing](en-Contributing) · [What's new](en-Changelog)

# Settings and data

## Appearance
- **Theme**: Dark / Light / System. **Light** by default; dark only if the system (or you) asks for it.
- **Brand themes**: Stellio, Bambu, Prusa, Voron, Creality; 33 palettes, custom accent color, adjustable background image.
- **Accessibility**: high contrast, reduced motion, visible keyboard focus, text size, color-blind mode.
- **8 languages**: fr, en, de, es, it, pt, ja, zh.
- Navigation reorderable by drag and drop; **undo the last setting you changed**.

[![Settings](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/en/settings.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/en/settings.png)

## Keyboard shortcuts
| Shortcut | Action |
|---|---|
| `Ctrl+K` | Command palette |
| `Ctrl+F` | Search |
| `Ctrl+N` | New download |
| `Ctrl+,` | Settings |
| `Ctrl+Z` | Undo the last deletion |
| `Alt+1-8` | Quick navigation |
| `Shift+Click` | Select a range |
| `↑ ↓ ← →` + `Enter` | Navigate and open |
| `F` | Favorites |
| `T` | Tag manager |
| `?` | Shortcuts help |
| `Esc` | Close / clear search |

## Where is my data?
| System | Folder |
|---|---|
| Windows | `%APPDATA%\Stellio` |
| macOS / Linux | `~/.stellio` |
| Windows portable | `data` next to `Stellio.exe` |
| Custom | `STELLIO_DATA_DIR` variable |

Contents: `stellio.db` database (SQLite), `app_settings.json` settings, `stellio.log` log, downloaded `extra_libs` modules. Code stays separate from data and is never touched by an update.

## Backup
- **Full export / import** (.zip) of your data.
- Schedulable **automatic backups**.
- 5-minute **trash**, operations journal with undo.
- Updates never lose data.

## Logs and diagnostics
- The default log level is **warning**; the `stellio.log` file is recreated at every start.
- **Debug mode**: turn it on in Settings; it applies at the next start.
- **Export diagnostics** (Settings → Diagnostics): secrets masked, built-in printers listed (type, model, status — no name, address or key).
- **Stellio health** block: overall state of the app.

## Suggestions and bugs
From the app: **Suggestions & bugs** in the sidebar. The message becomes a GitHub issue (anonymous, via a GitHub App), with a "New reply" badge.

---
<sub>🌍 [🇫🇷 Français](fr-Settings-and-Data) · [🇩🇪 Deutsch](de-Settings-and-Data) · [🇪🇸 Español](es-Settings-and-Data) · [🇵🇹 Português](pt-Settings-and-Data) · [🇮🇹 Italiano](it-Settings-and-Data) · [🇨🇳 中文](zh-Settings-and-Data) · [🇯🇵 日本語](ja-Settings-and-Data) · [All languages](Home)</sub>
