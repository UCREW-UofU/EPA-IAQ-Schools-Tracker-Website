# UCREW IAQ Schools Project

Interactive energy assessment results for UCREW's IAQ Schools grant.

Google Sheet -> GitHub Actions (1st of each month) -> `site_data.json` -> GitHub Pages.

## Updating
Edit the sheet. The site picks up changes on the 1st of the month.
**Need it now?** Actions > **Update dashboard** > **Run workflow**.

After adding reports, open the run's log:
- `FIX`: the site keeps its old numbers until this is corrected in the sheet.
- `CHECK`: published, but compare that row with the report.

## Setup
1. Sheet: Share > General access > **Anyone with the link: Viewer**.
2. Repo: Settings > Secrets and variables > Actions > **New repository secret**, named `SHEET_ID`. The value is the part of the sheet's address between `/d/` and `/edit`.
3. Repo: Settings > Pages > deploy from branch `main`, folder `/ (root)`.
4. Actions > Update dashboard > Run workflow.

No Google Cloud account or service key is needed.

## What is public
The site publishes each recommendation with its county, year and savings. School names and report numbers stay in the sheet.
Don't commit a copy of the sheet here.

## Indoor air quality
"Affects indoor air quality?" is Y for anything that changes on-site combustion (equipment or controls), ventilation, filtration or air movement. Any row that changes gas use should be Y; the log flags rows that disagree. The site counts these recommendations but doesn't estimate the effect.

## Emissions
CO2 and NOx come from the UCREW Air Quality Calculator. Paste the number columns of its AR Tracker table into the grey-headed columns of the Recommendations tab. The site shows gas plus the midpoint of electric low and high.
Rows without calculator values are estimated with the backup factors in `config.json` and listed as `CHECK` in the log. When the air quality team updates the calculator's factors, update `config.json` too.

## Implementation
A school counts as followed up when "Implementation survey complete?" is Y on the Assessments tab. The site compares implemented savings with the savings identified at those schools only.

Emissions are net: electricity added by a heat pump counts against the fuel it saves.
Coal goes in "Coal savings (MMBtu/yr)", the last column. The calculator doesn't cover coal, so the updater adds it with the EPA factors in `config.json`.

## Savings
Each recommendation is evaluated on its own, so combined savings can overlap and exceed a school's annual use. "Total identified" includes every recommendation, whatever its status.

## Related
Based on UCREW-UofU/BERP-Tracker-Website. A design or updater change made there has to be copied here, and the other way round.
