# Cyclistic Bike-Share Analysis

**Muath Muslih Alharthi** — Google Data Analytics Professional Certificate capstone

## Executive summary
How do annual members and casual riders use bikes differently? I explored 5.8 million public Divvy trip records and retained 5,649,082 rides from ten available months (December 2025 and February–October 2026). The aim is to inform strategies for converting casual riders to annual memberships, not to estimate individual conversion likelihood.

| Metric | Member | Casual |
|---|---:|---:|
| Recorded rides | 3,605,801 | 2,043,281 |
| Share of rides | 63.83% | 36.17% |
| Mean minutes | 12.17 | 18.19 |
| Median minutes | 8.79 | 11.26 |
| Weekend share | 23.80% | 37.67% |
| Electric bike share | 69.60% | 75.57% |
| 08:00 share | 7.18% | 3.52% |
| 17:00 share | 10.79% | 9.49% |

Shares by time and bike type are calculated within each rider category.

![Ride volume](visualizations/01_total_rides.png)

![Ride duration](visualizations/02_ride_duration.png)

## Business task and stakeholders
Cyclistic is the fictional bike-share business in Google's case study. Lily Moreno and the marketing team need evidence about rider behavior to guide membership marketing; executives review the strategy. The underlying source is real Divvy trip data, not a proprietary Cyclistic database.

## Data and approach
- Python, pandas, Matplotlib, Jupyter Notebook.
- Source: [Divvy trip data](https://divvy-tripdata.s3.amazonaws.com/index.html), subject to the [Divvy data license agreement](https://www.divvybikes.com/data-license-agreement).
- Ten files: `202512-divvy-tripdata.csv` and `202602-divvy-tripdata.csv` through `202610-divvy-tripdata.csv`.
- November 2025 and January 2026 are not covered by complete source files in this snapshot. January 2025 was outside the intended period and was not loaded.
- Merged and validated file schemas; removed 35 exact duplicate rows; converted timestamps; calculated duration in minutes; excluded 150,897 rides outside the inclusive 1–1,440 minute bounds; excluded 22 rides starting in incomplete months. Missing station data retained for non-location analyses. Final: 5,649,082 rides, 17 columns, 97.40% retained.
- Duration exclusions: 2.14% for members, 3.41% for casual rides; thresholds are analytical assumptions and may affect comparisons.

## Findings
### Weekly and hourly behavior
Members peak on Tuesday (16.29% of their trips); casual rides peak on Saturday (21.42%). Weekend share differs by 13.87 percentage points. Members have a distinct morning peak at 08:00 and both groups peak at 17:00. Patterns are consistent with commute/leisure hypotheses, but they do not establish trip purpose.

![Weekday distribution](visualizations/03_weekly_usage.png)

![Hour distribution](visualizations/04_hourly_usage.png)

### Monthly volume and bike type
Casual volume peaks in July (345,551); member volume peaks in August (511,009). July and August account for about one-third of all casual rides across the observed months. This suggests an opportunity to test summer acquisition campaigns. Electric bikes represent most observed rides in both categories; a difference in availability or price could explain part of the gap.

![Monthly volume](visualizations/05_monthly_usage.png)

![Bike type](visualizations/06_bike_preferences.png)

## Recommendations
1. **Seasonal acquisition:** test membership campaigns before and during summer; measure conversion lift against a randomized holdout.
2. **Electric-bike messaging:** test membership benefits and messaging after evaluating cost and fleet availability; measure incremental conversions and acquisition cost.
3. **Use-case messaging:** test commuting versus leisure messages and weekend exposure; measure conversions by randomized campaign group.

Proposals are not implemented and outcomes are not claimed.

## Limitations
The dataset is trip-level, with no persistent customer ID, trip purpose, prices, revenues, or membership conversion outcomes. Monthly coverage is incomplete; raw monthly totals are not adjusted for calendar days or weather. No causal effect is inferred. Missing station fields preclude comprehensive location analysis. No external marketing or financial data were used.

## Reproduce
1. Check source license terms and download the ten exact monthly files from the source link into `data/raw/`. The public data files and large derived CSV are intentionally not included.
2. Install dependencies: `python -m pip install -r requirements.txt`.
3. Open `notebooks/01_cyclistic_analysis.ipynb` from the notebooks directory. Restart the kernel and Run All. A substantial amount of RAM and disk space is needed.
4. Code creates `data/processed/cyclistic_cleaned.csv` and six PNG charts. The reviewed summary data and supplied figures are included; the count chart was regenerated from the corrected saved counts.

**Review status:** the original notebook's saved outputs were reconciled against the monthly, daily and bike-type totals. The portfolio notebook was reorganized to avoid stale variables and to apply the month filter before saving. Full-data execution of this revised notebook has not been independently performed here because the ten source CSVs were unavailable. A local clean run is required before publishing/relying on reproducibility.

## Project files
- [Analysis notebook](notebooks/01_cyclistic_analysis.ipynb)
- [Stakeholder report (PDF)](reports/Cyclistic_Case_Study_Compatible.pdf)
- [Charts](visualizations/)

## Acknowledgements
Case scenario: Google Data Analytics Capstone on Coursera. Data: Divvy public trip records. AI was used for guided learning, code explanations, review, and portfolio formatting; the learner ran the original analysis locally. This is an educational portfolio case study, not professional work for Divvy.
