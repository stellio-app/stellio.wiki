> 🇩🇪 [Startseite](de-Home) · [Installation](de-Installation) · [Erste Schritte](de-Getting-Started) · [Bibliothek](de-Library) · [Drucker](de-Printers) · [Filament](de-Filament) · [Downloads](de-Downloads) · [Künstliche Intelligenz](de-AI) · [Kosten und Verwaltung](de-Costs-and-Management) · [Fern- und mobiler Zugriff](de-Remote-Access) · [Server-Edition](de-Server-Edition) · [Einstellungen und Daten](de-Settings-and-Data) · [Fehlerbehebung](de-Troubleshooting) · [Mitwirken](de-Contributing) · **Neuigkeiten**

# Neuigkeiten

Was jede Stellio-Version bringt (Seite wird automatisch aus dem Changelog erzeugt).

## v1.0.7

- Fortschrittsanzeige der Drucker auf der Druckerseite und im Fenster eines Druckers ausgeblendet
- Android-App neu gebaut: interne (Heimnetz) und externe Adresse mit automatischem Wechsel, Kopplung per QR-Code, Kamera für Fotos fertiger Dateien und S.O.S Print
- Die APK wird bei jeder Release von GitHub automatisch gebaut, wenn sie sich geändert hat
- Foto am Druckende: wird aufgenommen, sobald der Druck 100 % erreicht (das Teil liegt noch auf dem Bett) – bei allen Druckern, statt erst einige Sekunden nach dem Stopp
- Das Druckfortschritts-Badge sitzt direkt links neben dem Pfeil „nach oben“, sobald dieser sichtbar ist – auf allen Seiten (keine Überlappung mehr)
- Bereich „Wiegen und Prognose“: Das TigerTag-Gewicht dient nur der Prognose; angezeigt werden nur bald leere Spulen (alle anderen stehen im Inventar)
- macOS: Ist Port 5000 belegt („AirPlay-Empfänger“), wählt Stellio automatisch einen anderen freien Port statt ein weißes Fenster anzuzeigen
- Foto am Druckende: nur noch ein Foto (kein Duplikat mehr durch die KI-Erkennung) und nie automatisch als „Fehlgeschlagen“ markiert; per Klick auf das Badge in der Galerie wählen Sie das Ergebnis
- Hinzugefügte Drucker (Typ, Modell, Status – nie Name, Adresse oder Schlüssel) sind jetzt immer im Log-Export und in aus Stellio gesendeten GitHub-Issues enthalten
- „Meine G-Codes“: neue Schaltfläche, um einen G-Code direkt im Standard-Slicer zu öffnen (in der Liste und in den Details)
- Linux-AppImage: auf einer älteren Basis gebaut (Ubuntu 22.04, ältere glibc), damit sie auf mehr Rechnern läuft, und mit .zsync-Datei bzw. eingebetteten Update-Informationen (Versionsverfolgung, Delta-Updates)
- AppImage: vereinfachter Dateiname ohne „linux“ (Stellio-vX.Y.Z-x86_64.AppImage)
- Design: folgt jetzt dem System und startet standardmäßig hell (dunkel nur, wenn System oder Nutzer es wünschen)
- Server / Proxmox-LXC: Schutzmechanismen hinzugefügt (auch für bestehende Container über update-stellio): automatische Prüfung jede Minute (startet Stellio neu, wenn es nicht mehr antwortet, startet das Netzwerk neu, wenn die IP-Adresse verloren geht, gibt Logs frei, wenn die Festplatte fast voll ist), Dienst, der nie aufgibt neu zu starten, CPU-/RAM-Limits, Logs auf 100 MB begrenzt

## v1.0.6

- Neuer Bildschirm „Verwaltung“ für den Finanzteil (Kundenangebote, Buchhaltung, Teilelager), nur sichtbar, wenn die Kosten-, Angebots- und Rechnungsfunktionen aktiviert sind; die anderen Neuerungen unten finden Sie unter „Bald drucken“, im Filament-Inventar und in den Einstellungen (Push-Benachrichtigungen, Slicer)
- Kunden-Statuslink: Ihr Kunde sieht das Angebot und nimmt es online an oder lehnt es ab; die Annahme erstellt den Druckauftrag und zeigt Ihre Anzahlungsangaben (Stellio wickelt keine Zahlung ab)
- Monatlicher Buchhaltungsexport: eine ZIP-Datei mit Beleg-CSV, Rechnungs-PDFs und Monatssummen
- Lager fertiger Teile mit Warnschwelle und Nachschub (Druckauftrag manuell oder automatisch)
- Intelligente Verteilung: Stellio schlägt für jeden wartenden Auftrag den besten Drucker vor (frei, Material geladen, Warteschlange) und startet nie einen Druck
- Tägliche oder wöchentliche Zusammenfassung per Benachrichtigung und Push (fertige Aufträge, Verzug, Energie, Spulen, Rechnungen, Bestand)
- Spulen wiegen: TigerTag-Restgewicht oder manuelle Wiegung, Tagesverbrauch und geschätztes Ende des Vorrats
- Slicer-Profile teilen: an eine andere gekoppelte Stellio-Instanz senden oder Originaldatei herunterladen
- Korrektur: Die Schaltfläche „Herunterladen“ eines mit einer Datei verknüpften G-Codes funktioniert jetzt auch in der Windows-App
- Korrektur: Das Kästchen „Foto am Druckende“ (wie KI-Überwachung und smarte Steckdose) wird bei Klipper-, OctoPrint- und PrusaLink-Druckern wieder gespeichert
- Korrektur: zuverlässigerer Zeitraffer (Bild auch ohne Snapshot-URL oder ffmpeg, kurze Netzwerkaussetzer werden toleriert); der Spulenabzug liest das Gewicht aus dem G-Code und warnt, wenn das Dateigewicht unbekannt ist
- „Meine Likes / Meine Kreationen“: automatische Prüfung der verbundenen Konten bei jedem Start der Desktop-App und alle 24 Stunden bei den Server-Editionen
- Angebotslinks: immer externe Links (nie eine lokale Adresse); ist der Fernzugriff aus, bietet der Bildschirm „Verwaltung“ an, ihn mit einem Klick zu aktivieren

