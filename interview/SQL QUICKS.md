# SQL Quick Reference Guide

## Schema Reference

```sql
departments(dept_id, dept_name)
employees(emp_id, name, email, dept_id, manager_id, salary, hire_date)
customers(customer_id, name, city)
orders(order_id, customer_id, order_date, amount, status)
logins(user_id, login_date)
```

---

## A. Basics

### 1. Filter, sort, and limit (top 5 earners in dept 10 above 50,000)
```sql
SELECT name, salary
FROM employees
WHERE dept_id = 10 AND salary > 50000
ORDER BY salary DESC
LIMIT 5;
```

### 2. Unique values
```sql
SELECT DISTINCT city
FROM customers;
```

### 3. Pattern matching (`LIKE` is case-sensitive in PostgreSQL; `ILIKE` is case-insensitive)
```sql
SELECT name
FROM employees
WHERE name ILIKE 'a%'; -- starts with A or a
```

### 4. `IN` and `BETWEEN`
```sql
SELECT *
FROM employees
WHERE dept_id IN (10, 20)
  AND hire_date BETWEEN '2024-01-01' AND '2024-12-31';
```

### 5. `NULL` checks (`= NULL` never works; use `IS NULL` / `IS NOT NULL`)
```sql
SELECT name
FROM employees
WHERE manager_id IS NULL;
```

### 6. Conditional column (`CASE`)
```sql
SELECT name,
  CASE
    WHEN salary >= 100000 THEN 'High'
    WHEN salary >= 50000  THEN 'Mid'
    ELSE 'Low'
  END AS band
FROM employees;
```

### 7. Default for `NULL` (`COALESCE`) and safe division (`NULLIF`)
`COALESCE` returns the first non-null value. `NULLIF(a, b)` returns `NULL` when `a = b`, which prevents division-by-zero errors.
```sql
SELECT name, COALESCE(manager_id, 0) AS manager
FROM employees;

SELECT order_id, amount / NULLIF(quantity, 0) AS unit_price
FROM order_items;
```

### 8. `INSERT`, `UPDATE`, and `DELETE`
```sql
INSERT INTO customers (customer_id, name, city) VALUES (1, 'Asha', 'Kanpur');
UPDATE employees SET salary = salary * 1.10 WHERE dept_id = 10;
DELETE FROM orders WHERE status = 'cancelled';
```

### 9. `RETURNING` clause on writes
Capture inserted, updated, or deleted rows in a single round trip.
```sql
UPDATE employees
SET salary = salary * 1.05
WHERE emp_id = 101
RETURNING emp_id, name, salary;
```

### 10. Pagination (`OFFSET` vs. keyset pagination)
`OFFSET` scans and discards skipped rows on large tables, whereas keyset pagination filters by the last seen key and stays fast.
```sql
SELECT * FROM orders ORDER BY order_id LIMIT 20 OFFSET 40;
SELECT * FROM orders WHERE order_id > 1040 ORDER BY order_id LIMIT 20;
```

### 11. Logical order of execution
`FROM` / `JOIN` -> `WHERE` -> `GROUP BY` -> `HAVING` -> `SELECT` -> `DISTINCT` -> `ORDER BY` -> `LIMIT`. Because `WHERE` runs before `SELECT`, you cannot reference a `SELECT` alias in `WHERE`.

---

## B. Joins and Set Operations

### 12. `INNER JOIN` (employees with department name)
```sql
SELECT e.name, d.dept_name
FROM employees e
JOIN departments d ON d.dept_id = e.dept_id;
```

### 13. `LEFT JOIN` (departments with no employees)
```sql
SELECT d.dept_name
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
WHERE e.emp_id IS NULL;
```

### 14. Anti-join (customers who never ordered)
```sql
SELECT c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;

SELECT name
FROM customers c
WHERE NOT EXISTS (
  SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);
```

### 15. Self join (employee with manager name)
```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.emp_id = e.manager_id;
```

### 16. Employees earning more than their manager
```sql
SELECT e.name
FROM employees e
JOIN employees m ON m.emp_id = e.manager_id
WHERE e.salary > m.salary;
```

### 17. Multi-table join and aggregation (total order amount per city)
```sql
SELECT c.city, SUM(o.amount) AS total
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.city
ORDER BY total DESC;
```

### 18. `FULL OUTER JOIN` and `CROSS JOIN`
`FULL OUTER JOIN` keeps unmatched rows from both sides, while `CROSS JOIN` produces every combination (use cautiously on large sets).
```sql
SELECT * FROM a FULL OUTER JOIN b ON a.id = b.id;
SELECT * FROM sizes CROSS JOIN colors;
```

