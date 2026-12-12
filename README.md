# Olist E-Commerce Sales & Delivery Analysis

**SQL Data Analytics Project | PostgreSQL**

## Project Summary

Analysed the Olist Brazilian E-Commerce Dataset using PostgreSQL to explore sales performance, customer activity, payment methods, product performance and delivery operations. Used SQL queries to extract business metrics and identify patterns in e-commerce data.

**Dataset:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Tools & Technologies

- PostgreSQL
- pgAdmin 4
- SQL
- Visual Studio Code
- Git & GitHub

## Database Overview

Created and worked with 8 relational tables:

| Table | Description |
|---|---|
| Customers | Customer details and locations |
| Orders | Order status and timestamps |
| Payments | Payment types and values |
| Products | Product details and categories |
| Order Items | Products, prices and freight |
| Sellers | Seller details and locations |
| Reviews | Customer ratings and reviews |
| Geolocation | ZIP codes and geographical coordinates |

## Analysis Performed

1. Total orders and customer analysis
2. Orders by status
3. Monthly order trends
4. Delivery performance and late deliveries
5. Average delivery time
6. Monthly revenue analysis
7. Top 10 best-selling products
8. Payment method analysis
9. Average customer review score
10. Top 10 sellers by revenue
11. Orders by customer state

## Key Metrics

| Metric | Result |
|---|---:|
| Total orders | 99,441 |
| Customer records | 99,441 |
| Unique customers | 96,096 |
| Orders with delivery dates | 96,476 |
| Late deliveries | 7,827 |
| Late delivery percentage | 8.11% |
| Average delivery time | 12.56 days |

## Business Insights

- 8.11% of orders with recorded delivery dates were delivered late.
- 91.89% were delivered on or before their estimated delivery dates.
- Average delivery time was 12.56 days.
- Delivery performance is an important area for operational improvement.

## Project Screenshots

| | |
|---|---|
| **Total Orders**<br>![Total Orders](images/01_total_orders.png) | **Total Customers**<br>![Total Customers](images/02_total_customers.png) |
| **Orders by Status**<br>![Orders by Status](images/03_orders_by_status.png) | **Monthly Orders Trend**<br>![Monthly Orders Trend](images/04_monthly_orders_trend.png) |
| **Delivery Performance**<br>![Delivery Performance](images/05_delivery_performance.png) | **Average Delivery Time**<br>![Average Delivery Time](images/06_average_delivery_time.png) |
| **Monthly Revenue**<br>![Monthly Revenue](images/07_monthly_revenue.png) | **Top Products**<br>![Top Products](images/08_top_products.png) |
| **Payment Analysis**<br>![Payment Analysis](images/09_payment_analysis.png) | **Average Review Score**<br>![Average Review Score](images/10_average_review_score.png) |
| **Top Sellers**<br>![Top Sellers](images/11_top_sellers.png) | **Orders by State**<br>![Orders by State](images/12_orders_by_state.png) |

## Skills Demonstrated

SQL querying, PostgreSQL database management, joins, aggregate functions, grouping, filtering, date functions, basic duplicate-record handling and data analysis.

## Project Structure

```
olist-sql-analysis/
├── data/
├── images/
├── sql/
├── .gitignore
└── README.md
```

- `sql/` – Table creation and analysis queries.
- `images/` – Screenshots of SQL query results.
- `data/` – Local dataset files, excluded from GitHub.

## How to Run

1. Download the dataset from the Kaggle link above and place the CSV files in a local `data/` folder.
2. Create a PostgreSQL database and run the table creation script from `sql/`.
3. Import the CSV files using pgAdmin (Import/Export Data, header ON).
4. Run the analysis queries from `sql/`.

## Project Status

- **SQL Analysis:** Completed
- **Future Enhancement:** Power BI dashboard for interactive data visualisation.

## Conclusion

This project provided practical experience in analysing e-commerce data using SQL and PostgreSQL. The analysis highlights order trends, revenue performance and delivery delays, which can help identify areas for operational improvement.

## Author

Priyanka Barbhai | [GitHub](https://github.com/priyanka022005) | priyankabarbhai02@gmail.com