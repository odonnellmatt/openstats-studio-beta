# OpenStats Studio Beta — version history

Current release: **[Beta 0.2.12](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.12-beta.1)**
· [Downloads](README.md#download-beta-0212)
· [What the program does](README.md#what-openstats-studio-does)

Beta 0.1.x releases have been removed from the Releases page. Their contents are
recorded here. Beta 0.2.0 to 0.2.11 are still listed there; use Beta 0.2.12 unless
you need to reproduce earlier output.

---

## Beta 0.2.12 — 2 January 2027

Beta 0.2.12 is out for Mac and for both Windows versions. Please update from any older beta: it corrects the calculations listed below.

If you come from 0.2.5 on Windows, this is a big step: the [version history](RELEASE_NOTES.md) also lists what 0.2.9, 0.2.10 and 0.2.11 brought and corrected. Keep a copy of your project files before you update.

### New since Beta 0.2.11

- **Map of the change between two periods.** In Map Studio choose "Change between two periods", then the two periods, and see the difference or the percentage for every place. No change is always a class break, and places without both values say why.
- **Nothing to install on a new Mac.** The app could ask for Apple's developer tools ("git") the first time. It no longer does; everything it needs is inside.
- **Figures** for seven more methods, among them mixture models and hidden Markov models.
- **Clear words when the data leave nothing to estimate**, for example when everyone gave the same answers or the predictors give the outcome exactly.
- **Ratios near 1** are shown with as many digits as they need: an odds ratio for one dollar of income reads 1.0000005, no longer 1.000.
- A predictor may now be called "const".

### Corrected since Beta 0.2.11

A project saved with an older beta marks the results that a correction affects.

- **Unit root and cointegration tests:** the p value was the one for very long series, while the critical values were those for your series, so the two could disagree. Both now come from the same distribution (ADF, Phillips-Perron, Engle-Granger, DF-GLS and the Fisher panel test). Two wrong entries in published tables that we used were replaced.
- **Time series with very large values**, such as totals in the thousands of millions: VAR, VECM, ARDL, panel VAR, panel tests, threshold and Markov-switching models keep their digits.
- **Quantile ARDL:** wrong numbers for values in the thousands or of a few thousandths; robust standard errors now follow the same method as Quantile regression and agree with R.
- **Quantile regression:** with too few rows near a quantile close to 0 or 1, meaningless standard errors were shown. The method now says so.
- **Process capability:** intervals of Pp and Ppk for lognormal, Weibull and gamma data were too narrow in small samples.
- **Designed experiments:** the column "Standard order" follows the usual (Yates) numbering. The runs themselves do not change.

### Please note

- This is a beta. Every method is marked Preview; check important results with a second program.
- This beta stops working on 2 July 2027. Your project files stay yours and open in a newer beta.
- The app is not signed by Apple or Microsoft. The [install steps](https://github.com/odonnellmatt/openstats-studio-beta#install) show how to approve it.
- It was tested by program. The Mac version was started from the finished file. The Windows versions were built by program and have not been opened by hand.

### Known limits

- TBATS can have several nearly equally good fits. The result says when its search may have stopped before the best one.
- DF-GLS with many lags in a short series finds a stationary series too rarely. The result says so.
- Process capability with fewer than 50 rows and very skewed data: the interval of Ppk can still be too narrow.
- The change between two periods is drawn for areas and symbols, not yet for heat maps, bins, clusters, dots, flows or films.
- Text columns with only ambiguous dates are read month first, with a warning.
- Exported scripts draw no figures.

---

## Beta 0.2.11 — 2 January 2027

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

---

## Beta 0.2.10 (Mac) — 1 January 2027

This release holds the Mac version. The Windows version stays at [Beta 0.2.5](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.5-beta.1). If you have Beta 0.2.9, please update: 0.2.10 corrects the calculations listed below.

### New since Beta 0.2.9

- **38 more methods, 569 in all.** Among them: 2 × 2 tables with odds and risk ratios, tests from summary numbers, intraclass correlation, crossover trials, nested ANOVA, diagnostic counts, serial measurements, uncertainty propagation, chi-square power and kriging.
- **Descriptive tables and frequencies.** Counts, percentages and running totals, chosen in the set-up or changed in the result.
- **Next steps.** Results suggest a suitable follow-up where good advice exists.
- **Figures** for most methods, drawn in one shared style.
- **Maps.** Live sources that keep up to date, and charts for geology and mining.
- **Handbook** as one PDF.

### Corrected since Beta 0.2.9

A project saved with an older beta marks the results that a correction affects.

- One-way ANOVA: Bonferroni and Holm comparisons used the wrong error term.
- Paired Wilcoxon: the estimate when some differences are zero.
- Effect sizes: one interval was shown for three different sizes.
- Process capability: intervals were too narrow.
- Diagnostic accuracy: intervals when a cell is empty, and the interval of Youden's J.
- Marginal effects and joint tests after least squares used the normal instead of the t and F distributions.
- Hadri panel test, GEE with few groups, panel regression with clustered errors, robust regression with a constant first predictor, and the density check of regression discontinuity.
- Response optimiser: the stored best setting.
- Crosstab follow-ups above 2 × 2, and the Cronbach follow-up.
- Risk ratio when a group has 0 % or 100 %.
- Columns with certain names, such as x, y or Residual, made some methods fail.
- Undo after a project was saved and opened again lost saved prediction columns.

### Please note

- This is a beta. Every method is marked Preview; check important results with a second program.
- This beta stops working on 1 July 2027. Your project files stay yours and open in a newer beta.
- The app is not signed by Apple. The [install steps](https://github.com/odonnellmatt/openstats-studio-beta#install) show how to approve it.
- It was tested by program and started from the finished file. Nobody has clicked through this exact build by hand.

### Known limits

- A project from 0.2.9: single older steps in a table cannot be undone one by one after opening; "undo all" works.
- A predictor called exactly "const" has to be renamed before follow-up tests.
- Robust linear regression uses 80 bootstrap samples unless you raise it.
- Process capability for fitted lognormal or Weibull data: the interval is still somewhat too narrow.
- Text columns with only ambiguous dates are read month first, with a warning.
- Exported scripts draw no figures.
- Population life table and randomisation list have no stored independent check yet.

---

## Beta 0.2.9 (Mac) — 1 January 2027

This release holds the Mac version. The Windows version stays at [Beta 0.2.5](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.5-beta.1). Beta 0.2.10 corrects the calculations listed at the end.

### New since Beta 0.2.5

- **One calm look.** Every screen uses the same rows, buttons and menus, and you choose which places stand at the top of the page.
- **Studios.** Chart, Map and Graph Studio start with an empty page and one list of tools on the left. Every part of a map can be moved over the map, and exports use the same page as the screen.
- **Animation.** Charts, graphs and maps can play over time, with stops, notes, moving or still icons and flights over a 3D map. They export as video.
- **Code.** Every result can be exported as a simple Python or R script.
- **Decimals.** 0 to 12 places, for one column, one table or the whole app.
- **Places.** Borders and area codes have their own page under Import data.
- **Search and Help me choose** understand everyday words better.
- **Exports.** Word export works again; PowerPoint export was removed.
- **Calculations.** Many methods were checked against R and published values and corrected. A project saved with an older beta marks the results that a correction affects.

### Please note

- This is a beta. Every method is marked Preview; check important results with a second program.
- This beta stops working on 1 July 2027. Your project files stay yours and open in the newer beta.
- The app is not signed by Apple. The [install steps](https://github.com/odonnellmatt/openstats-studio-beta#install) show how to approve it.
- It was tested by program and started from the finished file. Nobody has clicked through this exact build by hand.

### Known faults in 0.2.9, corrected in 0.2.10

- One-way ANOVA: Bonferroni and Holm comparisons use the wrong error term.
- Paired Wilcoxon: the estimate when some differences are zero.
- Effect sizes: one interval is shown for three different sizes.
- Process capability: intervals are too narrow.
- Diagnostic accuracy: intervals when a cell is empty, and the interval of Youden's J.
- Marginal effects and joint tests after least squares use the normal instead of the t and F distributions.
- Hadri panel test, GEE with few groups, panel regression with clustered errors, robust regression with a constant first predictor, and the density check of regression discontinuity.
- Crosstab follow-ups above 2 × 2, and the Cronbach follow-up.
- Risk ratio stops when a group has 0 % or 100 %.
- Undo after a project was saved and opened again can lose saved prediction columns.

---

## Beta 0.2.5 — 12 December 2026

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

---

## Beta 0.2.4 — 10 December 2026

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

---

## Beta 0.2.3 — 9 December 2026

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

---

## Beta 0.2.2 — 8 December 2026

### Windows fix (Beta 0.2.2)

Beta 0.2.2 replaces Beta 0.2.1, which was published a few hours earlier on the
same day.

- **Windows: data could not be loaded.** On Windows, Beta 0.2.1 and Beta 0.2.0
  showed a "Preserved chart recovery" notice with an error message every time
  the app started, and importing a file or loading the sample dataset did
  nothing. A small record the app writes at startup could not be saved on
  Windows. Beta 0.2.2 fixes this. No data was lost, because none could be
  loaded. If you installed 0.2.0 or 0.2.1 on Windows, install 0.2.2 over it.
- **Mac:** not affected by that fault. The Mac build changes only in its
  version number and in the wording below.
- **Plainer notice.** If that startup record ever cannot be saved, the app now
  says so in one plain sentence, with the technical detail under **Details**.

Checked before release: the ARM64 installer was installed over Beta 0.2.1 on
Windows 11 on ARM. The app started without the notice, the sample dataset
loaded, an analysis ran, a chart drew, and it started cleanly again after a
restart. The x64 installer passed the same automated tests of that startup
record on a Windows x64 build machine; it was not installed by hand.

Everything below was first published in Beta 0.2.1 and is listed in full,
because 0.2.1 was available for only a few hours.

### Map Studio (new)

Maps now have their own studio, under **Map Studio** in the navigation. Pick a
column with country names or codes, US states or counties, other regions, or
latitude and longitude, and the map appears; unmatched names are listed for
review with suggested matches. Three sample maps open offline.

- Boundaries and Natural Earth basemaps are bundled, so maps work offline.
  Online basemaps are optional and load only after you approve them.
- Layer types include choropleth with several classification methods,
  bivariate choropleth, proportional symbols, dot density, clusters, heat
  maps, hexagon bins, flow lines, 3D extrusion, cartograms, small multiples
  and a time slider.
- Equal-area and other projections (Equal Earth, Robinson, Winkel Tripel,
  Albers and more) as well as a 3D globe.
- Legend, scale bar, north arrow, locator inset, labels and callouts; box and
  lasso selection linked to your data rows; measuring and drawing tools.
- Import GeoJSON, TopoJSON, zipped Shapefiles, KML and GPX. Export PNG (up to
  4x), SVG, PDF and GeoJSON with the joined data, or send the map to Findings.
- Local Moran, hot-spot and geographically weighted regression results have
  an **Open in Map Studio** button in Results.
- Maps saved in Chart Studio can be upgraded to Map Studio; the original
  chart is kept.

### Chart Studio

- **Work on the chart itself.** Click any element to select it; the inspector
  shows only that element's settings. Drag axis ends to change the range, with
  alignment guides while you move things.
- **More layers and layouts.** Reference bands, rug marks, marginal
  distributions, error bars and zoom insets; small multiples and a second y
  axis on any suitable chart; reversed and broken axes, date ticks and number
  formats; gradients, opacity, marker shapes, bar width and drag-to-reorder
  categories.
- **Themes.** Curated themes, a palette editor that previews colour-vision
  deficiencies, saved themes, a project default theme and **Apply theme to
  all**. Copy the style of one element or chart and paste it onto another.
- **Gallery.** Previews draw with your own variables, with a row of chart
  types suggested for them.
- **Finish.** Size presets for journal columns, a full page and a 16:9 slide;
  copy as SVG or PNG; named version snapshots; a keyboard shortcuts panel.

### Resize figures and panes

Plots and diagrams in Results, charts and images in the Findings Builder, and
the canvases of Chart Studio, Graph Studio and Map Studio can be resized by
dragging an edge or corner. The figure is redrawn at the new size, so text
stays the same size. A readout shows the size, and it snaps to common journal
column widths. The size is saved with the project, and Findings exports use
the width you set. Side panes in Results and the Data Manager have the same
drag handles.

### A calmer top bar

- One **Project** menu replaces the separate Save project, Open project and
  Export data buttons. It holds Save project, Save project as, Open project,
  Export data and New project. A dot beside **Project** shows unsaved changes.
- The navigation and side lists no longer hide themselves when you open
  something. A **Full width** switch hides them when you want the room, and
  the choice is remembered.
- Every successful run now opens Results with the new run selected. If a run
  finishes while you are working elsewhere, a notice offers to open it instead
  of moving you.

### Changes to defaults and reported numbers

**Please check these if you reuse output from Beta 0.2.0.**

1. **Findings exports use A4 by default.** Word, PDF and HTML exports from the
   Findings Builder now default to A4 instead of US Letter, and wide tables
   and figures are fitted to the A4 text width. US Letter is still available
   in the export dialog. A report you exported before keeps its last page
   size, so check the setting before re-exporting.
2. **Plain table titles for ten methods.** Tables that carried an internal code
   or a vague title now have a plain title, for example *State-space
   forecasts*, *Transition probabilities* and *Reliability life-data fit*. The
   methods are synthetic control, latent transition models, the ML
   evaluation suite, nonlinear mixed-effects growth, equivalence and
   sequential power, the Monte Carlo experiment workspace, reliability
   life-data analysis, spatial point-pattern analysis, state-space models and
   multivariate conditional volatility. Only titles change, not numbers.
   Re-run the analysis to get the new titles in an export.
3. **Repeated identical runs count once in the multiplicity adjustment.** In
   the Study overview's recorded headline tests, running exactly the same
   analysis again no longer adds a new test, so Holm and Benjamini-Hochberg
   adjusted p-values can be smaller than in 0.2.0 if you had repeated runs. A
   note says how many identical re-runs were not counted. Any change to the
   options, data, filter, covariates or weights still counts as a new test.

### Fixes from a button-by-button review of the app

- p-values in follow-up suggestions read *p < 0.001* instead of *p = 0.000*.
- Joining datasets on key columns of incompatible types gives a clear error.
- Errors for damaged files name your file rather than a temporary path.
- Recode rules are built in a form; there is no JSON to edit.
- Comparing frequentist models offers only the tests that apply to them.
- In Findings exports, uploaded images keep their title and alt text, and an
  unresolved cross-reference prints as a plain note.
- A Graph Studio run that finishes after you leave the screen still reaches
  Results.

### Known limits

- The builds are not code-signed; see [Install](README.md#install).
- Text added in this release, including Map Studio and Chart Studio, is in
  English only for now.
- Fetching a FRED series from the import screen fails in this beta. World Bank
  series download normally.
- There is no automatic update. Install the new version over the old one; your
  projects are kept.
- Automated checks that each method runs are engineering checks, not
  independent statistical validation (see the [beta notice](README.md#beta-notice)).

---

## Beta 0.2.1 — 8 December 2026

Published a few hours before Beta 0.2.2 with the same features. It was replaced because its Windows build showed a
"Preserved chart recovery" notice at every start (see the Windows fix under Beta 0.2.2). The Mac build of 0.2.1
differs from 0.2.2 only in the version number and the wording of that notice.

---

## Beta 0.2.0 — 7 December 2026

### Many more methods

OpenStats Studio now offers **531 analysis methods across 32 families**, up from
145 in Beta 0.1.4. New and expanded areas include Bayesian analysis, clinical
and biomedical statistics, forecasting and volatility, financial statistics,
survey and missing-data methods, machine learning, quality and reliability, and
graph and network analysis.

Every method is run automatically on sample data against each build, at desktop
and tablet sizes. That is an engineering check that the method runs and its
output is laid out properly. It is not independent statistical validation, so
please review important results yourself (see the [beta notice](README.md#beta-notice)).

### Results you can screenshot

- **Every table says what it is.** Above each table there is now a title, then a
  line naming the test, the outcome and when it was run, for example
  *Linear regression (OLS): wage · 7 Dec 2026, 06:54*. A table copied or
  screenshotted on its own still tells the reader which analysis it came from.
- **Notes describe their own table.** Each note now explains only what is in the
  table above it: the scale, the kind of standard error, the confidence level,
  and the null hypothesis where one is tested. The run date is no longer in the
  note. Every table of every method was reviewed for this.
- **A calmer Results list.** The selected run is marked quietly, and the list
  can be collapsed so the results take the full width.
- **Table presentation you can edit.** The Table presentation panel was rebuilt:
  formatting is set per table, and every option in the panel takes effect.

### Output options do what they say

Options ticked in Setup now reach the results. For every method, each optional
table, plot and statistic was switched on and checked in the running app
(1,827 options in all).

For linear regression, the Q-Q, scale-location and leverage plots now appear
when they are ticked in Setup rather than always. Runs saved in earlier versions
keep the outputs they were saved with.

### Corrections to reported numbers

**If you used any of these in an earlier beta, please re-run that analysis.**

1. **Calibration analysis.** The calibration slope p-value now tests whether
   the slope equals 1 (ideal calibration) instead of whether it equals 0.
2. **Clinical study design.** Standard errors for risk ratios, odds ratios and
   incidence rate ratios are reported on the ratio scale (delta method).
   Confidence intervals and tests are still computed on the log scale.
3. **Multiple linear regression.** AIC, BIC and HQIC are reported as whole-model
   totals rather than per-observation averages, matching model comparisons
   elsewhere in the app and other statistical software.
4. **Power for independent and paired t tests.** One-sided calculations for a
   decrease now accept negative effect sizes and use the exact lower tail of
   the noncentral t distribution.
5. **ARIMA and ARFIMA diagnostics.** Ljung-Box tests subtract the number of
   estimated ARMA (and fractional differencing) parameters from the degrees of
   freedom, and are reported as unavailable when the chosen lag is too small.
6. **Automatic forecasting.** Exponential smoothing AIC and BIC use the full
   Gaussian log-likelihood, so they can be compared with undifferenced ARIMA
   models.
7. **Bayesian binomial test.** The Beta prior mean is computed from its exact
   formula rather than from simulated draws.
8. **Bayesian survival model.** Hazard-ratio credible intervals and their column
   headings follow the credible mass you choose (for example 5% and 95% at 90%)
   instead of always showing 2.5% and 97.5%.
9. **Topic model diagnostics.** The restart-stability table reports each run's
   largest shift in topic prevalence after the topics are matched, rather than
   a constant.
10. **Distribution goodness of fit.** Parametric-bootstrap tables report the
    single upper-tail critical value that matches the one-sided p-value.
11. **Nonlinear, joint and multivariate longitudinal models.** Log-scale
    variance, scale and hazard parameters no longer show Wald z statistics and
    p-values, which depended on the units of measurement. Estimates, standard
    errors and confidence intervals are unchanged.

### Also in this release

- The Findings Builder, exports (Word, PDF, HTML, Markdown) and the app's
  screens were brought to one consistent layout.
- Internal codes and row identifiers no longer appear in table titles or rows.
- Checks that were not actually tested are no longer shown as passing.

### Known limits

- The builds are not code-signed. See [Install](README.md#install) for the one
  extra step each system needs.
- Interface text added in this release is in English only for now.
- There is no automatic update. Install the new version over the old one; your
  projects are kept.

---

## Beta 0.1.4 — 29 July 2026

### New: qualitative and mixed-methods research

A complete qualitative surface alongside the statistical one: coding workspace,
codebook manager, cases, memos, queries, matrices, code flow and code network
views, quote wall, words studio, qualitative report and visualisation studio.
The **mixed-methods bridge** adds Creswell design templates and a guided
sample-study walkthrough.

### New: methodology transparency

- **Method cards and citations** for the procedures, with generated methods
  paragraphs suitable for a write-up.
- **Detailed Mode** guidance throughout setup, explaining why a column does or
  does not suit a role.
- **Latent variable models** — confirmatory factor analysis and structural
  equation / path models.
- **Agreement measures**, text and content analysis, QCA and Q-methodology.
- **Study record**: an analysis plan is locked with a SHA-256 hash, and every
  later run is classified as *pre-specified* or *exploratory* against it.

### Reworked method setup

The Model panel is now two independently scrolling sections separated by a
draggable splitter that is also operable from the keyboard (`role="separator"`,
Arrow keys, Home/End), with its position remembered between sessions.

Previously every variable assigned made the role cards taller and pushed the
variable browser further down the page, so building a model with fifteen
predictors meant scrolling back to the list after each click. The browser now
stays exactly where it is. For methods whose roles can only ever hold one column
each, the assigned area sizes itself to its content rather than reserving a fixed
share of the panel.

### Correctness and reachability

**Anyone who used the affected procedures in an earlier beta should re-run those
analyses.**

- **One column filling two roles in a single analysis is now refused.** Thirty-two
  procedures either crashed inside pandas (`arg must be a list, tuple, 1-d array,
  or Series`) or silently de-duplicated and fitted a model that had not been
  requested. The crashing set included independent-samples t-test, one-way ANOVA,
  Mann–Whitney, Kruskal–Wallis and Tukey HSD. The rule is now enforced centrally,
  so new procedures inherit it.
- **Survey weights** are guarded against doubling as an analysis, grouping or axis
  variable in weighted descriptives and weighted crosstabs.
- **Menu reachability**: an entire Text & Content Analysis submenu — eleven
  procedures — plus the agreement, CFA, SEM and GLMM entries were unreachable from
  the macOS menu bar. The native menu is regenerated, a test now fails if any
  declared group is left unattached, and the generator checks that allowed this to
  ship are wired into CI.
- **Cold validation review** of seven procedures, carried out against published
  references rather than the implementing code, with every finding closed.

### Platforms

- macOS 13 or later, Apple Silicon (`arm64`).
- Windows 10/11, x64.
- Windows 11, ARM64.

### Verify the downloads

| File | Size (bytes) | SHA-256 |
| --- | --- | --- |
| `OpenStats-Studio-Beta-0.1.4-macOS-Apple-Silicon.dmg` | 307,864,496 | `79218c5e6c94821c3cbaa26742abe83ce4fb27bce469967961f16745c19c362c` |
| `OpenStats-Studio-Beta-0.1.4-Windows-x64-setup.exe` | 206,466,614 | `5d33fb026edcbb075b710cc20ce443524625f1d8ea8bffcf0ccdc58b75e7e820` |
| `OpenStats-Studio-Beta-0.1.4-Windows-ARM64-setup.exe` | 206,303,607 | `13dfe0c5bbc5c87a0bf001f8bb95295b589b3ef4b2f3566e363990e81a281598` |

Neither platform's build is code-signed. See
**[Install](README.md#install)** for the extra step each operating system needs.

---

## Beta 0.1.3 — 20 July 2026

### New: Findings Builder

A structured notebook that lives inside the project, assembled from the results
actually run.

- **Send results in** from Results, Chart Studio or Graph Studio — tables,
  charts, graphs, coefficient plots, diagnostic plots and generated
  interpretations — or pull in a whole session at once with **Import session
  outputs**.
- **Write around the evidence**: headings and sections, **Key finding**
  callouts, info and warning boxes, equations, dividers and free text. Every
  block carries its own caption, comment, limitations and follow-up note.
- **Choose how each block tracks its source**: *live* blocks follow the analysis
  and can be refreshed with **Update from source**; *snapshot* blocks are
  deliberately frozen.
- **Provenance is recorded**: each block stores the run, result, method,
  dataset, variables and execution time it came from.
- **Keep editing in place**: reorder by drag or keyboard, collapse sections, jump
  back into Chart Studio or Graph Studio to adjust a figure, download charts as
  PNG.
- **Export** all blocks or a selection to **Word, PDF, HTML or Markdown**.

Notebooks save and reopen with the project. The screen is fully
keyboard-navigable with a built-in shortcuts panel.

### Statistical correctness

All 145 analysis procedures were verified
against independent references — published critical-value tables, textbook
worked examples and independent libraries (SciPy, statsmodels, scikit-learn,
linearmodels, arch) — rather than against the application's own code. Ten
defects were found and fixed.

**Anyone who used the affected procedures in an earlier beta should re-run those
analyses.**

### Corrected results

- **Grubbs' outlier test** used a conversion that was not the inversion of its
  published definition and reported a "significant outlier" on essentially any
  dataset, including clean ones. It now reproduces the published critical values
  exactly. Previously flagged outliers were frequently artefacts.
- **ADF / KPSS unit-root tests** were locked to "constant only" with no trend
  option, so a series stationary around a trend was reported as non-stationary
  and differencing was advised. A **Deterministic terms** option was added, and
  running constant-only on an obviously trending series now warns.
- **Repeated-measures sphericity (Mauchly's W, Greenhouse–Geisser ε)** used a
  non-orthonormal contrast and reported violations on data satisfying the
  assumption exactly. F, p and effect sizes were never affected.
- **ARIMA forecasting** of a differenced series (d ≥ 1) had no drift term, so a
  trending series forecast a flat line and scored worse than assuming no change.
  A **Trend / drift** option was added, drift is included by default once
  differenced, and backtests now display naive baselines.
- **Mardia's multivariate normality test** used the wrong covariance divisor,
  making it overly conservative in small samples.
- **Robust multivariate outlier screening** now uses a Minimum Covariance
  Determinant fit; its false-alarm rate previously rose with the correlation
  between variables.
- **Goodness-of-fit** silently produced an infinite chi-square and p = 0 when a
  category was missing or mistyped in expected proportions; it now explains the
  problem.

### Corrected reporting

- **Distance correlation** gained a permutation p-value and now discloses that
  the statistic is biased away from zero in small samples.
- **Descriptives** report `none` for the mode of an all-distinct variable rather
  than silently printing the minimum.
- Mixed models label AIC/BIC `n/a (REML)` where undefined; a duplicate
  probability column was removed from Bayesian output; robust regression column
  headings were aligned with the other regression tables.

### Safety

- **Mistyped analysis options are refused rather than silently ignored.**
  Previously an unrecognised setting was dropped and the analysis ran with its
  default, which could reverse a conclusion without warning. This also protects
  saved projects and exported reproducibility scripts from a renamed option
  quietly changing what is run.

### Verification

All 145 procedures are covered by independent numerical verification; the engine
test suite now stands at 1,394 tests. Kaplan–Meier and the log-rank test
reproduce the Freireich 6-MP trial exactly (χ² = 16.79, p = 4.17 × 10⁻⁵), and Cox
regression matches a from-definition Efron partial-likelihood implementation to
six decimal places.

**Platforms:** macOS 13+ (Apple Silicon), Windows 10/11 x64, Windows 11 ARM64.

---

## Beta 0.1.2 — 16 July 2026

- **Standard regression output**: the results page opens with the coefficient
  table and combined fit statistics (R², adjusted R², F, information criteria,
  Durbin–Watson), followed by the estimated equation and the ANOVA table — the
  familiar EViews/SPSS/R presentation.
- **Self-explanatory diagnostics**: every diagnostic test carries a
  plain-language **Note** column stating what the result means at the chosen
  significance level, with consistent significance stars on every p-value column.
  The Note column can be shown or hidden from **Table style**, and footnotes are
  numbered.
- **Better tables**: tables size to their content rather than stretching across
  the page, stay centred while being resized, and use consistent typography with
  more comfortable column spacing.
- **Exports that match the screen**: Word, PDF, HTML and Markdown exports follow
  the on-screen section order and include diagnostic charts (coefficient
  intervals, residuals vs fitted, Q–Q plot).
- **Mapping, graphing and charting**: independent map layers with per-layer
  sources and styling, cancellable rendering for large graphs, and a reworked
  Chart Studio ribbon with a Selection Pane supporting keyboard selection,
  lock/reorder/inspect actions and undo/redo.
- **Guidance everywhere**: concise working help for every option across the
  analysis catalogue.

**Platforms:** macOS 13+ (Apple Silicon), Windows 10/11 x64, Windows 11 ARM64.

---

## Beta 0.1.1 — 15 July 2026

- **Windows support**: first native installers for Windows x64 and Windows on
  ARM. On ARM devices the application runs natively while the bundled analytics
  engine uses Windows' built-in x64 compatibility layer.
- **Results tables**: every column — including the last — can be resized, and
  adjusted widths persist across navigation, autosave and project save/reopen.
  Table selection clears correctly and spacing improved.
- **Save, copy and export**: image save/copy failures fixed; "Export selected" to
  Word produces a genuine `.docx` document rather than a ZIP archive, alongside
  HTML, PDF and Markdown exports.
- **Equations**: estimated equations render as clean, unboxed mathematical text,
  consistently in the main window and the results pop-out.
- **Method help**: every option in every analysis dialog provides working,
  keyboard-accessible help.
- **Graph Studio**: running analyses can be cancelled, and very large graphs
  warn or are safely blocked instead of freezing the application.
- **Performance and packaging**: smaller application bundle and faster start-up.

**Platforms:** macOS 13+ (Apple Silicon), Windows 10/11 x64, Windows 11 ARM64.

---

## Beta 0.1.0 build 2 — 14 July 2026

- Bayesian estimation engine (conjugate foundation plus MCMC sampling).
- Machine-learning workbenches: classification, regression, clustering and
  anomaly detection.
- Network analysis procedures.
- Graph Studio: new graph document model and canvas screen.
- Expanded chart capability detection and data export.
- Native map document model and analysis menu updates.

**Platform:** macOS 13+ (Apple Silicon).

---

## Beta 0.1.0 — 13 July 2026

First public evaluation build, for macOS Apple Silicon. Brought data
preparation, statistical analysis, structured results, charts, maps and export
workflows into one local desktop application. Released to evaluate installation,
usability, compatibility and real-world research workflows ahead of a wider
release.

**Platform:** macOS 13+ (Apple Silicon).
