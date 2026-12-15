# HealthAtlas – Projektkontext

Stand: 3. Dezember 2026 · Arbeitsbranch: `dev`

HealthAtlas ist eine native macOS-App zur lokalen Darstellung eines bewusst
ausgewählten Apple-Health-Exports. Sie startet ohne Daten, verarbeitet nur eine
vom Nutzer ausgewählte lokale `Export.xml` oder ZIP-Datei und erstellt weder
Diagnosen noch Behandlungsempfehlungen. Es gibt keinen HealthKit-Zugriff, keine
Cloud-Synchronisierung, keine Telemetrie und kein Daten-Backend.

Repository: `https://github.com/Schrotty74/HealthAtlas`. Die Arbeitskopie ist
der lokale Projektordner beziehungsweise Repository-Root.

Die allgemeinen Arbeits-, Git-, Veröffentlichungs- und Repository-Datenschutzregeln stehen verbindlich in `AGENTS.md`. Diese Datei enthält den branch- und projektspezifischen technischen Kontext.

## Aktueller Stand

- Die aktuelle öffentliche Final-Version ist `Final 2.0.0` mit technischem Tag `v2.0.0`, ZIP, DMG und SHA-256-Dateien. Sie enthält den bytebasierten Fortschrittsbalken beim direkten XML- und ZIP-Import ohne Restzeitschätzung. Bei ZIP-Dateien dient ausschließlich die unkomprimierte Größe von `Export.xml` als Prozentbasis. Die Streaming-Parserdiagnose verfolgt Zeile und Spalte inkrementell, damit Importe mit vielen Records keine Position für jeden Record erneut berechnen. Die bisherige Streaming-Importprüfung für gültige Apple-Health-Varianten bleibt enthalten, darunter UTF-8-BOM, XML-Kopf, interne `DOCTYPE`, Kommentare, CDATA, unbekannte Erweiterungselemente und Records mit untergeordnetem Inhalt. Fehlgeformte XML-Strukturen bleiben abgewiesen; die kopierbare, datensparsame Diagnose enthält bei Stream-Parserfehlern zusätzlich Zeile und Spalte. Die aktuelle öffentliche Vorabversion ist `Beta 2.1.0` mit technischem Tag `v2.1.0-beta`. Das zusätzliche Theme Schwarz & Weiß, dessen native neutrale Flächen der hellen oder dunklen macOS-Darstellung folgen, verlässliche Theme-Wechsel, lesbare Kontraste und dezente Kartenanimationen für Clear Glass und Schwarz & Weiß bleiben enthalten.
- `dev` bleibt ohne Remote-Branch. Vor weiterer Arbeit zuerst `git status` und den Vergleich mit `beta` prüfen; eine weitere Beta entsteht erst aus neuen, ausdrücklich beauftragten Änderungen.
- Der lokale Dev-Build nutzt zusätzlich den geprüften Optimierungsstand: Karten teilen sich einen Animationstakt, nicht sichtbare Hintergrundanimationen pausieren, wiederholt benötigte Datentypnamen und Quellen-Normalisierungen werden zwischengespeichert. Die Scrollleiste erscheint nur bei tatsächlichem vertikalem Überlauf.
- Die App bietet lokale Importansicht, Quellen-Auswahl mit Datentyp-Suche, Übersichten mit separat auswählbarem gemeinsamen Verlauf, Verläufe für 7T, 15T, 30T, 3M, 6M und 1J, beschreibende Einblicke, Zeitraumvergleiche, anklickbare Datenkalendertage für 7T, 15T, 4W, 3M, 6M und 1J mit lokalem Wert, Musterkarte, Vollbild-Fokus, konfigurierbare Karten und Kartensortierung.
- In der kompakten Übersicht hat die obere Titelzeile jeder Karte eine feste, ausreichend hohe Textfläche, damit die Schrift nicht angeschnitten wird. Die besonders lange Apple-Handgelenktemperatur heißt dort verkürzt „Wrist Temperature“ beziehungsweise „Handgelenktemperatur“, ohne den vollständigen Namen in Quellen oder Detailansichten zu verändern.
- Direkte `Export.xml`-Dateien sowie ZIP-Archive werden vollständig lokal bis jeweils 5 GiB verarbeitet. XML wird inkrementell aus einem Dateistream gelesen; dabei überspringt der Stream-Parser auch die interne `DOCTYPE`-Deklaration regulärer Apple-Health-Exporte vollständig. Der Importdialog zeigt einen gedrosselt aktualisierten, monotonen Fortschrittsbalken anhand der tatsächlich gelesenen XML-Bytes und der bekannten XML-Gesamtgröße; bei ZIP ist dies die geprüfte unkomprimierte Größe von `Export.xml`. Während einer technisch unbestimmbaren Phase bleibt die Aktivitätsanzeige sichtbar, und eine erfolgreiche Verarbeitung erreicht erst nach Abschluss 100 Prozent. Bei ZIP prüft HealthAtlas zusätzlich die entpackte `Export.xml`, schreibt sie begrenzt temporär lokal und verarbeitet sie anschließend ebenfalls streambasiert. Der laufende Import kann abgebrochen werden, ohne unvollständige Daten zu übernehmen; vor dem Import weist die App darauf hin, dass Dateien über 500 MB lange dauern und Importe ab 1 GB mehrere Minuten benötigen können. Die Grenze ist eine HealthAtlas-Sicherheitsgrenze, keine Grenze von Apple Health oder macOS.
- Bei einem fehlgeschlagenen Import kann der Nutzer eine Diagnose in die Zwischenablage kopieren. Sie enthält nur App-/macOS-Version, Eingabeart, Dateigröße, Importstufe, technischen Fehlercode, gegebenenfalls verfügbare Parserposition und Laufzeit; Dateinamen, Pfade, XML-Inhalt und Gesundheitsdaten bleiben ausgeschlossen.
- Der Import liest die ursprüngliche XML sequenziell einmal. Für die 15-Minuten-Quellenregel werden nur eindeutige summierbare Intervallwerte und schlafende Schlafintervalle gebündelt in einer temporären lokalen Zwischenablage weiterverarbeitet; die übrigen Werte werden direkt aggregiert. Diese Zwischenablage erzeugt aus den geparsten Record-Attributen stets vollständige selbstschließende XML-Elemente und verarbeitet damit auch reguläre nicht-selbstschließende Records mit untergeordnetem Inhalt. Das vermeidet einen zweiten Vollzugriff auf große Exporte. Exakte Records werden anhand aller exportierten Attribute kompakt dedupliziert. Summierbare Intervalltypen verwenden eine deterministische Quellenregel pro 15-Minuten-Intervall; bei gleicher Abdeckung entscheidet die alphabetische Quellenreihenfolge ohne Unterschied von Groß- und Kleinschreibung oder Akzenten. Diskrete Messproben bleiben getrennt. Die ausführbaren Dev-, Beta- und Final-Builds verwenden Swift-Optimierung, damit große lokale Importe nicht wie ein unoptimierter Testlauf behandelt werden. Da der Export keine rekonstruierbare Apple-Quellenpriorität enthält, behauptet HealthAtlas keine identischen Werte zur Health-App.
- Deutsch und Englisch, die Themes Clear Glass, Midnight Glass, Aurora, Warmpaper und Schwarz & Weiß sowie die datensparsame Ersthilfe sind umgesetzt. Schwarz & Weiß verwendet neutrale macOS-Materialien und semantische Farben, folgt der hellen oder dunklen Systemdarstellung und behält farbige Kennzahlen-Akzente sowie unterschiedliche Linienstile für klare Diagramme. Im Design-Studio bleiben die drei KI-Dienste für eine Erklärung des passenden öffentlichen Handbuchs dauerhaft verfügbar; die deutschen und englischen Handbücher lassen sich dort getrennt öffnen. Erscheinungsbild, Handbuchhilfe und App-Aktualisierungen sind als drei zurückhaltende Bereiche gegliedert. Die Theme-Kacheln sind dort kompakter; das aktive Theme ist klar umrandet. Das Design-Studio zeigt zudem die installierte Version und kann die öffentliche GitHub-Release-Liste nach frei wählbarem Intervall oder manuell prüfen; dabei werden keine Gesundheitsdaten übertragen.
- Die App verwendet eine native Menüleiste für Import, PDF-Export, Ansicht und Fenstersteuerung; die Sidebar lässt sich über einen App-Button und das View-Menü ein- und ausblenden. Die aktive Sidebar-Auswahl verwendet die Cyan-Akzentfarbe statt Gelb. Im Design-Studio, der Übersicht sowie für Handbuch öffnen, Import ersetzen und Alle lokalen Daten löschen gelten einheitliche Höhe und Schrift; der Löschbutton verwendet zusätzlich den nativen roten Hintergrund bei unveränderter Form. Der PDF-Export ist ohne importierte Daten deaktiviert.
- In Quellen bleiben Kategorie und Suche direkt sichtbar. „Anzeigen & anpinnen“ bündelt Alle anzeigen, Keine anzeigen sowie die ausdrücklich benannten Ziele für Pin.
- Eigene interaktive Diagramm- und Kartenansichten sind als AppKit-Accessibility-Controls erreichbar; die bestehenden Themes bleiben unverändert.