## v1.0.5

- Architektur: main.py ist in 14 Module im Ordner modules/ aufgeteilt (Druck, smarte Steckdose, Zeitraffer, MQTT, Benachrichtigungen, Teilen, Kundenverfolgung, Backup, Feedback, Remote-Instanzen, Slicer-Profile, Kunden, Papierkorb, TigerTag, S.O.S Print), ohne Funktionsänderung
- Sicherheit: Code- und Konfigurationsdateien (.py, .sh, .yml, .db …) sind vom Browser aus nicht mehr erreichbar
- Korrektur: falsch platziertes Steckdosen-Symbol in der Druckerkarte
- Spoolman: Stellio schreibt den Verbrauch nicht mehr in Spoolman (Spulen wurden doppelt abgebucht: beim Senden an den Slicer und nach dem Druck durch Spoolman)

## v1.0.4

- Smarte Steckdose (Shelly, Tasmota, Home Assistant): Stellio liest während des Drucks die Watt und speichert den tatsächlichen Verbrauch (kWh) samt Kosten im Verlauf; die gemessene Leistung ersetzt anschließend die Schätzung in Angeboten. Neues Fenster „Verbrauch“ (pro Drucker, pro Zeitraum) und Live-Watt auf der Druckerkarte
- Kamera: automatisches Foto am Ende jedes Drucks, das der Galerie der Datei hinzugefügt wird
- KI-Fehlerüberwachung (Ollama mit Bildmodell, 100 % lokal): Warnung bei Spaghetti oder abgelöstem Teil, der Druck wird nie automatisch gestoppt. Steckdosen-Tokens werden verschlüsselt und nie an den Browser zurückgegeben

## v1.0.3

- Dashboard: Das Widget „Externe Konten“ funktioniert jetzt auch für Gastkonten (nur verbunden / nicht verbunden, nie Zugangsdaten)
- Meine Likes: Creality-Cloud-Modelle zeigen jetzt Titel und Bild, ohne Test in den Einstellungen; ein Teilfehler (Kreationen nicht gefunden) wird nicht mehr angezeigt, wenn Modelle vorhanden sind

## v1.0.2

- Fenster „Ziel wählen“ bei „Meine Likes“ und „Meine Kreationen“: gleiche Darstellung wie das Download-Fenster (Ordnerliste, Schaltfläche „Ordner erstellen“, Schaltfläche „Durchsuchen“)
- Neuer Farbenblind-Modus (Einstellungen > Barrierefreiheit): Rot-Grün oder Blau-Gelb, damit Erfolg / Warnung / Fehler leicht zu unterscheiden sind
- Neue Textgröße (Einstellungen > Barrierefreiheit): Normal, Groß oder Sehr groß für sehbehinderte Menschen
- 8 neue Farbpaletten (Rot, Gelb, Limette, Grau…); die Palettenliste lässt sich jetzt ein- und ausklappen
- Hintergrundbild: Darstellung (füllen, ganzes Bild, kacheln) wählbar, Größe und Position einstellbar
- 9 weitere Paletten (Schwarz & Rot, Schwarz & Gelb, Grau & Rot, Silber…) und scrollbare Palettenliste
- 4 weitere Paletten: Schwarz & Violett, Schwarz & Orange, Grau & Orange, Grau & Violett
- Automatische Updates: Eine vor weniger als 10 Minuten veröffentlichte Version wird nicht angeboten (außer bei „Nach Updates suchen“)
- Vorschaubilder: standardmäßig in Themenfarbe; die Option „Vorschaubildfarbe manuell“ gibt der gewählten Farbe Vorrang. Dunklere schwarze Paletten, kräftigeres Schwarz & Rot
- Widgets „Filamentbestand niedrig“ und „Zu bestellen“: schwarze oder weiße Filamente sind jetzt gut erkennbar
- Der Startbildschirm übernimmt die Farben der gewählten Palette
- Vorschaubilder pausiert: Der Wellen-Effekt auf wartenden Rahmen stoppt jetzt
- Vorschaubilder pausieren: Die Erzeugung stoppt jetzt wirklich (auch für sichtbare Karten), Warteanimationen werden angehalten
- Dashboard: Der Text in den Widgets berührt die Bildlaufleiste nicht mehr

## v1.0.1

- Demo und Gastkonten: „Nach Updates suchen“ und „Info“ zeigen jetzt die installierte Version (statt „{{version}}“ oder „Wird geladen…“)
- Demo: Administrations-Widgets des Dashboards (MQTT / Home Assistant, Updates, Instanzen, Sicherungen) werden ausgeblendet
- Fenster „Ziel wählen“ (Meine Likes / Meine Kreationen): Darstellung der Schaltflächen und Symbole korrigiert
- Downloads: Die Datei erscheint sofort in der Bibliothek, ohne den vollständigen Scan der Quellen abzuwarten (nützlich bei Netzwerkfreigaben), und die Fortschrittsanzeige zeigt den Stand der Vorschaubild-Erstellung

