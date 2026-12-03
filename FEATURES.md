# HealthAtlas feature overview

[Deutsch](FEATURES.de.md)

This page describes the current HealthAtlas functions in detail.

## What's New

- The shared health timeline now has its own selection: choose one to four active data types without changing cards, pins or the other areas.
- Trends and the local activity calendar now include a dedicated 15-day range; a calendar day can be clicked to reveal its local date and value.
- The local PDF report has its own period, data-type and theme choices, independent of the overview and timeline selections.
- Design Studio can show the installed version and check the public GitHub release list manually, at every launch, daily, weekly or monthly.
- Design Studio keeps the German and English public manuals plus the three privacy-safe manual-explanation services available at all times.

## Import and sources

- Import a local Apple Health `Export.xml` file or a ZIP archive containing one. The clinical companion file is intentionally not imported.
- The original XML is read sequentially once and supports up to 5 GiB. Only records needed for overlap handling use a bounded local temporary spool. Exact exported records are counted once; cumulative interval types use a deterministic 15-minute source-overlap rule, resolving equal coverage with case- and diacritic-insensitive alphabetical source order, while discrete samples remain distinct unless they are exact duplicates.
- HealthAtlas does not claim to reproduce Apple Health's private source-priority order. Sleep is bounded to one source per local interval, and workouts are deduplicated only when their complete exported attributes match.
- Review every recognised local data type in **Sources**, grouped by category. Category and search stay visible; **Show & pin** contains show all, show none, and the Pin destination.
- Pin types separately for Overview, Trends and Insights, and set their local order.
- Replace an import, delete all local data after confirmation, and see the import time for the current session.
- Failed imports offer a copyable technical diagnostic for GitHub issue #13. It excludes file names, paths, XML content, and health data.
- The data-quality card describes local coverage, missing dates and sparsely recorded types without rating health values.

## Overview

- Choose 4, 8 or 12 metric cards and use Compact, Standard or Focus density. Each density saves its own local card order.
- Open a metric card in a dedicated full-screen focus view.
- Choose one to four active data types independently for the shared health timeline, then compare their recent patterns alongside visual daily rings.
- Export a local PDF report with its own period, selected data types and theme. The save location is chosen explicitly.
- The overview uses bars for steps and energy, an area chart for sleep, and lines for other numeric values.

## Trends and focus

- Switch a selected metric between 7D, 15D, 30D, 3M, 6M and 1Y. In Beta 2.1.0, the menu beside those options offers calendar years and **All dates**. For long histories, the chart shows a bounded set of points that includes local highs and lows. Select a year to inspect individual days.
- View a factual comparison of the current period with the preceding one when enough local data is available.
- Use the local activity calendar for 1 week, 15 days, 4 weeks, 3 months, 6 months or 1 year. Click a day to see its local date and value.
- Trend notes report facts such as a local high value or the number of days with data; they do not rate health values.
- The full-screen focus view combines the selected metric's trend, period comparison and local calendar.

## Insights

- A local snapshot presents the latest local value and the number of local dates with values.
- Local coverage reports dates with and without values in the recent period.
- A recording pattern names the weekday with the most local entries. It describes recording frequency only.
- Insights are descriptive local summaries, never diagnoses or treatment recommendations.

## Appearance and local use

- Use the German or English interface.
- Use the native menu bar for import, the local PDF report, Design Studio and window controls; use the View menu to show or hide the sidebar.
- Choose Clear Glass, Midnight Glass, Aurora, Warmpaper or Black & White. Black & White uses macOS semantic colors and materials, follows the system appearance, and keeps cards and charts readable with neutral surfaces, colored metric accents and line styles. The app starts at 16:9 and remains freely resizable.
- In Design Studio, see the installed release and automatically check the public GitHub release list at every launch, daily, weekly or monthly, or check manually. A newer matching release is opened only after you choose its link.
- In Design Studio, open the German or English public manual separately, or use ChatGPT, Gemini or Claude to explain the matching manual from a general copied prompt. No imported or local health data is included.
- Guided empty states lead to Sources or local import when data or a selection is missing.
- The interface uses native glass surfaces and subtle animations while respecting the macOS reduced-motion preference.
- Interactive cards and charts are available as controls for macOS assistive technologies.

## Optional first-start help

- Open the matching public manual directly from the empty import screen.
- Optionally choose ChatGPT, Gemini or Claude for a first-start explanation. HealthAtlas copies a fixed, general question with the public manual link to the clipboard and opens the selected service only after your click.
- The prepared question never contains imported values or other local health data. You decide whether to paste it into the selected service.

## Privacy

- HealthAtlas uses no account, analytics, advertising, tracking or hidden cloud upload.
- An optional update check requests the public GitHub release list only; it never sends imported health values.
- Imported data remains in memory for the current app session. The app starts empty again after it is reopened.
- There is no direct HealthKit or cloud-service connection.
