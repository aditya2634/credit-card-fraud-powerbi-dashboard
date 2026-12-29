# Credit Card Fraud Detection Dashboard (Power BI)

End-to-end credit card fraud detection dashboard built in **Power BI Desktop** over Python-preprocessed transaction data (`fraud_data_for_powerbi.csv`), featuring DAX KPI measures, hourly/amount-range risk breakdowns, and interactive `transaction_type` cross-filtering.

![Credit Card Fraud Detection Dashboard](Screenshot%202026-12-23%20205717.png)
## Key KPIs
* **Total Transactions (`Total_Txns`):** ~5K
* **Fraud Count:** 98
* **Fraud Rate %:** ~1.96%
* **Fraud Amounts:** 223.01K

## Dashboard Visuals & DAX
* **KPI Cards:** `Total_Txns`, `Fraud count`, `Fraud Rate %`, and `Fraud amounts`
* **Amount Concentration:** Horizontal bar chart of `Fraud Count` by `Amount_Range` (highest concentration in `1001–5000`)
* **Hourly Trend:** Line chart of `Fraud Count` by `Hour` (derived from `time` via Python preprocessing)
* **Volume Breakdown:** Donut chart comparing `Normal` vs. `Fraud` transaction amounts with cross-filtering

## Data Preprocessing (Python / VS Code)
* Standardized column names and extracted `Hour` from the source `time` field in Jupyter Notebook / VS Code before loading into Power BI.

## Repository Contents
* `Credit_Card_Fraud_Dashboard.pbix` — Saved Power BI report
* `fraud_data_for_powerbi.csv` — Dataset used for reporting
* `Screenshot 2026-12-23 205717.png` — Final clean dashboard screenshot
* `README.md` — Project overview and documentation

## How to View
1. Clone or download this repository from [github.com/aditya2634](https://github.com/aditya2634).
2. Open `Credit_Card_Fraud_Dashboard.pbix` in **Power BI Desktop**.
3. If prompted for data source refresh, point it to `Screenshot%202026-12-23%20205717.png`.
