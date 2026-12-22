# Capital Bikeshare Operational Demand Analysis (2011-2012)

## Overview

This project analyzes the **Bike Sharing Dataset** (Capital Bikeshare, Washington, D.C., 2011-2012) to answer how a bike-sharing operator can optimize fleet availability across hours of the day, user segments, seasons, and weather conditions.

## Dataset & Attribution

- **Source:** [UCI Machine Learning Repository — Bike Sharing Dataset](https://archive.ics.uci.edu/)
- **Authors / Attribution:** Hadi Fanaee-T and Joao Gama; UCI Machine Learning Repository.
- **License:** CC BY 4.0
- **Files:** `hour.csv` (17,379 rows, 17 columns; primary storytelling data) and `day.csv` (731 rows, 16 columns; daily context). Zero missing values and zero duplicates in the inspected hourly data.

## Deliverables

- `report.txt` — Executive narrative report, tables, recommendations, and limitations.
- `README.md` — Project documentation and reproducibility notes.
- `bike_sharing_presentation.pdf` — 7-slide management deck (1. Business Problem, 2. Dataset & Methodology, 3. Demand Pattern, 4. User Behavior & Weather, 5. Key Findings, 6. Business Recommendations, 7. Limitations & Conclusion).

## Visual Evidence Referenced

- `hourly_demand.png` — Average hourly rental demand showing morning (08:00) and evening (17:00-18:00) peaks.
  ![hourly_demand](/outputs/hourly_demand.png)
- `user_behavior.jpg` — Comparison of casual vs. registered rental patterns.
  ![user_behavior](/outputs/user_behavior.png)
- `season_demand.png` — Seasonal variation across Spring, Summer, Fall, and Winter.
  ![season_demand](/outputs/season_demand.png)
- `weather_day_demand.png` — Demand across weather situations and working vs. non-working days.
  ![weather_day_demand](/outputs/weather_day_demand.png)

## Summary Recommendations

| Proven Finding                                            | Business Implication                | Recommendation                                                                     |
| --------------------------------------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------- |
| Bimodal hourly peaks (08:00 & 17:00-18:00)                | Fleet needs shift sharply by hour   | Rebalance before peaks and schedule maintenance overnight; run A/B station pilots. |
| Registered (\~81.2% mean share) vs. casual leisure demand | Segments differ by day and corridor | Allocate commuter stations on working days and leisure hubs on weekends/holidays.  |
| Clear > Mist/Cloudy > Light Rain/Snow                     | Rental volume drops in bad weather  | Adjust van redistribution and promos using short-term weather forecasts.           |

## Limitations

- Data is from **2011-2012** and may not capture modern commuter behavior, micromobility competitors, or e-bikes.
- Explicit hourly-to-daily total reconciliation was not printed in the provided notebook output; add a `df['cnt'].sum() == daily_df['cnt'].sum()` assertion when re-running.