### Änderungen in Beta 2.1.0 zu #16, #17 und #18

- Der frische Clone wurde mit dem Bootstrap-Skript aus `origin/main` auf dem lokalen Branch `dev` eingerichtet. Der bestätigte Stand liegt im lokalen Arbeitsbaum.
- Prozentbrüche aus Apple Health werden vor der Aggregation in Prozentpunkte umgerechnet. Kategoriedaten erscheinen als Einträge. Bei Menstruationsblutung zeigt die Tagesansicht auch die aufgezeichnete Kategorie. Die Quellenliste zeigt die Originalkennung im Tooltip und weist auf Werte hin, die sich wegen widersprüchlicher Einheiten oder ungültiger Zahlen nicht zusammenfassen lassen.
- In den Verläufen stehen Kalenderjahre und der gesamte Datenzeitraum zur Auswahl. Jahresansichten belassen einzelne Tage im Diagramm. In längeren Zeitreihen zeichnet die App eine begrenzte Anzahl von Punkten mit den jeweiligen Extremwerten. Zeitraumstatistiken berücksichtigen alle Tage des gewählten Ausschnitts.
- Die Dialoge für die Verlaufsauswahl und die PDF-Konfiguration verwenden native Checkboxfarben. Das Import-Fortschrittspanel übernimmt in Schwarz & Weiß die Systemfarben für Titel, Prozentanzeige und Hinweise. Kalenderdetails nutzen das native Popover-Material.
- Der frühere Discord-Link in der Seitenleiste ist durch ein Haus-Symbol für das Portfolio von Schrotty74 ersetzt. Das GitHub- und das Haus-Symbol nutzen in Schwarz & Weiß die zur Kachel passende Systemfarbe. Beide wurden im laufenden Dev-Build in der hellen und dunklen macOS-Darstellung geprüft. Unter Midnight Glass blieb die farbige Gestaltung der Link-Kacheln erhalten.
- Der Dev-Build aus dem frischen Clone und der Build mit den lokalen Änderungen wurden mit Xcode 27.2 erstellt. Die Swift-Tests prüfen 194 Datentypen der synthetischen Demo und enthalten die bisherigen Regressionen für ZIP, XML-Struktur, Überlappungen und Dateigröße. Ein zusätzlicher Test importierte 220.000 synthetische Messungen über 11.000 Tage in 3,58 Sekunden. Der separate 500-MiB-Test für XML und ZIP lief ebenfalls durch.
- Die veröffentlichten PDF-Handbücher beschreiben weiterhin die bisherige Final-Version. Ihre Hinweise zu den Verläufen und den neuen Auswahlmöglichkeiten sind bei der nächsten ausdrücklich beauftragten Aktualisierung der Handbücher abzugleichen.