## v1.0.0

- „Meine Likes“ und „Meine Kreationen“: Die Schaltfläche Herunterladen öffnet jetzt ein Fenster zur Wahl des Ziels (vorhandener Quellordner, neuer Ordner oder Quellordner hinzufügen) statt einer Meldung, zuerst einen auszuwählen. Gilt auch für „Alle herunterladen“
- MakerWorld: Ist die Sitzung abgelaufen oder wird sie abgelehnt, sagt die Meldung das jetzt deutlich (mit HTTP-Code) und bittet um erneute Anmeldung, statt nur „keine 3D-Datei gefunden“
- 3D-Ansicht: Modifikator-Volumen, negative Teile und erzwungene/blockierte Stützen in 3MF-Dateien aus Bambu Studio / Orca werden nicht mehr als Bauteile angezeigt (keine gestreckten Quader oder Zylinder mehr um das Modell)
- Gastkonten: Die Meldung „schreibgeschützt“ erscheint nur noch direkt nach einem Klick, nicht mehr wegen einer automatischen Hintergrundanfrage

## v0.9.9

- Schnellere Vorschaubilder: Der Software-Renderer (ohne GPU) ist jetzt mit numpy vektorisiert, bei großen Modellen (330.000 Flächen) bis zu 12× schneller, mit identischem Ergebnis
- Neuer Block „Stellio-Zustand“ unter Einstellungen → Diagnose: Speicher, Vorschaubild-Warteschlange, laufende Aufgaben, Datenbank, Speicherplatz, aktuelle Fehler, mit Warnungen und Ein-Klick-Kopie
- Erweiterter Abbruch: Vorschaubild-Warteschlange und Integritätsprüfung lassen sich jetzt stoppen, mit Erklärungen in den jeweiligen Fenstern
- Neues Vorgangsprotokoll (Taste J, Befehlspalette oder Einstellungen → Diagnose): Hinzufügen, Verschieben, Umbenennen, Löschen, Konvertieren und Aufteilen, mit Rückgängig für Umbenennen, Verschieben oder Löschen (über den Papierkorb)
- Drei neue Dashboard-Widgets: Stellio-Zustand, Papierkorb (gelöschte Elemente wiederherstellen) und Neuigkeiten (Text in der Sprache der Oberfläche)
- Neu: „Meine Likes“ und „Meine Kreationen“: Finde die Modelle, die du auf MakerWorld und Thingiverse geliked oder veröffentlicht hast, mit Vorschaubild, Ersteller und Link zum Modell. Ein Abschnitt pro Plattform, nur sichtbar, wenn das Konto verbunden ist und Modelle enthält; Download per Klick oder alles, was in der Bibliothek fehlt
- Vollständiger Papierkorb: Gelöschte Angebote, Rechnungen, Kunden, Aufträge, Projekte, Spulen und Dateien werden nicht mehr sofort gelöscht. Sie landen im Papierkorb (standardmäßig 30 Tage, einstellbar) und können dort wiederhergestellt oder endgültig gelöscht werden; nach jedem Löschen erscheint eine Rückgängig-Schaltfläche
- Darstellung: 12 neue Farbpaletten (Mitternacht, Ozean, Wald, Dämmerung, Rose, Glut, Nord, Papier, Minze, Himmel, Lavendel, Kirschblüte), ein Editor für jede Oberflächenfarbe (Hintergründe, Text, Rahmen, Status) und Export/Import von Designs
- Anpassbares Hintergrundbild (Einstellungen → Darstellung): Bild auswählen, Abdunkelung, Unschärfe und Deckkraft der Panels einstellbar; Fenster bleiben undurchsichtig
- Tastenkürzel: J (Protokoll), Pfeiltasten zum Navigieren im Bibliotheksraster, Eingabe zum Öffnen der ausgewählten Datei
- Automatisierte Testsuite im Repository (Ordner tests/, von GitHub Actions ausgeführt)

## v0.9.8

- Aufteilen der Platten einer 3MF-Datei: Das Fenster zeigt jetzt den Fortschritt (Fortschrittsbalken und „Platte 3 von 6“); die Aufteilung läuft im Hintergrund und bleibt alles-oder-nichts
- Fortschrittsanzeige für lange Vorgänge, die bisher keine hatten: Konvertierung mehrerer Dateien (Fortschrittsbalken und „2 / 5“ auf der Schaltfläche und in einer Benachrichtigung), Hinzufügen von Dateien per Drag & Drop und Import einer Sicherung (Upload-Prozentsatz, dann „Verarbeitung auf dem Server …“)
- Mehrplatten-Dateien: Die Anzahl der Platten wird jetzt auf der Vorschau angezeigt (neben dem Symbol)
- Das Aufteilen der Platten (keine Datei bleibt erhalten) und die Stapelkonvertierung (bereits konvertierte Dateien bleiben) lassen sich jetzt mit einer Schaltfläche „Abbrechen“ stoppen

## v0.9.7

