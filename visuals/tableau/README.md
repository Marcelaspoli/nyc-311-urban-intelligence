
# Urban Intelligence | Visual Analytics

A collection of analytical visualisations investigating geographical,
temporal, operational and socioeconomic patterns in NYC 311 residential
noise complaints between 2023 and 2025.

**Technology:** Tableau · Python · DuckDB · SQL · Statsmodels

[← Back to project overview](../README.md)

---

## 01. Geographic Disparities

### Borough-level closure times

**Objective:** Compare median and 90th-percentile administrative
closure times across the five NYC boroughs.

![Borough comparison](visuals/tableau/01_borough_closure_times.png)

**Key finding:** The Bronx exhibits substantially longer closure
times than other boroughs, particularly Manhattan.

---

## 02. Temporal Intelligence

### Monthly closure trends

**Objective:** Identify historical trends, seasonal fluctuations
and changes in administrative closure times.

![Monthly trends](visuals/tableau/02_monthly_closure_trends.png)

### Monthly complaint demand

**Objective:** Examine changes in complaint volume and identify
periods of unusually high demand.

![Monthly demand](visuals/tableau/02_monthly_complaints_volume.png)

---

## 03. Operational Outcomes

### Closure outcomes by waiting time

**Objective:** Investigate the association between administrative
closure duration and recorded complaint outcomes.

![Closure outcomes](visuals/tableau/03_closure_outcomes.png)

**Key finding:** Longer closure intervals are associated with
a higher proportion of complaints recorded as having no evidence
and a lower proportion recording action taken.

---

## Upcoming Visualisations

- 04 — Weekday and hourly demand patterns
- 05 — Community district rankings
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

[← Back to project overview](../README.md)