### Visuelle Dialogprüfung zu #16

Die Dev-App lief mit getrennten Testeinstellungen und synthetischen Exporten. Die helle und die dunkle macOS-Darstellung wurden für den jeweiligen Teststart übergeben. Native Dialoge wurden bei Bedarf einzeln als Fenster aufgenommen.

| Dialog oder Ansicht | Visuell geprüfte Darstellung |
| --- | --- |
| Datei öffnen, auch zum Ersetzen des Imports | Native Dateiauswahl in einem temporären Probeordner unter Schwarz & Weiß, Aqua |
| Importfortschritt | Großimport mit 500.000 synthetischen Datensätzen. Nach der Farbkorrektur waren Titel, Prozentangabe, Hinweise und Abbrechen unter Schwarz & Weiß in Aqua und Dark Aqua lesbar. Unter Midnight Glass in Aqua war das Panel ebenfalls lesbar. Ein Klick auf Abbrechen führte beim Erstimport zurück zur leeren Importansicht. |
| Importerfolg | Erfolgskarte unter Schwarz & Weiß, Aqua |
| Importfehler | Ungültiges XML, Warntext und beide Schaltflächen unter Schwarz & Weiß, Aqua |
| Gemeinsamer Verlauf und Auswahlwarnung | Checkboxen und Schaltflächen unter Schwarz & Weiß in Aqua und Dark Aqua. Warnung nach leerer Auswahl in Aqua. |
| PDF-Konfiguration | Zeitraum, Theme, Datentypen und Schaltflächen unter Schwarz & Weiß in Aqua und Dark Aqua |
| PDF speichern und Erfolgsmeldung | Nativer Speicherdialog und Abschlussmeldung unter Schwarz & Weiß, Aqua. Text der erzeugten Probe-PDF auf Körperfett und Menstruationsblutung geprüft. |
| PDF-Schreibfehler | Schreibfehler durch ein Dateigrößenlimit für den Testprozess ausgelöst. Fehlermeldung unter Schwarz & Weiß und Midnight Glass, jeweils Aqua. |
| Lokale Daten löschen | Bestätigung unter Schwarz & Weiß, Dark Aqua geöffnet und abgebrochen |
| Fokusansicht und Kalenderdetails | Fokusansicht und Werte im Kalender-Popover unter Schwarz & Weiß, Aqua |
| Über HealthAtlas | Nativer About-Dialog unter Schwarz & Weiß, Aqua |
| Design-Studio | Schwarz & Weiß und Wechsel zu Clear Glass, Midnight Glass, Aurora und Warmpaper in Aqua |

