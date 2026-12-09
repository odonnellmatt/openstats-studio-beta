# OpenStats Studio — Public Beta

A local-first desktop statistics application. Prepare data, run analyses, review
structured results and produce report-ready output in one workspace — on your own
machine, without sending datasets to a hosted service.

Built for researchers, students, analysts and educators.

---

## Download Beta 0.2.3

| Platform | Requirements | Download |
| --- | --- | --- |
| **macOS** | macOS 14+ · Apple Silicon | **[⬇ Download DMG](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.3-beta.1/OpenStats-Studio-Beta-0.2.3-macOS-Apple-Silicon.dmg)** · 331.4 MiB |
| **Windows** | Windows 10/11 · x64 | **[⬇ Download installer](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.3-beta.1/OpenStats-Studio-Beta-0.2.3-Windows-x64-setup.exe)** · 199.9 MiB |
| **Windows on ARM** | Windows 11 · ARM64 | **[⬇ Download installer](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.3-beta.1/OpenStats-Studio-Beta-0.2.3-Windows-ARM64-setup.exe)** · 199.0 MiB |

New here? Read **[what OpenStats Studio does](#what-openstats-studio-does)**, then follow the
**[install steps](#install)**. Windows and macOS both ask you to approve the app the first time
because the beta is not code-signed; the steps show exactly what to click.

Not sure which Windows build? **Settings → System → About → System type.**

<!-- Download links intentionally pin the release tag. GitHub's
     /releases/latest/ endpoint ignores prereleases, so a /latest/download/
     URL 404s while every release here is a prerelease. Update the tag in
     these three links when publishing a new beta. -->

[Release notes and checksums](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.3-beta.1)
 · [All releases](https://github.com/odonnellmatt/openstats-studio-beta/releases)
 · [Version history](RELEASE_NOTES.md)

> **Prerelease software.** Please read the [beta notice](#beta-notice) before use.

---

## What OpenStats Studio does

OpenStats Studio is a desktop statistics application for researchers, students,
analysts and educators. You bring in a dataset, prepare it, run an analysis,
read structured results, make figures and maps, and write up what you found,
all in one project on your own computer. It runs on Mac and Windows.

There is no account to create, and you do not need Python, R or an internet
connection to run analyses.

### The workflow in one project

1. **Bring data in and prepare it**: import, check variables, clean and
   transform.
2. **Choose and set up a method**: assign variables to roles and set options.
3. **Read the results**: every successful run opens Results.
4. **Make figures** in Chart Studio, Map Studio and Graph Studio.
5. **Assemble findings** in the Findings Builder.
6. **Export and save** results, figures, reports, data and the whole project.

### Bringing data in

Import supports CSV and TSV, Excel (.xlsx, .xlsm, .xls, .xlsb), OpenDocument
spreadsheets (.ods), Parquet, Feather/Arrow, JSON and JSON Lines, SQLite files,
SPSS (.sav, .zsav, .por), Stata (.dta), SAS (.sas7bdat, .xpt) and EViews
workfiles (.wf1, .wf2). Seven sample datasets are included to try things out.

The Data Manager shows every variable with its type, labels and missing-value
codes. The Data Editor and Data preparation screens cover the usual cleaning
and transformation steps: recoding, computing new variables from expressions,
log, square-root, standardising and winsorising transforms, lags, differences
and growth rates, dummy variables, duplicate flags and joins between datasets.
Each step is recorded in the dataset's history. Outlier review lets you flag
and review unusual values before you analyse.

**Shape data** turns a messy file into a tidy table. It shows the raw grid of
cells, finds the header rows, the table region, column types, number and date
formats, and missing-value codes, and lists what it suggests with one-click
**Apply**. Every step can be undone, the steps can be saved as a recipe and
applied to next month's file, and refreshing a dataset never removes work you
did later in the Data Manager. It also reads awkward inputs: merged Excel
cells, fixed-width text, pasted tables, nested JSON, HTML and XML tables, and
tables in PDF files.

**Public and financial data.** Import has a browser for public statistics:
national statistical offices and central banks, international bodies (for
example the World Bank, OECD, IMF, ECB, Eurostat and the BIS), climate, health
and trade sources, and financial market prices, exchange rates and academic
factor data. You pick a source, a dataset, the dimensions and the period, see
a preview, and bring it in with a record of where it came from. Some sources
need a free key from the provider; you add it in Settings.

**Databases.** You can browse and query PostgreSQL, MySQL and MariaDB, SQL
Server, SQLite and DuckDB: pick tables and columns, build a filter or write
SQL, preview, and import the result. Database files are opened read-only.

### Methods

OpenStats Studio offers **531 analysis methods in 32 families**, from the
largest: panel data and causal econometrics; multivariate and scale analysis;
clinical and biomedical statistics; regression and econometric models; power
and sample size; quality, DOE and reliability; forecasting and volatility;
Bayesian analysis; survival analysis; survey and weighted analysis; machine
learning; nonparametric tests; time series analysis; descriptive and
exploratory statistics; text and content analysis; mixed and longitudinal
models; data quality, missingness and outliers; group comparisons; financial
statistics; exact and small-sample tests; diagnostics and assumption checks;
correlation and association; mixture and latent class models; post-hoc and
multiple comparisons; spatial analysis; equivalence and non-inferiority; graph
and network analysis; classification and prediction; resampling and
simulation; qualitative comparative and mixed methods; reporting and custom
tables; and guided analysis, a **Help me choose** guide that recommends
methods for your design and outcome.

Methods can also be reached by goal: describe, compare groups, correlation
and association, regression, Bayesian analysis, machine learning, graph and
network analysis, time series, survival, power and planning, quality and
diagnostics. Each method has a method card with its assumptions and
references. A setup screen lists the variable roles and options, and refuses
a setup that cannot run, with a plain reason.

A qualitative and mixed-methods workspace adds a codebook, coding, cases,
memos, queries, matrices and a qualitative report.

### What Results show

- **Tables that say what they are.** Each table has a title and a line naming
  the test, the outcome and when it was run, so a copied table still says
  where it came from. Notes under a table explain its scale, the kind of
  standard error, the confidence level and the null hypothesis where one is
  tested.
- **Diagnostics and plots.** Diagnostic tables carry a plain-language note,
  and the plots you ticked in Setup appear with the run.
- **Interpretation and next steps.** A short written reading of the main
  numbers and suggested follow-up checks.
- **Working with runs.** Edit the setup and re-run, run by group, pin runs,
  set table formatting per table, and compare fitted models on the Models
  screen.

The Study overview lists your recorded headline tests with raw, Holm and
Benjamini-Hochberg adjusted p-values.

### Chart Studio

Chart Studio makes publication figures from your data or from a result. The
gallery previews chart types with your own variables and suggests types that
suit them. Types range from histograms, box, violin and raincloud plots, bar,
scatter and line charts to heat maps, Sankey diagrams, treemaps, forest plots,
survival curves with numbers at risk, ROC curves and control charts.

You work on the chart itself: click an element to select it and the inspector
shows only its settings; drag titles, legends and labels; double-click text to
edit it; drag the ends of an axis to change its range. Layers add reference
bands, rug marks, marginal distributions, error bars, significance brackets and
zoom insets. Charts can be split into small multiples or given a second y axis.
Axes can be log, square-root, reversed or broken, with date ticks and number
formats.

Curated themes include journal-style, minimal, presentation, high-contrast
dark and print grayscale looks. A palette editor shows how colours appear with
common colour-vision deficiencies. You can save your own themes and
templates, set a project default theme and apply a theme to every chart.
Version history keeps named snapshots, and every edit can be undone.

Charts export to PNG, JPG, TIFF, SVG, PDF and EPS, with size presets for
journal single, 1.5 and double columns, a full page and a 16:9 slide. You can
also copy a chart as SVG or PNG, export its data as CSV, and send it to
Findings.

### Map Studio

Map Studio makes maps from your data. Choose a column with place names, codes
or coordinates and the map appears. It recognises country names and ISO codes,
US states and county FIPS codes, other first-level regions, latitude and
longitude pairs and WKT geometry. Names that do not match are listed for
review, with suggested matches.

- **Boundaries and basemaps work offline.** World countries, first-level
  regions, US states and counties and Australian states are bundled, with
  Natural Earth basemaps in light, dark, muted and blank styles.
- **Layer types:** choropleth (quantile, equal interval, natural breaks,
  standard deviation, pretty, manual, unclassed, diverging and categorical),
  bivariate choropleth, proportional and graduated symbols, dot density,
  clustered points, heat maps, hexagon and grid bins, flow lines, routes, 3D
  extrusion, Dorling and tile-grid cartograms, small multiples and a time
  slider.
- **Projections:** Mercator, a 3D globe, Equal Earth, Natural Earth,
  Robinson, Winkel Tripel, Albers, Albers USA, Lambert and orthographic.
- **Map furniture:** title, editable legend with a histogram of the classes,
  scale bar, north arrow, locator inset, labels and callouts.
- **Exploring:** hover and pin details, select areas by box or lasso and tag
  or analyse the matching rows, search for places, measure distances and
  areas, and draw shapes. Buffer, dissolve, centroid and spatial-join tools
  are included.
- **Your own files:** GeoJSON, TopoJSON, zipped Shapefiles, KML, GPX and CSV
  with coordinates, reprojected to latitude and longitude on import.
- **From Results:** local Moran clusters, hot spots and geographically
  weighted regression results open in Map Studio with one button.

Maps export to PNG at up to 4x resolution, SVG, PDF with page-size presets,
and GeoJSON with the joined data. They can be copied as an image or sent to
Findings.

### Graph Studio

Graph Studio draws a network from columns that name the source and target of
each link, with optional weights. Choose a layout (spring, Kamada-Kawai,
circular, shell, spectral or multipartite), detect communities (Louvain,
greedy modularity or label propagation), colour nodes by community, and size
them by degree, strength, betweenness or PageRank. Graphs export as PNG or SVG,
node and edge tables export as CSV, and graphs can be sent to Findings.

### Findings Builder

The Findings Builder is a structured notebook inside your project, built from
the results you actually ran, so the write-up does not start from scratch.

- **Send results straight in.** From Results, Chart Studio, Map Studio or
  Graph Studio, send a table, chart, map, graph or interpretation to Findings,
  or import a whole session's outputs at once.
- **Write around your evidence.** Add headings, key-finding callouts, info and
  warning boxes, equations and free text. Each block can carry a caption,
  comment, limitations and follow-up note.
- **Provenance is recorded.** Each block stores the run, method, dataset,
  variables and time it came from. When you re-run an analysis, the block
  shows that an update is available and you choose whether to take it.
  Detach a block to keep it as a plain copy.
- **Keep editing in place.** Reorder by drag or keyboard, resize figures, and
  jump back to Chart Studio or Graph Studio to adjust a figure.
- **Export** to Word, PDF, PowerPoint, HTML or Markdown, all blocks or only
  the selected ones. Word, PDF and HTML exports use A4 pages by default, with
  US Letter available.

### Exports and projects

- **Results:** Word, PDF, HTML, Markdown, Excel, CSV, JSON, LaTeX or a ZIP
  bundle of the components; single tables to Excel or CSV.
- **Data:** CSV, TSV, Excel, Parquet, Feather, JSON, JSON Lines, SQLite,
  Stata and SAS XPORT, from the **Project** menu.
- **Projects** save to one `.osstudio` file with data, results, charts, maps,
  graphs, Findings and your figure and pane sizes, and reopen intact.

### What uses the internet

Nothing is sent anywhere unless you ask. These features can go online:

- **Online basemaps for maps** (street and tile maps from providers such as
  OpenFreeMap, OpenStreetMap and CARTO). The bundled offline basemaps are the
  default; an online basemap is loaded only after you approve it.
- **Public and financial data and databases.** These connect only when you
  use them. Public data downloads are off until you turn them on in Settings.
  Each download records the address, the retrieval time and a checksum. Keys
  you add are stored on your computer and are not shown back in full.

### Limits

OpenStats Studio is prerelease software. Features, project formats and outputs
may change, and defects may still be present. Automated tests check that each
method runs on sample data and that its output is laid out properly. These
are engineering checks, not independent statistical validation, so please
review important specifications and results yourself.

---

## What's new in Beta 0.2.3

Released 9 December 2026. This section lists what changed since Beta 0.2.2; the section above describes the whole program.

Beta 0.2.3 is an update to Beta 0.2.2. It adds three ways to bring data in: public and financial data
services, databases, and Shape data for messy files. The analysis methods,
Results, Chart Studio, Map Studio and Graph Studio are as they were in Beta
0.2.2; the navigation changed a little and one Findings Builder fault was fixed
(see Other changes).

### Public and financial data (new)

- **A data browser in Import data.** Choose a source by field or search across
  all of them, open a dataset, pick its dimensions, frequency and period, and
  see a live preview with a small trend line before you import.
- **About 70 sources.** Statistical data services used by many central banks
  and international bodies (ABS, OECD, Eurostat, ECB, BIS, IMF, UNICEF,
  ILOSTAT and others); US federal sources (FRED, BLS, BEA, Census, EIA, US
  Treasury, College Scorecard); national agencies and central banks (among
  them the RBA, UK ONS, Statistics Canada, Bank of Canada and Bank of England);
  the World Bank and other development, health, education and agriculture
  sources; DBnomics and open-data portals; climate, environment, clinical and
  trade sources (for example Open-Meteo, NASA POWER, NOAA, USGS, UN Comtrade
  and openFDA).
- **Financial data.** Market prices with a returns helper (Yahoo Finance),
  ECB exchange rates (Frankfurter), crypto prices (CoinGecko), Kenneth French
  factors, US Treasury yield curves and SEC EDGAR filings. Alpha Vantage,
  Tiingo and Nasdaq Data Link work with a free key. Terms of use are shown
  where a provider asks for them.
- **Keys.** Sources that need a free key ask for it where you need it, and
  keys can also be managed in **Settings → Public data**. **Save and test**
  says whether the key was saved and whether the provider accepted it. Saved
  keys are never shown back in full.
- **Where data came from.** Every import records the source, address,
  retrieval time and a checksum. The Data Manager shows this with a
  **Refresh** button that fetches the latest values.
- **Downloads stay off until you allow them** in Settings. When a provider
  refuses a request, the app says why in plain words, for example that the
  provider's security certificate could not be checked, rather than blaming
  your internet connection.

### Databases (new)

- **PostgreSQL, MySQL and MariaDB, SQL Server, SQLite and DuckDB.** Fill in a
  connection form, **Test** it, and save it to the connections list. SQLite
  and DuckDB files are opened read-only.
- **Browse and query.** See schemas and tables, pick columns, build a filter
  without writing SQL or write SQL yourself, preview the result, and import
  it. Long queries can be cancelled. An imported table remembers its query
  and can be refreshed.
- The database drivers are bundled with the app and listed in its software
  bill of materials. ODBC connections are not offered in this beta.

### Shape data (new)

- **For messy spreadsheets and text files.** Shape data shows the raw grid of
  cells and finds the header rows, the table region, column types, number and
  date formats (including thousands separators and local conventions) and
  missing-value codes.
- **Suggestions you can apply.** A ranked list of problems and suggestions,
  each with one-click **Apply**. **Apply all** keeps going past steps it
  cannot apply and tells you which it skipped and why.
- **Every step is undoable** and listed in order. Steps can be saved as a
  recipe and applied to a new file with the same layout. Stacking (wide to
  long) happens only when you ask for it.
- **Refresh is safe.** Refreshing a shaped dataset checks for changes in the
  source and never undoes work you did afterwards in the Data Manager,
  including variable labels, missing-value codes and outlier reviews.
- **More inputs.** Merged cells in Excel, OpenDocument spreadsheets, nested
  JSON and JSON Lines, HTML and XML tables, tables in PDF files, fixed-width
  and delimited text in any common encoding, compressed files, and pasted
  tables.
- **Large files** are streamed when they are committed.

### Other changes

- The Data Manager **History** shows shaping steps alongside the other
  changes to a dataset.
- A number shown with thousands separators in the preview is stored as a
  number, as the preview said. Spaces, no-break spaces and apostrophes used as
  thousands separators now import as numbers.
- Text columns holding decimals that have no declared type now show as Text
  until you set their type.
- Reshaping long to wide with **min** or **max** on a text column now stops
  with a clear error instead of guessing.
- When a refreshed dataset is compared with its source, cells a filter could
  not compare are now counted as type failures.
- **Navigation.** The left sidebar lists Results, Models, Analyses, Findings
  Builder and Project log under Workspace, straight after the Data Manager.
  The top bar marks the current page with an underline, and the Full width
  button has gone.
- **Fixed:** after typing in the Findings Builder, Analyze and the other pages
  could stop opening. They now open normally.

### Known limits in this beta

- **Public data sources were tested live only without keys.** On 9 December
  2026 every source that needs no key was tried once with a very small
  request; 28 returned data all the way through. Faults found then were fixed
  for ECB, Eurostat, IMF, ISTAT, the RBA, Socrata portals, UN Comtrade and
  openFDA. FRED without a key and IMF DataMapper still refuse requests from the
  app; the app now says so plainly. Some sources were checked only as far as
  their dataset lists. If a source fails for you, please report it.
- **Sources that need a key have not been tested with real keys.**
- **Database connections** have passed automated tests but have not been tried
  against a range of real servers.
- **Chart Studio and Map Studio** are unchanged from Beta 0.2.2.
- **The Windows installers were not install-tested before release.** They
  were built by the automated build, and their checksums were verified, but
  they were not installed and opened on a Windows computer first.
- **The Mac app was checked in parts.** Its signature, its start-up and an
  analysis run by its built-in engine were checked, and the same interface was
  clicked through in a web browser. That click-through was not repeated inside
  the installed Mac app.
- **Public data may fail to list its sources the first time.** When you first
  open Public data, the list of sources can fail to load once and then load
  when you try again. This comes from two requests arriving together at
  start-up. A fix will follow.

### Test results at the release commit

- **Interface tests:** 8,681 passed, 5 failed, 3 skipped. The 5 failures are
  tests that still describe an older layout (the Analyses list, the Findings
  Builder header and the Map Studio sidebar group that moved); the app
  behaves as intended.
- **Engine tests:** about 25,000 tests. Leaving aside 43 Bayesian tests that
  failed only because the test run was started without the setting the app
  itself uses (they pass with it, and the packaged app ran a Bayesian analysis
  correctly), about 25 still fail. Most are record-keeping checks: some
  methods are labelled Preview while their evidence records have not caught
  up, a register of independent checks is missing recently promoted methods,
  and two reference values are out of date. One check of how the test suite
  finds its own folder fails because of how macOS names its temporary folder;
  it was not examined further. None of these changes a result you see.
- **Packaged app:** the Mac engine passed its start-up and analysis checks,
  including a sampled Bayesian analysis.

Full detail is in **[RELEASE_NOTES.md](RELEASE_NOTES.md)**.

### Earlier betas

| Version | Highlights |
| --- | --- |
| **0.2.2** | Windows fix: the Windows builds of 0.2.0 and 0.2.1 could not load data; same features as 0.2.1 (Map Studio, 531 methods) |
| **0.2.1** | Published a few hours before 0.2.2 with the same features; replaced because its Windows build could not load data |
| **0.2.0** | 531 analysis methods across 32 families (up from 145); every table titled and described so it can be copied on its own; output options ticked in Setup reach the results for every method; eleven corrections to reported numbers (see the version history before reusing 0.1.x output) |
| **0.1.4** | Qualitative and mixed-methods research workspace; methodology transparency (method cards, citations, study record); reworked method setup; one column can no longer fill two roles in one analysis |
| **0.1.3** | Findings Builder; all 145 procedures verified against independent references (published critical-value tables, textbook examples, SciPy/statsmodels/scikit-learn/linearmodels/arch), correcting Grubbs, ADF/KPSS, ARIMA drift, sphericity, Mardia and more; mistyped options refused rather than silently ignored |
| **0.1.2** | Standard regression output (coefficients + fit statistics, equation, ANOVA); plain-language **Note** column on every diagnostic; content-sized tables; exports matching the screen; independent map layers; reworked Chart Studio ribbon |
| **0.1.1** | First Windows builds (x64 and ARM); resizable, persistent Results columns; genuine `.docx` export; cleaner equations; help in every dialog; cancellable Graph Studio |
| **0.1.0** | First public build (macOS); then Bayesian estimation and MCMC, ML workbenches, network analysis, Graph Studio and the map document model |

Full history: **[RELEASE_NOTES.md](RELEASE_NOTES.md)**

---

## Install

The beta is free to try. It is **not code-signed**, so Windows and macOS both
treat it as an app from an unknown developer and ask you to approve it. That is expected. The steps
below show each message you will see and exactly what to click. It takes about
two minutes. You do not need Python, R or an administrator account.

### Windows 10 and 11

**1. Pick the right installer.** Open **Settings → System → About** and read
**System type**:

- "x64-based processor" (most PCs): download `OpenStats-Studio-Beta-0.2.3-Windows-x64-setup.exe`
- "ARM-based processor" (Snapdragon and similar): download `OpenStats-Studio-Beta-0.2.3-Windows-ARM64-setup.exe`

**2. Keep the download if your browser warns about it.**

- **Microsoft Edge** may say the file "isn't commonly downloaded". Hover over
  the download, click the **three dots (…)**, choose **Keep**, then
  **Show more**, then **Keep anyway**.
- **Chrome** may say the file "is not commonly downloaded and may be
  dangerous". Click the arrow next to the message and choose **Keep**, or open
  **Downloads** (Ctrl + J) and choose **Keep dangerous file**.
- **Firefox** normally saves the file without a warning.

Until you choose **Keep**, Edge and Chrome leave the file in your Downloads
folder under a name like `Unconfirmed 123456.crdownload`, and it cannot be
opened. That file is the complete download waiting for your decision. Do not
rename it: go back to the browser, open **Downloads** (Ctrl + J) and choose
**Keep** as above. The file then gets its proper name ending in `-setup.exe`.

**3. Run the installer and approve the Windows warning.** Double-click the
downloaded file. Windows shows a blue box titled **"Windows protected your
PC"**, with the publisher listed as "Unknown publisher".

1. Click **More info** (the small link under the text).
2. Click **Run anyway** (the button that appears at the bottom).

**4. Follow the installer.** Choose **Next** and **Install**. It installs for
your Windows user only, so it does not normally ask for an administrator
password. On Windows 10, the installer may download Microsoft's WebView2
component the first time; let it finish (this needs an internet connection
once). Windows 11 already includes it.

**5. Start OpenStats Studio** from the Start menu. The first start takes a
little longer while the analysis engine loads.

**If something blocks you**

| What you see | What to do |
| --- | --- |
| The blue box has no **Run anyway** button | Right-click the downloaded file, choose **Properties**, tick **Unblock** at the bottom of the **General** tab, click **OK**, then run it again. |
| "Smart App Control blocked an app that may be unsafe" (some Windows 11 PCs) | Smart App Control blocks every unsigned app and has no "run anyway" option. It can only be turned off for the whole PC (**Windows Security → App & browser control → Smart App Control settings**), and Windows does not let you turn it back on without resetting the PC. We suggest using a different PC for this beta rather than turning it off. |
| Your antivirus removes or quarantines the file | Check the file against the checksum below. If it matches, restore the file from **Windows Security → Virus & threat protection → Protection history** (or your antivirus's quarantine list) and run it again. |
| A work or university PC refuses to install | Managed PCs often block unsigned apps. Ask your IT team, or use a personal PC. |
| Windows Firewall asks about the analysis engine | You can choose **Cancel**. The engine only talks to the app on your own computer and does not need network access. |

### Mac (Apple Silicon: M1 or later, macOS 14 or later)

**1. Download** `OpenStats-Studio-Beta-0.2.3-macOS-Apple-Silicon.dmg`. If Safari asks whether to allow downloads from
GitHub, choose **Allow**.

**2. Open the downloaded file** and drag **OpenStats Studio** onto the
**Applications** folder in the window that appears. If an older version is
there, choose **Replace**. Your projects are not affected.

**3. Open the app once so macOS records it.** Open **Applications** and
double-click **OpenStats Studio**. macOS stops it with a message that it could
not verify the app (the wording depends on your macOS version, for example
"Apple could not verify 'OpenStats Studio' is free of malware"). Click **Done**
(or **Cancel**). Do **not** click **Move to Bin**.

**4. Approve the app in System Settings.**

1. Open the **Apple menu → System Settings → Privacy & Security**.
2. Scroll down to the **Security** section. You will see a line saying
   **"OpenStats Studio" was blocked to protect your Mac**.
3. Click **Open Anyway** next to it.
4. Enter your Mac password or use Touch ID when asked.
5. In the last dialog, click **Open Anyway** (or **Open**).

macOS remembers this, so the app opens normally from then on. The first start
takes a little longer while the analysis engine loads.

On macOS 14 you can use a shortcut instead of steps 3 and 4: in
**Applications**, hold **Control** and click **OpenStats Studio**, choose
**Open**, then click **Open** in the dialog.

**If macOS says the app "is damaged and can't be opened"**, or there is no
**Open Anyway** button, use Terminal instead. Open the **Terminal** app (press
⌘ Space, type `Terminal`, press Return), paste this line and press Return:

```bash
xattr -dr com.apple.quarantine "/Applications/OpenStats Studio.app"
```

Nothing is printed when it works. The command only removes the "downloaded from
the internet" tag that macOS adds to the app; it does not change the app or any
security setting. Then open OpenStats Studio from Applications.

**The first time you open or save a file**, macOS may ask whether OpenStats
Studio can access your Documents, Desktop or Downloads folder. Choose **Allow**
for the folders where you keep your data.

Intel Macs and macOS 13 or earlier are not supported in this beta.

### Optional: check your download

Each file has a published SHA-256 checksum ([SHA256SUMS.txt](SHA256SUMS.txt),
also on the [release page](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.3-beta.1)). If the value you get is different,
delete the file and download it again.

- **Windows**, in Command Prompt (replace the file name if you downloaded the
  ARM64 installer):

  ```bat
  certutil -hashfile "%USERPROFILE%\Downloads\OpenStats-Studio-Beta-0.2.3-Windows-x64-setup.exe" SHA256
  ```

- **Mac**, in Terminal:

  ```bash
  shasum -a 256 ~/Downloads/OpenStats-Studio-Beta-0.2.3-macOS-Apple-Silicon.dmg
  ```

### Updating and removing

- **Update:** install the new version over the old one. Saved projects stay
  where you saved them. On Windows you will see the same warnings again; on a
  Mac you approve the new version once more in **Privacy & Security**.
- **Updating on Windows:** the installer says an older version is installed
  and offers **Uninstall before installing**. Keep that choice and click
  **Next**, then **Uninstall**. Leave **Delete the application data**
  unticked, click **Close** when it finishes, and carry on with **Next**.
- **Remove on Windows:** **Settings → Apps → Installed apps → OpenStats Studio
  → Uninstall**.
- **Remove on Mac:** drag OpenStats Studio from Applications to the Bin.

---

## Beta notice

This is prerelease software provided for evaluation. Features, project formats
and outputs may change, and defects may still be present.

- Do not rely on the beta as the sole copy of important work; keep backups.
- Independently review statistical specifications and important conclusions.
- Do not use it as the only basis for safety-critical, clinical, legal or
  financial decisions.
- There is no automatic update channel yet.

The macOS build is ad-hoc signed and **not Apple-notarised**; the Windows
installers are **not code-signed**. Both will therefore be blocked by the
operating system on first run, and clearing that block takes a deliberate manual
step — see [Install](#install). Confirm the published SHA-256 before you take it,
and do not bypass the warning if the checksum differs.

---

## Feedback

Please use this repository's **[Issues](https://github.com/odonnellmatt/openstats-studio-beta/issues)**
for beta feedback. Helpful reports include:

- your operating system version and device model
- what you were trying to do
- what you expected and what actually happened
- steps to reproduce, using non-confidential data

Please do not attach confidential datasets, personal information or private
project files to a public issue.

---

## Source

This repository is a download and feedback page only; it does not contain
application source code.

---

## Screenshots

### Data view
<img width="1796" height="1060" alt="Screenshot 2026-07-21 at 9 29 32 pm" src="https://github.com/user-attachments/assets/af546fb6-c543-4e6e-8dcb-512bc588580e" />

### Method catalogue
<img width="1796" height="1125" alt="Method catalogue" src="https://github.com/user-attachments/assets/be1b73c1-1f96-495c-9540-e3cba980ff96" />

### Configuring an analysis (multiple linear regression)
<img width="1793" height="1057" alt="Screenshot 2026-07-21 at 9 30 10 pm" src="https://github.com/user-attachments/assets/2c52406a-a09e-4619-8cb8-ff5f2b389702" />

### Results output
<img width="1795" height="1060" alt="Screenshot 2026-07-21 at 9 31 01 pm" src="https://github.com/user-attachments/assets/53f714a2-5ef5-4bed-80e6-05561ccc2435" />

### Findings Builder
<img width="1795" height="1059" alt="Screenshot 2026-07-21 at 9 35 13 pm" src="https://github.com/user-attachments/assets/a2bf2252-14c1-4a26-b812-d4d07c010212" />

### Chart gallery
<img width="1791" height="1054" alt="Screenshot 2026-07-21 at 9 31 37 pm" src="https://github.com/user-attachments/assets/1373a042-d728-44ce-9a16-fcafbd0fb1c1" />

