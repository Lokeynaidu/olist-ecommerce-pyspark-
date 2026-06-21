# E-Commerce Delivery & Revenue Analytics — PySpark on Databricks

An end-to-end data pipeline analyzing 100K+ Brazilian e-commerce orders to quantify how late deliveries affect customer satisfaction and which product categories drive revenue.

**Stack:** PySpark · Spark SQL · Databricks · Delta Lake

---

## Business questions

1. How much do late deliveries hurt customer review scores?
2. Which product categories generate the most revenue — and is the highest-volume category also the highest-revenue one?

## Dataset

[Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — ~100,000 orders placed between 2016 and 2018, across 9 relational tables (orders, order items, products, reviews, customers, sellers, payments, geolocation, and category translations).

## Pipeline

1. **Ingest** — load the CSVs into Spark, using an explicit 8-column schema for the orders table.
2. **Clean** — keep only delivered orders, drop duplicates and rows missing a delivery date (~96.5K orders remain).
3. **Transform** — join items → orders → products → category names into an item-level analysis view (~110K rows).
4. **Aggregate** — total revenue per category via `groupBy`/`agg`, plus a window-function ranking.
5. **SQL** — answer both business questions in pure Spark SQL (CTEs, `CASE` bucketing, joins).
6. **Persist** — save the results as Delta tables.
7. **Visualize** — build the charts in a Databricks dashboard.

## Key findings

### 1. Late deliveries collapse review scores

Average review score drops steadily the later an order arrives:

| Delivery timing | Avg review score |
|---|---|
| On time / early | 4.29 |
| 1–3 days late | 3.29 |
| 4–7 days late | 2.10 |
| 8+ days late | 1.70 |

On-time orders average **4.29 stars**, but orders delivered **8+ days late collapse to 1.70** — a 2.6-star drop. About **6.7% of orders are late**, and when they are late they tend to be *badly* late: the 8+ day bucket is the largest of the three late groups.

![Late delivery impact on review scores](late_delivery_impact.png)

### 2. Revenue concentrates in a few categories — and volume ≠ revenue

Top categories by revenue: **health & beauty (R$1.23M), watches & gifts (R$1.17M), bed/bath/table (R$1.02M)**.

A key nuance: `bed_bath_table` sells the **most items** but ranks only #3 in revenue, while `watches_gifts` sells far fewer items yet ranks #2 — because its average price is the highest on the board. Volume and revenue are not the same story.

![Revenue by product category](revenue_by_category.png)

## Skills demonstrated

- PySpark DataFrame API: explicit schemas, filtering, multi-table joins, window functions
- Spark SQL: CTEs, `CASE` logic, aggregations, joins
- Delta Lake table persistence
- Data-grain reasoning: separating order-level (lateness) from item-level (revenue) analysis
- Validating outputs against domain benchmarks to catch and fix a schema-mapping bug

## How to run

1. Download the dataset from Kaggle and upload the CSVs into a Databricks volume.
2. Open the notebook in Databricks (Free Edition works fine).
3. Update the `base` path to point at your volume, then run the cells top to bottom.