Die Ausschnitte des Fortschrittspanels liegen im ignorierten Ordner `dist/local-test/Pruefnachweise/`. Die Erfolgsmeldung bei aktivierter macOS-Einstellung „Bewegung reduzieren“ wurde nicht separat geöffnet. Für den älteren Meldungszweig „Datei lokal geprüft“ gibt es im aktuellen Import keinen Aufruf. Die visuelle Prüfung deckt die in der Tabelle genannten Kombinationen ab.

## Architektur

| Bereich | Aufgabe |
| --- | --- |
| `Sources/HealthAtlasApp/` | AppKit-/SwiftUI-App, Import, Datenaggregation, Oberfläche, KI-Ersthilfe und optionale Release-Prüfung |
| `Tests/HealthAtlasTests/` | Swift-Tests für Import, Datenverarbeitung und datensparsame Hilfe; `Fixtures/SourceOverlapValidation.xml` ist ein vollständig synthetischer, nicht gebündelter manueller und automatischer Quellenregeltest |
| `HealthAtlasUITests/` | Xcode-UI-Regressionstest für die stabile Positionierung der Design-Studio-Einstellungen bei Sprach- und Themewechsel |
| `Demo/AppleHealthDemo/` | sichere synthetische Testdaten |
| `Scripts/` | Dev-Build, Beta-/Final-Release, Paketierung, Backup und Datenschutzprüfung |
| `output/pdf/` | öffentliche deutsche und englische Handbücher |
| `tmp/pdfs/generate_healthatlas_manuals.py` | Generator der Handbücher |
| `HealthAtlas.xcodeproj/`, `Package.swift` | Xcode- und Swift-Package-Konfiguration |

