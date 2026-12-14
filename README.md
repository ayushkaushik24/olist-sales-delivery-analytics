# Olist Brazilian E-Commerce: Sales & Delivery Performance

End-to-end data analytics project built with **MySQL** and **Power BI** on the Olist Brazilian E-Commerce dataset (~100K orders, 2016–2018) to analyze revenue concentration, delivery punctuality, and their impact on customer review scores.

## Key Findings
- **Geographic Revenue Concentration:** Top 3 states (**SP ~37%**, **RJ ~13%**, **MG ~11%**) drive roughly **63%** of delivered revenue.
- **Delivery vs. Customer Satisfaction:** **92.01%** of delivered orders arrived on time with an average review score of **~4.29**, whereas the **7.99%** late orders dropped to an average review score of **~2.57**.

## Tech Stack
- **SQL (MySQL):** Data exploration, multi-table joins (`orders`, `customers`, `order_items`, `order_reviews`), deduplication, aggregations, and window functions.
- **Power BI:** Data modeling, calculated columns/measures (`Total Amount`, `Delivery Status`, `On-Time Rate %`), dark-themed executive dashboard, and interactive filtering.

## Dashboard Preview
![Dashboard Preview](dashboard_preview.png)

## Files in This Repository
- `olist_analysis.sql` — SQL queries for revenue, state share, MoM trends, and delivery vs. review analysis.
- `olist_sales_delivery_dashboard.pbix` — Interactive Power BI report.
