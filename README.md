-- Olist Sales Performance and Data Validation
-- Run in MySQL 8.0. The raw tables (orders, order_items, order_payments,
-- customers, products, sellers, order_reviews, category_translation) are loaded
-- from the CSV files with Python before this script runs. Amounts are in R$.

CREATE DATABASE IF NOT EXISTS olist_sales;
USE olist_sales;

-- 0. Prepare tables
-- ID columns load as long text, which MySQL cannot index, so convert them first.
ALTER TABLE orders         MODIFY order_id VARCHAR(50), MODIFY customer_id VARCHAR(50);
ALTER TABLE order_items    MODIFY order_id VARCHAR(50), MODIFY product_id VARCHAR(50), MODIFY seller_id VARCHAR(50);
ALTER TABLE order_payments MODIFY order_id VARCHAR(50);
ALTER TABLE order_reviews  MODIFY review_id VARCHAR(50), MODIFY order_id VARCHAR(50);
ALTER TABLE customers      MODIFY customer_id VARCHAR(50), MODIFY customer_unique_id VARCHAR(50);
ALTER TABLE products       MODIFY product_id VARCHAR(50);
ALTER TABLE sellers        MODIFY seller_id VARCHAR(50);

CREATE INDEX idx_orders_order  ON orders(order_id);
CREATE INDEX idx_orders_cust   ON orders(customer_id);
CREATE INDEX idx_items_order   ON order_items(order_id);
CREATE INDEX idx_items_prod    ON order_items(product_id);
CREATE INDEX idx_items_seller  ON order_items(seller_id);
CREATE INDEX idx_pay_order     ON order_payments(order_id);
CREATE INDEX idx_rev_order     ON order_reviews(order_id);
CREATE INDEX idx_cust_id       ON customers(customer_id);
CREATE INDEX idx_prod_id       ON products(product_id);
CREATE INDEX idx_sell_id       ON sellers(seller_id);

-- 1. Row counts (compare with the source files)
SELECT 'orders' AS tbl, COUNT(*) AS n FROM orders
UNION ALL SELECT 'order_items', COUNT(*) FROM order_items
UNION ALL SELECT 'order_payments', COUNT(*) FROM order_payments
UNION ALL SELECT 'customers', COUNT(*) FROM customers
UNION ALL SELECT 'products', COUNT(*) FROM products
UNION ALL SELECT 'sellers', COUNT(*) FROM sellers
UNION ALL SELECT 'order_reviews', COUNT(*) FROM order_reviews;

-- 2. Orders with no items or no payments
SELECT
    SUM(i.order_id IS NULL) AS orders_without_items,
    SUM(p.order_id IS NULL) AS orders_without_payments
FROM orders o
LEFT JOIN (SELECT DISTINCT order_id FROM order_items) i ON o.order_id = i.order_id
LEFT JOIN (SELECT DISTINCT order_id FROM order_payments) p ON o.order_id = p.order_id;

-- 3. The wrong-join trap: joining items to payments directly counts an order's
-- items once per payment row, so the naive total overstates sales.
SELECT
    (SELECT ROUND(SUM(price + freight_value), 2) FROM order_items)    AS items_total,
    (SELECT ROUND(SUM(payment_value), 2)         FROM order_payments) AS payments_total,
    (SELECT ROUND(SUM(oi.price + oi.freight_value), 2)
       FROM order_items oi
       JOIN order_payments op ON oi.order_id = op.order_id)           AS naive_join_total;

-- 4. Reconcile every order: item total (price + freight) vs payments
DROP TABLE IF EXISTS order_reconciliation;

CREATE TABLE order_reconciliation AS
SELECT o.order_id, o.order_status,
       COALESCE(i.items_value, 0) AS items_value,
       COALESCE(p.paid_value, 0)  AS paid_value,
       ROUND(COALESCE(p.paid_value, 0) - COALESCE(i.items_value, 0), 2) AS difference
FROM orders o
LEFT JOIN (SELECT order_id, SUM(price + freight_value) AS items_value
           FROM order_items GROUP BY order_id) i ON o.order_id = i.order_id
LEFT JOIN (SELECT order_id, SUM(payment_value) AS paid_value
           FROM order_payments GROUP BY order_id) p ON o.order_id = p.order_id;

SELECT COUNT(*) AS orders,
       SUM(ABS(difference) <= 0.05) AS matched,
       SUM(ABS(difference) > 0.05)  AS mismatched,
       ROUND(100 * SUM(ABS(difference) > 0.05) / COUNT(*), 2) AS pct_mismatched
FROM order_reconciliation;

SELECT order_status, COUNT(*) AS orders, SUM(ABS(difference) > 0.05) AS mismatched
FROM order_reconciliation
GROUP BY order_status
ORDER BY orders DESC;

-- Largest mismatches among delivered orders
SELECT order_id, items_value, paid_value, difference
FROM order_reconciliation
WHERE order_status = 'delivered' AND ABS(difference) > 0.05
ORDER BY ABS(difference) DESC
LIMIT 10;

-- Do the overpayments involve installments? (consistent with installment interest)
SELECT
    SUM(rc.difference >  0.05) AS overpaid,
    SUM(rc.difference < -0.05) AS underpaid,
    SUM(rc.difference >  0.05 AND x.max_inst > 1) AS overpaid_with_installments