`Package.swift` deklariert keine externen Swift-Package-Abhängigkeiten. Das Projekt benötigt Xcode/Swift sowie die für die vorhandenen Bash- und zsh-Skripte verfügbare Shell-Umgebung. Projektabhängigkeiten, Anmeldungen, Zertifikate oder Tokens werden nicht automatisch installiert, angelegt oder geändert.

## Build- und UI-Prüfung

- Vor einer Funktionsprüfung den tatsächlich laufenden HealthAtlas-Prozess anhand des exakten Pfads des Dev-App-Bundles beenden und danach ausschließlich dieses Bundle starten.
- Erst bestätigen, dass der laufende Prozess zu diesem Build-Pfad gehört. Ohne diese Bestätigung keine Aussage über sichtbare Änderungen oder eine erfolgreiche Korrektur treffen.
- Keine Bildschirmaufnahme, Bildschirm- oder UI-Steuerung verwenden, sofern der Nutzer dies nicht ausdrücklich verlangt. Bei einer unklaren Prüfung „nicht verifiziert“ sagen, statt ein Ergebnis zu behaupten.

## Branch-Grenzen

| Branch | Zweck | Grenze |
| --- | --- | --- |
| `dev` | ausschließlich lokale Arbeitslinie | wird nicht nach GitHub gepusht; Änderungen erst nach ausdrücklichem Beta-Auftrag übernehmen |
| `beta` | öffentliche Vorabversion auf GitHub | enthält die veröffentlichte Vorabversion `Beta 2.1.0` |
| `main` | Final-Linie auf GitHub | enthält die ausdrücklich freigegebene Final-Version `Final 2.0.0` |

Die Branches haben unterschiedliche Historien und Dokumentationsstände. Dateien nicht allein zur Vereinheitlichung zwischen Branches kopieren oder zusammenführen. Die ausführlichen Funktionsübersichten `FEATURES.md` und `FEATURES.de.md` werden jedoch auf `dev`, `beta` und `main` gepflegt. Sie ergänzen README und Projektkontext, ersetzen aber keine Branch- oder Release-Regeln.

Die lokalen Refs `beta` und `main` entsprechen jeweils `origin/beta` und `origin/main`. Weder zu `main` wechseln noch Branches zusammenführen, sofern dies nicht ausdrücklich beauftragt wurde.

## Build, Test und Veröffentlichung

- Für öffentliche Betas und Finals erzeugt das Paketierungsskript eine gemeinsame `SHA256SUMS.txt` für DMG und ZIP. Die Release-Skripte laden nur diese Prüfsummendatei hoch.

```zsh
swift test
Scripts/build-development.sh
```

