# Cloud Cost Forecasting & Segmentation for FY2027 Budget Planning

Forecasting next year's cloud budget from only **7 months of billing data** across **30 products**, with three budget scenarios, an uncertainty range, and a cost-efficiency screening.

![FY2027 budget scenarios](images/budget_scenarios.png)

## Problem

A digital-product division had to draft its **2027 cloud budget**, but:

- Only **Jan–Jul 2026** billing was available (no earlier history, so no seasonality).
- Cost was spread across **30 products**, with no clear view of which ones drive spending, which are stable, and which look unusual.
- A single "run-rate × 12" number gives no sense of risk or range.

## Solution

| Step | What I did |
|------|------------|
| 1. Data check | Validated the data and split products into *stable*, *new/ramping*, and *ended*, because each type needs a different forecast rule. |
| 2. Backtest | Compared 4 simple methods with walk-forward validation. With only 7 data points per product, simple and transparent beats complex. |
| 3. Budget | Built **Low / Base / High** scenarios for FY2027, plus a **Monte-Carlo** simulation (10,000 runs) for the statistical uncertainty. |
| 4. Segmentation | Grouped stable products by cost level, volatility, and trend using **K-Means**. |
| 5. Efficiency | Related cost to CPU/memory usage and flagged products with unusually high cost per GiB. |
| 6. Anomalies | Detected unusual product-months with **robust z-score** and **Isolation Forest**. |

All scenario assumptions (e.g. −10% optimisation, +15% growth) are in one cell, so anyone can change them and re-run.

## Results

- **Cost is concentrated:** the top 5 products make up about **75%** of total cost, so optimisation effort should focus there.
- **Simplest method won:** the plain run-rate (mean of history) was the most accurate, with a product-level error (WAPE) of **9.5%**. Linear trend did not help.
- **Budget range:** Base ≈ the 2026 run-rate (**0.0% difference**). Low is about **−10%** and High about **+16%** versus Base. The Monte-Carlo P10–P90 range is roughly **−6% / +7%** around the median.
- **Products are not independent:** the median correlation between products' monthly cost shapes is **0.94**, which suggests shared cost allocation. So the **total** figure is more reliable than any single product's number.
- **Cost follows usage:** cost correlates with memory and CPU (Spearman **0.62** for both, 21 products with metrics). A short list of products with high cost per GiB is flagged for review.
- **Segments:** 2 clear clusters among 23 stable products (silhouette 0.69).
- **Anomalies:** 43 product-months flagged by robust z-score, 5 by Isolation Forest. These are screening signals, not verdicts.

![Pareto of cost by product](images/pareto.png)

## Limitations & Next Steps

- 7 months of data cannot show seasonality or year-over-year growth, so scenario factors are judgement-based and adjustable.
- Cost/usage ratios are screening indicators only (costs include databases and storage not covered by CPU/memory).
- Next: add 2025 billing data, add CPU/memory *limits* for rightsizing, and build a Streamlit dashboard.

## Tech Stack

Python · pandas · NumPy · SciPy · scikit-learn · Matplotlib

## How to Run

```bash
git clone https://github.com/<username>/cloud-cost-forecasting-fy2027.git
cd cloud-cost-forecasting-fy2027
pip install -r requirements.txt
jupyter notebook notebooks/cloud_infra_cost_forecasting_fy2027.ipynb
```

## Data Note

The dataset is anonymised and scaled for public sharing. Product names are masked and cost values do not reflect real figures.