- Vorschaubilder: Eine Datei, deren Rendering das Zeitlimit überschreitet, wird nicht mehr in einer Schleife neu gestartet (sie behielt ihr Ersatzbild, aber die Abdeckungsprüfung stellte sie bei jedem Durchlauf wieder in die Warteschlange, mit demselben Fehlschlag); Dateien ab 20 MB werden nacheinander gerendert, damit eine große Bibliothek den Speicher nicht mehr erschöpft
- Vorschaubilder: Das CPU-Rendering (wenn OpenGL nicht verfügbar ist) läuft jetzt nur noch einzeln, weil mehrere gleichzeitige Renderings sich gegenseitig ausbremsten (ein großes Mesh: 6 s allein, 109 s je Rendering bei sechs parallel) und ihr Zeitlimit überschritten; die Normalenkorrektur, die dieses Rendering nicht braucht, entfällt (12 s gespart bei einem großen Mesh, identisches Bild)

## v0.9.6

- Speicher: Vorschaubilder, deren Rendering das Zeitlimit überschreitet, stapeln sich nicht mehr im Hintergrund (sie belegten CPU und Speicher, während die nächsten starteten, und konnten bei sehr großen Bibliotheken mit schweren Dateien den Arbeitsspeicher erschöpfen): Sie werden gezählt, beenden sich so früh wie möglich selbst, und die Erzeugung wartet auf ihr Ende, bevor sie fortfährt

## v0.9.5

- Design: folgt standardmäßig dem hellen/dunklen Systemmodus (auch auf dem Konto- und Anmeldebildschirm) und wechselt live mit dem System; die Auswahl Dunkel/Hell bleibt in den Einstellungen verfügbar
- Sprache: Unter Windows/macOS startet Stellio in der Systemsprache (oder der im Installer gewählten); die Sprachauswahl verschwindet von der Anmeldeseite und bleibt in den Einstellungen. Der Windows-Installer folgt ebenfalls der Systemsprache (EN, FR, DE, ES, IT, PT, JA)
- Öffentliche Nur-Lese-Demo: STELLIO_DEMO=1 erzeugt 12 freie Modelle und öffnet die Oberfläche mit einem Klick als Gast (Anleitung docs/DEMO.md); README mit Demo-GIF und Screenshots je Funktion

## v0.9.4

- Dashboard: Das Mausrad scrollt die Seite jetzt auch dann, wenn sich der Mauszeiger über einem Widget befindet (zuvor musste man in der Server-/Browser-Edition an eine andere Stelle der Seite zeigen, um scrollen zu können)
- Fehlende Texte übersetzt: Das Feld „Externe Adresse“ der Drucker und die Meldungen zum Senden an den PC-Slicer erscheinen jetzt in der gewählten Sprache, unter Windows wie in der Server-Edition (LXC)
- Kunden-Tracking: ein öffentlicher Link pro Auftrag (in der Warteschlange, im Druck, abholbereit) zum Weitergeben an Ihren Kunden, mit optionaler Nachricht; keine Preise oder internen Details sichtbar, der Link lässt sich mit einem Klick widerrufen (Link-Schaltfläche in der Auftragsliste); ist der Fernzugriff nicht aktiv, bietet das Fenster an, den Cloudflare-Link mit einem Klick zu erstellen statt eines IP-Links
- Neuer Bibliotheksfilter „Jetzt bei mir druckbar“: zeigt nur Dateien, die auf das Druckbett mindestens eines Ihrer Drucker passen und deren Gewicht zu Ihren Spulen im Lager oder im AMS passt
- Suche per Foto (Kamera-Schaltfläche in der Suchleiste): findet in Ihrer Bibliothek Modelle, die einem Foto ähneln, mit einem 100 % lokalen Ollama-Bildmodell; Indexierung im Hintergrund, ein Bild nach dem anderen, pausierbar und bei knappem Speicher ausgesetzt; standardmäßig schonender Modus (pausiert, solange Sie Stellio nutzen oder die CPU ausgelastet ist, halbe Kernzahl, Modell wird danach aus dem Speicher entladen), mit Option „Schneller“
- Filamentinventar: Der manuelle Bestand wird ausgeblendet, wenn er in den Einstellungen deaktiviert ist
- Über: TigerTag-Logo und Partnerschaftsschaltflächen an den globalen Stil angepasst
- Konverter: neue Ausgabeformate (ASCII-STL, PLY, OFF, GLB); STEP/STP/PLY/AMF als Quelle werden jetzt akzeptiert
- Reparaturseite neu gestaltet (Übersicht, Werkzeuge, Analysekarte mit Fortschritt)
- Non-Manifold-Fehler werden bei der Vorschaubild-Erstellung und der Hintergrundanalyse erkannt
- Filterfenster breiter in mehreren Spalten: alles sichtbar ohne Scrollen

## v0.9.3

