# U.S. Airline Flight Delays: A 22-Year Analysis (2003–2025)
 
An analysis of more than two decades of U.S. domestic flight data to answer a simple question: **what causes flight delays, and which causes matter most?** Built with SQL and Snowflake for the analysis, and Power BI for the dashboard.
 
![Dashboard](Screenshot 2026-07-31 112623.png)
 
## Overview
 
Using the U.S. Department of Transportation's on-time performance data, this project examines nearly 144 million flights across 22 years to understand how often flights are delayed, why, which carriers perform best, and how delays shift by season and over time.
 
The goal was to take a large, real-world dataset and turn it into a clear, defensible story — the kind of analysis that supports business decisions.
 
## Data
 
- **Source:** U.S. DOT Bureau of Transportation Statistics (BTS), Airline On-Time Performance — Delay Cause summary statistics
- **Coverage:** January 2003 – 2025
- **Scale:** ~143.8 million flights across 38 carriers
- **Grain:** Each row summarizes one carrier at one airport in one month, including flight counts, delayed-flight counts, and delay minutes broken out by cause
## Tools
 
- **SQL** — all analysis and aggregation
- **Snowflake** — data warehouse hosting the dataset
- **Power BI** — dashboard and visualizations
## Key Findings
 
### 1. Nearly one in five flights is delayed
Across 22 years and roughly 143.8 million flights, **19.2%** arrived 15 or more minutes late (27.6 million delayed flights). This 15-minute threshold is the official BTS definition of a delayed flight.
 
### 2. Late-arriving aircraft is the single largest cause of delay
Ranked by total delay minutes over the full period:
 
| Cause | Delay minutes | What it means |
|---|---|---|
| Late-arriving aircraft | 637M | The plane arrived late from its previous flight (the "domino effect") |
| Carrier | 521M | Causes within the airline's control (maintenance, crew, fueling, etc.) |
| National Airspace System | 408M | Air traffic control, congestion, airport operations |
| Weather | 89M | Extreme weather |
| Security | 3M | Security-related (negligible by comparison) |
 
The headline insight: delays are driven far more by **cascading knock-on effects** than by weather. A single late aircraft in the morning ripples across the rest of the day. And because a late-arriving aircraft is often late due to a *carrier* issue on its prior leg, the airline's own operations likely drive an even larger share of total delay than any single category shows.
 
### 3. Delta had the best on-time record among major carriers
Delay rates ranged from 7% to 31.5% across 38 carriers. The worst performers were mostly small regional airlines. Among high-volume major carriers, the ranking was:
 
| Carrier | Delay rate |
|---|---|
| Delta Air Lines (DL) | **16.0%** |
| Southwest (WN) | 18.8% |
| United (UA) | 19.6% |
| American (AA) | 20.7% |
| JetBlue (B6) | 24.4% |
 
Delta beat the 19.2% industry average and posted the lowest delay rate of any major U.S. carrier over the period.
 
### 4. Delays follow clear seasonal and historical patterns
 
**By season** — delays show a double peak: **summer** (June 23.1%, July 22.8%) driven by storms and heavy travel, and **December** (22.7%) driven by winter weather and holidays. **September is the calmest month at 14.9%** — meaning a summer flight is roughly 50% more likely to be delayed than a September one.
 
**By year** — delays peaked at 24.2% in 2007, stayed broadly stable (17–21%) through the 2010s, then collapsed to **9.3% in 2020** as COVID-19 grounded air travel — the single clearest anomaly in the dataset — before rebounding to ~20% by 2022. Notably, despite decades of flight growth, delay rates show **no long-term upward trend** (18.3% in 2025 vs. 17.1% in 2003).
 
## A Note on Data Validation
 
An early version of the baseline query returned a delay rate of 96.6% — an obviously impossible figure, since real airline delay rates run 15–20%. Rather than accept the output, I traced the cause: the dataset is pre-aggregated, so the delay column held *total delay minutes* per group rather than a per-flight value. Correcting the query to sum the appropriate flight-count columns produced the accurate 19.2% rate. Validating outputs against real-world expectations was central to trusting every finding here.
 
## Repository Contents
 
- `README.md` — this summary
- `dashboard.png` — the Power BI dashboard
- `flight-delays-analysis.pbix` — the Power BI file
- `queries.sql` — the SQL queries behind each finding
## Sample Query
 
The corrected baseline calculation:
 
```sql
SELECT
  SUM(ARR_FLIGHTS) AS total_flights,
  SUM(ARR_DEL15) AS delayed_flights,
  ROUND(100.0 * SUM(ARR_DEL15) / SUM(ARR_FLIGHTS), 1) AS pct_delayed
FROM airlines;
```
 
## Possible Extensions
 
- Rebuild the analysis in Python (pandas) and add a delay-prediction model with scikit-learn
- Connect Power BI directly to Snowflake for live refresh
- Add airport-level analysis to identify the most delay-prone hubs
---
 
*Author: [Your Name] — built as a portfolio project analyzing aviation operations data.*
