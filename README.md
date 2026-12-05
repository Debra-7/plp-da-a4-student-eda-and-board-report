
# PLP Data Analytics – Week 4 Assignment
## Student EDA and Board Report

This repository contains two data analytics engagements completed as part of the PLP Data Analytics programme.

## Project Overview

### Engagement 1: Student Performance Analysis

**Audience:** County Education Office

**Objective:** Analyse student performance data to identify patterns associated with academic achievement and factors that may help identify learners at risk.

The analysis covers:
- Dataset structure and descriptive statistics.
- Distribution of student scores and study hours.
- Relationships between attendance, study hours and academic performance.
- Performance comparisons across counties and school types.
- Statistical hypothesis testing and regression analysis.

**Key Findings:**

1. Private schools recorded a higher mean score (76.01) than public schools (70.46) in the generated dataset.
2. The difference in mean scores was statistically significant (p-value approximately 3.92 × 10⁻²³).
3. Study hours had a positive relationship with average scores, with a regression slope of 2.12.
4. Study hours explained approximately 49.5% of the variation in average scores (R² = 0.495).
5. The dataset is synthetic, and the observed school-type difference does not establish a real-world or causal effect.

**Notebook:** `student_eda.ipynb`

### Engagement 2: Duka Electronics Sales Analysis

**Audience:** Board of Directors, Duka Electronics

**Objective:** Analyse first-half 2026 sales performance to identify revenue trends, branch contributions, product performance and sales channel patterns.

The analysis covers:
- Overall sales KPIs.
- Monthly revenue trends.
- Revenue by branch, product and sales channel.
- Branch-level product and channel comparisons.
- Average order value analysis.
- Revenue distribution.

**Key Findings:**

1. Total revenue was KES 71,792,500 from 1,000 orders and 3,012 units sold.
2. April recorded the highest monthly revenue at KES 13,518,300.
3. Nairobi generated the highest branch revenue at KES 26,106,100.
4. Laptops contributed KES 41,535,000, approximately 57.9% of total revenue.
5. In-store sales generated the highest channel revenue at KES 40,969,200, while phone orders recorded the highest average order value.

### One-Page Board Report

The report summarises Duka Electronics' first-half 2026 sales performance.

![Duka Electronics Board Report](reports/duka_board_report.png)

### Interactive Dashboard

The interactive Looker Studio dashboard provides sales performance scorecards, monthly revenue trends, branch, product and channel breakdowns, and filters.

See [`dashboard.md`](dashboard.md) for the dashboard link, screenshots and details.

## Repository Structure

```text
plp-da-a4-student-eda-and-board-report/
│
├── generate_data.py
├── student_performance.csv
├── duka_sales.csv
├── student_eda.ipynb
├── board_report.ipynb
├── dashboard.md
├── requirements.txt
│
├── figures/
│   ├── attendance_study_heatmap.png
│   ├── average_subject_scores.png
│   ├── county_school_performance.png
│   ├── school_type_by_county.png
│   ├── student_correlation_heatmap.png
│   ├── study_hours_boxplot.png
│   ├── study_hours_histogram.png
│   ├── study_hours_regression.png
│   ├── before.png
│   ├── after.png
│   ├── dashboard_overview.png
│   └── dashboard_breakdowns.png
│
└── reports/
    ├── duka_board_report.png
    ├── monthly_revenue.png
    ├── branch_revenue.png
    ├── product_revenue.png
    ├── channel_revenue.png
    ├── branch_product_heatmap.png
    ├── branch_channel_mix.png
    ├── monthly_branch_trends.png
    ├── branch_average_order_value.png
    └── revenue_distribution.png
```

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/Debra-7/plp-da-a4-student-eda-and-board-report.git
   ```

2. Navigate to the project directory.

3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Generate both datasets:

   ```bash
   python generate_data.py
   ```

5. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Run `student_eda.ipynb` and `board_report.ipynb` from top to bottom.

## Data and Methodology

Both datasets are generated using the provided Python data generators. The analyses use Python libraries including Pandas, NumPy, Matplotlib, Seaborn and SciPy.

The student dataset is synthetic. The Duka sales analysis covers records dated 1 January to 29 June 2026. June is incomplete, and revenue should not be interpreted as profit because product costs and operating expenses are not available.

## Board Summary

Duka Electronics generated KES 71.79 million in revenue from 1,000 orders and 3,012 units sold during the first half of 2026. April was the strongest month, contributing KES 13.52 million, while June recorded the lowest revenue at KES 10.90 million; however, June's data only runs through the 29th. Nairobi led branch performance with KES 26.11 million, representing approximately 36.4% of total revenue. Laptops were the leading product, generating KES 41.54 million or 57.9% of revenue. In-store sales contributed the most revenue at KES 40.97 million, while phone orders recorded the highest average order value at KES 79,576.24. Management should investigate branch-level performance differences, prioritise inventory planning for high-revenue products, and examine practices associated with higher-value phone orders. These findings describe revenue patterns rather than profitability or the causes of performance differences.

---

**Note:** This project uses synthetic datasets for educational analysis.