- Druckerkarten: Ist ein Drucker offline, ersetzt ein Logo das schwarze Kamerafeld, die Live-Schaltflächen (Überwachung, Aktualisieren) werden ausgeblendet und die Karte öffnet sich nicht mehr per Klick; Bearbeiten, Wartung und Löschen bleiben verfügbar
- Einstellungen für Klipper-, OctoPrint- und PrusaLink-Drucker: neues Feld „Externe Adresse“ (z. B. https://drucker.meinedomain.de); Stellio nutzt die lokale Adresse, wenn sie antwortet, und wechselt sonst automatisch zur externen (Status, Verlauf, Kamera)
- Klipper-Drucker: Restzeit und geschätzte Gesamtzeit zu Beginn eines Drucks sind jetzt realistisch (z. B. 15 h statt 4 h 20): Stellio geht von der Slicer-Schätzung aus und passt sich dann schrittweise dem tatsächlichen Fortschritt an
- Windows und alle Editionen: Die Vorschaubild-Erzeugung passt sich dynamisch an den Rechner an, ohne den Rest zu blockieren: weniger parallele Renderings bei knappem Speicher, Pause bei weniger als 10 % freiem RAM (mindestens 1 GB), ein eigenes Speicherlimit für Stellio (25 % des RAM, 1,5 bis 6 GB) und Freigabe ungenutzten Speichers nach jedem Rendering
- Vorschaubilder: neue Pause-/Fortsetzen-Schaltfläche neben dem Fortschrittsbalken, um die Erzeugung jederzeit zu stoppen oder fortzusetzen (bereits begonnene Renderings werden beendet; beim Öffnen einer Datei wird deren Vorschaubild weiterhin erzeugt)
- Die Schaltfläche „Anwendung beenden“ wurde aus der Kopfzeile entfernt: Stellio wird über das Schließen-Kreuz des Fensters beendet

## v0.9.2

- Klipper-/Moonraker-Drucker: Der angezeigte Fortschritt entspricht jetzt Mainsail (Position in der G-Code-Datei) statt dem zeitbasierten Fortschritt (M73); die Abweichung konnte mehrere Punkte betragen (z. B. 27 % in Stellio vs. 19 % in Mainsail)
- Server-/LXC-Edition: Ein großer Scan (z. B. eine SMB-Quelle mit ~2.000 Dateien) kann die Maschine nicht mehr überlasten: Es werden die dem Container tatsächlich zugewiesenen Kerne erkannt (nicht die des Proxmox-Hosts), das Rendern von Vorschaubildern wird entsprechend begrenzt und bei fast erschöpftem Arbeitsspeicher auf 1 reduziert, und Stellio läuft mit niedriger CPU- und Festplattenpriorität
- Proxmox-Edition (LXC): Das Installationsskript begrenzt den Stellio-Dienst jetzt auf 75 % des Arbeitsspeichers (schrittweise Drosselung, harter Stopp bei 85 %) und 75 % der CPU des Containers; Vorschaubilder pausieren außerdem, wenn der Container-Speicher fast erschöpft ist, statt wiederholt vom Kernel beendet zu werden (OOM)

## v0.9.1

- Proxmox-Skript: Der Fehler „storage_type: command not found“ bei der Speicherauswahl für den Container wurde behoben
- Erstinstallation: Das Fenster „Neuigkeiten“ erscheint nicht mehr über der geführten Tour; es wird nach der Tour angezeigt (bei leerer Bibliothek gar nicht, dort ersetzt es die Aufforderung zum Hinzufügen einer Quelle)
- Server-Edition (Proxmox, Docker, Raspberry Pi …): Die Einstellung „Start“ (Stellio beim Windows-Start starten) wird nicht mehr angezeigt, da sie nur für die Windows-Version gilt
- Server-Edition: „An Slicer senden“ öffnet die Datei jetzt im auf Ihrem PC installierten Slicer (OrcaSlicer, Bambu Studio, PrusaSlicer), auch bei Dateien aus einer Netzwerkquelle (SMB); bei anderen Slicern wird die Datei heruntergeladen

## v0.9.0

- Projekte: Ein Klick auf das Bild eines Teils in der Dateiliste des Projekts öffnet es im 3D-Viewer
- MQTT / Home Assistant: Spulen-Sensoren verwenden das Spoolman-Symbol (3D-Drucker-Düse); ein nicht vorhandenes Symbol wurde ersetzt
- Proxmox-Skript: Die Container-Festplatte beträgt jetzt standardmäßig 32 statt 8 GB (verhindert eine volle Festplatte durch Vorschaubilder und Sicherungen)
- Bibliothek: Ist die Quelle einer Datei nicht verfügbar, bleibt ihr Vorschaubild sichtbar, ist aber deutlich dunkler (schon beim Laden der Liste)
- Erster Start: Ist die Bibliothek nach der Tour leer, fordert ein Fenster zum Hinzufügen einer Quelle oder von Dateien auf; die Schaltfläche „Hinzufügen“ öffnet das Fenster zum Hinzufügen einer Quelle
- Quellen: Die Verfügbarkeit wird jetzt in zwei Schritten geprüft, zuerst das Netzwerk, dann die Quelle (Server, dann Freigabe); auf Trennungen und Wiederverbindungen wird sofort reagiert und der zuletzt bekannte Zustand beim Start angezeigt, damit Vorschaubilder ohne Scan abdunkeln
- Viewer: Bei fehlendem Netzwerk oder nicht verfügbarer Quelle zeigt ein Klick auf das Vorschaubild ein Fenster mit dem Grund statt den Viewer mit Fehler zu öffnen; die Schaltfläche „Im Viewer öffnen“ wird im Detailfenster (Rechtsklick) ausgeblendet
- Bibliothek: Ist eine Quelle beim automatischen Scan nicht erreichbar (Netzwerk getrennt, Laufwerk abgezogen, Verbindung während des Scans verloren), bleiben ihre Dateien und Vorschaubilder in der Bibliothek, statt entfernt zu werden
- Dateidetails (Rechtsklick): Ist die Quelle nicht verfügbar, wird die Datei nicht mehr analysiert; stattdessen wird der Grund angezeigt
- Neu: G-Code-Archiv in jedem Projekt (GitHub-Vorschlag). Bewahren Sie G-Code mit präzisen Einstellungen auf, z. B. für technische Teile oder Prototypen aus technischen Filamenten: Material, Düse, Schichthöhe, Temperaturen, Zeit und Gewicht werden aus der Datei gelesen, dazu freie Notizen, Download und Löschen
- Neu: Aktionsmenü einer Datei > „Meine G-Codes“, um eigene G-Codes für diese Datei hochzuladen (Einstellungen aus der Datei gelesen, Notizen, Download, Löschen); sie bleiben auch bei nicht verfügbarer Quelle erhalten
- Neues Dashboard-Widget „G-Code“: archivierte G-Codes (aus Projekten und Dateien) mit ihren Einstellungen; ein Klick öffnet die Details im gleichen Layout wie der Rechtsklick auf eine Datei, mit Vorschaubild der Datei und dem G-Code

## v0.8.9

- Neu: MQTT / Home Assistant erstellt zusätzlich zu den Druckern ein Gerät „Stellio“ mit rund vierzig Sensoren: Dateianzahl (gesamt, STL, 3MF, G-Code, neu im Monat), Bibliotheksgröße, Favoriten, Projekte, Quellen, Drucke (gesamt, heute, 7 und 30 Tage, Fehlschläge, Erfolgsquote, Stunden), Drucker online oder im Druck, Spulen, fällige Wartungen, ungelesene Benachrichtigungen, Kosten, offene Angebote, unbezahlte und überfällige Rechnungen, Kunden, Aufträge, Version, Laufzeit und Datenbankgröße. Kosten-, Angebots- und Auftragssensoren folgen dem Schalter „Kosten, Angebote und Rechnungen“
- Neu: MQTT / Home Assistant erhält weitere Sensoren. Pro Drucker: Kammertemperatur, aktuelle und gesamte Schicht, kumulierte Druckstunden, Tage bis zur nächsten Wartung, Warnungen „Spule fast leer“ und „Druckabweichung“. Gerät Stellio: dieselben Warnungen als Binärsensoren, eine Entität pro Spoolman-, TigerTag- oder manueller Spule (Restgewicht), nächste Lieferung, noch zu druckende Teile, geplante und tatsächliche Marge, Datum der letzten Sicherung, verfügbares Update (alle 6 h geprüft) und neueste Version

## v0.8.8

- Neu: Bereich „Kosten, Angebote und Rechnungen“ in den Einstellungen, der Druckpreise, Angebote und SMTP bündelt, mit Hauptschalter: Deaktiviert werden alle Kosten-, Angebots-, Rechnungs-, Kunden- und Auftragsfunktionen ausgeblendet (Aktionsmenüs, Dateidetails, Projekte, Verlauf, Statistiken, Dashboard). Die Daten bleiben erhalten
- Neu: Spulenprüfung und -auswahl beim Senden an den Slicer. Das Sendefenster listet das gesamte Inventar (Spoolman, TigerTag, manuell, AMS) mit Restmenge und Anzeige „reicht / reicht nicht“; die gewählte Spule wird der Datei zugewiesen, und reicht sie nicht, fragt der Versand mit Angabe der fehlenden Menge nach; auch beim Sammelversand lässt sich die Spule pro Datei wählen, mit Prüfung der Gesamtmenge
- Neu: tatsächliche Marge bei Aufträgen. Jeder aus einem Angebot erzeugte Auftrag vergleicht die geplante mit der bisher tatsächlichen Marge (gemessene Druckstunden, misslungene Teile als Ausschuss, Material), mit Summe in der Warteschlange
- Neu: Auftragswarteschlange. Ein auf „angenommen“ gesetztes Angebot erstellt automatisch eine Druckaufgabe (Teil, Menge, Material) für den am wenigsten ausgelasteten Drucker, mit geplantem Liefertermin, Zählung gedruckter Teile und Verspätungshinweisen; optional automatischer Fortschritt bei jedem fertigen Druck
- Neu: proaktive Warnungen. Benachrichtigung (und Push), wenn eine Spule fast leer ist (einstellbare Schwelle), die Temperatur von der Solltemperatur abweicht oder der Druckfortschritt stockt
- Neu: vorausschauende Wartung. Jede Aufgabe zeigt das geschätzte Fälligkeitsdatum anhand deines tatsächlichen Druckpensums (Stunden pro Tag über 30 Tage); 3 Tage vorher kommt eine Benachrichtigung
- Neu: Zahlungsverfolgung. Jedes Angebot und jede Rechnung hat einen Status (Entwurf, gesendet, angenommen, bezahlt, überfällig) und ein Fälligkeitsdatum; das Dashboard zeigt überfällige Rechnungen mit dem offenen Betrag (optionale Push-Benachrichtigung „Überfällige Rechnungen“)
- Neu: Kundenverzeichnis. Kundenkarten (Kontakt, Steuernummer, Notizen), Verlauf sowie Summen berechnet / eingegangen / offen pro Kunde, Import aus dem Angebotsverlauf, Autovervollständigung und automatische Kontaktdaten in Angeboten und Rechnungen
- Neu: Versand von Angeboten und Rechnungen per E-Mail (SMTP-Server in den Einstellungen, Test-E-Mail) und CSV-Buchhaltungsexport (Zeitraum und Dokumenttypen wählbar, Excel-kompatibel)
- Neu: Anzahlungsrechnungen und Gutschriften. Aus einem Angebot kann eine Anzahlungsrechnung (in % oder Betrag) erstellt werden; die Schlussrechnung zieht bereits berechnete Anzahlungen ab; auf jede Rechnung kann eine volle oder teilweise Gutschrift ausgestellt werden (Nummerierung GS-JJJJ-NNNN)
- MQTT: Der Test-Button veröffentlicht jetzt die Entitäten an Home Assistant, konfigurierbares Discovery-Präfix und Hinweis, wenn MQTT nicht aktiviert/gespeichert ist

## v0.8.7

- Neu: Bambuddy-Drucker. Füge einen von deinem Bambuddy-Server verwalteten Bambu-Lab-Drucker hinzu (Adresse, API-Schlüssel, Drucker aus der Liste wählen): Status, Fortschritt, Temperaturen, Dateiname, Kamera und Zeitraffer stehen in Stellio zur Verfügung
- Neu: Prognose des Filamentverbrauchs. Das Inventar schätzt für jede Spule, wie viele Tage sie im Tempo deiner letzten Drucke reicht, und das Widget „Nachbestellen“ warnt vor dem Ende (Schwelle in Tagen in den Einstellungen für niedrigen Bestand einstellbar)
- Neu: MQTT-/Home-Assistant-Integration. Stellio veröffentlicht den Status deiner Drucker (Status, Fortschritt, Restzeit, Temperaturen, Datei) auf deinem MQTT-Broker und legt die Entitäten in Home Assistant automatisch an; inklusive Ereignissen für beendete und fehlgeschlagene Drucke (Einstellungen › MQTT / Home Assistant) (Server-Edition: Raspberry Pi, Proxmox, Linux)
- Neu: intelligente Sammlungen in der Bibliothek. Chips mit Live-Zähler (diese Woche hinzugefügt, nie gedruckt, bereits erfolgreich, nochmal versuchen, schnelle Drucke, große Projekte) filtern die Bibliothek mit einem Klick, neben deinen gespeicherten Filtern
- Verbesserung: Fenster mit Formular schließen sich nicht mehr beim Klick daneben, damit keine Eingabe verloren geht (Schließen-Kreuz, Abbrechen und Esc funktionieren weiterhin)
- Fix: Im Kostenberechnungsfenster zeigt die Beschriftung „Strompreis“ die Einheit nicht mehr doppelt an, und die Felder Preis und Leistung stehen auf gleicher Höhe
- Verbesserung: Ein Klick auf ein Angebot (Dashboard oder Angebotsverlauf) öffnet jetzt direkt dessen PDF in einem Vorschaufenster, mit Download-Schaltfläche
- Verbesserung: Die beiden Spalten der Einstellungsseite sind ausgeglichen, mit gleich vielen Bereichen links und rechts
- Neu: zwei Dashboard-Widgets. „Zeitraffer“ listet die neuesten Zeitraffer (Klick öffnet das Video), und „MQTT / Home Assistant“ (Server-Edition) zeigt den Verbindungsstatus zum Broker; ein Klick zeigt die in Home Assistant sichtbaren Entitäten mit Werten und Topics
- Angebote: Rabatt (in % oder Betrag), Bearbeiten bestehender Angebote und Erstellung einer endgültigen, nummerierten Rechnung aus einem Angebot
- Angebote: PDF gegen Änderungen gesperrt, Ankreuzfeld „Einverstanden“ und Unterschriftsfeld des Kunden
- Angebote: Textkopieren im PDF jetzt gesperrt, AGB auf Seite 2 (Standardtext in allen 8 Sprachen, in den Einstellungen anpassbar)
- Angebote: Das Öffnen aus dem Dashboard fragt keinen Code mehr ab (unverschlüsselte Vorschau; das heruntergeladene PDF bleibt gesperrt)

## v0.8.6

- Neu: automatischer Zeitraffer. In den Druckereinstellungen aktivieren: Stellio macht während des Drucks Fotos mit der Druckerkamera und erstellt am Ende ein MP4-Video (Liste, Wiedergabe, Download und Löschen auf der Druckerseite; einstellbares Intervall, ffmpeg erforderlich)
- Neu: schreibgeschützte Freigabelinks. Im Werkstattmodus einen geheimen Link zu einer Seite ohne Konto erstellen, die den Druckerstatus zeigt (Fortschritt, Restzeit, Temperaturen, optional Dateinamen); jederzeit widerrufbar
- Neu: Warnungen bei Qualitätsverschlechterung. Das Dashboard meldet, wenn die Fehlerquote eines Druckers, Materials oder Profils in den letzten 30 Tagen deutlich steigt
- Fix: Das beim Hinzufügen gewählte Bambu-Lab-Modell wird jetzt korrekt gespeichert (Kameras von X1/X2/P2/H2 nutzten fälschlich den A1-Modus)

## v0.8.5

- Dashboard: Ein Klick auf „Update verfügbar“ öffnet jetzt direkt das Update-Fenster (statt der Einstellungen)
- Senden an den Slicer: Die Prüfung vor dem Druck zeigt jetzt, ob das Teil aufs Druckbett passt (und auf welche anderen Drucker, falls es zu groß ist) oder weist auf einen nicht angegebenen Bauraum hin
- Drucker: Der Bauraum wird automatisch aus dem Modell vorgeschlagen (Bambu, Creality, Prusa, Elegoo, FlashForge …) und bleibt änderbar
- Verlauf: Neuer Button für einen teilbaren Druckbericht (PNG mit Vorschaubild, Dauer, Filament, Drucker und optional Kosten) zum Herunterladen oder Kopieren
- Neuer „Werkstattmodus“: Vollbildanzeige der Drucker (Fortschritt, Restzeit, Temperaturen) für Tablet und Smartphone, hält den Bildschirm wach, auch über #workshop erreichbar

## v0.8.4

- Drucker hinzufügen: Die Kompatibilitätsprüfung ist aktuell (Bambu X2D/P2S/H2, Elegoo Centauri Carbon 1 und 2 sowie Saturn/Mars-Resin, FlashForge 5M/5M Pro/AD5X, Creality K1/K2/Ender-3 V3/Hi werden als kompatibel erkannt und wählen den passenden Typ)
- Drucker hinzufügen: Die Bambu-Lab-Bezeichnung in der Typauswahl nennt jetzt alle unterstützten Familien (X1, X2D, P1, P2S, A1, H2)
- Bibliothek: Das Label „Neu“ bei neuen Dateien ist jetzt in allen Sprachen übersetzt
- Dokumentation: Die READMEs (8 Sprachen) zeigen mehr Screenshots der Kernfunktionen und listen die unterstützten Druckermarken und -modelle auf
- Inventare (Spoolman / manuell / TigerTag): jeder Bereich lässt sich wie in den Einstellungen einklappen, der Zustand wird gespeichert

## v0.8.3

- Einstellungen: neue Option „Vorschau-Leistung“ (Automatisch / Sparsam / Normal / Schnell), um zu wählen, wie viele Vorschaubilder gleichzeitig erzeugt werden; im Automatikmodus erzeugt ein schwächerer Rechner nur eines nach dem anderen und eine große Neuerzeugung wird gestreckt
- Vorschaubilder: Der Fortschrittsanzeiger ist übersetzt („Vorschaubilder: 120/800 · ausstehend: 680“), zeigt die Zahl gleichzeitiger Renderings und startet bei jeder Aktualisierung neu
- Mehrfarbige 3MF-Vorschaubilder: schnelleres Einlesen der gemalten Farben
- Vorschaubilder: sehr detaillierte Modelle (Schneeflocken, durchbrochene oder flache Teile, bis 400.000 Dreiecke) werden nicht mehr in Splitter zerlegt; riesige 3MF-Dateien (mehrere zehn MB Mesh) verwenden die Plattenvorschauen des Slicers, sofort und originalgetreu; betroffene Vorschaubilder werden automatisch neu erzeugt
- Korrektur: Während der Vorschau-Erzeugung verschwindet die Bibliothek nicht mehr mit „Verbindungsfehler“ (geschütztes Lesen des Caches, Liste bleibt sichtbar, automatischer neuer Versuch)
- Vorschaubilder im Netzwerk (SMB): deutlich schnelleres Kopieren in großen Blöcken, höchstens 2 gleichzeitige Lesevorgänge, damit das NAS nicht überlastet wird, automatische Pause bei nicht erreichbarem Server und eine klare Fehlermeldung (statt „expected str, bytes or os.PathLike object, not NoneType“)
- 3MF-Vorschaubilder: Der weiße Hintergrund von Slicer-Vorschauen wird entfernt (Objekt auf dunklem Hintergrund zugeschnitten), und Vorschauen mit sichtbarem Gitterbett werden zugunsten des 3D-Renderings in den Dateifarben verworfen; betroffene Vorschaubilder, auch im Netzwerk, werden automatisch neu erzeugt
- PrusaSlicer-3MF-Vorschaubilder: Die Slicer-Vorschau mit dem Gitterbett wird nicht mehr verwendet; das Teil wird wie eine STL in 3D gerendert (volles Mesh, Filamentfarbe der Datei); betroffene Vorschaubilder werden automatisch neu erzeugt
- PrusaSlicer-3MF-Miniaturen: Eine Datei, deren Filamente alle dieselbe Farbe haben, wird als einfarbiges Teil (volles Mesh) statt als vereinfachte Mehrfarbdarstellung gerendert; mehrfarbige 3MF behalten mehr Dreiecke. Konsole: harmlose SMB-Netzwerkwarnungen ausgeblendet, pywebview-Dialogkonstanten aktualisiert
- Einstellungen › Druckpreise: Der Preisaufschlag (%) lässt sich wieder einmalig festlegen; er dient als Standardwert für Kostenrechner und Angebote
- Druckverlauf: Der Verkaufspreis (Kosten + Aufschlag) wird neben den Kosten angezeigt, wenn ein Aufschlag festgelegt ist; Statistiken und Berichte basieren weiterhin auf den Selbstkosten
- Windows: Solange Stellio läuft, erscheint ein Stellio-Symbol neben der Uhr (Klick = öffnen, Rechtsklick = Öffnen / Beenden); portable Version: Der Ordner des integrierten Browsers wird vor dem Öffnen geprüft, und bei Fehlern beim Öffnen des Fensters werden die Details ins Protokoll geschrieben

🔗 [GitHub Releases](https://github.com/stellio-app/stellio/releases)

---
<sub>🌍 [🇫🇷 Français](fr-Changelog) · [🇬🇧 English](en-Changelog) · [🇪🇸 Español](es-Changelog) · [🇵🇹 Português](pt-Changelog) · [🇮🇹 Italiano](it-Changelog) · [🇨🇳 中文](zh-Changelog) · [🇯🇵 日本語](ja-Changelog) · [Alle Sprachen](Home)</sub>
