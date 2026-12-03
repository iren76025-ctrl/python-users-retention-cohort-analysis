# Python Users Retention & Cohort Analysis

## Project Overview

This project analyzes customer acquisition dynamics, sales performance, and cohort retention over a 23-month period (January 2024 – November 2025) using Python. The workflow covers data validation, table merging, feature engineering, cohort matrix construction (both user counts and retention rates), cumulative revenue analysis, and interactive visualization.

## Tools

* **Python**
* **Pandas** (data cleaning, merging, grouping, cohort tables)
* **Matplotlib / Seaborn / Plotly** (data visualization and interactive HTML dashboard)
* **Google Colab / Jupyter Notebook**
* **GitHub** for project publication and GitHub Pages hosting

Open in Google Colab https://colab.research.google.com/drive/16JNofnA7EQ0S1o_Kme-jhgCNkLJOP_uh



## Dataset

The project uses two Excel tables containing customer and order records:

| File | Description |
| :--- | :--- |
| `users.xlsx` | Customer profile data: `user_id`, registration/acquisition details |
| `orders 1.xlsx` | Order transaction data: `order_id`, `user_id`, `order_date`, `order_status`, `total_amount` |


Open HTML report https://iren76025-ctrl.github.io/python-users-retention-cohort-analysis/

## Repository Structure

```text
python-eda-cohort-analysis/
├── README.md
├── data/
│   ├── orders 1.xlsx
│   └── users.xlsx
├── docs/
│   └── index.html
└── notebooks/
    └── Users_Retention_&_Cohort_Analysis.ipynb
```

## Analysis Steps

1. Mounted Google Drive and loaded the raw datasets into Google Colab.
2. Performed basic data structure validation, summary statistics (`describe`), and missing values checks (`isna().sum()`).
3. Merged the customer and order datasets using `user_id`.
4. Engineered date-based features (`cohort_month`, order month, and cohort index/lifetime period).
5. Analyzed new customer acquisition trends and monthly sales dynamics (revenue and order volume).
6. Built cohort matrices to track returning customers and calculated percentage retention rates across cohorts.
7. Analyzed cohort revenue and cumulative revenue growth over time.
8. Visualized retention heatmaps, acquisition trends, and exported a final interactive HTML dashboard.

## Key Python Topics Used

* Data Loading & Merging: `pd.read_excel()`, `pd.read_csv()`, `pd.merge()`
* Exploratory Data Analysis (EDA): `.info()`, `.describe()`, `.isna().sum()`
* Date & Time Manipulation: `pd.to_datetime()`, `.dt.to_period('M')`
* Aggregations & Grouping: `.groupby()`, `.nunique()`, `.agg()`, `.cumsum()`
* Cohort Analysis & Reshaping: `.pivot_table()`, retention matrix normalization
* Visualization & Export: heatmaps, line/bar charts, exporting interactive `.html` dashboard

## Key Insights

Based on the analyzed dataset (Jan 2024 – Nov 2025):

* **Data Completeness:** The orders dataset is clean with zero missing values across key fields (`order_id`, `user_id`, `order_date`, `order_status`, `total_amount`).
* **Consistent Customer Acquisition:** Monthly new customer acquisition remained steady in early 2024, ranging between **145 and 207 new users per month** (peaking in March 2024 with 207 users).
* **Revenue & Retention Dynamics:** Cohorts show strong initial Month-0 revenue (ranging from ~$62.7K to ~$97.9K across 2025 cohorts), followed by a noticeable drop-off in Month 1 and stabilizing repeat purchases in subsequent months.
* **Long-Term Value:** Cumulative revenue tracking highlights which acquisition cohorts continue generating steady repeat orders over a 12+ month horizon.

## Recommendations / Next Steps

* **Improve Month-1 Onboarding:** Focus marketing and CRM efforts (welcome emails, second-order discounts) on converting first-time buyers within their first 30 days, where the steepest retention drop occurs.
* **Analyze High-Performing Cohorts:** Investigate marketing campaigns or product changes from peak acquisition/revenue months (e.g., March 2024 and May 2025) to replicate successful strategies.
* **Segment by Acquisition Channel & Order Status:** Extend the cohort breakdown by traffic source and filter strictly by completed/delivered orders to refine net LTV calculations.

## Files

* `notebooks/Users_Retention_&_Cohort_Analysis.ipynb` — full Python analysis notebook with code, charts, and conclusions
* `docs/index.html` — final interactive HTML dashboard
* `data/users.xlsx` — customer dataset
* `data/orders 1.xlsx` — order transactions dataset
