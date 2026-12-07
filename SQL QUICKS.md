
sql
departments(dept_id, dept_name)
employees(emp_id, name, email, dept_id, manager_id, salary, hire_date)
customers(customer_id, name, city)
orders(order_id, customer_id, order_date, amount, status)
logins(user_id, login_date)
A. Basics

1. Filter, sort, limit. Top 5 earners in dept 10 above 50000.

sql
SELECT name, salary FROM employees
WHERE dept_id = 10 AND salary > 50000
ORDER BY salary DESC LIMIT 5;

2. Unique values.

sql
SELECT DISTINCT city FROM customers;

3. Pattern matching. LIKE is case-sensitive in PostgreSQL, ILIKE is not.

sql
SELECT name FROM employees WHERE name ILIKE 'a%';   -- starts with A or a

4. IN and BETWEEN.

sql
SELECT * FROM employees
WHERE dept_id IN (10, 20) AND hire_date BETWEEN '2024-01-01' AND '2024-12-31';

5. NULL check. = NULL never works, use IS NULL.

sql
SELECT name FROM employees WHERE manager_id IS NULL;

6. CASE (conditional column).

sql
SELECT name,
  CASE WHEN salary >= 100000 THEN 'High'
       WHEN salary >= 50000  THEN 'Mid'
       ELSE 'Low' END AS band
FROM employees;

7. Default for NULL.

sql
SELECT name, COALESCE(manager_id, 0) AS manager FROM employees;

8. INSERT, UPDATE, DELETE.

sql
INSERT INTO customers (customer_id, name, city) VALUES (1, 'Asha', 'Kanpur');
UPDATE employees SET salary = salary * 1.10 WHERE dept_id = 10;
DELETE FROM orders WHERE status = 'cancelled';

9. Pagination. OFFSET gets slow on big tables. Keyset pagination uses the last seen id and stays fast.

sql
SELECT * FROM orders ORDER BY order_id LIMIT 20 OFFSET 40;
SELECT * FROM orders WHERE order_id > 1040 ORDER BY order_id LIMIT 20;

10. Order of execution (often asked). FROM/JOIN, WHERE, GROUP BY, HAVING, SELECT, DISTINCT, ORDER BY, LIMIT. That is why you can't use a SELECT alias inside WHERE.

B. Joins

11. INNER JOIN. Employees with department name.

sql
SELECT e.name, d.dept_name
FROM employees e JOIN departments d ON d.dept_id = e.dept_id;

12. LEFT JOIN. Departments with no employees.

sql
SELECT d.dept_name
FROM departments d LEFT JOIN employees e ON e.dept_id = d.dept_id
WHERE e.emp_id IS NULL;

13. Customers who never ordered (anti-join). Two common ways.

sql
SELECT c.name FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;

SELECT name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);

14. Self join. Employee with manager name.

sql
SELECT e.name AS employee, m.name AS manager
FROM employees e LEFT JOIN employees m ON m.emp_id = e.manager_id;

15. Employees earning more than their manager.

sql
SELECT e.name FROM employees e
JOIN employees m ON m.emp_id = e.manager_id
WHERE e.salary > m.salary;

16. Three-table join. Total order amount per city.

sql
SELECT c.city, SUM(o.amount) AS total
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.city ORDER BY total DESC;

17. FULL and CROSS join. FULL keeps unmatched rows from both sides. CROSS gives every combination (use with care).

sql
SELECT * FROM a FULL OUTER JOIN b ON a.id = b.id;
SELECT * FROM sizes CROSS JOIN colors;

18. The NOT IN trap. If the subquery returns even one NULL, NOT IN returns no rows. Prefer NOT EXISTS.

sql
SELECT name FROM customers
WHERE customer_id NOT IN (SELECT customer_id FROM orders);   -- breaks if customer_id has NULL
C. Grouping and aggregation

19. Count per group.

sql
SELECT dept_id, COUNT(*) AS headcount FROM employees GROUP BY dept_id;

20. HAVING. Departments with more than 5 employees.

sql
SELECT dept_id FROM employees GROUP BY dept_id HAVING COUNT(*) > 5;

21. COUNT variants. COUNT(*) counts rows, COUNT(col) skips NULLs, COUNT(DISTINCT col) counts unique non-null values.

sql
SELECT COUNT(*), COUNT(manager_id), COUNT(DISTINCT dept_id) FROM employees;

22. Monthly revenue.

sql
SELECT date_trunc('month', order_date) AS month, SUM(amount) AS revenue
FROM orders GROUP BY 1 ORDER BY 1;

