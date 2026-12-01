# Olist Sales Performance and Data Validation Dashboard

![Sales Performance](page1_sales.png.png)

## Business problem

Leadership doesn't trust its sales numbers. Build one validated source of truth for sales, then use it to show where revenue is made, how deliveries perform, and where money is lost.

## Data

Olist Brazilian E-Commerce Public Dataset (Kaggle): 99,441 orders placed between September 2016 and October 2018, spread across 8 related tables (orders, order items, payments, customers, products, sellers, reviews, category translation). All amounts are in Brazilian reais (R$). The raw files are not included in this repository; download them from Kaggle (search "Brazilian E-Commerce Public Dataset by Olist").

## Tools

Python (pandas, SQLAlchemy) to load the data, MySQL for validation and modelling, Power BI (DAX) for the dashboard.

## Approach

1. **Loaded all 8 tables into MySQL** and checked that row counts matched the source files (99,441 orders, 112,650 order items, 103,886 payments, 99,441 customers, 32,951 products, 3,095 sellers, 99,224 reviews).
2. **Validated before building anything.** An order can have several items and several payments, so I reconciled every order's item total (price plus freight) against its payments.
3. **Set rules for the source of truth** (see below) and built a star schema: two fact tables (orders, order items) and three dimensions (products, sellers, customers), plus a calendar table in DAX.
4. **Built DAX measures** for revenue, freight, delivery performance and reviews, and checked the Power BI figures against the SQL results.
5. **Designed a four-page dashboard:** Sales Performance, Delivery and Reviews, Data Validation, Key Insights and Recommendations.

## Validation results

| Check | Result |
|---|---|
| Order items total | R$15,843,553 |
| Customer payments total | R$16,008,872 |
| Naive join of items to payments | R$16,566,544, which overstates item sales by R$722,991 (4.6%) because orders with several payments get counted several times |
| Delivered orders that reconcile | 96,221 of 96,478 (99.7%) |
| Delivered exceptions | 231 overpaid on installment plans, 6 overpaid for other reasons, 20 underpaid |
| Orders paid for but containing no items | 772 orders, R$162,592 (unavailable: 603 orders, R$124,339; canceled: 161 orders, R$37,338) |
| Cleaned fact table vs source | 112,650 item rows and R$15,843,553.24, identical |

The 772 paid-but-empty orders explain about 98% of the R$165K gap between payments and item sales.

## Rules used for the source of truth

1. Realized sales are delivered orders only.
2. Revenue comes from order items (product price, with freight reported separately). Payments are the control total.
3. Trend analysis covers January 2017 to August 2018, because the months before and after have too few orders to trust (November 2016 has none).
4. Orders paid for but containing no items are excluded from sales and flagged.

## Key findings

- Product revenue was about R$13.2M on delivered orders in the analysis window. It grew through 2017, peaked around November 2017, and stayed roughly flat through 2018.
- Freight equals 16.6% of product revenue.
- 91.9% of delivered orders arrive on time. Late orders average a 2.57 review score versus 4.29 for on-time orders.
- Sao Paulo is the largest market by a wide margin (about 38% of revenue). Delivery is slowest in northern states such as RR, AP and AM (about 26 to 30 days, against a 12.5-day average), but these states have few orders.

## Recommendations

1. Check stock availability before taking payment: 603 "unavailable" orders held R$124K of customer money.
2. Review refund handling for the 772 paid-but-empty orders.
3. Target late deliveries in the slowest states, because late orders carry much lower review scores.
4. Use one agreed definition of sales (delivered orders, from order items) for all reporting.

## Limitations

- The dataset has no cost data, so profit cannot be calculated. The dashboard focuses on revenue, freight, delivery and reviews.
- Reviews and lateness show an association, not proof of cause.
- The explanation of installment overpayments is consistent with the data but not proven.
- Averages for small states rest on few orders.

## Dashboard pages

![Sales Performance](page1_sales.png.png)
![Delivery and Reviews](page2_delivery.png.png)
![Data Validation](page3_validation.png.png)
![Key Insights](page4_insights.png.png)

## Repository contents

| File | Description |
|---|---|
| `olist_validation.sql` | Validation checks, reconciliation, star-schema tables |
| `page1_sales.png` to `page4_insights.png` | Screenshots of the four dashboard pages |

## Author

Hiba P A | [LinkedIn](https://www.linkedin.com/in/hibapa)
