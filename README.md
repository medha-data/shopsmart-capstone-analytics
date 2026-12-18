# ShopSmart | Sales & Marketing Analytics

## Project Overview

An end-to-end e-commerce data analytics capstone project analyzing sales performance, marketing effectiveness, customer behavior, retention, and revenue forecasting across 2024–2025.

Completed as part of the TripleTen Data Analytics program.

## Business Objectives

- Evaluate sales and marketing campaign performance.
- Identify high-performing products and geographic markets.
- Analyze customer behavior and retention patterns.
- Develop a predictive model for customer spending.
- Forecast future revenue and identify seasonal trends.
- Provide actionable business recommendations.

## Tools & Technologies

| Tool | Application |
|---|---|
| Google Sheets | Data cleaning, KPI calculations and campaign analysis |
| SQL (PostgreSQL) | Data extraction, joins, aggregations, CTEs and window functions |
| Python | Data preprocessing and predictive analytics |
| Pandas & NumPy | Data manipulation and analysis |
| Scikit-learn | Linear regression and model evaluation |
| Power BI | Interactive dashboards, cohort analysis and forecasting |

## Project Workflow

### 1. Data Cleaning & Spreadsheet Analysis
- Checked for duplicate records and missing values.
- Standardized campaign identifiers and marketing channels.
- Calculated revenue, profit, average order value and profit margins.
- Analyzed marketing campaign performance.

### 2. SQL Analysis
- Analyzed completed, cancelled and returned orders.
- Evaluated campaign performance across multiple years.
- Identified top-performing cities and product categories.
- Extracted and prepared datasets for Python and Power BI.

### 3. Python & Predictive Analytics
- Merged customer and transactional datasets.
- Performed customer-level aggregation and feature encoding.
- Developed a linear regression model to predict customer spending.
- Evaluated model performance using MAE, MSE and baseline comparison.

### 4. Power BI & Business Intelligence
Developed a three-page interactive report covering:
- Executive sales performance and KPIs.
- Customer retention and cohort analysis.
- Revenue forecasting and seasonality.
## Power BI Dashboard Visualizations

### 1. Sales Performance Overview

Interactive executive dashboard highlighting $6.66 million in revenue, $3.09 million in profit, and a 46.42% profit margin, with filters for year, country and marketing campaign.

![Sales Overview](sales-overview.png)

### 2. Customer Retention & Cohort Analysis

Monthly cohort analysis visualizing repeat purchasing behavior and customer retention patterns across 2024–2025.

![Customer Cohort Analysis](customer-cohort-analysis.png)

### 3. Revenue Forecasting

A 12-month revenue forecast incorporating historical sales trends, seasonality and a 95% confidence interval, with projected 2026 revenue of approximately $3.34 million.

![Revenue Forecast](revenue-forecast.png)


## Key Business Findings

| Metric | Result |
|---|---:|
| Completed Orders | 17,492 |
| Top Product Category | Electronics |
| Electronics Revenue | $3.57 million |
| Top-Performing City | London |
| London Revenue | $813,069.96 |
| Top Marketing Campaign | Brand Awareness |
| Brand Awareness Revenue (2025) | $524,247.07 |
| Forecasted Revenue (2026) | $3.34 million |

## Predictive Model Evaluation

| Metric | Result |
|---|---:|
| Linear Regression MAE | $986.66 |
| Baseline MAE | $991.46 |
| RMSE | $1,309.42 |

The regression model demonstrated limited improvement over the baseline, indicating that demographic variables alone are insufficient for accurately predicting customer spending.

## Business Recommendations

- Investigate the drivers of Brand Awareness campaign performance.
- Evaluate marketing profitability before reallocating budgets.
- Prioritize inventory planning around seasonal demand.
- Use customer cohort analysis to inform retention strategies.
- Incorporate transaction history, purchase frequency and engagement data to improve predictive modeling.

## Project Files

[View SQL and Python Analysis Notebook](ShopSmart_Sales_Marketing_Analytics.ipynb)

## Data & Reproducibility

This portfolio version contains saved analytical results. Source datasets, private links and database credentials are excluded. Authorized source data is required to rerun the analysis.

The 2026 revenue forecast represents projected rather than actual revenue.

## About the Author

**Medha Sharan**

Data Analytics & Business Intelligence professional with a background in financial analysis, banking and business development.

- [LinkedIn](https://www.linkedin.com/in/medhasharan)
- [GitHub](https://github.com/medha-data)
