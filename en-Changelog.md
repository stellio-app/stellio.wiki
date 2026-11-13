> 🇬🇧 [Home](en-Home) · [Installation](en-Installation) · [Getting started](en-Getting-Started) · [Library](en-Library) · [Printers](en-Printers) · [Filament](en-Filament) · [Downloads](en-Downloads) · [Artificial intelligence](en-AI) · [Costs and management](en-Costs-and-Management) · [Remote and mobile access](en-Remote-Access) · [Server edition](en-Server-Edition) · [Settings and data](en-Settings-and-Data) · [Troubleshooting](en-Troubleshooting) · [Contributing](en-Contributing) · **What's new**

# What's new

What each Stellio version brings (page generated automatically from the changelog).

## v1.0.7

- Printer progress badge hidden on the Printers page and inside a printer's window
- Android app rebuilt: internal (local network) and external address with automatic switching between them, pairing by QR code, camera for photos of finished files and S.O.S Print
- The APK is built automatically by GitHub on each release when it has changed
- End-of-print photo: taken when the print reaches 100% (the part is still on the bed), on all printers, instead of a few seconds after it stops
- The print progress badge sits right next to the left of the “back to top” arrow when it is shown, on every page (no more overlap)
- “Weighing and forecast” section: TigerTag weight is only used to predict stock-outs; only spools about to run out are shown (the rest are in the inventory)
- macOS: if port 5000 is busy (“AirPlay Receiver”), Stellio now automatically picks another free port instead of showing a blank window
- End-of-print photo: a single photo (no more duplicate with AI detection) and never marked “Failed” automatically; click the Failed/Successful badge in the gallery to choose the result
- Added printers (type, model, status — never name, address or key) are now always included in the log export and in GitHub issues sent from Stellio
- “My G-codes”: new button to send a G-code straight to the default slicer (in the list and in the G-code details)
- Linux AppImage: built on an older base (Ubuntu 22.04, older glibc) to run on more machines, and shipped with a .zsync file / embedded update information (version tracking, delta updates)
- AppImage: simplified file name without “linux” (Stellio-vX.Y.Z-x86_64.AppImage)
- Theme: now follows the system and starts light by default (dark only if the system or the user asks for it)
- Server / Proxmox LXC: safeguards added (also applied to existing containers through update-stellio): automatic check every minute (restarts Stellio if it stops responding, restarts the network if the IP address is lost, frees logs when the disk is almost full), service that never gives up restarting, CPU/RAM caps, logs limited to 100 MB

## v1.0.6

- New “Management” screen for the financial side (customer quotes, accounting, parts stock), shown only when the cost, quote and invoicing features are enabled; the other new features below live in “To print soon”, the filament inventory and Settings (Push notifications, Slicer)
- Customer tracking link: your customer reads the quote and accepts or declines it online; acceptance creates the print job and shows your deposit details (Stellio processes no payment)
- Monthly accounting export: one ZIP file with the document CSV, invoice PDFs and a monthly totals summary
- Finished-parts stock with alert threshold and restock (print job created by hand or automatically)
- Smart dispatch: Stellio suggests the best printer for each waiting job (free, material loaded, queue) and never starts a print
- Daily or weekly summary by notification and push (finished jobs, delays, energy, spools, invoices, stock)
- Spool weighing: TigerTag remaining weight or manual weighing, daily use and estimated run-out date
- Slicer profile sharing: send to another paired Stellio instance or download the original file
- Fix: the “Download” button of a G-code linked to a file now also works in the Windows app
- Fix: the “End-of-print photo” checkbox (like AI watch and the smart plug) is saved again for Klipper, OctoPrint and PrusaLink printers
- Fix: more reliable timelapse (frame grabbed even without a snapshot URL or ffmpeg, short network drops tolerated); spool deduction reads the weight from the G-code and warns when the file weight is unknown
- “My likes / My creations”: automatic check of the connected accounts at every launch of the desktop app, and every 24 h on server editions
- Quote links: always external links (never a local address); if remote access is off, the Management screen offers to turn it on in one click

## v1.0.5

- Architecture: main.py is split into 14 modules in the modules/ folder (printing, smart plug, timelapse, MQTT, notifications, sharing, customer tracking, backup, feedback, remote instances, slicer profiles, clients, trash, TigerTag, S.O.S Print), with no change in behaviour
- Security: code and configuration files (.py, .sh, .yml, .db…) are no longer reachable from the browser
- Fix: misplaced plug icon in the printer card
- Spoolman: Stellio no longer writes consumption to Spoolman (spools were debited twice: when sending to the slicer, then again by Spoolman after the print)

