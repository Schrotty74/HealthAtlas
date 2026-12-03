# HealthAtlas

HealthAtlas ist eine datenschutzorientierte macOS-App, die einen lokalen Apple-Health-Export verständlich und grafisch aufbereitet.

Die App startet leer, importiert ausschließlich eine vom Nutzer gewählte Datei und zeigt ausgewählte Gesundheitsdaten in einem ruhigen, modernen Dashboard. HealthAtlas konzentriert sich auf Verläufe und persönliche Muster statt auf Rohdaten-Tabellen.

## Was HealthAtlas bietet

- Eine lokale Apple-Health-`Export.xml`-Datei oder ein ZIP-Archiv importieren und die erkannten Datentypen gezielt auswählen.
- Quellen nach Kategorie oder Suche durchsuchen. Das Menü **Anzeigen & anpinnen** zeigt oder verbirgt alle Typen und legt fest, ob Pin für Übersicht, Verläufe oder Einblicke gilt.
- 4, 8 oder 12 Übersichtskacheln, ihre Dichte und lokale Reihenfolge festlegen.
- Ein bis vier Datentypen unabhängig für den gemeinsamen Gesundheitsverlauf auswählen.
- Einen Wert über 7T, 15T, 30T, 3M, 6M und 1J verfolgen. Punkte und Kalendertage lassen sich anklicken. In Beta 2.1.0 stehen auch Kalenderjahre und der gesamte Zeitraum zur Auswahl.
- Den aktuellen Zeitraum mit dem unmittelbar vorherigen vergleichen und einen Wert in einer Vollbild-Fokusansicht öffnen.
- Lokale Momentaufnahmen, Abdeckung und Erfassungsmuster ohne Diagnose oder Gesundheitsbewertung lesen.
- Einen lokalen PDF-Bericht mit eigener Auswahl für Zeitraum, Datentypen und Theme exportieren.
- Deutsch oder Englisch, eines von vier Glass-Themes oder das nativ wirkende Theme Schwarz & Weiß und die manuelle oder geplante Prüfung der öffentlichen GitHub-Release-Liste nutzen.
- Die beiden öffentlichen Handbücher getrennt öffnen oder ChatGPT, Gemini beziehungsweise Claude das passende Handbuch anhand einer allgemeinen kopierten Frage erklären lassen. Lokale Gesundheitsdaten sind nicht enthalten.

Neuigkeiten und alle Details stehen in der [vollständigen Funktionsübersicht](FEATURES.de.md).

### Screenshots

Alle Screenshots zeigen die aktuelle HealthAtlas-Oberfläche mit ausschließlich synthetischen Demodaten; persönliche Gesundheitsdaten sind nicht zu sehen.

<table>
  <tr><th align="left">Import</th><th align="left">Quellen</th></tr>
  <tr>
    <td><a href="Screenshots/final-import.png"><img src="Screenshots/final-import.png" alt="Leere HealthAtlas-Startansicht für den Apple-Health-Import" width="100%"></a></td>
    <td><a href="Screenshots/final-sources.png"><img src="Screenshots/final-sources.png" alt="HealthAtlas-Auswahl importierter Apple-Health-Datentypen" width="100%"></a></td>
  </tr>
  <tr><th align="left">Übersicht</th><th align="left">Verläufe</th></tr>
  <tr>
    <td><a href="Screenshots/final-overview.png"><img src="Screenshots/final-overview.png" alt="HealthAtlas-Übersicht mit Verlaufsauswahl und PDF-Bericht" width="100%"></a></td>
    <td><a href="Screenshots/final-trends.png"><img src="Screenshots/final-trends.png" alt="HealthAtlas-Verlauf mit 15-Tage-Zeitraum und lokalem Kalender" width="100%"></a></td>
  </tr>
  <tr><th align="left">Einblicke</th><th align="left">Design-Studio</th></tr>
  <tr>
    <td><a href="Screenshots/final-insights.png"><img src="Screenshots/final-insights.png" alt="Beschreibender lokaler HealthAtlas-Einblick" width="100%"></a></td>
    <td><a href="Screenshots/final-design-studio.png"><img src="Screenshots/final-design-studio.png" alt="HealthAtlas-Themes, Sprache, Handbuchhilfe und App-Aktualisierungen" width="100%"></a></td>
  </tr>
</table>

## Datenschutz an erster Stelle

HealthAtlas ist für lokale Verarbeitung ausgelegt. Persönliche Gesundheitsdaten sollen auf dem Mac des Nutzers bleiben. Das Projekt verwendet keine Analyse, Werbung, Nachverfolgung oder versteckten Cloud-Upload.

Das Projekt enthält weder Analytics, Werbung, Tracking, Konto noch Cloud-Upload. Importierte Daten bleiben nur für die laufende App-Sitzung im Speicher; beim nächsten Öffnen startet die App wieder leer. Wenn du eine Update-Prüfung aktivierst, ruft HealthAtlas ausschließlich die öffentliche GitHub-Release-Liste ab; Gesundheitsdaten werden dabei nie übertragen.

## Lokale Builds und Gatekeeper

Den lokalen Dev-Build erstellst du mit:

```bash
bash Scripts/build-development.sh
```

Die einzige startbare Dev-App liegt anschließend unter `dist/local-test/HealthAtlas-Development/HealthAtlas Dev.app`.
Auch ein direkter Build oder Run des gemeinsamen Dev-Schemes in Xcode aktualisiert genau diese App.
Der Ordner `.build` ist ausschließlich der temporäre Compiler-Arbeitsbereich von Xcode, keine zweite App zum Öffnen.

