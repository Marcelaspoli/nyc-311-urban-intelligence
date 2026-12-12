
# Urban Intelligence | Visual Analytics

A collection of analytical visualisations investigating geographical,
temporal, operational and socioeconomic patterns in NYC 311 residential
noise complaints between 2023 and 2025.

**Technology:** Tableau · Python · DuckDB · SQL · Statsmodels

[← Back to project overview](README.md)

---

## 01. Geographic Disparities

### Borough-level closure times

**Objective:** Compare median and 90th-percentile administrative
closure times across the five NYC boroughs.

![Borough comparison](01_borough_closure_times.png)

**Key finding:** The Bronx exhibits substantially longer closure
times than other boroughs, particularly Manhattan.

---

## 02. Temporal Intelligence

### Monthly closure trends

**Objective:** Identify historical trends, seasonal fluctuations
and changes in administrative closure times.

![Monthly trends](02_monthly_closure_trends.png)

### Monthly complaint demand

**Objective:** Examine changes in complaint volume and identify
periods of unusually high demand.

![Monthly demand](02b_monthly_complaints_volume.png)

---

## 03. Operational Outcomes

### Closure outcomes by waiting time

**Objective:** Investigate the association between administrative
closure duration and recorded complaint outcomes.

![Closure outcomes](03_closure_outcomes.png)

**Key finding:** Longer closure intervals are associated with
a higher proportion of complaints recorded as having no evidence
and a lower proportion recording action taken.

---
## 04. Temporal Demand & Closure Patterns

**Objective:** Identify temporal variations in complaint demand
and administrative closure times across weekdays and hours.

![Temporal heatmap](04_temporal_heatmap.png)
![Temporal closure times heatmap](04b_temporal_closure_heatmap.png)

**Key finding:** Complaint demand peaks during late-night weekend
hours, while the longest median closure times occur during
weekday afternoon periods.

**Interactive functionality:** Parameter-driven metric selection
between complaint volume and median closure time.

---

## 05. Community District Disparities

**Objective:** Investigate geographical disparities at the
community district level, beyond borough-level comparisons.

![Community district ranking](05_district_ranking.png)

**Key finding:** Bronx Community District 12 exhibits the
longest median and 90th-percentile closure times among
eligible districts.

**Interactive functionality:** Dynamic Top N ranking,
borough filtering and median/P90 metric selection.

**Methodology:** Only districts with at least 500 recorded
complaints are included.
---
## Upcoming Visualisations

- 06 — Bronx CB12 demand surge
- 07 — Household income and closure-time association
- 08 — Adjusted borough regression estimates
- 09 — Income sensitivity analysis

---

## Methodological Note

Administrative closure time does not necessarily represent
police arrival time or successful complaint resolution.
Observed statistical associations do not establish causation.

**Data sources:** NYC Open Data and US Census Bureau.