### 19. The `NOT IN` trap with `NULL`
If a subquery returns even one `NULL`, `NOT IN (...)` evaluates to unknown and returns zero rows. Prefer `NOT EXISTS` or filter out `NULL`s.
```sql
SELECT name
FROM customers
WHERE customer_id NOT IN (SELECT customer_id FROM orders); -- breaks if customer_id has NULL
```

### 20. `UNION` vs. `UNION ALL` vs. `INTERSECT` vs. `EXCEPT`
`UNION` deduplicates rows (sorts/hashes), whereas `UNION ALL` keeps duplicates and is faster. `INTERSECT` returns shared rows; `EXCEPT` returns rows from the first query not in the second.
```sql
SELECT city FROM customers
UNION ALL
SELECT DISTINCT 'Unknown' WHERE FALSE;

SELECT customer_id FROM orders
INTERSECT
SELECT customer_id FROM high_value_customers;
```

---

## C. Grouping and Aggregation

### 21. Count per group
```sql
SELECT dept_id, COUNT(*) AS headcount
FROM employees
GROUP BY dept_id;
```

### 22. `HAVING` (departments with more than 5 employees)
```sql
SELECT dept_id
FROM employees
GROUP BY dept_id
HAVING COUNT(*) > 5;
```

### 23. `COUNT` variants
`COUNT(*)` counts all rows, `COUNT(col)` ignores `NULL`s, and `COUNT(DISTINCT col)` counts distinct non-null values.
```sql
SELECT COUNT(*), COUNT(manager_id), COUNT(DISTINCT dept_id)
FROM employees;
```

### 24. Monthly revenue
```sql
SELECT date_trunc('month', order_date) AS month, SUM(amount) AS revenue
FROM orders
GROUP BY 1
ORDER BY 1;
```

### 25. Customers with > 3 orders and total > 10,000
```sql
SELECT customer_id, COUNT(*) AS orders, SUM(amount) AS total
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 3 AND SUM(amount) > 10000;
```

### 26. Conditional aggregation (`CASE` and `FILTER`)
`FILTER (WHERE ...)` is clean and PostgreSQL-specific.
```sql
SELECT
  SUM(CASE WHEN status = 'paid' THEN 1 ELSE 0 END) AS paid,
  COUNT(*) FILTER (WHERE status = 'refunded') AS refunded
FROM orders;
```

### 27. Department with highest average salary
```sql
SELECT dept_id, AVG(salary) AS avg_sal
FROM employees
GROUP BY dept_id
ORDER BY avg_sal DESC
LIMIT 1;
```

### 28. Subtotals and grand totals (`ROLLUP` / `GROUPING SETS`)
Compute grouped subtotals and overall totals in a single pass.
```sql
SELECT COALESCE(dept_id::text, 'ALL DEPTS') AS dept,
       SUM(salary) AS total_salary
FROM employees
GROUP BY ROLLUP (dept_id)
ORDER BY dept_id NULLS LAST;
```

---

## D. Subqueries and CTEs

### 29. Above-average earners
```sql
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

### 30. Highest paid in each department (correlated subquery)
```sql
SELECT name, dept_id, salary
FROM employees e
WHERE salary = (
  SELECT MAX(salary) FROM employees WHERE dept_id = e.dept_id
);
```

### 31. `EXISTS` (customers with at least one order over 5,000)
```sql
SELECT name
FROM customers c
WHERE EXISTS (
  SELECT 1 FROM orders o
  WHERE o.customer_id = c.customer_id AND o.amount > 5000
);
```

### 32. Common Table Expression (`WITH`)
CTEs break complex logic into readable top-to-bottom steps.
```sql
WITH dept_avg AS (
  SELECT dept_id, AVG(salary) AS avg_sal
  FROM employees
  GROUP BY dept_id
)
SELECT e.name, e.salary, d.avg_sal
FROM employees e
JOIN dept_avg d ON d.dept_id = e.dept_id
WHERE e.salary > d.avg_sal;
```

### 33. Recursive CTE (org hierarchy with levels)
```sql
WITH RECURSIVE org AS (
  SELECT emp_id, name, manager_id, 1 AS level
  FROM employees
  WHERE manager_id IS NULL
  UNION ALL
  SELECT e.emp_id, e.name, e.manager_id, o.level + 1
  FROM employees e
  JOIN org o ON e.manager_id = o.emp_id
)
SELECT * FROM org;
```

### 34. `EXISTS` vs. `IN` vs. `JOIN`
`EXISTS` stops at the first match and avoids `NULL` pitfalls. `IN` works well for small static or subquery lists without `NULL`s. `JOIN` is ideal when you need columns from multiple tables. Always verify execution plans with `EXPLAIN`.

---

## E. Window Functions

### 35. `ROW_NUMBER` vs. `RANK` vs. `DENSE_RANK`
For salaries `100, 100, 90`: `ROW_NUMBER` gives `1, 2, 3`; `RANK` gives `1, 1, 3` (skips rank); `DENSE_RANK` gives `1, 1, 2` (no gap).
```sql
SELECT name, salary,
  ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn,
  RANK()       OVER (ORDER BY salary DESC) AS rnk,
  DENSE_RANK() OVER (ORDER BY salary DESC) AS drnk