Dev-, Beta- und Final-Builds sind ad hoc signiert. macOS Gatekeeper kann
beim ersten Öffnen einen Hinweis anzeigen.

So öffnest du einen lokalen Build, ohne Gatekeeper systemweit abzuschalten:

1. Im Finder bei gedrückter Control-Taste auf `HealthAtlas.app`,
   `HealthAtlas Beta.app` oder `HealthAtlas Dev.app` klicken und
   **Öffnen** wählen.
2. Im Hinweisfenster nochmals **Öffnen** bestätigen.
3. Falls macOS die App weiter blockiert: **Systemeinstellungen → Datenschutz &
   Sicherheit** öffnen und bei genau diesem HealthAtlas-Build **Dennoch
   öffnen** wählen.

Mach das nur bei einem Build, den du selbst erstellt oder vom offiziellen
HealthAtlas-GitHub-Release erhalten hast. Gatekeeper wird dadurch nicht
systemweit deaktiviert.

## Datenquellen

Apple-Health-ZIP-Archive mit `Export.xml` und direkte `Export.xml`-Dateien werden lokal gelesen; die klinische Zusatzdatei wird bewusst nicht importiert. Es gibt keine direkte HealthKit- oder Cloud-Anbindung.

Während des Imports zeigt HealthAtlas den Anteil der tatsächlich gelesenen XML-Bytes. Bei ZIP-Archiven dient die geprüfte unkomprimierte Größe von `Export.xml` als Grundlage. Während einer Phase ohne zuverlässig bekannte Gesamtgröße bleibt die Aktivitätsanzeige sichtbar. HealthAtlas schätzt keine verbleibende Zeit.

Bei einem fehlgeschlagenen Import lässt sich aus der Fehlermeldung eine technische Diagnose für GitHub-Issue #13 kopieren. Sie enthält App- und macOS-Version, Eingabeart, Dateigröße, Importstufe, Fehlercode, verfügbare XML-Zeile und -Spalte sowie Laufzeit. Dateiname, Pfad, XML-Inhalt und Gesundheitsdaten bleiben ausgeschlossen.

HealthAtlas liest die ursprüngliche XML einmal sequenziell und unterstützt Dateien bis 5 GiB. Nur summierbare Intervallwerte und Schlafintervalle, die für die Quellenregel benötigt werden, landen begrenzt in einer lokalen temporären Zwischenablage. Exakte Records mit denselben exportierten Attributen werden nur einmal gezählt. Bei summierbaren Intervalltypen wie Schritten, Distanz und aktiver Energie vergleicht HealthAtlas unterschiedliche Quellen in lokalen 15-Minuten-Intervallen, damit überlappende Anteile nicht doppelt addiert werden. Einzelmessungen wie Herzfrequenz und Gewicht bleiben getrennte Messproben, sofern sie keine exakten Dubletten sind. Schlafdauer wird ebenfalls auf eine Quelle pro lokalem Intervall begrenzt; Workouts werden nur bei vollständig gleichen exportierten Attributen dedupliziert. Der Export enthält nicht genug Informationen, um Apples interne Quellenpriorität nachzubilden. HealthAtlas verwendet deshalb diese deterministische lokale Regel und behauptet keine identischen Werte zur Health-App. Bei gleicher Abdeckung entscheidet eine stabile alphabetische Quellenreihenfolge ohne Unterschied von Groß- und Kleinschreibung oder Akzenten.

## Demo ohne persönliche Daten

Für einen sicheren Test liegt eine vollständig synthetische Apple-Health-Datei im Repository: [`Demo/AppleHealthDemo/Export.xml`](Demo/AppleHealthDemo/Export.xml). Sie enthält fiktive Werte für alle aktuell unterstützten, nicht veralteten Apple-Health-Exporttypen; persönliche Exportwerte werden nicht übernommen.

In HealthAtlas **Apple Health importieren …** wählen und diese Datei öffnen. Unter **Quellen** Datentypen wählen, unter **Übersicht** Kartenzahl und Dichte festlegen und unter **Verläufe** Datentyp, Zeitraum und einzelne Punkte ausprobieren. Es werden keine persönlichen Daten benötigt oder hochgeladen.

## Sicher testen

Zum Testen liegt eine vollständig synthetische Demo bei:

1. HealthAtlas öffnen und **Apple Health importieren …** wählen.
2. [`Demo/AppleHealthDemo/Export.xml`](Demo/AppleHealthDemo/Export.xml) auswählen.
3. Unter **Quellen** die gewünschten Werte wählen.
4. Kacheln, Mehrfach-Verlauf und Ringe unter **Übersicht**, Punkte und Zeiträume unter **Verläufe** sowie Abdeckung und Erfassungsmuster unter **Einblicke** erkunden.

## Beta-Pakete

Das Beta-Skript erzeugt lokal eine ad-hoc-signierte App sowie ZIP, DMG und
SHA-256-Dateien, legt sie lokal ab und veröffentlicht einen GitHub-Pre-Release.

```bash
bash Scripts/create-beta-from-dev.sh
```

Die App liegt danach unter `dist/releases/beta/<version>/`; ZIP, DMG,
Prüfsummen und Changelog unter `Backup/releases/beta/<version>/`.

## Projektstatus

Final 2.0.0 ist die stabile Veröffentlichung. Beta 2.1.0 ist als Vorabversion verfügbar. HealthAtlas bleibt ein lokales Visualisierungswerkzeug und bietet keine medizinische Integration, Diagnosen oder Behandlungsempfehlungen.

## Lizenz

HealthAtlas steht unter der [GNU General Public License v3.0](LICENSE).
