# Sales Analysis

A data-analysis repository containing exported sales, customer, product, calendar, and budget datasets for exploring commercial performance.

## Overview

This project is intended as a foundation for sales reporting and business intelligence analysis. The included files support building data models, dashboards, and KPI views that connect sales activity with product, customer, time-period, and budget dimensions.

## Included Data

| File | Purpose |
| --- | --- |
| `Exported Data - FACT_InternetSales.csv` | Transaction-level internet sales fact data |
| `Exported Data - DIM_Customers.csv` | Customer dimension data |
| `Exported Data - DIM_Products.csv` | Product dimension data |
| `Exported Data - DIM_Calendar.csv` | Calendar/time dimension data |
| `Sent Over Data - SalesBudget.csv` | Sales-budget reference data |

## Suggested Analysis Workflow

1. Load the calendar, customer, and product files as dimensions.
2. Link them to the internet-sales fact table using the relevant keys.
3. Compare actual sales with the budget dataset.
4. Build KPIs such as revenue, units sold, budget variance, growth, and top products.
5. Segment results by time, product category, and customer attributes.

## Tools You Can Use

The CSV files can be explored with Power BI, Tableau, Excel, SQL, Python, or other BI tools.

### Python Quick Start

```python
import pandas as pd

sales = pd.read_csv("Exported Data - FACT_InternetSales.csv")
customers = pd.read_csv("Exported Data - DIM_Customers.csv")
products = pd.read_csv("Exported Data - DIM_Products.csv")
calendar = pd.read_csv("Exported Data - DIM_Calendar.csv")
budget = pd.read_csv("Sent Over Data - SalesBudget.csv")
```

## Data Notes

- Review data types and key columns before joining files.
- Validate grain and aggregation levels before comparing sales with budget.
- Treat the data as an analytical sample unless its provenance and refresh schedule are documented separately.

## License

No license has been specified. Add a license before using or distributing this project beyond personal or educational purposes.