FROM employees;
```

### 36. Top 3 salaries per department
```sql
SELECT *
FROM (
  SELECT name, dept_id, salary,
         DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
  FROM employees
) t
WHERE rnk <= 3;
```

### 37. Running total
```sql
SELECT order_date, amount,
       SUM(amount) OVER (ORDER BY order_date) AS running_total
FROM orders;
```

### 38. Month-over-month change (`LAG` and `LEAD`)
`LAG` looks backward to previous rows; `LEAD` looks forward to upcoming rows.
```sql
WITH monthly AS (
  SELECT date_trunc('month', order_date) AS month, SUM(amount) AS revenue
  FROM orders
  GROUP BY 1
)
SELECT month, revenue,
       revenue - LAG(revenue) OVER (ORDER BY month) AS mom_change,
       LEAD(revenue) OVER (ORDER BY month) AS next_month_revenue
FROM monthly;
```

### 39. Moving average over a sliding frame
```sql
SELECT order_date, amount,
       AVG(amount) OVER (
         ORDER BY order_date
         ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
       ) AS moving_avg_3
FROM orders;
```

### 40. Difference from group average
```sql
SELECT name, dept_id, salary,
       salary - AVG(salary) OVER (PARTITION BY dept_id) AS diff_from_avg
FROM employees;
```

### 41. Percent of total
```sql
SELECT customer_id, amount,
       ROUND(100.0 * amount / NULLIF(SUM(amount) OVER (), 0), 2) AS pct_of_total
FROM orders;
```

### 42. Quartiles (`NTILE`) and first/last in partition (`FIRST_VALUE`)
```sql
SELECT name, dept_id, salary,
       NTILE(4) OVER (ORDER BY salary) AS quartile,
       FIRST_VALUE(name) OVER (
         PARTITION BY dept_id ORDER BY salary DESC, emp_id ASC
       ) AS top_earner
FROM employees;
```

### 43. Window function vs. `GROUP BY`
`GROUP BY` collapses rows into one row per group. Window functions preserve every input row and compute metrics across a defined window.

---

## F. Classic Interview Problems

### 44. Second highest salary
```sql
SELECT MAX(salary)
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;

SELECT salary
FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS r
  FROM employees
) t
WHERE r = 2
LIMIT 1;
```

### 45. Nth highest salary (example: `N = 3`)
```sql
SELECT DISTINCT salary
FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS r
  FROM employees
) t
WHERE r = 3;
```

### 46. Find duplicate emails
```sql
SELECT email, COUNT(*)
FROM employees
GROUP BY email
HAVING COUNT(*) > 1;
```

### 47. Delete duplicate rows while keeping one
```sql
DELETE FROM employees a
USING employees b
WHERE a.email = b.email AND a.emp_id > b.emp_id;
```

### 48. First order per customer (`DISTINCT ON` in PostgreSQL)
```sql
SELECT DISTINCT ON (customer_id) customer_id, order_id, order_date
FROM orders
ORDER BY customer_id, order_date, order_id;
```

### 49. Gaps and islands (3+ consecutive login days)
Subtracting `ROW_NUMBER()` (as integer days) from `login_date` produces a constant group key for consecutive dates.
```sql
WITH d AS (
  SELECT DISTINCT user_id, login_date FROM logins
),
g AS (
  SELECT user_id, login_date,
         login_date - ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date)::int AS grp
  FROM d
)
SELECT user_id,
       MIN(login_date) AS start_date,
       MAX(login_date) AS end_date,
       COUNT(*) AS consecutive_days
FROM g
GROUP BY user_id, grp
HAVING COUNT(*) >= 3;
```

### 50. Missing IDs in a sequence
```sql
SELECT g.id
FROM generate_series(
  (SELECT MIN(id) FROM t),
  (SELECT MAX(id) FROM t)
) AS g(id)
LEFT JOIN t ON t.id = g.id
WHERE t.id IS NULL;
```

### 51. Median salary
```sql
SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) AS median_salary
FROM employees;
```

### 52. Pivot rows to columns (hires per department by year)
```sql
SELECT dept_id,
  SUM(CASE WHEN EXTRACT(YEAR FROM hire_date) = 2023 THEN 1 ELSE 0 END) AS hired_2023,
  SUM(CASE WHEN EXTRACT(YEAR FROM hire_date) = 2024 THEN 1 ELSE 0 END) AS hired_2024
