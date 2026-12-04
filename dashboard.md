# Duka Electronics — Looker Studio Dashboard Specification

## Data source
Generate `duka_sales.csv` with `python generate_data.py`. Upload it to Google Sheets or connect the CSV directly. The source is synthetic, one row per order, and covers 1 January–29 June 2026.

## Calculated fields
- **Revenue:** `quantity * unit_price`
- **Average order value:** `SUM(Revenue) / COUNT_DISTINCT(order_id)`
- **Units sold:** `SUM(quantity)`

## Scorecards
1. Total revenue (KES)
2. Distinct orders
3. Units sold
4. Average order value (KES)

## Charts
1. Monthly revenue time series, with June labelled partial (data through 29 June).
2. Sorted revenue by branch.
3. Sorted revenue by product.
4. Revenue by channel.
5. Q1 vs Q2 revenue by branch, with Q2 coverage disclosed (1 April–29 June).

## Filters
- Date range
- Branch
- Product
- Channel

## Design
Use PLP redberry `#8E0000` only to highlight the key finding, neutral grey for comparison bars, direct labels and insight-led chart titles. Include the data source and refresh date.

## Data safeguards
The data are synthetic. Revenue is not profit. There are no cost, discount, returns, inventory, customer or marketing-spend fields. Do not claim profit, margin, stock-outs, retention or campaign return.

**Published dashboard URL:** Not yet published. Add the viewer link only after creating and checking the report's access settings.
