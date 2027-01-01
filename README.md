# OpenStats Studio — Public Beta

A local-first desktop statistics application. Prepare data, run analyses, review
structured results and produce report-ready output in one workspace — on your own
machine, without sending datasets to a hosted service.

Built for researchers, students, analysts and educators.

---

## Download Beta 0.2.11

| Platform | Requirements | Download |
| --- | --- | --- |
| **macOS** | macOS 14+ · Apple Silicon | **[⬇ Download DMG](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.11-beta.1/OpenStats-Studio-Beta-0.2.11-macOS-Apple-Silicon.dmg)** · 372.4 MiB |
| **Windows** | Windows 10/11 · x64 | **[⬇ Download installer](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.11-beta.1/OpenStats-Studio-Beta-0.2.11-Windows-x64-setup.exe)** · 236.6 MiB |
| **Windows on ARM** | Windows 11 · ARM64 | **[⬇ Download installer](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.11-beta.1/OpenStats-Studio-Beta-0.2.11-Windows-ARM64-setup.exe)** · 235.6 MiB |

New here? Read **[what OpenStats Studio does](#what-openstats-studio-does)**, then follow the
**[install steps](#install)**. Windows and macOS both ask you to approve the app the first time
because the beta is not code-signed; the steps show exactly what to click.

Not sure which Windows build? **Settings → System → About → System type.**

[Release notes and checksums](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.11-beta.1)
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
One **Combine** page joins datasets by matching rows on key columns, stacks
rows, or puts series side by side by date across monthly, quarterly and
yearly data, including financial years against calendar years.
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
need a free key from the provider; you add it in Settings. **My sources** lets
you add your own data source by its web address, map its columns and save it.

**Databases.** You can browse and query PostgreSQL, MySQL and MariaDB, SQL
Server, SQLite and DuckDB: pick tables and columns, build a filter or write
SQL, preview, and import the result. Database files are opened read-only.

### Methods

OpenStats Studio offers **569 analysis methods in 32 families**, from the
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
a setup that cannot run, with a plain reason. Methods with one outcome can be
run for several outcomes in one step, with the results grouped together.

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
- **Change and re-run.** Every result has a button that opens its settings as
  they were. Change one and run again; the new result says what changed, and a
  report that uses it can be brought up to date in one step.
- **Working with runs.** Run by group, pin runs, choose 0 to 12 decimal places
  per column, table or everywhere, and compare fitted models on the Models
  screen.
- **The code behind it.** Most results give a short script in Python and R that
  repeats the calculation on your file.

The Study screen holds the study's overview, its analysis plan and a
Multiple testing tab that lists your recorded headline tests with raw, Holm
and Benjamini-Hochberg adjusted p-values.

### Chart Studio

Chart Studio makes publication figures from your data or from a result. The
gallery previews chart types with your own variables and suggests types that
suit them. Types range from histograms, box, violin and raincloud plots, bar,
scatter and line charts to heat maps, Sankey diagrams, treemaps, forest plots,
survival curves with numbers at risk, ROC curves and control charts.

All three studios share one layout: commands above the figure and one settings
pane on the left, its sections listed with icons (on a narrow screen the pane
becomes a sheet under the figure). You work on the
chart itself: click an element to select it and the left pane shows only its
settings; drag titles, legends and labels; double-click text to
edit it; drag the ends of an axis to change its range. Layers add reference
bands, rug marks, marginal distributions, error bars, significance brackets and
zoom insets. Most chart types take several variables at once, on one chart
with a key or in panels, one per variable, with points, fit lines with their
equations, smoothers and bands drawn for each. Charts can be split into small
multiples or given a second y axis.
Axes can be log, square-root, reversed or broken, with date ticks and number
formats.

Curated themes include journal-style, minimal, presentation, high-contrast
dark and print grayscale looks. A palette editor shows how colours appear with
common colour-vision deficiencies. You can save your own themes and
templates, set a project default theme and apply a theme to every chart.
Version history keeps named snapshots, and every edit can be undone.

Charts, maps and graphs can be animated over time, with pins, captions and your
own pace, and saved as a film. Icons can move along a path or stand still.

Charts export to PNG, JPG, TIFF, SVG, PDF and EPS, with size presets for
journal single, 1.5 and double columns, a full page and a 16:9 slide. You can
also copy a chart as SVG or PNG, export its data as CSV, and send it to
Findings.

### Map Studio

Map Studio makes maps from your data. Choose a column with place names, codes
or coordinates and the map appears. It recognises country names and ISO codes,
US states and county FIPS codes, other first-level regions, latitude and
longitude pairs and WKT geometry. Names that do not match are listed for
review, with suggested matches, and you can fix the rest with a search; the
fixes are saved with the project.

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
- **Your own files:** Shapefiles (zipped or loose), GeoJSON, TopoJSON, KML and
  KMZ, GPX, WKT, GeoPackage and CSV with coordinates, reprojected to latitude
  and longitude on import from about 300 coordinate systems.
- **Live and geological data:** live sources can be kept up to date on the map,
  and there are charts for geology and mining.
- **From Results:** local Moran clusters, hot spots and geographically
  weighted regression results open in Map Studio with one button.

Maps are laid out on a page (A4, A3, Letter, slide or your own size) and
export to PNG at a stated width, SVG and PDF with text kept, and GeoJSON with
the joined data; an atlas exports one page per value of a column. They can be copied as an image or sent to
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
- **Export** to Word, PDF, Excel, LaTeX, HTML or Markdown, all blocks or only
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
are engineering checks. Most methods were also compared with R or another
reference program on test data. Every method is still marked Preview, so please
review important specifications and results yourself.

---

## What's new in Beta 0.2.11

Released 2 January 2027. This section lists what changed since Beta 0.2.10; the section above describes the whole program.

Mac and both Windows versions are at 0.2.11 again. Please update from any older beta: 0.2.11 corrects the calculations listed below.

If you come from 0.2.5 on Windows, this is a big step: the [version history](RELEASE_NOTES.md) also lists what 0.2.9 and 0.2.10 brought and corrected. Keep a copy of your project files before you update.

### New since Beta 0.2.10

- **Change and re-run.** Every result has a button that opens its settings as they were. Change one, run it, and the new result says what changed. In a report, "Update all" brings the heading, tables, predictions, figures and text up to date; your own words stay.
- **Sample size planning** for exact tests gives the first size that reaches the target and the size from which the power stays above it.
- **A forecast for every person** in models over time, with its interval.
- **Blanks inside a time series** are named with their row and date, or handled as the method allows. They are no longer skipped.

### Corrected since Beta 0.2.10

A project saved with an older beta marks the results that a correction affects. Most of these faults came to light in an independent check of the methods against R and other reference programs.

- **Time series:** blanks inside a series were skipped and the values around them treated as neighbours (VAR, GARCH, unit root tests, wavelets, autocorrelation and others). TBATS, exponential smoothing and some ARIMA models could stop before the best fit. Series with very large values lost digits in Granger causality, threshold models, unit root and cointegration tests. Seasonal adjustment left calendar and holiday effects in the adjusted series.
- **Regression discontinuity and kink:** the automatic bandwidths were not the ones they were named after.
- **Outliers:** the robust search could stop before it had found the tightest half of the data.
- **Q methodology:** weights, rotation and flagging of sorts.
- **Bayesian:** priors of linear regression, means and event rates depended on the unit of the data.
- **Instrumental variables and dynamic panels** with few clusters: intervals were too narrow.
- **Text:** contractions such as "didn't" were cut in two, phrases in dictionaries never matched, and sentiment scores missed some strengthening and softening words.
- **Networks:** density, eigenvector centrality and PageRank.
- **Surveys:** replicate weights are measured around the mean of the replicates unless you choose otherwise, as in R; bootstrap replicate weights, marginal effects with imputed data, and total columns of weighted tables.
- **Planning:** Cohen's kappa and Fisher's exact test; some sizes were one person too high; single points of some power curves.
- **Quality:** linearity studies follow CLSI EP06-A; run rules marked too many points; sigma from moving ranges was 0.03 % too high and reached over blank rows.
- **Mixed logit:** elasticities of attributes with negative values.
- **Intervals** from 80 to 499 random draws use 1,000 by default.

### Please note

- This is a beta. Every method is marked Preview; check important results with a second program.
- This beta stops working on 1 July 2027. Your project files stay yours and open in a newer beta.
- The app is not signed by Apple or Microsoft. The [install steps](https://github.com/odonnellmatt/openstats-studio-beta#install) show how to approve it.
- It was tested by program. The Mac version was started from the finished file. The Windows versions were built by program and have not been opened by hand.

### Known limits

- TBATS can have several nearly equally good fits. The result says when its search may have stopped before the best one.
- Models over time and test scoring models can show a table with only a technical remark when the data leave nothing to estimate, for example when everyone gave the same answers.
- Series in the thousands of millions that move only by units can still lose digits, or be refused, in VAR, VECM, ARDL, panel VAR and threshold models. Subtract a round number first.
- An odds ratio for a very small unit, such as one dollar of income, can show as 1.000. Use a larger unit, such as thousands.
- A predictor called exactly "const" has to be renamed before follow-up tests.
- Process capability for fitted lognormal or Weibull data: the interval is still somewhat too narrow.
- Text columns with only ambiguous dates are read month first, with a warning.
- Exported scripts draw no figures.

Full detail is in **[RELEASE_NOTES.md](RELEASE_NOTES.md)**.

### Earlier betas

| Version | Highlights |
| --- | --- |
| **0.2.10** | Mac only. 38 more methods (569 in all); descriptive tables and frequencies; suggested next steps; figures for most methods; charts for geology and mining; a handbook |
| **0.2.9** | Mac only. Animated charts, maps and graphs; Python and R scripts for results; 0 to 12 decimal places; one page layout for screen and every export |
| **0.2.5** | Several variables per chart; one Combine page for joining datasets; many methods for several outcomes at once; maps by variable; smaller project files |
| **0.2.4** | Chart, Map and Graph Studio rebuilt around one layout; many more Map Studio features and base maps; public data series combined into one dataset with update checks and code export |
| **0.2.3** | Public and financial data from about 70 sources, database connections (PostgreSQL, MySQL and MariaDB, SQL Server, SQLite, DuckDB) and Shape data for messy files |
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

- "x64-based processor" (most PCs): download `OpenStats-Studio-Beta-0.2.11-Windows-x64-setup.exe`
- "ARM-based processor" (Snapdragon and similar): download `OpenStats-Studio-Beta-0.2.11-Windows-ARM64-setup.exe`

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

**1. Download** `OpenStats-Studio-Beta-0.2.11-macOS-Apple-Silicon.dmg`. If Safari asks whether to allow downloads from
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
also on the [release page](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.11-beta.1)). If the value you get is different,
delete the file and download it again.

- **Windows**, in Command Prompt (replace the file name if you downloaded the
  ARM64 installer):

  ```bat
  certutil -hashfile "%USERPROFILE%\Downloads\OpenStats-Studio-Beta-0.2.11-Windows-x64-setup.exe" SHA256
  ```

- **Mac**, in Terminal:

  ```bash
  shasum -a 256 ~/Downloads/OpenStats-Studio-Beta-0.2.11-macOS-Apple-Silicon.dmg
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

