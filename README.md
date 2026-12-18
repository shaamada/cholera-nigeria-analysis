# Cholera in Nigeria, 2021: weekly spatio-temporal analysis

Weekly suspected-cholera counts for all 37 Nigerian states (including FCT), extracted from NCDC situation-report PDFs. The notebooks validate the extracted data, describe state-level time series and trends, map weekly spatial clustering (Getis-Ord Gi*), and compare weekly cases with CHIRPS rainfall.

Course project for a spatio-temporal analysis / GIS seminar. Study area: Nigeria, with attention to the Lake Chad basin states (Borno, Yobe, Adamawa).

## Research questions

1. Where and when do cholera cases cluster week to week?
2. How does weekly rainfall relate to weekly cases, and at what lag?

## Repository layout

```
notebooks/
  01_extract_and_validate.ipynb      PDF reports -> weekly state x case table + validation
  02_time_series_and_trends.ipynb    state series, Mann-Kendall trends, peaks
  03_hotspots_gi_star.ipynb          weekly Getis-Ord Gi* hot/cold spots
  04_rainfall_and_lags.ipynb         CHIRPS weekly rainfall, lagged correlations
data/
  sample/       3 NCDC reports (weeks 34, 42, 52) so notebook 01 runs without the full set
  boundaries/   OCHA admin-1 shapefile (37 features)
  processed/    CSV outputs of the notebooks (committed)
results/        figures
reports/        full set of 26 NCDC PDFs (not committed, see .gitignore)
```

Notebooks are self-contained: each defines its own functions, with docstrings listing **Inputs / Parameters / Outputs**. Run them in order; each reads the CSVs written by the previous one.

## Setup

