# OpenStats Studio — Public Beta

A local-first desktop statistics application. Prepare data, run analyses, review
structured results and produce report-ready output in one workspace — on your own
machine, without sending datasets to a hosted service.

Built for researchers, students, analysts and educators.

---

## Download Beta 0.2.10 (Mac) and 0.2.5 (Windows)

| Platform | Requirements | Download |
| --- | --- | --- |
| **macOS** | macOS 14+ · Apple Silicon | **[⬇ Download DMG](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.10-beta.1/OpenStats-Studio-Beta-0.2.10-macOS-Apple-Silicon.dmg)** · 371.9 MiB · Beta 0.2.10 |
| **Windows** | Windows 10/11 · x64 | **[⬇ Download installer](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.5-beta.1/OpenStats-Studio-Beta-0.2.5-Windows-x64-setup.exe)** · 209.8 MiB |
| **Windows on ARM** | Windows 11 · ARM64 | **[⬇ Download installer](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.5-beta.1/OpenStats-Studio-Beta-0.2.5-Windows-ARM64-setup.exe)** · 208.9 MiB |

New here? Read **[what OpenStats Studio does](#what-openstats-studio-does)**, then follow the
**[install steps](#install)**. Windows and macOS both ask you to approve the app the first time
because the beta is not code-signed; the steps show exactly what to click.

Not sure which Windows build? **Settings → System → About → System type.**

<!-- Download links intentionally pin the release tag. GitHub's
     /releases/latest/ endpoint ignores prereleases, so a /latest/download/
     URL 404s while every release here is a prerelease. Update the tag in
     these three links when publishing a new beta. -->

[Release notes of 0.2.10 for Mac](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.10-beta.1)
 · [Release notes of 0.2.5 for Windows](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.5-beta.1)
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

## What's new in Beta 0.2.5

The Mac version is newer than this section: what changed in 0.2.10 is in the **[version history](RELEASE_NOTES.md)**.

Released 12 December 2026. This section lists what changed since Beta 0.2.4; the section above describes the whole program.

Beta 0.2.5 is an update to Beta 0.2.4. Most charts now take several
variables at once, datasets are joined from one Combine page, many methods
can be run for each of several outcomes in one step, and Map Studio can draw
one map per variable and recognise place names in your data. Large datasets draw and save much faster, and project
files are much smaller. The qualitative workspace was rebuilt, several
methods gained options, and faults found in testing on the iPad and the Mac
were fixed.

**Projects saved by this build use project format 5 and do not open in Beta
0.2.4 or earlier.** Beta 0.2.4 says so when you try, rather than opening the
file. Projects from earlier betas open in 0.2.5 as before. Keep a copy of
your project files before upgrading.

### Several variables on one chart

- **20 chart types take several value variables:** line, area, bar, stacked
  bar, scatter, histogram, density, frequency polygon, box plot, violin,
  raincloud, ridgeline, probability plot, Mean ± CI, pie, donut, waffle,
  dose–response, ROC and control charts. Tap or click a variable to add it
  or remove it; the first variable is no longer replaced.
- The variables can share one chart with a key, or be drawn as **Panels**,
  one per variable. Line and area charts can put a variable on a **right
  axis**. Histograms and frequency polygons can use one set of bins for all
  variables or each variable's own.
- Means, medians, fitted lines and other layers are drawn per variable and
  named in the key. A panel's n counts the values it draws.
- A chart's caption names the statistic it shows (for example Spearman's rho
  or Kendall's tau on a correlation heat map, or "Mean of income" on a line
  chart).
- A legend that cannot fit shows the entries that fit and says how many are
  not shown; the Legend tab names them.
- Chart Studio's Data tab has a row filter (for example year = 2019).
- **Layers** (points, fit lines with their equations, smoothers and bands)
  can be added to every chart kind that can show them, for each variable.
- Fit statistics on large scatter plots are computed from all rows, not
  only the points drawn, and state the n they use.
- Chart and map kinds are listed with the most-used first.

### Combine

- **One Combine page** for joining data, opened from the Data Manager
  header, Home and the top of the Transform list: **Match rows** (join on
  key columns), **Stack rows** (append) and **Side by side by date**. The
  page suggests the key columns and says how many rows matched.
- **Side by side by date** joins monthly, quarterly and yearly data,
  including financial years against calendar years: a financial year is
  matched to the calendar year it ends in, and you can choose otherwise.
- Combined public data series are named by what tells them apart (for
  example cpi_sydney, cpi_melbourne and cpi_australia instead of cpi,
  cpi_abs and cpi_abs_2), with labels such as "All groups CPI · Sydney".
  Names and labels can be edited on the Combine series page.
- **Add series…** adds a series to an existing combined dataset as a new
  version; **Add from this project…** adds a dataset already in the project.

### Run for each outcome

- Methods with one outcome variable (212 of the 531) can be run for several
  outcomes in one step from Analyse. The results appear as one group in
  Results, with a compact table across outcomes and a sentence noting that
  the p-values are not adjusted for the number of outcomes.
- Group comparisons state one direction of difference for every outcome
  (for example "Difference: Female − Male, the same for every outcome").
- Logistic, probit, Firth and the proportions TOST accept a yes/no outcome
  and say which value is modelled.

### Several columns at once

- 28 Data Manager transformations that work on one column can now
  be applied to several columns in one step; the summary lists the columns
  in the order they will be changed.

### Maps by variable

- Map Studio small multiples can be split by **Variables** (2 to 16 numeric
  columns, one map each) as well as by a category. The colour scale is
  either shared, with one key, or per map, and a line says which.
- Point maps in small multiples draw each place from that panel's own rows,
  and the key counts what is drawn ("6,000 rows drawn as 948 places; rows
  close together share one symbol").
- Base maps: seven street styles that can be edited (colours, labels,
  roads), opacity, grey, brightness and contrast for satellite and other
  picture base maps, and street maps exported to SVG and PDF as vectors.
- Exports at an exact size in millimetres (with common journal widths), and
  PDFs of maps on an online base keep their text as text.
- **Place names in your data.** Map Studio recognises countries, states,
  counties and cities in a column, shows what it matched, and lets you fix
  the rest with a search. Fixes are saved with the project.
- World maps have a **Flat | Globe** choice; new maps start flat.

### Large data

- Charts with more than 4,000 marks draw the marks as one picture inside
  the figure, so a 20,000-row scatter with three variables no longer freezes
  the app. Exports carry the same picture, and say so.
- Dot plots of large samples group nearby values (the note under the figure
  says how many values each dot stands for); samples of up to 300 values keep
  every dot. Opening a Results group of large t-tests no longer pauses.
- **Plot every point** draws datasets of up to 100,000 rows; the note under a
  sampled chart says why it was sampled.
- A newer chart request now stops the one it replaces, so changing a slow
  chart no longer waits for the old one.

### Project files

- Project files are much smaller and save and open faster. Results no longer
  carry several copies of their row lists and model data. For example, a
  50,000-row dataset with 60 results saved to about 4.4 MB in 13.5 seconds;
  a project of 8 datasets and 60 results that the iPad could not save in
  Beta 0.2.4 now saves.
- A project whose results include a chart equation now saves.

### Public data

- **Panes that can be hidden and resized.** Each side pane (Sources,
  Datasets) has a header row with its name and a **Hide** button. A hidden
  pane becomes a narrow strip with its name written on it; tap it to bring
  the pane back at its last width. Drag the line between panes, with a
  finger or the pointer, to change their widths; the widths are remembered.
  The same Hide control is now used for side panes across the app.
- **My sources:** you can add your own data source by its web address,
  check it, map its columns, preview it and save it.
- Import and preview carry on when the iPad is rotated or the window is
  resized.
- **"Last N years" now ends at the To date shown.** Before, some sources
  (for example IMF World Economic Outlook and DBnomics) ran the period on
  into future years; **All** and **Refresh** still run to the latest period.
- **Five sources are no longer offered:** Yahoo Finance, Alpha Vantage,
  Open-Meteo, FAOSTAT bulk downloads and the WHO Global Health Observatory,
  because their terms do not allow use in a commercial product. Data you
  imported from them stays in your projects; refreshing it says the source
  is not available in this version.

### Methods

- Logistic, probit, Poisson and negative binomial regression: robust and
  clustered standard errors, case weights, and an exposure for count models;
  these export as R, Python and Stata code.
- Clustered standard errors for difference-in-differences and IV/2SLS.
- One-way ANOVA: Welch's F, and Tukey, Games-Howell or pairwise t
  comparisons with Bonferroni or Holm. Repeated-measures ANOVA takes a
  between-subjects factor (mixed ANOVA).
- Exploratory factor analysis: oblimin and promax rotations, with pattern
  and structure matrices and factor correlations.
- Crosstabs: row, column and total percentages, expected counts and adjusted
  residuals under each count. Descriptive statistics: a choice of
  statistics, including trimmed means, geometric means and the mode.
- Findings for many models now say what was fitted on how many rows and give
  the main estimates with intervals.
- **Updating Findings.** After you change an option and run again, the
  update applies to the whole result, offers any tables the newer run adds,
  and marks parts the newer run no longer has.
- A one-way ANOVA run with Welch chosen now states Welch's F and its p in
  its sentences and summary (the tables were already right).
- The Results list names every term of a model, including categorical
  predictors and interactions.

### Changes to reported results

- **p-values print in one style:** 0.254, < 0.001 and > 0.999 (before:
  0.2538 and < .0001). The full value is kept for copying.
- Options that must be whole numbers (for example the number of components
  in PCA, or N per group in a power calculation) refuse a fraction with a
  sentence naming the option, instead of rounding it silently.
- Regression, factorial ANOVA and ARIMA refuse an outcome or series that has
  the same value in every row, instead of printing meaningless statistics.
  Logistic regression refuses predictors whose scales differ too much to fit
  reliably, and ARIMA refuses a fit that does not converge to finite values.
- Correlations with a constant variable are left blank with a note.
  Crosstabs treat blank labels as missing. Kaplan–Meier shows survival at
  the horizon you set. Reliability with very few complete rows warns, and
  omega is not reported. Network analysis treats blank identifiers as
  missing.
- On import, blank cells in text columns are missing values.

### Qualitative workspace

- Rebuilt as its own section: start a study (or open a sample study),
  Sources (several files at once, survey answers from a spreadsheet or the
  open dataset, text preparation), Coding (margin stripes, keyboard coding,
  code by search, find in source, split view, margin notes), Codebook (tree,
  table and theme board), Cases, Memos, Queries (text search, word
  frequency, coding queries with case conditions, co-occurrence), Matrices
  (including a framework matrix), Team (coders and agreement), Rigor and
  Report.
- Studies are saved automatically two seconds after each change. A study
  exports to Word, Excel, CSV and HTML, and as a REFI-QDA project (.qdpx)
  for other qualitative software.

### Faults fixed

- **iPad freezes.** Adding a Points layer to a dated line chart froze the
  app. The top bar could freeze the app, or lay it out at the wrong width,
  after a rotation, a window resize or a tap near its More button. The
  engine's start-up could time out after the app had been in the
  background. Treemap and sunburst charts could crash when resized.
- **Charts.** Dated charts put each year's or quarter's value under the
  right label. Long titles and notes wrap inside the figure on screen and in
  exports, and an export has the size its dialog states. Rotating the iPad
  lays out Chart Studio and Graph Studio once instead of several times.
- **Maps.** A shared key over small multiples counts every map's places and
  covers every value drawn. Rotating or resizing no longer adds an Undo step
  or an autosave to an unchanged map. Moving a slider is one Undo step.
- **Results and Findings.** Opening a group of results or a Findings page no
  longer pauses on large samples. Rank tests show group means with their
  intervals, labelled as such.
- **Data.** Repeated names get "(2)", "(3)"; a date format suggestion offers
  "DD Month YYYY".
- **Saving.** Large projects that the iPad refused at its size limit now
  save; the size is checked before the file is written.
- **Late fixes from testing.** A Points layer on a line chart froze the
  page. A smoother on a 20,000-row scatter froze the page, and the 20,000-row
  scatter in Panels paused. Equations on large scatter panels were fitted
  to the 2,000 points drawn instead of all rows. In Panels, a layer drew
  every variable in every panel. A combined yearly series was drawn under
  the next year's label. Monthly data from CSV or Excel was read as
  irregular in Side by side by date. State maps of Germany and Japan froze
  on every draw. After "Update all", results could appear under the wrong
  outcome's heading. All of these are fixed.
- Less empty space under the recovery notice. Opening an SPSS file on the
  iPad now says plainly that this is not supported there.

### Known limits in this beta

- **This is a test build.** All 531 analysis methods carry the Preview
  label: each has passed its own checks, but none has been through the full
  independent review a final release needs. Review important results
  independently and keep backups of your work.
- **Project format 5:** files saved by Beta 0.2.5 do not open in Beta 0.2.4
  or earlier.
- **Languages.** The interface can be switched between 22 languages, but
  many interface strings are not yet translated and show in English, and
  every result sentence, table label and method name from the analysis
  engine is in English in every language.
- **The Windows installers** were built and their checksums checked against
  the build, but they were not install-tested on a Windows computer for
  this release.
- **The Mac app** was smoke-tested by script only. Neither the Mac app nor
  the Windows installers were clicked through by hand after packaging.
- **Testing.** Six independent walks were made on the iPad's own engine in
  tablet mode at two window sizes over 11 and 12 December. One walk compared
  about 330 numbers shown on screen from 20 methods, and 156 numbers in each
  of the Word, PDF and HTML exports, with independent computation and found
  no mismatch. The Public data panes and the place-name features were not
  walked on a physical device.
- **Charts.** Line and area chart fits above 2,000 points use the drawn
  sample (the screen says so). Some layers are not drawn on panels; each
  says so. The Smoother layer has no span control, and in panels its curves
  take the variable's colour. Legend entries can be renamed in the Legend
  tab but not yet by tapping the figure, and edits to a figure are not yet
  listed in the Project log.
- **Combine** has no half-yearly frequency and does not line up quarters
  with different quarter ends.
- **Maps.** UK regions are not bundled, and Gibraltar has no shape. The
  first tap on Globe can pause for under a second. After you fix the last
  place name, the Data tab can still show the old count until it is
  reopened.
- **Methods.** The mixed model needs at least one numeric predictor. Factor
  analysis extracts two factors by default. The ARIMA forecast is labelled
  by step, not by date. Results made before September 2026 get no update
  offers.
- **Graph Studio.** The default-size export of a large network is hard to
  read; export it at a larger size.
- **SPSS files** open on the Mac and Windows but not on the iPad.
- Once, during testing under heavy load, the Qualitative coding page closed
  and unsaved work was lost. This was not reproduced.
- There is no in-app updater yet; it is planned for the next beta.
- **My sources** (your own data sources) and the editable street base maps
  are new and have passed automated tests only.
- **Native Save dialogs and the iPad Files picker** were not exercised.
- **PDF and EPS exports with non-Latin text** (for example Arabic, Chinese)
  draw the figure as one 300 dpi picture instead of vector text.
- **Map Studio** takes about a quarter of a second per step to redraw while
  the window is being resized.
- **Sources that need a key** have not been tested with real keys.
- **Database connections** have passed automated tests but have not been
  tried against a range of real servers; ODBC on Windows has not been tried
  with a real driver.

### Methods under review

An internal specialist audit of the statistical methods began on 12
December. Most numbers checked so far agree with independent computation.
The outputs below were reported as wrong or unreliable. They are not yet
fixed or independently re-checked, so please do not rely on them in this
build:

1. Panel diagnostics: the serial-correlation test.
2. Event-study difference-in-differences: the pre-trend test, the breakdown
   table and the "overall" effect when the Callaway–Sant'Anna estimator is
   chosen.
3. Switching difference-in-differences: it gives a plain two-way
   fixed-effects estimate.
4. Wild cluster bootstrap p-values when there are few clusters.
5. Regression discontinuity: the bandwidth and the default (conventional)
   inference.
6. Standard errors in two-way and high-dimensional fixed-effects panel
   models when the fixed effects are nested in the clusters (they are too
   large).
7. The small-sample standard-error options in GEE.
8. Repeated-measures ANOVA: the value labelled "generalized eta-squared" is
   partial eta-squared.
9. The link test after Poisson and negative binomial regression.
10. The confidence interval for the rank-biserial effect size in the exact
    Mann–Whitney and exact Wilcoxon tests.
11. Logit, probit and Poisson with fractional weights: standard errors may
    be too small.
12. Mixed models and Cox regression do not yet accept categorical
    predictors as such.

The audit continues across all method groups, and its results will be
addressed in the next betas. All methods remain labelled Preview.

### Test results at the release commit

- Interface tests: 11,383 passed in 1,033 test files across 49 folders,
  none failed. Type check: no errors.
- Engine tests: 5,830 passed and 15 failed; all 15 are in groups that were
  already known to fail before this build (none is new).
- Contract, iPad start-up and language-catalogue checks passed.
- The packaged Mac app was checked by script: it starts, its engine answers,
  it lists all 531 methods with the same labels as the source, and it lists
  80 public data sources.
- These are engineering checks on a test build, not a certification of the
  statistical results.

### Trademarks

SPSS is a trademark of IBM Corporation. Stata is a registered trademark of StataCorp LLC. SAS is a
registered trademark of SAS Institute Inc. Excel is a trademark of Microsoft Corporation.
OpenStats Studio reads files in these formats for compatibility and is not affiliated with or
endorsed by their owners.

Full detail is in **[RELEASE_NOTES.md](RELEASE_NOTES.md)**.

### Earlier betas

| Version | Highlights |
| --- | --- |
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

- "x64-based processor" (most PCs): download `OpenStats-Studio-Beta-0.2.5-Windows-x64-setup.exe`
- "ARM-based processor" (Snapdragon and similar): download `OpenStats-Studio-Beta-0.2.5-Windows-ARM64-setup.exe`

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

**1. Download** `OpenStats-Studio-Beta-0.2.10-macOS-Apple-Silicon.dmg`. If Safari asks whether to allow downloads from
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
also on the [release page](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.10-beta.1)). If the value you get is different,
delete the file and download it again.

- **Windows**, in Command Prompt (replace the file name if you downloaded the
  ARM64 installer):

  ```bat
  certutil -hashfile "%USERPROFILE%\Downloads\OpenStats-Studio-Beta-0.2.5-Windows-x64-setup.exe" SHA256
  ```

- **Mac**, in Terminal:

  ```bash
  shasum -a 256 ~/Downloads/OpenStats-Studio-Beta-0.2.10-macOS-Apple-Silicon.dmg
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

