# Supply Chain Performance Dashboard
**Excel · Business Analytics · Supply Chain Management**

A portfolio project built to demonstrate supply chain analytics skills including KPI design, supplier evaluation, data modelling, and executive dashboarding — all within Microsoft Excel.

---

## Project Overview

This workbook analyses **144 supply chain transactions** across **12 SKUs**, **5 suppliers**, and **4 distribution centre regions** over a full financial year (Jan–Dec 2024). Every figure on the dashboard is computed live from the raw data using Excel formulas — no hardcoded numbers.

---

## What's Inside

| Sheet | Description |
|---|---|
| **About** | Project overview, KPI definitions, and navigation guide |
| **Raw Data** | 144 transaction rows — the single source of truth for all calculations |
| **KPI Summary** | Month-by-month KPIs computed via SUMIF / COUNTIFS / AVERAGEIF |
| **Supplier Scorecard** | Weighted performance ranking across 5 suppliers |
| **Dashboard** | Executive-level visual dashboard with KPI tiles, 6 charts, and insights |

---

## KPIs Tracked

- **Fill Rate** — Qty Delivered ÷ Qty Ordered (benchmark: ≥ 95%)
- **OTIF %** — On-Time AND In-Full (Actual LT ≤ Promised LT, Qty ≥ 95% of order)
- **Average Lead Time** — Per supplier and per month
- **Stockout Events** — Months where fill rate fell below 90%
- **Defect Rate** — Defects ÷ Units Delivered per supplier
- **Weighted Supplier Score** — Fill Rate (30%) + OTIF (25%) + Lead Time (20%) + Quality (15%) + Cost (10%)

---

## Key Findings

- Annual **Fill Rate of 92.1%** sits below the 95% industry benchmark — driven by TechSource (88.6%) underperforming
- Portfolio **OTIF of 26.4%** is critically low; TechSource scored only 5.6%, signalling consistent lead time failures
- **49 stockout events** in FY2024, heaviest in September and November — a seasonal pattern addressable with a 10–15% safety stock uplift for Coffee and Apparel SKUs
- **BrewCo** ranked #1 supplier (84.7/100); recommended as primary consolidation target
- **Recommendation:** Dual-source Appliance SKUs to reduce TechSource dependency risk

---

## Excel Skills Demonstrated

- `SUMIF`, `COUNTIFS`, `AVERAGEIF` — formula-driven KPI computations referencing Raw Data
- `RANK()` — dynamic supplier ranking
- Conditional formatting with colour scales (green → amber → red)
- Dashboard design — KPI tiles, section headers, chart layout
- Line, column, and horizontal bar charts with per-series colour coding
- Structured workbook navigation across 5 interconnected sheets

---

## About

**Talha Masud**
Bachelor of Business — Business Analytics & Supply Chain Management
University of Wollongong, 2025
Sydney, NSW

[LinkedIn](https://www.linkedin.com/in/talha-masud-ba90751a0/) · talhamasud967@gmail.com
