# Nifty 100 Financial Intelligence Platform

An end-to-end data analytics project covering the Indian mutual fund industry —
from raw data ingestion and live NAV API integration, through data cleaning and
a SQLite star-schema database, to exploratory data analysis, performance &
risk analytics, and an interactive Power BI dashboard.

---

## 1. Project Overview

This repository contains a 6-phase capstone pipeline:

| Phase | Focus | Key Outputs |
|-------|-------|-------------|
| Day 1 | Data ingestion + live NAV API | `scripts/etl_pipeline.py`, `scripts/live_nav_fetch.py`, `requirements.txt` |
| Day 2 | Data cleaning + SQLite star schema | `data/processed/*.csv`, `data/db/bluestock_mf.db`, `sql/schema.sql`, `sql/queries.sql`, `data_dictionary.md` |
| Day 3 | Exploratory data analysis | `notebooks/03_eda_analysis.ipynb` (15+ Plotly/Seaborn charts) |
| Day 4 | Performance analytics | `notebooks/04_performance_analytics.ipynb`, `scripts/compute_metrics.py`, `fund_scorecard.csv`, `alpha_beta.csv` |
| Day 5 | Power BI dashboard | `dashboard/bluestock_mf.pbix` |
| Day 6 | Advanced risk analytics | `notebooks/05_advanced_analytics.ipynb`, `scripts/recommender.py`, `var_cvar_report.csv` |

The dataset covers **40 mutual fund schemes** across major AMCs (SBI, HDFC,
ICICI, Axis, Kotak, Mirae Asset, Nippon, ABSL, DSP, UTI, etc.), with daily NAV
history (2022–2026), ~32,800 investor transactions, scheme performance metrics,
AUM, SIP inflows, folio counts, benchmark indices, and portfolio holdings.

---

## 2. Project Structure

```
bluestock_mf_capstone/
├── data/
│   ├── raw/                       # Original downloaded files
│   ├── processed/                 # Cleaned, merged CSVs
│   └── db/                        # bluestock_mf.db (SQLite)
├── notebooks/
│   ├── 01_data_ingestion.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda_analysis.ipynb
│   ├── 04_performance_analytics.ipynb
│   └── 05_advanced_analytics.ipynb
├── scripts/
│   ├── etl_pipeline.py
│   ├── live_nav_fetch.py
│   ├── compute_metrics.py
│   └── recommender.py
├── sql/
│   ├── schema.sql
│   └── queries.sql
├── dashboard/
│   └── bluestock_mf.pbix
├── reports/
│   ├── Final_Report.pdf
│   └── Presentation.pptx
├── data_dictionary.md
├── requirements.txt
└── README.md
```

---

## 3. Setup Instructions

### Prerequisites
- Python 3.9+
- pip
- (Optional) Power BI Desktop — to open/edit the dashboard

### 3.1 Clone the repository
```bash
git clone https://github.com/Dishanaveen18/bluestock_mf_capstone.git
cd bluestock_mf_capstone
```

### 3.2 Create a virtual environment (recommended)
```bash
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
```

### 3.3 Install dependencies
```bash
pip install -r requirements.txt
```

`requirements.txt` includes: `pandas`, `numpy`, `matplotlib`, `seaborn`,
`plotly`, `sqlalchemy`, `requests`, `scipy`, `jupyter`.

---

## 4. File Descriptions