## v1.0.4

- Smart plug (Shelly, Tasmota, Home Assistant): Stellio reads the watts while printing and records the real energy use (kWh) and its cost in the history; the measured power then replaces the estimate in quotes. New “Consumption” window (per printer, per period) and live watts on the printer card
- Camera: automatic photo at the end of each print, added to the file's gallery
- AI failure monitoring (vision Ollama, 100% local): alert on spaghetti or a detached part, never stopping the print automatically. Plug tokens are encrypted and never sent back to the browser

## v1.0.3

- Dashboard: the “External accounts” widget now also works for guest accounts (connected / not connected only, never any credentials)
- My likes: Creality Cloud models now show their title and image without having to run the test in Settings; a partial error (creations not found) is no longer shown when models exist

## v1.0.2

- “Choose the destination” window of “My likes” and “My creations”: same look as the Download window (folder list, Create folder button, Browse button)
- New colour-blind mode (Settings > Accessibility): red-green or blue-yellow, so success / warning / error states are easy to tell apart
- New text size (Settings > Accessibility): Normal, Large or Extra large for people with low vision
- 8 new colour palettes (red, yellow, lime, grey…) and the palette list can now be collapsed
- Background image: choose how it is displayed (fill, whole image, tile) and adjust its size and position
- 9 more palettes (black & red, black & yellow, grey & red, silver…) and a scrollable palette list
- 4 more palettes: black & purple, black & orange, grey & orange, grey & purple
- Automatic updates: a release published less than 10 minutes ago is not offered (unless you click “Check for updates”)
- Thumbnails: by default they use the theme colour; the “Manual thumbnail colour” option gives priority to the colour you pick. Darker black palettes, more vivid black & red
- “Low filament stock” and “To order” widgets: black or white filaments are now clearly visible
- The startup splash screen now uses the colours of the chosen palette
- Thumbnails paused: the wave effect on waiting frames now stops
- Thumbnail pause: generation now really stops (including for visible cards) and the waiting animations are turned off
- Dashboard: widget text no longer touches the scroll bar

## v1.0.1

- Demo and guest accounts: “Check for updates” and “About” now show the installed version (instead of “{{version}}” or “Loading…”)
- Demo: admin-only dashboard widgets (MQTT / Home Assistant, updates, instances, backups) are hidden
- “Choose the destination” window (My likes / My creations): fixed the display of the buttons and icons
- Downloads: the file now appears in the library right away, without waiting for the full scan of your sources (useful with a network share), and the progress bar shows how far its thumbnail generation has got

## v1.0.0

- “My likes” and “My creations”: the Download button now opens a window to choose the destination (existing source folder, new folder, or add a source folder) instead of a message asking you to pick one first. Same for “Download all”
- MakerWorld: when the session has expired or is refused, the message now says so clearly (with the HTTP code) and asks you to sign in again, instead of a plain “no 3D file found”
- 3D viewer: modifier volumes, negative parts and support enforcers/blockers in Bambu Studio / Orca 3MF files are no longer shown as parts (no more stretched boxes or cylinders around the model)
- Guest accounts: the “read-only” message now only appears right after you click, not because of an automatic background request

## v0.9.9

- Faster thumbnail generation: the software renderer (no GPU) is now vectorised with numpy, up to 12× faster on large models (330,000 faces), with identical results
- New “Stellio health” block in Settings → Diagnostic: memory, thumbnail queue, running jobs, database, disk, recent errors, with alerts and one-click copy
- Extended cancellation: the thumbnail queue and the integrity check can now be stopped, with explanations in the relevant windows
- New operations log (J key, command palette or Settings → Diagnostic): add, move, rename, delete, convert and split, with undo for a rename, move or deletion (from the trash)
- Three new dashboard widgets: Stellio health, Trash (restore deleted items) and What's new (text in the interface language)
- New “My likes” and “My creations”: find the models you liked or published on MakerWorld, Thingiverse, Creality Cloud, Snapmaker Space, Nexprint and Printables, with thumbnail, creator and a link to the model. One section per platform, shown only when the account is connected and has models; download in one click, or everything missing from your library
- Full trash: deleted quotes, invoices, clients, orders, projects, spools and files are no longer erased right away. They go to the trash (30 days by default, adjustable), where you can restore them or delete them permanently; an Undo button appears right after each deletion
- Appearance: 12 new color palettes (Midnight, Ocean, Forest, Dusk, Rose, Ember, Nord, Paper, Mint, Sky, Lavender, Cherry blossom), an editor to customize every interface color (backgrounds, text, borders, status) and theme export/import
- Customizable background image (Settings → Appearance): pick an image, adjustable darkening, blur and panel opacity; windows stay opaque
- Keyboard shortcuts: J (log), arrow keys to browse the library grid, Enter to open the selected file
- Automated test suite added to the repository (tests/ folder, run by GitHub Actions)

