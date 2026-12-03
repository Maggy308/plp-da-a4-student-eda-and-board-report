# Duka Electronics dashboard

The dashboard can be built in Looker Studio after importing `duka_sales.csv`.

## Data preparation
Create a calculated field named **Revenue** using:
`quantity * unit_price`

## Recommended scorecards
- Total orders: COUNT_DISTINCT(order_id)
- Units sold: SUM(quantity)
- Total revenue (KES): SUM(Revenue)
- Average order value: SUM(Revenue) / COUNT_DISTINCT(order_id)

## Recommended charts
1. Time series: order_date by Revenue (monthly).
2. Bar chart: branch by Revenue.
3. Bar chart: product by Revenue.
4. Pie or bar chart: channel by order count.
5. Table: branch, orders, units sold and revenue.

## Important
The dataset is synthetic. Costs and inventory are not supplied, so profit and stock availability cannot be reported. Add the published Looker Studio report URL here after creating and sharing the dashboard:
**Dashboard URL:** Not yet published.
