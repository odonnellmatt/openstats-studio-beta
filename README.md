# OpenStats Studio — Public Beta

A local-first desktop statistics application. Prepare data, run analyses, review
structured results and produce report-ready output in one workspace — on your own
machine, without sending datasets to a hosted service.

Built for researchers, students, analysts and educators.

---

## Download Beta 0.2.0

| Platform | Requirements | Download |
| --- | --- | --- |
| **macOS** | macOS 14+ · Apple Silicon | **[⬇ Download DMG](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.0-beta.1/OpenStats-Studio-Beta-0.2.0-macOS-Apple-Silicon.dmg)** · 320.2 MiB |
| **Windows** | Windows 10/11 · x64 | **[⬇ Download installer](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.0-beta.1/OpenStats-Studio-Beta-0.2.0-Windows-x64-setup.exe)** · 190.1 MiB |
| **Windows on ARM** | Windows 11 · ARM64 | **[⬇ Download installer](https://github.com/odonnellmatt/openstats-studio-beta/releases/download/v0.2.0-beta.1/OpenStats-Studio-Beta-0.2.0-Windows-ARM64-setup.exe)** · 189.2 MiB |

New here? Follow the two-minute **[install steps](#install)**: both systems show
a warning the first time because the beta is not code-signed.

Not sure which Windows build? **Settings → System → About → System type.**

<!-- Download links intentionally pin the release tag. GitHub's
     /releases/latest/ endpoint ignores prereleases, so a /latest/download/
     URL 404s while every release here is a prerelease. Update the tag in
     these three links when publishing a new beta. -->

[Release notes and checksums](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.0-beta.1)
 · [All releases](https://github.com/odonnellmatt/openstats-studio-beta/releases)
 · [Version history](RELEASE_NOTES.md)

> **Prerelease software.** Please read the [beta notice](#beta-notice) before use.

---

## What's in Beta 0.2.0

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

Full detail is in **[RELEASE_NOTES.md](RELEASE_NOTES.md)**.

### Earlier betas

| Version | Highlights |
| --- | --- |
| **0.1.4** | Qualitative and mixed-methods research workspace; methodology transparency (method cards, citations, study record); reworked method setup; one column can no longer fill two roles in one analysis |
| **0.1.3** | Findings Builder; all 145 procedures verified against independent references (published critical-value tables, textbook examples, SciPy/statsmodels/scikit-learn/linearmodels/arch), correcting Grubbs, ADF/KPSS, ARIMA drift, sphericity, Mardia and more; mistyped options refused rather than silently ignored |
| **0.1.2** | Standard regression output (coefficients + fit statistics, equation, ANOVA); plain-language **Note** column on every diagnostic; content-sized tables; exports matching the screen; independent map layers; reworked Chart Studio ribbon |
| **0.1.1** | First Windows builds (x64 and ARM); resizable, persistent Results columns; genuine `.docx` export; cleaner equations; help in every dialog; cancellable Graph Studio |
| **0.1.0** | First public build (macOS); then Bayesian estimation and MCMC, ML workbenches, network analysis, Graph Studio and the map document model |

Full history: **[RELEASE_NOTES.md](RELEASE_NOTES.md)**

---

## What you can do with it

- Import, inspect and prepare common research datasets.
- Run 531 analysis methods across 32 families — including
  regression and GLMs, panel and causal econometrics, time series and
  forecasting, survival, clinical and diagnostic statistics, quality and DOE,
  survey and missing-data methods, Bayesian analysis, and machine-learning and
  network workbenches.
- Review structured output with diagnostics and plain-language guidance.
- **Assemble a Findings notebook** — send any table, chart, graph, coefficient
  plot or interpretation straight from Results into a structured document, add
  headings, key findings, callouts, equations and notes around them, reorder by
  drag or keyboard, and export the whole thing to Word, PDF, HTML or Markdown.
  See [Findings Builder](#findings-builder) below.
- Build charts, graphs and maps; export to Word, PDF, HTML, Markdown and Excel.
- Save projects and reopen them with results intact.
- Work locally by default. Optional online map layers are clearly identified
  before any request is made.

---

## Findings Builder

Analysis usually ends with a pile of output and a separate document to write. The
**Findings** screen closes that gap: it is a structured notebook that lives inside
your project, built from the results you actually ran.

**Send results straight in.** From Results, Chart Studio or Graph Studio, push any
table, chart, graph, coefficient plot, diagnostic plot or generated interpretation
into the notebook — or pull in a whole session's output at once with **Import
session outputs**.

**Write around your evidence.** Add headings and sections, **Key finding**
callouts, info and warning boxes, equations, dividers and free text. Every block
can carry its own caption, comment, limitations and follow-up note, so the
caveats travel with the result instead of living in your head.

**Choose how each block tracks its source.** Blocks are *live*, *copy* or
*snapshot*. A live block follows the analysis it came from and can be refreshed
with **Update from source** when you re-run with different options; a snapshot is
deliberately frozen so a figure you have already written about cannot move under
you.

**Provenance is recorded, not reconstructed.** Each block stores the run, result,
method, dataset, variables and execution time it came from — so months later you
can still tell which analysis produced a given table.

**Keep editing without leaving.** Reorder by drag or keyboard, collapse sections,
jump back into Chart Studio or Graph Studio to adjust a figure in place, or
download any chart as PNG.

**Export the finished document** to **Word, PDF, HTML or Markdown** — all blocks
or just the ones you select. Charts embed as images, tables as real tables.

Notebooks are saved inside the project and reopen with it. The screen is fully
keyboard-navigable and has a built-in shortcuts panel.

---

## Install

The beta is free to try but is **not code-signed**, so macOS and Windows both
show a warning the first time. That is expected. Each system needs one extra
step, shown below. It takes about two minutes.

### Mac (Apple Silicon: M1 or later, macOS 14 or later)

1. **Download** `OpenStats-Studio-Beta-0.2.0-macOS-Apple-Silicon.dmg` from the table above.
2. **Open the downloaded file** and drag **OpenStats Studio** onto the
   **Applications** folder in the window that appears. If an older version is
   there, choose **Replace**. Your projects are not affected.
3. **Allow the app to open.** Open the **Terminal** app (press ⌘ Space, type
   `Terminal`, press Return), paste this line and press Return:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/OpenStats Studio.app"
   ```

   Nothing is printed when it works. This only removes the "downloaded from the
   internet" tag that macOS adds; it does not change the app.
4. **Open OpenStats Studio** from Applications or Launchpad. The first start
   takes a little longer while the analysis engine loads.

**If macOS says the app "is damaged and can't be opened"**, step 3 was skipped
or mistyped. Run it again, exactly as written, then open the app.

**If macOS says the developer "cannot be verified"**, open **System Settings →
Privacy & Security**, scroll down to **Security** and choose **Open Anyway**.

Intel Macs and macOS 13 or earlier are not supported in this beta.

### Windows 10 and 11

1. **Pick your installer.** Open **Settings → System → About** and read
   **System type**:
   - "x64-based processor" (most PCs): download `OpenStats-Studio-Beta-0.2.0-Windows-x64-setup.exe`
   - "ARM-based processor" (Snapdragon and similar): download `OpenStats-Studio-Beta-0.2.0-Windows-ARM64-setup.exe`
2. **Run the downloaded file.** Windows shows a blue box, **"Windows protected
   your PC"**. Click **More info**, then **Run anyway**.
3. **Follow the installer**, then start **OpenStats Studio** from the Start
   menu. The first start takes a little longer while the analysis engine loads.

**If there is no "Run anyway" button**, right-click the downloaded file, choose
**Properties**, tick **Unblock** at the bottom of the General tab, click **OK**
and run it again.

**If your antivirus removes the file**, restore it from **Windows Security →
Virus & threat protection → Protection history**, but only after the checksum
below matches.

You do not need Python, R or an internet connection to run analyses.

### Optional: check your download

Each file has a published SHA-256 checksum ([SHA256SUMS.txt](SHA256SUMS.txt),
also on the [release page](https://github.com/odonnellmatt/openstats-studio-beta/releases/tag/v0.2.0-beta.1)). If the value you get is different,
delete the file and download it again.

- **Mac**, in Terminal:

  ```bash
  shasum -a 256 ~/Downloads/OpenStats-Studio-Beta-0.2.0-macOS-Apple-Silicon.dmg
  ```

- **Windows**, in Command Prompt:

  ```bat
  certutil -hashfile "%USERPROFILE%\Downloads\OpenStats-Studio-Beta-0.2.0-Windows-x64-setup.exe" SHA256
  ```

### Updating and removing

- **Update:** install the new version over the old one. Saved projects stay
  where you saved them.
- **Remove on Mac:** drag OpenStats Studio from Applications to the Bin.
- **Remove on Windows:** **Settings → Apps → Installed apps → OpenStats Studio
  → Uninstall**.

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