FROM employees
GROUP BY dept_id;
```

### 53. Employees hired in the last 30 days
```sql
SELECT name
FROM employees
WHERE hire_date >= CURRENT_DATE - INTERVAL '30 days';
```

### 54. Rolling 7-day active users
```sql
SELECT d.day,
       COUNT(DISTINCT l.user_id) AS dau_7d_unique
FROM generate_series(
  CURRENT_DATE - INTERVAL '6 days',
  CURRENT_DATE,
  INTERVAL '1 day'
) AS d(day)
LEFT JOIN logins l
  ON l.login_date > d.day::date - INTERVAL '7 days'
 AND l.login_date <= d.day::date
GROUP BY d.day
ORDER BY d.day;
```

---

## G. DDL, Constraints, and Transactions

### 55. `CREATE TABLE` with constraints
```sql
CREATE TABLE orders (
  order_id    BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id INT NOT NULL REFERENCES customers(customer_id),
  order_date  DATE NOT NULL DEFAULT CURRENT_DATE,
  amount      NUMERIC(10,2) CHECK (amount >= 0),
  status      TEXT NOT NULL DEFAULT 'new'
);
```

### 56. Core integrity constraints
`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, and `DEFAULT` enforce data rules directly at the storage layer rather than relying solely on application code.

### 57. `ALTER TABLE` and index creation
```sql
ALTER TABLE employees ADD COLUMN phone TEXT;
CREATE INDEX idx_orders_customer_date ON orders (customer_id, order_date);
```

### 58. Transactions and savepoints
Transactions guarantee atomicity (`COMMIT` or `ROLLBACK`). Savepoints let you roll back partial steps inside a transaction without aborting the whole block.
```sql
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 1;
SAVEPOINT sp1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;
-- ROLLBACK TO SAVEPOINT sp1; -- undo only step 2 if needed
COMMIT;
```

### 59. Upsert (`ON CONFLICT`)
```sql
INSERT INTO customers (customer_id, name, city)
VALUES (1, 'Asha', 'Lucknow')
ON CONFLICT (customer_id)
DO UPDATE SET city = EXCLUDED.city;
```

### 60. `ON DELETE CASCADE` vs. `RESTRICT`
`ON DELETE CASCADE` automatically deletes child rows when a parent row is deleted—convenient, yet risky if used carelessly. `RESTRICT` (the default) blocks deletion while dependent rows exist.

---

## H. PostgreSQL and Performance

### 61. `EXPLAIN` vs. `EXPLAIN ANALYZE`
`EXPLAIN` shows the optimizer's estimated plan; `EXPLAIN ANALYZE` executes the query and reports actual timing and row counts. Watch out for unexpected sequential scans (`Seq Scan`) on large tables or wide discrepancies between estimated and actual rows.
```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 42;
```

### 62. Why an index might be skipped
Indexes can be bypassed when you apply a non-sargable function to an indexed column (such as `WHERE LOWER(email) = ...` without an expression index), use a leading wildcard (`LIKE '%abc'`), introduce type mismatches, or fetch a large fraction of the table where a sequential scan is cheaper.

### 63. Composite index column order
An index on `(customer_id, order_date)` supports lookups on `customer_id` alone or `(customer_id, order_date)`, but not `order_date` alone. Place equality/high-selectivity filter columns before range/sort columns.

### 64. Partial and expression indexes
Index only the rows or expressions you query frequently to shrink index size and speed up writes.
```sql
CREATE INDEX idx_orders_open ON orders (customer_id, order_date)
WHERE status = 'open';

CREATE INDEX idx_employees_lower_email ON employees (LOWER(email));
```

### 65. Why avoid `SELECT *`
`SELECT *` transfers unneeded columns, prevents index-only scans, and can break application code if table schemas evolve.

### 66. MVCC and `VACUUM`
PostgreSQL uses Multi-Version Concurrency Control (MVCC), creating new row versions on updates so readers and writers do not block each other. `VACUUM` (and autovacuum) reclaims dead tuples and refreshes planner statistics.

### 67. `JSONB`, arrays, and `generate_series`
PostgreSQL supports `JSONB` queries/indexing, array types, and `generate_series` for date ranges and synthetic test rows.
```sql
SELECT data->>'name'
FROM events
WHERE data @> '{"type":"click"}';
```

### 68. Systematic slow-query checklist
Inspect `EXPLAIN ANALYZE`, add/tune composite or partial indexes, select only required columns, push filters down early, avoid wrapping indexed columns in functions, verify join keys/types, keep statistics fresh (`ANALYZE`), and use partitioning or materialized views for heavy analytical queries.