### Scripts (`scripts/`)
| File | Purpose |
|------|---------|
| `etl_pipeline.py` | Loads all raw CSVs from `data/raw/`, profiles them (`.shape`, `.dtypes`, `.head()`), applies cleaning rules, and writes cleaned CSVs to `data/processed/` and tables to `data/db/bluestock_mf.db`. |
| `live_nav_fetch.py` | Calls the [mfapi.in](https://www.mfapi.in/) API to fetch live NAV history for HDFC Top 100 (125497), SBI Bluechip (119551), ICICI Bluechip (120503), Nippon Large Cap (118632), Axis Bluechip (119092), and Kotak Bluechip (120841); saves results to `data/raw/`. |
| `compute_metrics.py` | Computes daily returns, CAGR, Sharpe, Sortino, Alpha/Beta, max drawdown, VaR/CVaR, and the composite fund scorecard for all 40 schemes. |
| `recommender.py` | Simple risk-based fund recommender — takes a risk appetite (Low / Moderate / High), maps it to a `risk_grade`, and returns the top 3 funds by Sharpe ratio within that grade. |

### Data — Processed (`data/processed/`)
| File | Rows | Description |
|------|------|-------------|
| `clean_nav.csv` | 46,000 | Daily NAV per scheme (forward-filled, deduplicated, validated > 0) |
| `clean_transactions.csv` | 32,778 | Investor transactions with type, amount, demographics |
| `clean_performance.csv` | 40 | Fund master attributes (AMC, category, expense ratio, fund manager, risk category, etc.) |
| `clean_scheme_perf.csv` | 40 | Returns, Sharpe, Sortino, Alpha/Beta, std dev, max drawdown, AUM, risk grade |
| `clean_aum.csv` | 90 | AUM by fund house and date (2022–2025) |
| `clean_sip_inflows.csv` | 48 | Monthly SIP inflow, active accounts, YoY growth |
| `clean_category_inflows.csv` | 144 | Monthly net inflow by fund category |
| `clean_folio_count.csv` | 21 | Industry folio counts (2022–2025) |
| `clean_benchmarks.csv` | 8,050 | Daily NIFTY 50 / NIFTY 100 / CRISIL index levels |
| `clean_holdings.csv` | 322 | Stock-level sector weights per scheme |
| `alpha_beta.csv` | 40 | Alpha & Beta vs NIFTY 100 (from `linregress`) |
| `fund_scorecard.csv` | 40 | Composite 0–100 fund score (return, Sharpe, alpha, expense ratio, drawdown) |
| `var_cvar_report.csv` | 40 | Historical VaR and CVaR (95%) per scheme |

### Database & SQL
| File | Purpose |
|------|---------|
| `data/db/bluestock_mf.db` | SQLite database — `dim_fund`, `fact_nav`, `fact_transactions`, `fact_performance`. |
| `sql/schema.sql` | Table definitions, primary/foreign keys. |
| `sql/queries.sql` | Analytical queries (top funds by AUM, average NAV per month, transaction breakdowns, low-expense funds, etc.). |
| `data_dictionary.md` | Column-level documentation: data types, constraints, business definitions. |

### Notebooks (`notebooks/`)
| File | Purpose |
|------|---------|
| `01_data_ingestion.ipynb` | Loads and profiles all raw CSVs; fetches live NAV data; documents anomalies. |
| `02_data_cleaning.ipynb` | Cleans, validates and merges raw data into the `data/processed/` CSVs and loads `data/db/bluestock_mf.db`. |
| `03_eda_analysis.ipynb` | NAV trends, AUM growth, SIP inflows, demographics, geography, folio growth, correlations, sector allocation — 15+ charts and 10 documented insights. |
| `04_performance_analytics.ipynb` | Daily returns, CAGR (1/3/5yr), Sharpe, Sortino, Alpha/Beta, max drawdown, fund scorecard, benchmark comparison. |
| `05_advanced_analytics.ipynb` | VaR/CVaR, rolling 90-day Sharpe, investor cohorts, SIP continuity, sector HHI, advanced insights. |

### Dashboard & Reports
| File | Purpose |
|------|---------|
| `dashboard/bluestock_mf.pbix` | 4-page Power BI dashboard (Industry Overview, Fund Performance, Investor Analytics, SIP & Market Trends). |
| `reports/Final_Report.pdf` | Full written project report. |
| `reports/Presentation.pptx` | 12-slide summary presentation. |

---

## 5. How to Run the ETL Pipeline

Run the steps below in order from the project root (with the virtual
environment activated).

### Step 1 — Ingest raw data and profile it
```bash
python scripts/etl_pipeline.py --stage ingest
```
or open `notebooks/01_data_ingestion.ipynb`.

Loads each raw CSV from `data/raw/`, prints shape/dtypes/head, and flags
anomalies (date format issues, inconsistent transaction-type labels,
out-of-range expense ratios, etc.).

### Step 2 — Fetch live NAV data (optional, requires internet)
```bash
python scripts/live_nav_fetch.py
```
Pulls the latest NAV history for the 6 key schemes from mfapi.in and saves
them to `data/raw/`.

### Step 3 — Clean and merge the data
```bash
python scripts/etl_pipeline.py --stage clean
```
or open `notebooks/02_data_cleaning.ipynb`.

This produces the cleaned CSVs in `data/processed/`:
- Parses and sorts NAV dates, forward-fills weekend/holiday gaps, removes
  duplicates, validates `nav > 0`.
- Standardises `transaction_type` to SIP / Lumpsum / Redemption, validates
  `amount > 0`, normalises dates, checks `kyc_status`.
- Validates return columns are numeric and `expense_ratio` falls within
  0.1%–2.5%.

### Step 4 — Load the cleaned data into SQLite
```bash
python scripts/etl_pipeline.py --stage load
```
This runs the equivalent of:
```python
from sqlalchemy import create_engine
import pandas as pd

engine = create_engine("sqlite:///data/db/bluestock_mf.db")

pd.read_csv("data/processed/clean_performance.csv").to_sql("dim_fund", engine, if_exists="replace", index=False)
pd.read_csv("data/processed/clean_nav.csv").to_sql("fact_nav", engine, if_exists="replace", index=False)
pd.read_csv("data/processed/clean_transactions.csv").to_sql("fact_transactions", engine, if_exists="replace", index=False)
pd.read_csv("data/processed/clean_scheme_perf.csv").to_sql("fact_performance", engine, if_exists="replace", index=False)
```
Verify row counts match the source CSVs (see `data_dictionary.md` for
expected counts).

### Step 5 — Run analytical SQL queries
```bash
sqlite3 data/db/bluestock_mf.db < sql/queries.sql
```
or open `data/db/bluestock_mf.db` in any SQLite client (DB Browser for
SQLite, etc.) and run the queries in `sql/queries.sql` interactively.

### Step 6 — Compute performance & risk metrics
```bash
python scripts/compute_metrics.py
```
or run `notebooks/04_performance_analytics.ipynb` and
`notebooks/05_advanced_analytics.ipynb`.

Generates `fund_scorecard.csv`, `alpha_beta.csv`, `var_cvar_report.csv` and
related charts in `data/processed/`.

### Step 7 — Run the full notebook suite
```bash
jupyter notebook
```
Then open, in order:
1. `notebooks/01_data_ingestion.ipynb`
2. `notebooks/02_data_cleaning.ipynb`
3. `notebooks/03_eda_analysis.ipynb`
4. `notebooks/04_performance_analytics.ipynb`
5. `notebooks/05_advanced_analytics.ipynb`

### Step 8 — Run the fund recommender
```bash
python scripts/recommender.py
```
Follow the prompt to enter a risk appetite (`Low` / `Moderate` / `High`) and
view the top 3 recommended funds by Sharpe ratio within that risk grade.

---

## 6. How to Open the Dashboard

1. Install **Power BI Desktop** (Windows) if you don't already have it:
   https://powerbi.microsoft.com/desktop/
2. Open `dashboard/bluestock_mf.pbix` in Power BI Desktop.
3. If prompted to refresh data sources, point Power BI to:
   - `data/processed/` (for the cleaned CSVs), or
   - `data/db/bluestock_mf.db` via the SQLite ODBC driver, if you're using
     the database connection instead of CSVs.
4. Click **Refresh** on the Home ribbon to reload the latest data.
5. Navigate the 4 dashboard pages using the tabs at the bottom:
   - **Industry Overview** — KPI cards, AUM trend, top fund houses
   - **Fund Performance** — scorecard table, return-vs-risk scatter, NAV vs benchmark
   - **Investor Analytics** — transaction split, demographics, state-wise volume
   - **SIP & Market Trends** — category inflows, SIP growth, FY25 top categories
6. Use the slicers (fund house, category, plan, state, age group, city tier)
   to filter all visuals on a page, and right-click a row in the fund
   scorecard table to drill through to the NAV detail page.

A static export of the full dashboard is available as `reports/Final_Report.pdf`
for users without Power BI Desktop.

---

## 7. Notes & Known Issues

- `aum_crore` in `dim_fund` is a structural placeholder for some schemes;
  fund-house-level AUM is sourced from `clean_aum.csv` instead.
- `fact_transactions` and `fact_performance` tables may need to be reloaded
  if `data/db/bluestock_mf.db` was generated before the latest cleaning run —
  re-run Step 4 above to refresh row counts.
- Live NAV fetch (`scripts/live_nav_fetch.py`) requires internet access to
  `api.mfapi.in`.

---

## 8. Tech Stack

Python (pandas, numpy, scipy) · matplotlib · seaborn · plotly · SQLite +
SQLAlchemy · Jupyter · Power BI · Git / GitHub
