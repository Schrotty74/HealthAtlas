# HealthAtlas

[Deutsch](README.de.md)

HealthAtlas is a privacy-first macOS app for turning a local Apple Health export into clear, visual insights.

It starts empty, imports only a file you choose, and turns selected health data into a calm, modern dashboard. HealthAtlas focuses on trends and personal patterns instead of raw tables.

## What HealthAtlas offers

- Import a local Apple Health `Export.xml` file or ZIP archive and choose the recognised data types to show.
- Browse Sources by category or search. The **Show & pin** menu lets you show or hide all types and choose whether Pin applies to Overview, Trends or Insights.
- Configure 4, 8 or 12 overview cards, their density and their local order.
- Choose one to four data types independently for the shared health timeline.
- Follow a selected metric across 7D, 15D, 30D, 3M, 6M and 1Y, with clickable points and a local calendar. Beta 2.1.0 also offers calendar years and **All dates**.
- Compare the current period with the immediately preceding period and open a metric in a full-screen focus view.
- Read local snapshots, coverage and recording patterns without diagnoses or health ratings.
- Export a local PDF report with its own period, data-type and theme choices.
- Use German or English, choose from four glass themes or the native-looking Black & White theme, and check the public GitHub release list manually or on a selected schedule.
- Open either public manual separately, or let ChatGPT, Gemini or Claude explain the matching manual from a general copied prompt. No local health data is included.

See [what’s new and the complete feature overview](FEATURES.md).

### Screenshots

All screenshots show the current HealthAtlas interface with synthetic demo data only; no personal health data is shown.

<table>
  <tr><th align="left">Import</th><th align="left">Sources</th></tr>
  <tr>
    <td><a href="Screenshots/final-import.png"><img src="Screenshots/final-import.png" alt="HealthAtlas empty import screen" width="100%"></a></td>
    <td><a href="Screenshots/final-sources.png"><img src="Screenshots/final-sources.png" alt="HealthAtlas source selection for imported Apple Health data types" width="100%"></a></td>
  </tr>
  <tr><th align="left">Overview</th><th align="left">Trends</th></tr>
  <tr>
    <td><a href="Screenshots/final-overview.png"><img src="Screenshots/final-overview.png" alt="HealthAtlas overview with timeline and PDF report controls" width="100%"></a></td>
    <td><a href="Screenshots/final-trends.png"><img src="Screenshots/final-trends.png" alt="HealthAtlas interactive trend with 15-day range and local calendar" width="100%"></a></td>
  </tr>
  <tr><th align="left">Insights</th><th align="left">Design Studio</th></tr>
  <tr>
    <td><a href="Screenshots/final-insights.png"><img src="Screenshots/final-insights.png" alt="HealthAtlas descriptive local insight" width="100%"></a></td>
    <td><a href="Screenshots/final-design-studio.png"><img src="Screenshots/final-design-studio.png" alt="HealthAtlas themes, language, manual help and app update settings" width="100%"></a></td>
  </tr>
</table>

## Privacy first

HealthAtlas is designed around local processing. Personal health data should remain on the user's Mac. The project does not include analytics, advertising, tracking or hidden cloud uploads.

The project contains no analytics, advertising, tracking, account or cloud upload. Imported data stays in memory for the current app session and the app opens empty again next time. If you enable an update check, HealthAtlas requests only the public GitHub release list; it never includes health data.

## Local builds and Gatekeeper

Create the local Dev app with:

```bash
bash Scripts/build-development.sh
```

The only runnable Dev output is `dist/local-test/HealthAtlas-Development/HealthAtlas Dev.app`.
Building or running the shared Dev scheme directly in Xcode refreshes this same app.
The `.build` directory is only Xcode's temporary compiler workspace, not a second app to open.

Dev, Beta and Final builds are ad-hoc signed. macOS Gatekeeper may show a
warning the first time one is opened.

To open a local build without disabling Gatekeeper system-wide:

1. In Finder, Control-click `HealthAtlas.app`, `HealthAtlas Beta.app` or `HealthAtlas Dev.app` and choose **Open**.
2. Confirm **Open** in the dialog.
3. If macOS still blocks it, open **System Settings → Privacy & Security** and
   choose **Open Anyway** for that specific HealthAtlas build.

Only do this for a build you created yourself or obtained from the official
HealthAtlas GitHub release. This does not disable Gatekeeper system-wide.

## Data sources

Apple Health ZIP archives containing `Export.xml` and direct `Export.xml` files
are read locally. The clinical companion file is intentionally not imported.
There is no direct HealthKit or cloud-service connection.

During import, HealthAtlas shows the portion of XML bytes actually read. For ZIP
archives, it uses the verified uncompressed size of `Export.xml`. The activity
indicator remains visible while no reliable total size is available. HealthAtlas
does not estimate remaining time.

If an import fails, the error message can copy a technical diagnostic for
GitHub issue #13. It contains the app and macOS versions, input type, file
size, import stage, error code, available XML line and column, and elapsed
time. It never includes a file name, path, XML content, or health data.

HealthAtlas reads the original XML sequentially once and supports files up to
5 GiB. Only cumulative interval records and asleep intervals needed for source
overlap handling are written to a bounded local temporary spool. Exact records
with the same exported attributes are counted once.
For cumulative interval types such as steps, distance and active energy, records
from different sources are compared in local 15-minute intervals so overlapping
portions are not added twice. Discrete measurements such as heart rate and body
mass remain separate samples unless they are exact duplicates. Sleep duration is
likewise bounded to one source per local interval; workouts are deduplicated only
when their complete exported attributes match. The export does not provide enough
information to reproduce Apple Health's private source-priority order, so
HealthAtlas uses this deterministic local rule and does not claim identical values
to the Health app. Equal coverage is resolved using a case- and
diacritic-insensitive alphabetical source order.

## Demo without personal data

The repository includes a fully synthetic Apple Health file for safe testing: [`Demo/AppleHealthDemo/Export.xml`](Demo/AppleHealthDemo/Export.xml). It contains fictional values for every currently supported, non-deprecated Apple Health export type; no personal export values are included.

In HealthAtlas, choose **Import Apple Health…** and select that file. Use **Sources** to choose data types, **Overview** to select card count and density, and **Trends** to try data types, periods and individual points. No personal data is required or uploaded.

## Try it safely

Use the included synthetic demo instead of personal data:

1. Open HealthAtlas and choose **Import Apple Health…**.
2. Select [`Demo/AppleHealthDemo/Export.xml`](Demo/AppleHealthDemo/Export.xml).
3. Choose the metrics under **Sources**.
4. Explore cards, the shared timeline and rings in **Overview**, point details and time ranges in **Trends**, and coverage and recording patterns in **Insights**.

## Beta packages

The beta script builds an ad-hoc-signed app plus ZIP, DMG and SHA-256 files,
stores them locally and publishes a GitHub pre-release.

```bash
bash Scripts/create-beta-from-dev.sh
```

The app is written to `dist/releases/beta/<version>/`; ZIP, DMG, checksums and
the changelog are written to `Backup/releases/beta/<version>/`.

## Project status

Final 2.0.0 is the stable release. Beta 2.1.0 is available as a pre-release. HealthAtlas remains a local visualisation tool and does not provide medical integration, diagnoses or treatment recommendations.

## Repo activity

![Repobeats analytics image](https://repobeats.axiom.co/api/embed/5794869c28ec7fa1c826d7670ee193444623e93a.svg "Repobeats analytics image")

## License

HealthAtlas is licensed under the [GNU General Public License v3.0](LICENSE).
