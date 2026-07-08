# Retail Sales & Customer Insights Dashboard (Power BI)

## Problem
Retail operations teams need a way to monitor sales performance, customer demographics, and location-level trends without manually rebuilding reports each time. This project builds an interactive Power BI dashboard on top of raw transaction and customer data, covering KPI tracking, demographic breakdowns, and month-over-month revenue trends.

## Approach
Two raw CSV files (sales transactions and customer demographics) were imported directly into Power BI and modeled and cleaned there, rather than pre-processed in another tool, specifically to demonstrate Power Query and data modeling skills:

- Built a one-to-one relationship between the sales and customer tables on `customer_id`
- Cleaned missing age values in Power Query (119 nulls replaced with the calculated median, using a dynamic `List.Median` formula rather than a hardcoded number)
- Handled a locale-sensitive date parsing issue (day-first `DD-MM-YYYY` dates, explicitly set via Power Query's locale option rather than left to auto-detection)
- Built custom DAX measures, including a month-over-month revenue variance measure using explicit year/month filtering (avoiding `DATEADD`'s contiguous-date-table requirement, since this dataset has no dedicated date table)
- Created binned age groups for demographic analysis

## Report Structure (3 pages)
1. **Overview** — KPI cards (Total Revenue, Transactions, Average Transaction Value, Total Customers), revenue trend by month, revenue by gender/category/shopping mall, with slicers for gender, shopping mall, and category
2. **Demographics & Trends** — payment method breakdown, transaction volume by age group, average transaction value by category, and a month-over-month revenue variance table
3. **Mall & Category Breakdown** — a shopping mall x category revenue matrix, customer base size by mall, and highest/lowest performing mall KPI cards

## Key Insights
- Transaction volume for the 10-19 age group is roughly **1/5th** of every other age group, while average transaction value is nearly identical across all age groups (663-698), suggesting age affects *how many* people shop, not *how much* they spend per visit
- Average transaction value varies enormously by category: **Technology averages ~3,157 per transaction vs Food & Beverage at ~16**, a meaningful difference for understanding which categories drive high-value vs high-frequency purchases
- Customer base size varies roughly **4x** across shopping malls (Mall of Istanbul: ~19,900 customers vs Emaar Square Mall: ~4,800), useful context for interpreting revenue differences between locations
- Gender split (~60% female / 40% male) and payment method mix (~45% cash) are both remarkably consistent across every category and mall, suggesting these aren't meaningful segmentation variables for this dataset

## Tools
Power BI Desktop (Power Query, DAX, data modeling), Excel

## Data
[Sales and Customer Data](https://www.kaggle.com/datasets/dataceo/sales-and-customer-data) on Kaggle (two files: sales transactions and customer demographics, ~99,000 records each)

## How to view
- See `Retail_Sales_Dashboard.pdf` for a static preview of all 3 pages (no Power BI needed)
- To explore interactively: download `Retail_Sales_Dashboard.pbix` and open in Power BI Desktop (free)