- Die startbare Dev-App heißt ausschließlich `HealthAtlas Dev.app` und liegt unter `dist/local-test/HealthAtlas-Development/HealthAtlas Dev.app`; auch ein direkter erfolgreicher Xcode-Dev-Build aktualisiert genau dieses Bundle. Öffentliche Beta-Pakete enthalten `HealthAtlas Beta.app`, Final-Pakete `HealthAtlas.app`; diese Channel-Namen nicht austauschen.
- Nach jeder Änderung im Abschluss immer den Link zur passenden App-Variante angeben: Dev für lokale Entwicklungsänderungen, Beta für Beta-Veröffentlichungen und Final für Final-Veröffentlichungen. Keine App, insbesondere nicht Dev, ohne ausdrücklichen Auftrag automatisch öffnen.
- Jeder Build schreibt die Git-Commitanzahl als interne Buildnummer in die App; die öffentliche Marketing-Version bleibt für Beta- und Final-Freigaben ausdrücklich festgelegt.
- `Scripts/create-beta-from-dev.sh` erstellt vom lokalen Branch `dev` eine Beta `X.Y.0` oder einen Beta-Bugfix `X.Y.Z` und veröffentlicht ihn nach `beta`.
- Auf einem sauber geklonten Mac vergleicht `Scripts/bootstrap-local-dev.sh` die dokumentierten öffentlichen Versionen von `origin/beta` und `origin/main`. Es legt den ausschließlich lokalen Branch `dev` aus der neueren Linie an, ohne einen Remote-Tracking-Branch einzurichten, und wechselt anschließend zu `dev`. Bei gleichen oder nicht lesbaren Versionen bricht es sicher ab.
- Nach einer erfolgreich veröffentlichten Beta erstellt das Beta-Skript zusätzlich einen gleichwertigen lokalen Commit auf `dev`; dieser Commit wird nie gepusht. Ein Final kehrt nach der Veröffentlichung zu `dev` zurück und überschreibt keine späteren lokalen Dev-Commits.
- Vor dem Erzeugen des Beta-Commits aktualisiert dieses Skript die Beta-Zeile in `PROJECT_CONTEXT.md` automatisch auf die tatsächlich angeforderte Beta- oder Bugfix-Version; diese Korrektur wird Teil desselben Beta-Commits.
- `Scripts/publish-beta-as-final.sh` erstellt einen Final-Snapshot `X.0.0` standardmäßig aus der freigegebenen `beta`-Linie oder mit `--from-dev` direkt aus `dev` auf `main`. Es prüft den lokalen `dev`-Branch vor dem Release, aktualisiert die bekannten Final-Referenzen in `PROJECT_CONTEXT.md` und `NEXT_STEPS.md` im Final-Snapshot und lädt den neuen Final-Tag anschließend zur Commit-Prüfung nach. Die getrennten Branch-Historien bleiben dabei erhalten.
- Beide Veröffentlichungswege sind technisch gesperrt: Eine Beta startet nur mit `Scripts/create-beta-from-dev.sh [X.Y.Z] --publish-beta --confirm-publish-beta`; ein Final oder Bugfix auf `main` nur mit `Scripts/publish-beta-as-final.sh [X.Y.Z] --publish-final --confirm-publish-final`. Die Versionsnummer ist optional; ohne sie verwenden die Skripte die konfigurierte Marketing-Version. Die Flags sind ausschließlich eine technische Sperre und keine zusätzliche Anforderung an den Nutzer: Nur ein direkter Auftrag des Nutzers wie „Baue eine Beta“ oder „Baue ein Final“ genügt. Ohne beide passenden Flags brechen die Skripte vor Build, Commit, Tag, Release und Push ab.
- Vor Releases `Scripts/privacy-check.sh` ausführen; Release-Paketierung und Backups benötigen ihre jeweils explizite Umgebungsfreigabe.
- Nach jeder Neuerstellung oder Änderung der PDF-Handbücher beide Ausgaben rendern und jede Seite visuell prüfen. Seitenumbrüche so anpassen, dass keine überwiegend leeren Inhaltsseiten entstehen; Text, Tabellen, Grafiken und Bildbeschriftungen dürfen weder überlappen noch abgeschnitten werden.
- Die allgemeinen Regeln für Builds, Commits, Pushes, Tags, Releases und Backups stehen in `AGENTS.md`.
- GitHub-Changelog-Titel beginnen ausschließlich mit `Final X.0.0`, `Beta X.Y.0` oder `Bugfix X.Y.Z`. Bei Final-Releases steigt die erste Stelle, bei Betas die zweite und bei Bugfixes die dritte Stelle auf Basis der letzten Veröffentlichung. Technische Git-Tags bleiben maschinenlesbar, etwa `v1.0.0` oder `v1.1.0-beta`.
- Das Beta-Skript bestimmt die vorherige Beta anhand der öffentlichen GitHub-Releases. Nach jeder Veröffentlichung lädt es den neuen technischen Tag lokal nach und prüft, dass er auf denselben Beta-Commit verweist. Dadurch bleiben lokale Tag-Referenzen, `beta` und die öffentliche Vorabversion nachvollziehbar synchron.

## Projektspezifische Regeln

- Dev, Beta und Final verwenden getrennte App-IDs und lokale Einstellungen.
- Bei sichtbaren Funktions-, Bedienungs- oder Datenschutzänderungen README, beide Handbücher und die Kontextdateien gegen den tatsächlichen Stand abgleichen.
