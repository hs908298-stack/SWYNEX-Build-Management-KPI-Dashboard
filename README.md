# SWYNEX – Management KPI Dashboard

## Project Overview
This project focuses on building an interactive Management KPI Dashboard using Power BI to analyze retail sales performance, profitability, returns, and regional trends.

## Project Objectives
- Analyze Net Sales and Gross Profit.
- Monitor Gross Margin and Return Rate.
- Track monthly sales trends.
- Compare category-wise profitability.
- Analyze regional sales performance.
- Enable interactive Month and Region filtering.

## Tools & Technologies
- Power BI Desktop
- Power Query
- DAX
- CSV Dataset

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Net Sales | 699,180.00 |
| Gross Profit | 244,662.88 |
| Gross Margin | 34.99% |
| Return Rate | 8.07% |

*Note: Currency was not specified in the supplied dataset.*

## Dashboard Features
- KPI cards for management reporting.
- Monthly Net Sales trend.
- Category-wise Gross Profit comparison.
- Regional Net Sales comparison.
- Category-wise Return Rate.
- Interactive Month and Region slicers.

## Data Cleaning & Preparation
The supplied retail dataset was processed using Power Query.

- Removed duplicate records.
- Removed rows with invalid dates.
- Removed records with missing unit prices.
- Corrected column data types.
- Prepared the cleaned dataset for analysis.

Final cleaned dataset: **483 records**.

## Assumptions
- Returned transactions are excluded from Net Sales and COGS calculations.
- Gross Profit = Net Sales − COGS.
- Gross Margin = Gross Profit / Net Sales.
- Return Rate = Returned Records / Total Records.
- Currency is not assumed because it is not specified in the dataset.

## Validation
Dashboard KPI totals were reconciled against the Task 02 retail profitability analysis.

Interactive Month and Region slicers were tested to verify that KPI cards and charts respond to filter selections.

## Repository Files
- `SWYNEX_Task_03_Management_KPI_Dashboard.pbix` – Power BI dashboard file.
- `Dashboard_Screenshot.png` – Dashboard preview.

## Project Outcome
Developed an interactive Power BI dashboard that helps management monitor retail performance, profitability, returns, and regional trends.

---

**Project:** SWYNEX Data Analyst Internship – Task 03  
**Author:** Harshit Srivastava
