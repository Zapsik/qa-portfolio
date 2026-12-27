# SQL Practice for QA

> Portfolio sample with a generic schema. Not a client database.

Example queries I use when validating data during testing:

```sql
-- Find duplicate emails in a users table
SELECT email, COUNT(*) AS cnt
FROM users
GROUP BY email
HAVING COUNT(*) > 1;

-- Orders without a matching customer (broken reference)
SELECT o.id, o.customer_id
FROM orders o
LEFT JOIN customers c ON c.id = o.customer_id
WHERE c.id IS NULL;

-- Latest order per customer
SELECT customer_id, MAX(created_at) AS last_order_at
FROM orders
GROUP BY customer_id;

-- Records created today, for checking a fresh test run
SELECT *
FROM orders
WHERE DATE(created_at) = CURRENT_DATE;
```

Databases I have worked with: MySQL and Oracle.
