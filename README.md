# Customer Churn Analysis — Telco

**Aspiring Data Analyst portfolio project | Python, pandas, matplotlib, seaborn**

Which customers are leaving, and why? This project analyses Telco customer churn to find the groups most at risk and suggest concrete retention actions.

- **Author:** Chinchumari Vanaja — B.Tech (Computer Science), aspiring Data Analyst
- **LinkedIn:** https://www.linkedin.com/in/chinchumari-vanaja-1a774834a
- **GitHub:** https://github.com/vanajachinchumari-ship-it

## Dataset

- **Telco Customer Churn**, Kaggle: https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- 7,043 customers, 21 columns
- File: `WA_Fn-UseC_-Telco-Customer-Churn.csv`
- Target: `Churn` (Yes / No) — about 26.5% churned (1,869 of 7,043)
- Note: the CSV was downloaded on 2026-12-08 from IBM's public copy of the same dataset (https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv) — verified identical to the Kaggle file: 7,043 rows, 21 columns, same columns, 26.5% churn. The Kaggle link above is still the source to cite.

## Tools

Python, pandas, NumPy, matplotlib, seaborn, Jupyter Notebook

## What I did

1. **Cleaned the data** — fixed `TotalCharges`, which is read as text because of blank rows, and handled missing values.
2. **Explored churn** — overall churn rate, then churn by contract type, tenure, payment method, internet service, gender, and senior-citizen status.
3. **Visualised it** — churn by contract / internet service / payment method, and tenure distribution.
4. **Recommended** — 3 retention actions based on what the charts actually show.

## How to run

1. Download the CSV from the Kaggle link above (free Kaggle account) into this folder.
2. Open `customer_churn_starter.ipynb` in Jupyter / VS Code and run the cells top to bottom.
3. The notebook saves `telco_churn_cleaned.csv` at the end.

## Key findings

All numbers below come from running the notebook on 2026-12-08 (7,043 customers; 7,032 after cleaning 11 blank `TotalCharges` rows; overall churn 26.6%).

- **Contract matters most:** month-to-month customers churn at 42.7%, vs 11.3% on one-year and only 2.8% on two-year contracts.
- **New customers leave fastest:** customers in their first 6 months churn at 53.3%; by 48–72 months it falls to 9.5%.
- **Fibre optic churns more than DSL:** 41.9% for fibre optic vs 19.0% for DSL and 7.4% for customers with no internet service.
- **Payment method is a signal:** electronic-check payers churn at 45.3%, vs 15.3% for credit-card (automatic) payers.
- **Who else is at risk:** senior citizens churn at 41.7% (vs 23.7%), and customers without a partner at 33.0% (vs 19.7%). Churned customers also pay more on average — mean monthly charges $74.44 vs $61.31 for customers who stayed.

## Recommendations

1. **Retain month-to-month customers early:** offer an incentive to move to a one-year contract, and check in with new customers in their first 6 months — that is where over half leave.
2. **Look into fibre-optic service and pricing:** fibre customers churn at more than twice the DSL rate, so review service quality, outages and price for that group first.
3. **Move electronic-check payers to automatic payment:** they churn at 45.3%; offer automatic bank transfer or card payment with a small incentive, and give senior citizens extra support at sign-up.

## Files

- `customer_churn_starter.ipynb` — full analysis notebook (run 2026-12-08, all cells with outputs and charts)
- `telco_churn_cleaned.csv` — cleaned dataset, saved by the notebook (7,032 rows)
- `WA_Fn-UseC_-Telco-Customer-Churn.csv` — original dataset (already in this folder)
- Charts are embedded in the notebook's outputs (churn by contract / internet / payment, and tenure histogram) — open the notebook on GitHub to see them

## Portfolio

This is one of two featured projects on my GitHub profile, alongside Bank Customer Churn Prediction: https://github.com/vanajachinchumari-ship-it

- **Author:** Chinchumari Vanaja — B.Tech (Computer Science), aspiring Data Analyst, based in Hyderabad, Telangana
- **LinkedIn:** https://www.linkedin.com/in/chinchumari-vanaja-1a774834a