Python 3.12 with [uv](https://docs.astral.sh/uv/).

```bash
brew install poppler          # provides pdftotext (macOS); apt install poppler-utils on Linux
uv sync
uv run jupyter lab
```

Main packages: pandas, numpy, scipy, matplotlib, geopandas, libpysal, esda, rasterio, rasterstats, earthengine-api.

**Earth Engine is only needed to re-download rainfall.** `data/processed/rainfall_weekly_state.csv` is committed, so notebook 04 runs without an account. To refresh it, authenticate once (`earthengine authenticate`), set your own Google Cloud project ID, and set `REFRESH = True` in the notebook:

```bash
export EE_PROJECT=your-cloud-project-id
```

**No PDFs?** Notebook 01 falls back to `data/sample/` and runs its self-checks on those three reports.

## What each notebook does

| Notebook | Key functions | Main outputs |
|---|---|---|
| 01 | `extract_report`, `build_dataset`, `parse_weekly_sentence`, `parse_table_rows`, `failed_checks`, `continuous_runs` | `weekly_state_cases.csv`, `validation_report.csv`, `fig_epicurve.png` |
| 02 | `mann_kendall`, `state_summary`, `longest_zero_run` | `state_trends.csv`, `fig_state_timeseries.png` |
| 03 | `gi_star`, `min_distance_band`, `load_states`, `z_to_bin` | `gi_star_weekly.csv`, `fig_gi_star_weeks.png`, `fig_hotspot_counts.png` |
| 04 | `fetch_weekly_rainfall`, `lag_correlations`, `week_ranges` | `rainfall_weekly_state.csv`, `lag_correlations.csv`, `fig_rain_cases_top_states.png`, `fig_lag_correlation.png` |

### Methods in brief

- **Extraction:** weekly counts are read from the sentence "In the reporting week, N states reported X suspected cases - State (n), ..." in each report; the state table is used as a cross-check. Epi weeks run Monday to Sunday (week 1 of 2021 starts 2021-01-04).
- **Trend:** Mann-Kendall test (Kendall tau-b via `scipy.stats.kendalltau`).
- **Hot spots:** Getis-Ord Gi* with a fixed-distance band and binary weights including the focal state, in the Africa Albers Equal Area projection (ESRI:102022). Confidence bins at |z| >= 1.645 / 1.960 / 2.576 (90 / 95 / 99%). The default band is the smallest distance that gives every state at least one neighbour (about 195 km). An optional cross-check against `esda` is included.
- **Rainfall:** CHIRPS v3 daily (`UCSB-CHC/CHIRPS/V3/DAILY_SAT`, 0.05 degrees) summed to epi weeks and averaged over each state.
- **Lags:** Pearson and Spearman correlation of weekly cases with rainfall lagged 0 to 4 weeks, for the six states with the most cases.

## Data

| Dataset | Source | Notes |
|---|---|---|
| Weekly cholera counts | NCDC cholera situation reports | 24 weeks of 2021 (24, 25, 27, 30, 32-49, 51, 52) x 37 states = 888 rows |
| Admin-1 boundaries | OCHA / HDX Common Operational Datasets | check the licence on HDX before reuse |
| Rainfall | CHIRPS v3 (UCSB Climate Hazards Center) via Google Earth Engine | public domain |

Missing weeks: 26, 28, 29 (monthly update), 31 and 50 were not available. The longest unbroken run is weeks 32-49 (18 weeks, 16,638 cases), which is the window used for trends and hot spots.

## Key results

- **Data quality:** the extracted weekly totals match the total printed in each report in 23 of 24 weeks (week 24 prints none and is unverified). Where the state table is readable it matches the sentence counts.
- **Trend:** national cases fall over weeks 32-49 (Mann-Kendall tau = -0.83, p < 0.001). Bauchi accounts for 4,845 cases, 29.1% of the window total. Borno shows no significant trend (p > 0.05).
- **Hot spots:** weekly Gi* flags north-central states (Bauchi, Kano, Jigawa, Gombe, Plateau) in weeks 32-36 and north-western states (Katsina, Zamfara) around week 40. The number of hot-spot states per week declines from 5-7 early in the window to about 2-4 late.
- **Rainfall:** weekly cases and rainfall rise and fall together through the rainy season in the northern states. Correlations with lagged rainfall are positive in all six states examined (Spearman roughly 0.4 to 0.85, Borno about 0.1-0.2).

Figures: `results/fig_epicurve.png`, `fig_state_timeseries.png`, `fig_gi_star_weeks.png`, `fig_hotspot_counts.png`, `fig_rain_cases_top_states.png`, `fig_lag_correlation.png`.

## Limitations

- **One year, 24 weeks, 37 areas.** Few time points per state; weeks with missing reports are gaps, not zeros.
- **Reporting artefacts.** Counts are as first reported (later reports revise earlier weeks). A blank state is read as 0 but may mean "not reporting"; this matters most in the dry season, when many states show zero weeks.
- **Weekly Gi* is relative and space-only.** Each week compares states with the others in that week, so hot spots appear even as total cases fall, and at very low counts they mostly highlight clusters of zeros. It is not a space-time analysis.
- **Space-time (EHSA) was run separately in ArcGIS Pro, not in these notebooks.** A 37-location x 18-week cube (default 168,088 m distance) returned no significant emerging-hot-spot pattern for any state, with an overall decreasing trend (z = -4.77). It is not reproduced here.
- **Distance band differs:** the notebooks use about 195 km so every state has a neighbour; the ArcGIS cube used 168 km.
- **Mann-Kendall p-values are optimistic** because autocorrelation is ignored.
- **Rainfall is a seasonal confounder.** Cases and rainfall share a seasonal shape, so the positive correlations describe co-movement, not a lagged effect, and the data do not show a "dry spell precedes cases" pattern. CHIRPS daily values are derived from pentad/monthly products, so weekly sums are more reliable than single days.
- **Lake Chad extent** (surface-water change) was not analysed.

## Future steps

- Deseasonalise or use state-specific rainfall anomalies and dry-spell definitions before testing lags.
- Add more years of NCDC reports to give each state more weeks.
- Space-time analysis in Python (space-time cube, emerging hot spots) and dynamic time warping between rainfall and case series.
- Add a Lake Chad water-extent layer to test the basin hypothesis directly.
- Interactive map of weekly cases and hot spots (e.g. folium).

## Licence and credits

Code: add a licence file (MIT suggested). Case data: Nigeria Centre for Disease Control (NCDC). Boundaries: OCHA. Rainfall: Climate Hazards Center, UC Santa Barbara (CHIRPS).
