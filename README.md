# Voltra — AI-Powered Sales Analytics Dashboard

An end-to-end sales analytics project built to demonstrate SQL, Python, statistical
forecasting, machine learning segmentation, and BI dashboarding on a single realistic
dataset. Everything in this repo actually runs — the numbers on the dashboard are the
real output of the SQL queries and Python models included here, not mocked figures.

**Fictional company:** Voltra, a direct-to-consumer electronics & home-tech retailer.
**Dataset:** 3 years (Jan 2023–Sep 2025) of synthetic but realistic transactional data —
650 customers, 18 products across 5 categories, ~16,500 orders, $1.8M revenue.

---

## What's in here

- `voltra_dashboard_3.html` (rename to `index.html`) — the interactive dashboard, open in any browser
- `voltra_sales_data_2.xlsx` — raw data + a formula-driven Summary tab (SUM/SUMIF/VLOOKUP)
- `voltra_sales_dashboard_project_2.zip` — full project: SQL schema + queries, Python scripts (segmentation, forecasting, profitability, AI insights), data generator, dashboard source

## The four components

### SQL
A 3-table schema (customers, products, transactions) and 8 analysis queries covering
monthly trend, product profitability, category rollups, RFM inputs, regional
performance, YoY growth, acquisition-channel efficiency, and repeat-purchase rate.

### Python
- **Segmentation** — RFM (Recency/Frequency/Monetary) features + K-Means clustering,
  labeled into 5 business segments: Champions, Loyal Customers, Potential Loyalists,
  At Risk, Hibernating.
- **Forecasting** — trend + seasonal decomposition revenue forecast, 4.36% in-sample MAPE.
- **Profitability** — products classified into a revenue-vs-margin quadrant (Star /
  Volume Driver / Niche Winner / Review).
- **AI Insights** — reads the model outputs and generates plain-English findings +
  recommendations.

### Excel
Raw data plus a Summary tab where every KPI is a live formula, not a hardcoded value.

### Dashboard
Single-file interactive HTML (Chart.js) — KPI strip, revenue forecast chart, AI insight
feed, customer segmentation bubble chart, product profitability scatter, and
regional/channel/category breakdowns.

## Key finding
Champions make up 26.6% of customers but drive 71% of total revenue — a concentration
risk worth building a retention program around.

## Tech stack
Python (pandas, scikit-learn) · SQL (SQLite, portable DDL) · Excel · Chart.js