FROM order_reconciliation rc
LEFT JOIN (SELECT order_id, MAX(payment_installments) AS max_inst
           FROM order_payments GROUP BY order_id) x ON rc.order_id = x.order_id
WHERE rc.order_status = 'delivered' AND ABS(rc.difference) > 0.05;

-- 5. Orders per month (shows the incomplete first and last months)
SELECT DATE_FORMAT(order_purchase_timestamp, '%Y-%m') AS month, COUNT(*) AS orders
FROM orders
GROUP BY month
ORDER BY month;

-- 6. Dimension tables
DROP TABLE IF EXISTS dim_products;
CREATE TABLE dim_products AS
SELECT p.product_id,
       COALESCE(t.product_category_name_english, p.product_category_name, 'unknown') AS category
FROM products p
LEFT JOIN category_translation t ON p.product_category_name = t.product_category_name;

DROP TABLE IF EXISTS dim_sellers;
CREATE TABLE dim_sellers AS
SELECT seller_id, seller_city, seller_state FROM sellers;

DROP TABLE IF EXISTS dim_customers;
CREATE TABLE dim_customers AS
SELECT customer_id, customer_unique_id, customer_city, customer_state FROM customers;

-- 7. Fact table: one row per order
-- Rules: realized sale = delivered; trend window = Jan 2017 to Aug 2018.
DROP TABLE IF EXISTS fact_orders;
CREATE TABLE fact_orders AS
SELECT
    o.order_id,
    o.customer_id,
    o.order_status,
    CAST(o.order_purchase_timestamp AS DATE) AS purchase_date,
    o.order_delivered_customer_date,
    o.order_estimated_delivery_date,
    DATEDIFF(o.order_delivered_customer_date, o.order_purchase_timestamp) AS delivery_days,
    CASE WHEN o.order_delivered_customer_date IS NULL THEN NULL
         WHEN o.order_delivered_customer_date > o.order_estimated_delivery_date THEN 1
         ELSE 0 END AS is_late,
    r.review_score,
    rc.items_value, rc.paid_value, rc.difference,
    CASE WHEN o.order_status = 'delivered' THEN 1 ELSE 0 END AS is_realized_sale,
    CASE WHEN o.order_purchase_timestamp >= '2017-01-01'
          AND o.order_purchase_timestamp <  '2018-09-01' THEN 1 ELSE 0 END AS in_analysis_window
FROM orders o
LEFT JOIN order_reconciliation rc ON o.order_id = rc.order_id
LEFT JOIN (SELECT order_id, ROUND(AVG(review_score), 2) AS review_score
           FROM order_reviews GROUP BY order_id) r ON o.order_id = r.order_id;

-- Reconciliation labels (safe update mode is switched off for this session only)
SET SQL_SAFE_UPDATES = 0;

ALTER TABLE fact_orders ADD COLUMN is_reconciled TINYINT;
ALTER TABLE fact_orders ADD COLUMN reconciliation_status VARCHAR(30);

UPDATE fact_orders fo
LEFT JOIN (SELECT order_id, MAX(payment_installments) AS max_inst
           FROM order_payments GROUP BY order_id) x
       ON fo.order_id = x.order_id
SET fo.is_reconciled = CASE WHEN ABS(fo.difference) <= 0.05 THEN 1 ELSE 0 END,
    fo.reconciliation_status = CASE
        WHEN ABS(fo.difference) <= 0.05 THEN 'Matched'
        WHEN fo.difference > 0 AND x.max_inst > 1 THEN 'Overpaid (installments)'
        WHEN fo.difference > 0 THEN 'Overpaid (other)'
        ELSE 'Underpaid' END;

SET SQL_SAFE_UPDATES = 1;

-- 8. Fact table: one row per order item
DROP TABLE IF EXISTS fact_order_items;
CREATE TABLE fact_order_items AS
SELECT oi.order_id, oi.order_item_id, oi.product_id, oi.seller_id,
       fo.customer_id, fo.purchase_date, fo.order_status,
       fo.is_realized_sale, fo.in_analysis_window,
       oi.price, oi.freight_value,
       ROUND(oi.price + oi.freight_value, 2) AS item_total
FROM order_items oi
JOIN fact_orders fo ON oi.order_id = fo.order_id;

-- 9. Checks on the clean tables
SELECT COUNT(*) FROM fact_orders;                         -- expect 99441
SELECT COUNT(*) AS item_rows, ROUND(SUM(item_total), 2) AS item_total
FROM fact_order_items;                                    -- expect 112650 and 15843553.24

-- Delivered orders by reconciliation status
SELECT order_status = 'delivered' AS is_delivered,
       reconciliation_status,
       COUNT(*) AS orders
FROM fact_orders
GROUP BY is_delivered, reconciliation_status
ORDER BY is_delivered DESC, orders DESC;

-- 10. Money paid for orders that contain no items
SELECT order_status,
       COUNT(*) AS orders,
       ROUND(SUM(paid_value), 2) AS paid_but_no_items_value
FROM fact_orders
WHERE items_value = 0 AND paid_value > 0
GROUP BY order_status WITH ROLLUP;

-- 11. Figures that the Power BI cards must match
SELECT COUNT(*) AS delivered_orders_in_window
FROM fact_orders WHERE is_realized_sale = 1 AND in_analysis_window = 1;

SELECT ROUND(SUM(price), 2) AS product_revenue
FROM fact_order_items WHERE is_realized_sale = 1 AND in_analysis_window = 1;
