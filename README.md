# OpenStats Studio — Public Beta

A local-first desktop statistics application. Prepare data, run analyses, review
structured results and produce report-ready output in one workspace — on your own
machine, without sending datasets to a hosted service.

Built for researchers, students, analysts and educators.

---

## Download Beta 0.2.4

| Platform | Requirements | Download |
| --- | --- | --- |
| **macOS** | macOS 14+ · Apple Silicon | **[⬇ Download DMG](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.4-beta.1/OpenStats-Studio-Beta-0.2.4-macOS-Apple-Silicon.dmg)** · 338.2 MiB |
| **Windows** | Windows 10/11 · x64 | **[⬇ Download installer](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.4-beta.1/OpenStats-Studio-Beta-0.2.4-Windows-x64-setup.exe)** · 206.4 MiB |
| **Windows on ARM** | Windows 11 · ARM64 | **[⬇ Download installer](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.4-beta.1/OpenStats-Studio-Beta-0.2.4-Windows-ARM64-setup.exe)** · 205.5 MiB |

New here? Read **[what OpenStats Studio does](#what-openstats-studio-does)**, then follow the
**[install steps](#install)**. Windows and macOS both ask you to approve the app the first time
because the beta is not code-signed; the steps show exactly what to click.

Not sure which Windows build? **Settings → System → About → System type.**

<!-- Download links intentionally pin the release tag. GitHub's
     /releases/latest/ endpoint ignores prereleases, so a /latest/download/
     URL 404s while every release here is a prerelease. Update the tag in
     these three links when publishing a new beta. -->

[Release notes and checksums](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.4-beta.1)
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

The Study screen holds the study's overview, its analysis plan and a
Multiple testing tab that lists your recorded headline tests with raw, Holm
and Benjamini-Hochberg adjusted p-values.

### Chart Studio

Chart Studio makes publication figures from your data or from a result. The
gallery previews chart types with your own variables and suggests types that
suit them. Types range from histograms, box, violin and raincloud plots, bar,
scatter and line charts to heat maps, Sankey diagrams, treemaps, forest plots,
survival curves with numbers at risk, ROC curves and control charts.

All three studios share one layout: two rows of commands above the figure and
one settings pane on the left, with its sections as tabs above the figure (on
a narrow screen the pane becomes a sheet under the figure). You work on the
chart itself: click an element to select it and the left pane shows only its
settings; drag titles, legends and labels; double-click text to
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
- **Your own files:** Shapefiles (zipped or loose), GeoJSON, TopoJSON, KML and
  KMZ, GPX, WKT, GeoPackage and CSV with coordinates, reprojected to latitude
  and longitude on import from about 300 coordinate systems.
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

## What's new in Beta 0.2.4

Released 10 December 2026. This section lists what changed since Beta 0.2.3; the section above describes the whole program.

Beta 0.2.4 is an update to Beta 0.2.3. Chart Studio, Map Studio and Graph
Studio were rebuilt around one layout, Map Studio gained a large set of new
features, and public data series can now be combined into one dataset that
checks itself for updates and exports as code. Public data has no row caps
and 16 more sources, and Map Studio has many more base maps and overlays. Results and the rest of the
app were made quieter and more consistent, and time-series methods now read
quarterly, half-yearly and yearly dates correctly.

### One layout for the three studios

- **Settings in one place.** Chart Studio, Map Studio and Graph Studio each
  have two rows above the figure (the document row with Undo, Redo, Export,
  Save, Publish to Results and Add to Findings; and a row of section tabs) and
  one settings pane on the left showing the chosen section. Nothing sits to
  the right of the figure or under it. On a narrow screen, such as an iPad
  held upright, the pane becomes a sheet under the figure.
- **Finding a setting.** Tabs with many sections list them at the top, and a
  search can show only the settings you have changed.
- **Chart Studio.** Opening a dataset shows the gallery first, with a row to
  continue your last chart. A dated line or area chart opens as a finished
  time series: title from the dataset, the unit on the value axis (for
  example "Index, Sep 2025 = 100"), and up to five series named at their line
  ends instead of in a key. A chart can fill the window. Layers can be added
  on top of any chart (points, lines, smoothers, intervals, boxes, violins,
  text and reference lines), including error bars by design (SD, SE,
  confidence and prediction intervals, median and IQR). Every chart type
  draws its axes the same way, so the Axis settings apply everywhere. New:
  posterior interval plots for Bayesian results, Shape by on scatter
  charts, colour groups in the scatterplot matrix, and a source note under the
  figure that travels into every export. A chart can be saved as a reusable
  type and rebuilt on another dataset.
- **Graph Studio.** Network figures are ready for publication: arrows end at
  the node's edge, two-way ties curve apart, and labels, title and legend fit
  inside the figure. Five more layouts, notes you can place and resize on the
  canvas, and Publish to Results shows the styled network.

### Map Studio

- **Your own boundaries.** Shapefiles (zipped or as separate files),
  GeoJSON, TopoJSON, KML and KMZ, GPX, WKT and GeoPackage, reprojected from
  about 300 coordinate systems. States and provinces for every country,
  Australian council areas, SA4 regions and postcodes, and UK local authority
  districts now ship with the app.
- **Places by name.** A column of town and city names can be placed on the
  map offline, using a bundled list of about 34,000 places, with close
  spellings offered for review.
- **Classes you can see and edit.** A class editor over the distribution of
  values, with breaks you can drag or type, class counts, and new head/tail,
  geometric and defined-interval methods. Your own colour ramps and number
  formats.
- **More ways to show data.** Equal-area hexagon and square bins, clusters
  that split as you zoom, density surfaces for heat maps, line widths and
  symbol sizes read from a column, and side-by-side or difference maps that
  compare two layers.
- **Uncertainty and spatial statistics.** With a margin-of-error or
  standard-error column, less reliable places are drawn paler or hatched.
  Spatial statistics (such as Moran's I) read as a plain sentence with small
  tables.
- **Exploring.** Tooltips choose their own fields and can show a small chart
  of a place over time; pinned cards stay beside their place; the line above
  the map counts the selected places and rows.
- **Pages and exports.** A map is laid out on a page (A4, A3, Letter, 16:9,
  square or a custom size), with insets that are either a locator or a
  detail. SVG and PDF exports keep text as text; an atlas exports one page
  per value of a column. The map's credit names the data's source and the
  base map's required attribution.

### Combining public data series (new)

- **Combine list.** Next to **Add to project** in the public data browser,
  **Add to combine list** collects series from one or more sources.
- **Combine series.** Each series shows its frequency, unit, span and rows.
  Choose how to match them (by date, by date and place, or on columns you
  choose) and how to bring them to one frequency. A live summary shows the
  result's frequency, rows and span before you create it.
- **Readable results.** Period columns read as periods ("1948 Q3", "Aug
  1990", "2025–26"), in the Data Manager, in result tables and in charts.
  Variables get short plain names, and their units carry the base period
  ("Index numbers, Sep 2025 = 100").
- **Sources tab.** The Data Manager's Sources tab lists each series with its
  provider, retrieval date, span and state, and the steps that built the
  dataset in plain sentences.
- **Update checks.** When the project opens (once per session, only if
  downloads are allowed and you are online), the app checks whether newer
  data is available and says so. An update keeps earlier versions; results,
  charts and Findings made with older data are marked, and **Re-run all**
  re-runs them on the new data.
- **Code export.** A combined dataset exports as a ZIP with a commented
  Python script and a base R script that rebuild it, downloading the data
  from the source where the scripts can (ABS, RBA, ECB, BIS, IMF, Eurostat,
  World Bank, Our World in Data, WHO, UN SDG, DBnomics, FRED with your own
  key and others). Export says, for each source, whether its data travels
  with the code, is downloaded by the script, or neither.
- **Chart these series** opens Chart Studio with the line chart drawn.

### Time series

- Quarterly, half-yearly and yearly dates count as regular periods, so ARIMA
  on quarterly data no longer reports the data as irregularly spaced.
  Forecast evaluation, ARFIMA and decomposition accept these dates.
- Decomposition takes its seasonal period from the data's calendar when you
  leave it blank (12 for monthly, 4 for quarterly, 2 for half-yearly, 52 for
  weekly) and says which it used. Yearly data is refused for a seasonal split
  with a sentence that says why.
- Warnings from a model's estimation read as a sentence ("The ARIMA
  estimation reported: …").

### Results and naming

- **One header for every result** (title, Add to Findings and a menu), with
  quieter tables, data tables moved into the menu, a source note under each
  table and figure, and a mark on results made with older data, with
  **Re-run**.
- **Names.** A variable's label is shown exactly as written in the dataset
  and wins over its column name; a name you type for a chart layer wins over
  both. Variables without a label are shown with a readable form of their
  name. Matrix tables, heat maps and fit equations use the labels.

### Data

- Rows can be excluded, tagged and given a note from the Data Manager and
  from Results figures. This is recorded and can be undone, and earlier
  results are marked.
- **Tidy this for me** makes a messy file usable in one undoable step; wide
  layouts, numbered columns (score1, score2, …), missing-value codes such as
  9, 99 and 999, and repeated rows are offered as one-click changes. A sheet
  that holds several tables can be split into one dataset per table, and
  several files of the same kind can be stacked.
- The public data browser states each frequency's rows and span, chooses the
  longest history by default, and **Add to project** waits for the preview of
  the exact selection.
- The Windows app can connect to databases through an installed ODBC driver.

### Across the app

- **Home** is a start page: Continue lists the dataset in use and the
  project's recent results, unfinished setups, charts, maps and graphs.
- **One Study screen** with Overview, Analysis plan and Multiple testing
  tabs replaces Project setup and Study overview.
- **Sidebar** shortened from about 46 rows to about 20: the method categories
  fold under one entry, and Qualitative is one entry until a qualitative
  project is open.
- **One look throughout:** one top bar, one page header, one set of buttons
  and lists, nothing cut off at iPad sizes. Method setup shares one variable
  list with search and a type filter.
- **Power and sample-size calculators** run without a dataset; their results
  open in Results and can be saved.
- **Fixed:** the Public data list of sources could fail to load the first
  time it was opened (two requests arriving together at start-up). It now
  loads the first time.

### Fixes from tester feedback on 10 December

- **Results.** Each table and figure has its actions on a quiet row above
  it; the caption and the date sit on their own lines; standard errors print
  on their own line under the estimate. A fitted model has a visible **Save
  model** button, and the Models page lists fitted models with Save model
  beside each.
- **Results survive a reload.** Saved runs are now kept in the app's
  database instead of a small, size-limited store, which also made method
  setup fast again (it had slowed down as results piled up) and removed a
  storage error when saving charts. Results from Beta 0.2.3 are carried over
  when you first open 0.2.4.
- **Copy as image** gives the figure itself with a small margin, not the
  width of the page.
- **Reports.** Word, PDF and HTML reports print figure text at a readable
  size, and report files are named after the result's title.
- **Coefficient plots** from Results show the figure only by default; the
  estimate columns can be switched on.
- **One reporting style.** The APA and Econometrics switch is gone; number
  choices (decimals, significance stars, leading zero, standard errors in
  parentheses, thousands separators) are under **Settings › Numbers and
  tables**, and can be set per table. Projects that used the old styles open
  as before.
- **Chart Studio.** The Checks tab is gone; the Annotate list is not cut off
  on iPad; a failed save is said once beside Save, with **Try again**.
- **Map Studio.** Many more base maps (33, of which 4 work offline), sharp at
  every zoom, with switchable roads, borders and place names drawn over the
  map; place names are drawn above the data; the credit line is readable over
  satellite imagery; the locator inset works on US maps; every Size and Insets
  control changes the map. Annotate offers circles, polygons, freehand lines
  and curved arrows.
- **Methods.** Catalogue rows end with a clear open arrow. Setup defaults
  follow the chosen variables, and problems are explained in plain words
  before you press Run.
- **Sidebar** follows the order of research work: data, then analysis, then
  figures and write-up, with the Project log at the end.
- **Data Manager.** Plain wording in Outliers and History; a hand edit shows
  a mark and an Undo; Joins, Likert scale and Workflow templates are under
  More tools. **Shape data** now flags duplicate rows, impossible values,
  inconsistent spellings and mixed date formats. A condition builder filters
  rows, and text-cleaning steps (tidy spaces, change case, find and replace)
  were added.
- **Public data.** No row caps: large requests are fetched in parts, up to
  the limit of the device. Every selection ends in Import with a size
  estimate; region codes arrive on every row; UN Comtrade, WITS, Eurostat,
  OECD and the Philippine Statistics Authority fetch the full span; an empty
  result is explained instead of creating an empty dataset; when a choice has
  no data (for example a national total at small-area level) the app says so
  and offers a way forward. **16 more keyless sources** from Europe, Asia,
  Oceania and the Americas, with a Where list to find sources by region.
  Sources whose terms do not allow the data to be reused are refused with a
  sentence saying why.
- **Frequencies and crosstabs** list equal counts in value order and show
  value labels.
- **Code export.** The Python script repeats the new text-cleaning steps and
  Remove duplicates, and stops with a plain sentence naming any step it
  cannot repeat yet.

### Known limits in this beta

- **This is a test build.** All 531 analysis methods carry the Preview
  label: each has passed its own checks, but none has been through the full
  independent review a final release needs. Review important results
  independently and keep backups of your work.
- **Languages.** The interface can be switched between 22 languages, but
  about 7,400 interface strings are not yet translated and show in English,
  and every result sentence, table label and method name from the analysis
  engine is in English in every language.
- **The Windows installers were built by the automated build and not
  install-tested** on a Windows computer for this release. Their checksums
  were checked against the build.
- **The Mac app was smoke-tested by script, not clicked through.** Its
  signature, its start-up, its built-in engine and the method list were
  checked; the same interface was clicked through in a web browser.
- **Native Save dialogs and the iPad Files picker** were not exercised.
- **A very large public data import** (about 900,000 rows) blocks the app for
  about two minutes while it imports.
- **Copy as table** puts an apostrophe before negative numbers in some model
  statistics, so a spreadsheet reads them as text.
- **Upgrading keeps your results:** this was tested with a full Beta 0.2.3
  profile in an automated test, not on a real installed copy. Keep a copy of
  your project files before upgrading.
- **Coefficient plots** in Results leave some empty space at the right.
- **Not tried with live data in the app:** an update that brings a new
  period into a combined dataset, the stale marks it sets, **Re-run all**, and
  opening an earlier version. These passed automated tests.
- **Sources that need a key** have not been tested with real keys. FRED
  without a key, IMF DataMapper and a few others still refuse requests; the
  app says so plainly.
- **Database connections** have passed automated tests but have not been
  tried against a range of real servers; ODBC on Windows has not been tried
  with a real driver.

### Test results at the release commit

- **Interface tests:** 9,587 passed, 1 failed, 3 skipped; the one failure
  was a test still expecting old wording and was corrected afterwards.
  Three automated walk-throughs of the browser interface still describe an
  older layout and fail for that reason.
- **Engine tests:** the areas changed for this release were run in full:
  2,898 passed and 8 failed; 6 of those were export tests updated for the
  new report layout (they now pass), and 2 are record-keeping checks that
  failed before this release too. Public data and combined-data tests
  (852), code export (207) and the method sweep with outliers (802) all
  passed. The full engine suite was not re-run for this release.
- **Interface checks:** design checks and the chart, map and graph layout
  checks passed. A walk through the running interface at desktop and iPad
  sizes (an analysis, Save model, reports, Chart Studio, Data Manager, a
  2,215-row public data import, Map Studio with satellite base maps,
  drawings and exports) passed.
- **Packaged Mac app (by script):** the disk image's signature checks out;
  the app starts its built-in engine in about 4 seconds; the engine answers,
  lists all 531 methods with the same labels as the source, measures a
  distance on the map, and lists 85 public data sources. The interface
  type checks and the Map Studio tests (710) pass from a clean copy of the
  release source.

Full detail is in **[RELEASE_NOTES.md](RELEASE_NOTES.md)**.

### Earlier betas

| Version | Highlights |
| --- | --- |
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

- "x64-based processor" (most PCs): download `OpenStats-Studio-Beta-0.2.4-Windows-x64-setup.exe`
- "ARM-based processor" (Snapdragon and similar): download `OpenStats-Studio-Beta-0.2.4-Windows-ARM64-setup.exe`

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

**1. Download** `OpenStats-Studio-Beta-0.2.4-macOS-Apple-Silicon.dmg`. If Safari asks whether to allow downloads from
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
also on the [release page](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.4-beta.1)). If the value you get is different,
delete the file and download it again.

- **Windows**, in Command Prompt (replace the file name if you downloaded the
  ARM64 installer):

  ```bat
  certutil -hashfile "%USERPROFILE%\Downloads\OpenStats-Studio-Beta-0.2.4-Windows-x64-setup.exe" SHA256
  ```

- **Mac**, in Terminal:

  ```bash
  shasum -a 256 ~/Downloads/OpenStats-Studio-Beta-0.2.4-macOS-Apple-Silicon.dmg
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

