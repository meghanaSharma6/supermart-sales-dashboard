# Supermarket Sales Analysis Dashboard (Sapphire IQ Project)

## Overview
An end-to-end Excel data analytics project evaluating **8,523 retail product records** across **10 store outlets** and **16 product categories** to uncover revenue drivers, outlet performance benchmarks, visibility correlations, and statistical sales distributions.

## Folder Structure
- `data/Supermarket_Sales_Data.xlsx` — Raw dataset and cleaned dataset with standardized fat content labels and Z-score outlier flags.
- `dashboard/Supermarket_Sales_Dashboard.xlsx` — Multi-tab dynamic Excel workbook featuring an Executive Dashboard, KPI cards, native Excel charts, and formula-driven tables (`SUMIFS`, `AVERAGEIFS`, `COUNTIFS`, `CORREL`, `STDEV.S`, `PERCENTILE.INC`) for Objectives 1–4.
- `screenshots/` — Visual exports of the Executive Dashboard and individual task views (`objective_1` through `objective_4`) plus full PDF export.

## Key Business Takeaways
1. **Overall Performance:** Total revenue is **$1,201,681.49** with an average sales value of **$140.99** per record and **6.61%** average visibility.
2. **Pareto Category Concentration:** The top 4 categories (*Fruits & Vegetables, Snack Foods, Household, Frozen Foods*) generate **50.60%** of total revenue.
3. **Outlet Dominance:** **Supermarket Type1** accounts for **65.54%** of all sales, while **Low Fat** items outsell **Regular** items ~1.83x across every outlet.
4. **Visibility Independence:** Product visibility shows near-zero correlation with sales ($r = -0.0013$), highlighting an opportunity to optimize shelf space allocation.