23. Customers with more than 3 orders and total above 10000.

sql
SELECT customer_id, COUNT(*) AS orders, SUM(amount) AS total
FROM orders GROUP BY customer_id
HAVING COUNT(*) > 3 AND SUM(amount) > 10000;

24. Conditional aggregation. Two ways, and FILTER is PostgreSQL-specific.

sql
SELECT SUM(CASE WHEN status = 'paid' THEN 1 ELSE 0 END) AS paid,
       COUNT(*) FILTER (WHERE status = 'refunded') AS refunded
FROM orders;

25. Department with the highest average salary.

sql
SELECT dept_id, AVG(salary) AS avg_sal FROM employees
GROUP BY dept_id ORDER BY avg_sal DESC LIMIT 1;
D. Subqueries and CTEs

26. Above-average earners.

sql
SELECT name, salary FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

27. Highest paid in each department (correlated subquery).

sql
SELECT name, dept_id, salary FROM employees e
WHERE salary = (SELECT MAX(salary) FROM employees WHERE dept_id = e.dept_id);

28. EXISTS. Customers with at least one order over 5000.

sql
SELECT name FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o
              WHERE o.customer_id = c.customer_id AND o.amount > 5000);

29. CTE (WITH). It names a subquery so the main query reads top to bottom.

sql
WITH dept_avg AS (
  SELECT dept_id, AVG(salary) AS avg_sal FROM employees GROUP BY dept_id
)
SELECT e.name, e.salary, d.avg_sal
FROM employees e JOIN dept_avg d ON d.dept_id = e.dept_id
WHERE e.salary > d.avg_sal;

30. Recursive CTE. Org chart with levels.

sql
WITH RECURSIVE org AS (
  SELECT emp_id, name, manager_id, 1 AS level
  FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.emp_id, e.name, e.manager_id, o.level + 1
  FROM employees e JOIN org o ON e.manager_id = o.emp_id
)
SELECT * FROM org;

31. EXISTS vs IN vs JOIN? EXISTS stops at the first match and handles NULLs safely. IN suits small lists. JOIN is best when you need columns from both tables. The planner often treats them similarly, so check with EXPLAIN.

E. Window functions

32. ROW_NUMBER vs RANK vs DENSE_RANK. For salaries 100, 100, 90: ROW_NUMBER gives 1,2,3. RANK gives 1,1,3 (gap). DENSE_RANK gives 1,1,2 (no gap).

sql
SELECT name, salary,
  ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn,
  RANK()       OVER (ORDER BY salary DESC) AS rnk,
  DENSE_RANK() OVER (ORDER BY salary DESC) AS drnk
FROM employees;

33. Top 3 salaries per department.

sql
SELECT * FROM (
  SELECT name, dept_id, salary,
         DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
  FROM employees
) t WHERE rnk <= 3;

34. Running total.

sql
SELECT order_date, amount,
       SUM(amount) OVER (ORDER BY order_date) AS running_total
FROM orders;

35. Month-over-month change with LAG.

sql
SELECT month, revenue,
       revenue - LAG(revenue) OVER (ORDER BY month) AS change
FROM (SELECT date_trunc('month', order_date) AS month, SUM(amount) AS revenue
      FROM orders GROUP BY 1) m;

36. Moving average of the last 3 rows.

sql
SELECT order_date, amount,
       AVG(amount) OVER (ORDER BY order_date
                         ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS moving_avg
FROM orders;

37. Compare each salary to its department average.

sql
SELECT name, dept_id, salary,
       salary - AVG(salary) OVER (PARTITION BY dept_id) AS diff_from_avg
FROM employees;

38. Percent of total.

sql
SELECT customer_id, amount,
       ROUND(100.0 * amount / SUM(amount) OVER (), 2) AS pct_of_total
FROM orders;

39. Split into quartiles.

sql
SELECT name, salary, NTILE(4) OVER (ORDER BY salary) AS quartile FROM employees;

40. Window function vs GROUP BY? GROUP BY collapses rows into one per group. A window function keeps every row and adds a computed column over a "window" of related rows.

F. Classic interview problems

41. Second highest salary. Three ways.

sql
SELECT MAX(salary) FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;

SELECT salary FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS r FROM employees
) t WHERE r = 2 LIMIT 1;

42. Nth highest salary (here N = 3). Change 3 to N.

sql
SELECT DISTINCT salary FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS r FROM employees
) t WHERE r = 3;

43. Find duplicate emails.

sql
SELECT email, COUNT(*) FROM employees GROUP BY email HAVING COUNT(*) > 1;

