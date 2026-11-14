> 🇬🇧 [Home](en-Home) · [Installation](en-Installation) · [Getting started](en-Getting-Started) · [Step-by-step guide](en-How-To) · **Library** · [Printers](en-Printers) · [Filament](en-Filament) · [Downloads](en-Downloads) · [Artificial intelligence](en-AI) · [Costs and management](en-Costs-and-Management) · [Remote and mobile access](en-Remote-Access) · [Server edition](en-Server-Edition) · [Settings and data](en-Settings-and-Data) · [Troubleshooting](en-Troubleshooting) · [Contributing](en-Contributing) · [What's new](en-Changelog)

# Library

[![The library](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/en/library.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/en/library.png)

## Sources and thumbnails
- Multiple sources: local folders, files, SMB/NFS shares.
- **Automatic 3D thumbnails** (PyRender, or a CPU fallback renderer) with an enlarged preview on hover.
- Generation **pauses as soon as you use the app** and resumes afterwards.
- **Thumbnail performance** setting: Automatic / Eco / Normal / Fast.
- Formats: STL, 3MF (including multi-plate and PrusaSlicer), OBJ, STEP/STP, PLY, AMF (converted to STL for slicers that cannot read them), and archives (ZIP, RAR, 7z, TAR) browsable directly.

## Organize
- Colored **tags**, with AI auto-tagging; tag several files in one click.
- **Favorites**, advanced filters (type, size, weight, print status), **saved filters**.
- Status filters: "Sent to slicer", "Already printed", "Already succeeded", "Already failed".
- **"Filament stock" filter**: keeps only files printable with the spools you own.
- Sort, search and filters are **remembered** when you reopen the app.
- **"Print soon" queue**, reorderable, sendable to the slicer.
- **Bulk rename** (find/replace, prefix, suffix, numbering) with a preview.
- **Undo deletions** (`Ctrl+Z`) thanks to a 5-minute temporary trash; also works for tags, projects and sources.
- **Green / red halo** around the thumbnail: green for a file already printed successfully, red for a failed print (gallery and details views).
- **Already printed** (⋯ menu of a file): record by hand a print made elsewhere — pick the printer, the settings (slicer profile) and the spool, then **Success** or **Failed**. The file joins the “Printed OK” / “Failed” filters and its details sheet (right-click) shows the printer, settings and spool.
- Fast selection: `Shift+click` for a range, arrows + `Enter`.
- **Duplicate detection** (exact and similar geometry).
- **Model origin**: source link, author, license, notes, download date.
- **Drag and drop** 3D files from your file explorer, also through a browser.

[![Green (success) and red (failed) halo on thumbnails](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/en/library-halo.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/en/library-halo.png)

[![“Already printed”: printer, settings, spool](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/en/already-printed.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/en/already-printed.png)

## Search
- Classic search and **AI semantic search** ("I'm looking for a support for…"), with recent searches remembered.
- **Smart collections**.

## Projects / assemblies
Group several files for a single object.
- **Multi-plate** 3MF: adding it to a project splits it into one 3MF per plate (6 plates = 6 files), stored in a hidden folder.
- **"Split plates"** action in a file's ⋯ menu.
- Project card: click the thumbnail = 3D viewer; "All / In progress / Completed" filter remembered; **Project cost** in one button.

[![Projects](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/en/projects.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/en/projects.png)

## 3D viewer and tools
- **3D viewer** (Three.js, works offline), plate navigation.
- **Automatic bed nesting** (rectpack, or real silhouette with shapely).
- **Mesh repair** (trimesh + pymeshfix) with before/after comparison.
- **Converter** STL ↔ 3MF ↔ OBJ.
- **Printability analysis** (overhangs) and **suggested orientations**.
- **Integrity check** (corrupted or missing files).
- Detailed **statistics** (formats, platforms, profile reliability).

[![The 3D viewer](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/en/viewer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/en/viewer.png)

## History and photos
- **History** paginated by week, with success/failure rating (which feeds the AI), **View file** and **Reprint** buttons, filters by platform, result and dates.
- **Print photo gallery**. The end-of-print photo is then set to *Success* or *Failed* with one click.
- **My G-codes**: G-codes linked to a file, download, and an **Open in slicer** button.
- Library **backup**: see [Settings and data](en-Settings-and-Data).

---
<sub>🌍 [🇫🇷 Français](fr-Library) · [🇩🇪 Deutsch](de-Library) · [🇪🇸 Español](es-Library) · [🇵🇹 Português](pt-Library) · [🇮🇹 Italiano](it-Library) · [🇨🇳 中文](zh-Library) · [🇯🇵 日本語](ja-Library) · [All languages](Home)</sub>