## v0.9.8

- Splitting the plates of a 3MF: the window now shows progress (progress bar and “plate 3 of 6”); the split runs in the background and is still all-or-nothing
- Progress added to long operations that had none: converting several files (progress bar and “2 / 5”, on the button and in a notification), adding files by drag and drop, and importing a backup (upload percentage, then “Processing on the server…”)
- Multi-plate files: the number of plates is now shown on the thumbnail (next to the icon)
- The plate split (no file is kept) and the batch conversion (files already converted are kept) can now be cancelled with a “Cancel” button while they run

## v0.9.7

- Thumbnails: a file whose render exceeds its time limit is no longer retried in a loop (it kept its placeholder thumbnail, but the coverage check put it back in the queue on every pass, with the same failure each time); files of 20 MB and more are rendered one at a time so a large library no longer exhausts memory
- Thumbnails: CPU rendering (when OpenGL is not available) now runs one at a time, because several simultaneous renders slowed each other down (one large mesh: 6 s alone, 109 s each when six ran together) and exceeded their time limit; normal fixing, which this renderer does not need, is skipped (12 s saved on a large mesh, identical image)

## v0.9.6

- Memory: thumbnail renders that exceed their time limit no longer pile up in the background (they kept using CPU and memory while the next ones started, which could exhaust RAM on very large libraries of heavy files): they are now counted, stop on their own as soon as possible, and generation waits for them to finish before continuing

## v0.9.5

- Theme: now follows the system light/dark mode by default (including the account creation and login screen) and switches live when the system changes; the Dark/Light choice remains available in settings
- Language: on Windows/macOS, Stellio starts in the system language (or the one chosen in the installer); the language selector is removed from the login page and stays in settings. The Windows installer also follows the system language (EN, FR, DE, ES, IT, PT, JA)
- Public read-only demo: STELLIO_DEMO=1 generates 12 free models and opens the interface as a guest in one click (guide docs/DEMO.md); README now has a demo GIF and per-feature screenshots

## v0.9.4

- Dashboard: the mouse wheel now scrolls the page even when the cursor is over a widget (previously, on the server/browser edition, you had to point elsewhere on the page to scroll)
- Missing texts translated: the printers' "External address" field and the send-to-PC-slicer messages now appear in the chosen language, on Windows and on the server edition (LXC)
- Customer tracking: one public link per order (queued, printing, ready for pickup) to send to your customer, with an optional message; no price or internal detail is exposed, and the link can be revoked in one click (link button in the orders queue); if remote access isn't on, the window offers to create the Cloudflare link in one click instead of an IP-address link
- New "Printable at home right now" library filter: keeps only files that fit the bed of at least one of your printers and whose weight fits your spools in stock or in the AMS
- Search by photo (camera button in the search bar): find the models in your library that look like a photo, using a 100% local Ollama vision model; background indexing, one image at a time, pausable and suspended when memory runs low; gentle mode by default (paused while you use Stellio or the CPU is busy, half the cores, model unloaded from memory when done), with a "go faster" option
- Filament inventory: the manual inventory section is hidden when disabled in settings
- About: TigerTag logo and partnership buttons matched to the global style
- Converter: new output formats (ASCII STL, PLY, OFF, GLB) and STEP/STP/PLY/AMF sources now really accepted
- Repair page redesigned (summary, tools, analysis card with progress)
- Non-manifold defects are now detected during thumbnail generation and background analysis
- Filters window widened into several columns: everything is visible without scrolling

## v0.9.3