44. Delete duplicates, keep one.

sql
DELETE FROM employees a USING employees b
WHERE a.email = b.email AND a.emp_id > b.emp_id;

45. First order of each customer. DISTINCT ON is PostgreSQL-specific.

sql
SELECT DISTINCT ON (customer_id) customer_id, order_id, order_date
FROM orders ORDER BY customer_id, order_date;

46. Users who logged in 3 or more consecutive days (gaps and islands). Subtracting the row number from the date gives the same value for consecutive days.

sql
WITH d AS (SELECT DISTINCT user_id, login_date FROM logins),
g AS (
  SELECT user_id, login_date,
         login_date - ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date)::int AS grp
  FROM d
)
SELECT user_id, MIN(login_date) AS start_date, MAX(login_date) AS end_date, COUNT(*) AS days
FROM g GROUP BY user_id, grp HAVING COUNT(*) >= 3;

47. Find missing ids in a sequence.

sql
SELECT g.id FROM generate_series(
         (SELECT MIN(id) FROM t), (SELECT MAX(id) FROM t)) AS g(id)
LEFT JOIN t ON t.id = g.id
WHERE t.id IS NULL;

48. Median salary.

sql
SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) FROM employees;

49. Pivot rows to columns. Hires per department by year.

sql
SELECT dept_id,
  SUM(CASE WHEN EXTRACT(YEAR FROM hire_date) = 2023 THEN 1 ELSE 0 END) AS hired_2023,
  SUM(CASE WHEN EXTRACT(YEAR FROM hire_date) = 2024 THEN 1 ELSE 0 END) AS hired_2024
FROM employees GROUP BY dept_id;

50. Employees who joined in the last 30 days.

sql
SELECT name FROM employees WHERE hire_date >= CURRENT_DATE - INTERVAL '30 days';
G. DDL, constraints and transactions

51. CREATE TABLE with constraints.

sql
CREATE TABLE orders (
  order_id    BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id INT NOT NULL REFERENCES customers(customer_id),
  order_date  DATE NOT NULL DEFAULT CURRENT_DATE,
  amount      NUMERIC(10,2) CHECK (amount >= 0),
  status      TEXT NOT NULL DEFAULT 'new'
);

52. Constraint types? PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL, CHECK and DEFAULT. They enforce integrity in the database, not only in app code.

53. ALTER TABLE and indexes.

sql
ALTER TABLE employees ADD COLUMN phone TEXT;
CREATE INDEX idx_orders_customer_date ON orders (customer_id, order_date);

54. Transaction. Both updates happen or neither does.

sql
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;
COMMIT;      -- or ROLLBACK;

55. Upsert (insert or update).

sql
INSERT INTO customers (customer_id, name, city) VALUES (1, 'Asha', 'Lucknow')
ON CONFLICT (customer_id) DO UPDATE SET city = EXCLUDED.city;

56. What does ON DELETE CASCADE do? Deleting a parent row automatically deletes its child rows. Useful but dangerous, so use it deliberately.

H. PostgreSQL and performance

57. EXPLAIN vs EXPLAIN ANALYZE? EXPLAIN shows the planned execution. EXPLAIN ANALYZE actually runs the query and shows real times and row counts. Look for a Seq Scan on a big table where an Index Scan was expected.

sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 42;

58. Why might an index not be used? A function on the column (WHERE LOWER(email) = ... unless you index the expression), a leading wildcard (LIKE '%abc'), a type mismatch, or a query that returns a large share of the table so a scan is cheaper.

59. Composite index order? An index on (customer_id, order_date) helps filters on customer_id alone or on both. It does not help a filter on order_date alone. Put the equality column first.

60. Why avoid SELECT *? It reads and sends unneeded columns, blocks index-only scans, and breaks code if columns change.

61. What is MVCC in PostgreSQL? Multi-Version Concurrency Control: updates create new row versions, so readers never block writers. Old versions pile up and are cleaned by VACUUM.

62. What is VACUUM? It removes dead row versions left by updates and deletes and updates statistics. Autovacuum does this in the background.

63. JSONB, arrays and generate_series? PostgreSQL can store and index JSON (JSONB), supports array columns, and can generate rows (generate_series), which helps with dates and test data.

sql
SELECT data->>'name' FROM events WHERE data @> '{"type":"click"}';

64. How would you speed up a slow query? Run EXPLAIN ANALYZE, add or fix an index, select only needed columns, filter early, avoid functions on indexed columns, check join conditions, update statistics, and consider partitioning or a materialized view for heavy reports.