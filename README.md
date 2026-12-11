<p align="center">
  <img src="assets/banner.png" alt="Urban Intelligence — NYC 311 Service Analytics" width="100%">
</p>

# Urban Intelligence
### NYC 311 Service Analytics

*Investigating urban service disparities through large-scale data
processing, statistical modelling and data visualisation.*

![Python](https://img.shields.io/badge/Python-E8EFE9?style=flat-square&logo=python)
![DuckDB](https://img.shields.io/badge/DuckDB-E8EFE9?style=flat-square)
![SQL](https://img.shields.io/badge/SQL-E8EFE9?style=flat-square)
![Parquet](https://img.shields.io/badge/Parquet-E8EFE9?style=flat-square)
![Tableau](https://img.shields.io/badge/Tableau-E8EFE9?style=flat-square)
![Status](https://img.shields.io/badge/Status-In_Development-D9E7DD?style=flat-square)

---

## Overview

Urban Intelligence is an independent applied data science project
examining geographical, temporal and socioeconomic differences
in NYC residential noise complaint closure times.

The project combines large-scale public sector data with US Census
income estimates to investigate patterns in urban service delivery.

## Dataset

| Metric | Value |
|---|---:|
| Original source records | Approx. 22 million |
| Filtered source records | Approx. 10 million |
| Analysed residential noise requests | 1,139,517 |
| Regression observations | 199,739 |
| Study period | 2023–2025 |

**Data sources**

- [NYC Open Data — 311 Service Requests](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9/about_data)
- [US Census Bureau — American Community Survey](https://data.census.gov/)

## Key Findings

- Median closure times in the Bronx are approximately 2.54 times
  those in Manhattan.
- Geographic disparities persist after controlling for income
  and temporal characteristics.
- The relationship between income and closure time weakens
  substantially after accounting for borough differences.
- Longer closure times are associated with fewer recorded
  interventions.

These findings describe statistical associations, not causal effects.

## Technical Architecture

```mermaid
flowchart TD
    A[NYC Open Data] --> C[Python and DuckDB]
    C --> D[Parquet Storage]
    D --> E[SQL Analytics]
    B[US Census API] --> F[Statistical Modelling]
    D --> F
    E --> G[Tableau Visualisation]
    F --> G
```

## Visual Analytics

Interactive visual analytics developed in Tableau to investigate
geographical disparities, temporal patterns and operational outcomes
across NYC residential noise complaints.

### Featured Analysis — Geographic Disparities

<p align="center">
  <img src="visuals/tableau/01_borough_closure_times.png" width="90%" alt="Borough closure times">
</p>

<details>
<summary><b>01 — Geographic Disparities</b></summary>

### Borough-level closure times

![Borough comparison](visuals/tableau/01_borough_closure_times.png)

</details>

<details>
<summary><b>02 — Temporal Trends & Complaint Demand</b></summary>

### Monthly closure trends

![Monthly trends](visuals/tableau/02_monthly_closure_trends.png)

### Monthly complaint volume

![Monthly demand](visuals/tableau/02b_monthly_complaints_volume.png)

</details>

<details>
<summary><b>03 — Operational Outcomes</b></summary>

### Closure outcomes by waiting time

![Closure outcomes](visuals/tableau/03_closure_outcomes.png)

</details>

<br>

**[Explore the complete visualisation gallery →](visuals/tableau/README.md)**

*Interactive Tableau dashboards are currently in development.*

## Analytical Methodology

- Large-scale data filtering and validation
- CSV-to-Parquet conversion
- SQL aggregation and percentile analysis
- US Census API integration
- Spearman correlation analysis
- Multivariate log-linear regression
- Clustered standard errors and sensitivity analysis

## Research Findings

The complete analytical findings and limitations are available
in the [research documentation](report/findings.md).

## Development Roadmap

- [x] Data acquisition and cleaning
- [x] DuckDB analytical pipeline
- [x] SQL-based exploratory analysis
- [x] Socioeconomic statistical analysis
- [x] Multivariate regression
- [ ] Interactive Tableau dashboards
- [ ] Time series forecasting
- [ ] Machine learning and anomaly detection
- [ ] Geospatial analytics
- [ ] Automated data ingestion and testing
- [ ] Final research report

## Limitations

Complaint records reflect reporting behaviour, not necessarily
the actual distribution of noise incidents.

Time to administrative closure does not necessarily measure
police arrival or successful problem resolution.

The analysis focuses on residential noise complaints and should
not be generalised to all municipal services.

## Author

**Marcela Poli**

Data Science · Artificial Intelligence · Data Engineering

[LinkedIn](https://www.linkedin.com/in/marcela-salomoni-poli-996b56354)

## License

MIT License