- Printer cards: when a printer is offline, a logo replaces the black camera square, the live buttons (monitoring, refresh) are hidden and the card no longer opens on click; edit, maintenance and delete remain available
- Klipper, OctoPrint and PrusaLink printer settings: new "External address" field (e.g. https://printer.mydomain.com); Stellio uses the local address when it responds and switches automatically to the external one otherwise (status, history, camera)
- Klipper printers: remaining and total estimated time early in a print are now realistic (e.g. 15 h shown for a 4 h 20 print): Stellio starts from the slicer's estimate, then gradually follows the actual progress
- Windows and all editions: thumbnail generation now adapts dynamically to the machine without blocking everything else: fewer parallel renders when memory gets tight, a pause when less than 10% of RAM is free (1 GB minimum), a memory ceiling of its own for Stellio (25% of RAM, 1.5 to 6 GB) and unused memory released after each render
- Thumbnails: new pause / resume button next to the progress bar to stop or restart generation at any time (renders already started finish; opening a file still generates its thumbnail)
- Removed the "Quit application" button from the header: close Stellio with the window's close button

## v0.9.2

- Klipper / Moonraker printers: the progress shown now matches Mainsail (position in the G-code file) instead of the time-based progress (M73); the gap could reach several points (e.g. 27% in Stellio vs 19% in Mainsail)
- Server / LXC edition: a big scan (e.g. an SMB source of ~2,000 files) can no longer overload the machine: the cores actually allocated to the container are detected (not the Proxmox host's), thumbnail rendering is limited accordingly and drops to 1 when free memory is nearly exhausted, and Stellio runs at low CPU and disk priority
- Proxmox (LXC) edition: the install script now caps the Stellio service at 75% of the container's RAM (gradual throttling, hard stop at 85%) and 75% of its CPU; thumbnails also pause when the container's memory is nearly exhausted instead of being killed repeatedly by the kernel (OOM)

## v0.9.1

- Proxmox script: fixed the "storage_type: command not found" error when choosing the container storage
- First install: the "What's new" window no longer appears over the guided tour; it shows after the tour (and not at all on an empty library, where the add-source prompt replaces it)
- Server edition (Proxmox, Docker, Raspberry Pi…): the "Startup" setting (launch Stellio when Windows starts) is no longer shown, as it only applies to the Windows version
- Server edition: "Send to slicer" now opens the file in the slicer installed on your PC (OrcaSlicer, Bambu Studio, PrusaSlicer), including files from a network (SMB) source; for other slicers, the file is downloaded

## v0.9.0

- Projects: clicking a part's image in the project file list opens it in the 3D viewer
- MQTT / Home Assistant: spool sensors use the Spoolman icon (3D printer nozzle), replacing a non-existent icon
- Proxmox script: the container disk now defaults to 32 GB instead of 8 GB (avoids a full disk with thumbnails and backups)
- Library: when a file's source is unavailable, its thumbnail stays visible but is clearly darker (from the moment the list loads)
- First run: after the guided tour, if the library is empty, a window invites you to add a source or files, with an "Add" button that opens the add-source window
- Sources: availability is now checked in two steps, network first and then the source (server, then share), reacting immediately to disconnections and reconnections and showing the last known state at startup, so thumbnails darken without waiting for a scan
- Viewer: when the network is down or the source is unavailable, clicking a thumbnail shows a window with the reason instead of opening the viewer with an error, and the "Open in viewer" button is hidden in the details window (right-click)
- Library: when a source is unreachable during the automatic scan (network down, drive unplugged, connection lost mid-scan), its files and thumbnails stay in the library instead of being removed
- File details (right-click): when the source is unavailable the file is no longer analysed; the reason is shown instead
- New: G-code archive in each project (GitHub suggestion). Keep G-code with precise settings, for example for technical parts or prototypes in engineering filaments: material, nozzle, layer height, temperatures, time and weight are read from the file, with free notes, download and delete
- New: a file's Actions menu > "My G-code" to upload your own G-code attached to that file (settings read from the file, notes, download, delete), kept even when the source is unavailable
- New "G-code" dashboard widget: archived G-code (from projects and files) with their settings; a click opens the details in the same layout as right-clicking a file, with the file's thumbnail and the G-code

## v0.8.9

- New: MQTT / Home Assistant also creates a "Stellio" device (in addition to the printers) with about forty sensors: file counts (total, STL, 3MF, G-code, new this month), library size, favorites, projects, sources, prints (total, today, 7 and 30 days, failures, success rate, hours), printers online or printing, spools, maintenance due, unread notifications, costs, pending quotes, unpaid and overdue invoices, customers, orders, version, uptime and database size. Cost, quote and order sensors follow the "Costs, quotes and invoicing" switch
- New: MQTT / Home Assistant gets more sensors. Per printer: chamber temperature, current and total layer, cumulated print hours, days until next maintenance, "spool almost empty" and "print drift" alerts. Stellio device: the same alerts as binary sensors, one entity per Spoolman, TigerTag or manual spool (remaining weight), next delivery, parts left to print, expected and actual margin, last backup date, update available (checked every 6 h) and latest version

## v0.8.8

- New: "Costs, quotes and invoicing" section in settings grouping print pricing, quotes and SMTP, with a master switch: when off, everything about costs, quotes, invoices, customers and orders is hidden (action menus, file details, projects, history, statistics, dashboard). Data is kept
- New: spool check and choice when sending to the slicer. The send window lists the whole inventory (Spoolman, TigerTag, manual, AMS) with remaining quantity and an enough / not enough indicator; the chosen spool is assigned to the file, and if it isn't enough the send asks for confirmation and shows what is missing; group sends also let you pick the spool file by file, with a check on the cumulative quantity
- New: real margin on orders. Each order created from a quote compares the expected margin with the actual margin so far (measured print hours, failed parts counted as scrap, material), with a total in the order queue
- New: order queue. A quote set to "accepted" automatically creates a print task (part, quantity, material) assigned to the least busy printer, with a planned delivery date, printed-part tracking and late flags; optional automatic progress on every finished print
- New: proactive alerts. Notification (and push) when a spool is almost empty (adjustable threshold), when the temperature drifts from its target or when a print's progress is stuck
- New: predictive maintenance. Each task shows its estimated due date based on your real printing pace (hours per day over 30 days), with a notification 3 days ahead
- New: payment tracking. Every quote and invoice has a status (draft, sent, accepted, paid, overdue) and a due date; the dashboard flags overdue invoices with the amount left to collect (optional "Overdue invoices" push notification)
- New: customer book. Customer records (contact details, tax ID, notes), history and invoiced / collected / outstanding totals per customer, import from the quote history, auto-complete and automatic contact details on quotes and invoices
- New: send quotes and invoices by e-mail (SMTP server configurable in settings, test e-mail) and CSV accounting export (period and document types of your choice, Excel-friendly)
- New: deposit invoices and credit notes. A deposit invoice (percentage or amount) can be issued from a quote; the final invoice deducts deposits already invoiced; a full or partial credit note can be issued on any invoice (numbering AV-YYYY-NNNN)
- MQTT: the Test button now publishes the entities to Home Assistant, configurable discovery prefix and a hint when MQTT isn't enabled/saved

## v0.8.7

- New: Bambuddy printers. Add a Bambu Lab printer managed by your Bambuddy server (address, API key, pick the printer from the list): status, progress, temperatures, file name, camera and timelapse are available in Stellio
- New: filament consumption forecast. The inventory estimates how many days each spool will last at the pace of your recent prints, and the “To order” widget warns you before you run out (threshold in days adjustable in the low-stock settings)
- New: MQTT / Home Assistant integration. Stellio publishes your printers' state (status, progress, time left, temperatures, file) to your MQTT broker and automatically declares the entities in Home Assistant; print finished and failed events included (Settings › MQTT / Home Assistant) (server edition: Raspberry Pi, Proxmox, Linux)
- New: smart collections in the library. Chips with live counts (added this week, never printed, already succeeded, to retry, quick prints, big projects) filter the library in one click, next to your saved filters
- Improvement: windows containing a form no longer close when you click outside them, so you never lose what you were typing (the close button, Cancel and Esc still work)
- Fix: in the cost calculation window, the “Electricity price” label no longer shows the unit twice and the price and power fields are aligned at the same height
- Improvement: clicking a quote (dashboard or quote history) now opens its PDF directly in a preview window, with a button to download it
- Improvement: the two columns of the Settings page are balanced, with the same number of sections on the left and on the right
- New: two dashboard widgets. “Timelapses” lists the latest timelapses (click to open the video), and “MQTT / Home Assistant” (server edition) shows the broker connection status; clicking it lists the entities visible in Home Assistant with their values and topics
- Quotes: discount (percent or amount), editing of existing quotes and creation of a final numbered invoice from a quote
- Quotes: PDF locked against modification, tick-box "Approved" mention and customer signature box
- Quotes: text copying now disabled in the PDF, general terms and conditions on page 2 (default text in all 8 languages, editable in Settings > Quotes)
- Quotes: opening a quote from the dashboard no longer asks for a code (unencrypted preview; the downloaded PDF stays locked)

## v0.8.6

- New: automatic timelapse. Turn it on in a printer's settings: Stellio takes photos with its camera while printing and builds an MP4 video at the end (list, playback, download and delete from the Printers page; adjustable interval, ffmpeg required)
- New: read-only share links. From workshop mode, create a secret link to a no-account page showing the printers' status (progress, time left, temperatures, optional file names), revocable at any time
- New: quality drift alerts. The dashboard flags when the failure rate of a printer, material or profile rises noticeably over the last 30 days
- Fix: the Bambu Lab model chosen when adding a printer is now saved correctly (X1/X2/P2/H2 cameras were wrongly using the A1 mode)

## v0.8.5

- Dashboard: clicking “Update available” now opens the update window directly (instead of Settings)
- Send to slicer: the pre-print check now tells you if the part fits on the bed (and which other printers it fits on if it is too big), or flags that the build volume is not set
- Printers: the build volume is now suggested automatically from the model (Bambu, Creality, Prusa, Elegoo, FlashForge…) and stays editable
- History: new button to create a shareable print report (PNG image with thumbnail, duration, filament, printer and optional cost) to download or copy
- New “Workshop mode”: full-screen printer display (progress, time left, temperatures) designed for tablets and phones, keeps the screen awake, also reachable via #workshop

## v0.8.4

- Add printer: the compatibility check is up to date (Bambu X2D/P2S/H2, Elegoo Centauri Carbon 1 & 2 and Saturn/Mars resin, FlashForge 5M/5M Pro/AD5X, Creality K1/K2/Ender-3 V3/Hi are recognised as compatible and pick the right type)
- Add printer: the Bambu Lab label in the type selector now lists every supported family (X1, X2D, P1, P2S, A1, H2)
- Library: the “New” badge on recent files is now translated in every language
- Documentation: the READMEs (8 languages) show more screenshots of key features and list the supported printer brands and models
- Inventories (Spoolman / manual / TigerTag): each section can be collapsed like the Settings sections, state is remembered

## v0.8.3

- Settings: new "Thumbnail performance" option (Automatic / Eco / Normal / Fast) to choose how many thumbnails are drawn at the same time; in automatic mode a modest machine draws only one at a time and a large regeneration is spread out
- Thumbnails: the progress indicator is translated ("Thumbnails: 120/800 · pending: 680"), shows the number of simultaneous renders and restarts on every refresh
- Multicolor 3MF thumbnails: faster reading of painted colors
- Thumbnails: very detailed models (snowflakes, perforated or flat parts, up to 400,000 triangles) are no longer shredded into shards; huge 3MF files (tens of MB of mesh) use the slicer's plate previews, instant and faithful; affected thumbnails are regenerated automatically
- Fix: during thumbnail generation, the library no longer disappears with "Connection error" (protected cache reading, list kept on screen, automatic retry)
- Network (SMB) thumbnails: much faster copy using large blocks, at most 2 simultaneous reads so the NAS is not overloaded, automatic pause for an unreachable server, and a clear error message (instead of "expected str, bytes or os.PathLike object, not NoneType")
- 3MF thumbnails: the white background of slicer previews is removed (object cropped onto the dark background) and previews showing the grid bed are discarded in favor of the 3D render using the file's colors; affected thumbnails, including network ones, are regenerated automatically
- PrusaSlicer 3MF thumbnails: the slicer preview showing the grid bed is no longer used; the part is rendered in 3D like an STL (full mesh, the file's filament color); affected thumbnails are regenerated automatically
- PrusaSlicer 3MF thumbnails: a file whose filaments all share the same colour is now rendered as a single-colour part (full mesh) instead of a simplified multicolour render; multicolour 3MFs keep more triangles. Console: harmless SMB network warnings hidden, pywebview dialog constants updated
- Settings › Print pricing: the pricing margin (%) can be set once again; it is the default value for the cost calculator and quotes
- Print history: the sale price (cost + margin) is shown next to the cost when a margin is set; statistics and reports remain based on the actual cost
- Windows: a Stellio icon appears next to the clock while Stellio is running (click = open, right-click = Open / Quit); portable version: the built-in browser folder is checked before opening and the error details are written to the logs if the window cannot open

🔗 [GitHub Releases](https://github.com/stellio-app/stellio/releases)

---
<sub>🌍 [🇫🇷 Français](fr-Changelog) · [🇩🇪 Deutsch](de-Changelog) · [🇪🇸 Español](es-Changelog) · [🇵🇹 Português](pt-Changelog) · [🇮🇹 Italiano](it-Changelog) · [🇨🇳 中文](zh-Changelog) · [🇯🇵 日本語](ja-Changelog) · [All languages](Home)</sub>
