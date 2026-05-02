# US Higher Education Enrollment & Outcomes Dashboard

A Power BI dashboard built to analyze enrollment trends, student retention, and graduation outcomes across US higher education institutions using data from the US Department of Education's College Scorecard.

---

## Dashboard Preview

> *Open the `.pbix` file in Power BI Desktop or view the exported PDF for a static preview.*

---

## Business Questions Answered

- How has student enrollment trended across public, private nonprofit, and private for-profit institutions from 2022 to 2024?
- Which US states have the highest average student retention rates?
- Is there a correlation between institutional retention rates and graduation rates?
- How has total enrollment changed year-over-year?

---

## Key Metrics

| Metric | Description |
|---|---|
| Total Enrolled | Total undergraduate enrollment across all institutions |
| Avg Retention Rate | Average full-time student retention rate by institution |
| Avg Graduation Rate | Average 4-year graduation rate (C150_4) |
| YoY Enrollment Change | Year-over-year percentage change in total enrollment |

---

## Visuals Built

- **KPI Cards** — Snapshot of total enrollment, retention rate, graduation rate, and YoY change
- **Line Chart** — Enrollment trend by institution type (Public, Private Nonprofit, Private For-Profit) across 3 years
- **Bar Chart** — Top 15 states ranked by average retention rate
- **Scatter Plot** — Retention vs graduation rate correlation by institution, sized by enrollment and colored by institution type with quadrant lines at 70%

---

## Technical Highlights

- **Data modeling** — Star schema with YearTable dimension connected to appended Enrollment fact table
- **Power Query** — Cleaned and transformed 3 years of raw College Scorecard CSV data including handling of suppressed values, N/A errors, and type conversions
- **DAX measures** — YoY enrollment change, averages with null handling, formatted display measures for KPI cards
- **Data source integration** — Appended 3 separate annual CSV files into a single unified Enrollment table

---

## Data Source

**US Department of Education — College Scorecard**
- Website: [collegescorecard.ed.gov](https://collegescorecard.ed.gov/data)
- Files used:
  - `Most-Recent-Cohorts-Institution.csv` (2022)
  - `MERGED2023_24_PP.csv` (2023)
  - `MERGED2024_25_PP.csv` (2024)
- Key columns: UNITID, INSTNM, STABBR, CONTROL, UGDS, RET_FT4, C150_4, C200_4

---

## Tools Used

| Tool | Purpose |
|---|---|
| Power BI Desktop | Report building, data modeling, DAX |
| Power Query (M) | Data ingestion, cleaning, transformation |
| DAX | Measures, KPIs, calculated columns |
| Excel | Initial column trimming of raw CSV files |

---

## Files in This Repository

| File | Description |
|---|---|
| `US_Higher_Education_Dashboard.pbix` | Power BI file — open in Power BI Desktop |
| `US_Higher_Education_Dashboard.pdf` | Static PDF export for quick preview |
| `README.md` | This file |

---

## About

Built as part of a Business Intelligence portfolio to demonstrate end-to-end BI development skills including data ingestion, transformation, modeling, DAX, and dashboard design.

*Developed by [Your Name] — [Your LinkedIn URL]*
