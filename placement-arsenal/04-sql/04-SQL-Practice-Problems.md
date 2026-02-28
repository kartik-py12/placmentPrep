# 🧩 SQL Practice Problems — 30+ Interview Questions

> [!danger] **TYPE these out. Don't just read. Open a SQL fiddle and practice.**

---

## Schema (Used across problems)

```sql
-- employees(id, name, salary, department_id, manager_id, hire_date)
-- departments(id, department_name)
-- orders(id, customer_id, amount, order_date, status)
-- customers(id, name, email, city, signup_date)
-- products(id, name, price, category)
-- order_items(order_id, product_id, quantity)
```

---

## 🟢 Easy

### P1. Second highest salary
<details><summary>Answer</summary>

```sql
-- Method 1
SELECT MAX(salary) FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Method 2
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;

-- Method 3 (handles NULL if < 2 distinct salaries)
SELECT (
    SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1
) AS second_highest;
```
</details>

### P2. Nth highest salary
<details><summary>Answer</summary>

```sql
SELECT salary FROM (
    SELECT DISTINCT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) t WHERE rnk = N;
```
</details>

### P3. Employees who earn more than their manager
<details><summary>Answer</summary>

```sql
SELECT e.name AS employee
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```
</details>

### P4. Duplicate emails
<details><summary>Answer</summary>

```sql
SELECT email FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```
</details>

### P5. Customers who never ordered
<details><summary>Answer</summary>

```sql
-- LEFT JOIN
SELECT c.name FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
WHERE o.id IS NULL;

-- NOT IN
SELECT name FROM customers
WHERE id NOT IN (SELECT DISTINCT customer_id FROM orders);

-- NOT EXISTS
SELECT name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
```
</details>

### P6. Department with highest average salary
<details><summary>Answer</summary>

```sql
SELECT d.department_name, AVG(e.salary) AS avg_sal
FROM employees e
JOIN departments d ON e.department_id = d.id
GROUP BY d.department_name
ORDER BY avg_sal DESC
LIMIT 1;
```
</details>

---

## 🟡 Medium

### P7. Employees earning above department average
<details><summary>Answer</summary>

```sql
SELECT e.name, e.salary, e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary) FROM employees e2
    WHERE e2.department_id = e.department_id
);

-- Using CTE
WITH dept_avg AS (
    SELECT department_id, AVG(salary) AS avg_sal
    FROM employees GROUP BY department_id
)
SELECT e.name, e.salary, d.avg_sal
FROM employees e
JOIN dept_avg d ON e.department_id = d.department_id
WHERE e.salary > d.avg_sal;
```
</details>

### P8. Top 3 earners in each department
<details><summary>Answer</summary>

```sql
WITH ranked AS (
    SELECT name, department_id, salary,
        DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT name, department_id, salary FROM ranked WHERE rnk <= 3;
```
</details>

### P9. Consecutive login days (find users with 3+ consecutive days)
<details><summary>Answer</summary>

```sql
WITH consecutive AS (
    SELECT user_id, login_date,
        login_date - ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) * INTERVAL '1 day' AS grp
    FROM logins
)
SELECT user_id, MIN(login_date) AS start_date, MAX(login_date) AS end_date,
    COUNT(*) AS streak
FROM consecutive
GROUP BY user_id, grp
HAVING COUNT(*) >= 3;
```
</details>

### P10. Department-wise salary rank
<details><summary>Answer</summary>

```sql
SELECT name, department_id, salary,
    RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS dept_rank
FROM employees;
```
</details>

### P11. Running total of orders by date
<details><summary>Answer</summary>

```sql
SELECT order_date, amount,
    SUM(amount) OVER (ORDER BY order_date) AS running_total
FROM orders;
```
</details>

### P12. Customers with orders in every month of 2023
<details><summary>Answer</summary>

```sql
SELECT customer_id
FROM orders
WHERE YEAR(order_date) = 2023
GROUP BY customer_id
HAVING COUNT(DISTINCT MONTH(order_date)) = 12;
```
</details>

### P13. Month-over-month revenue growth
<details><summary>Answer</summary>

```sql
WITH monthly AS (
    SELECT DATE_FORMAT(order_date, '%Y-%m') AS month,
        SUM(amount) AS revenue
    FROM orders
    GROUP BY month
)
SELECT month, revenue,
    LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
    ROUND((revenue - LAG(revenue) OVER (ORDER BY month)) * 100.0 
        / LAG(revenue) OVER (ORDER BY month), 2) AS growth_pct
FROM monthly;
```
</details>

### P14. Delete duplicate rows (keep one)
<details><summary>Answer</summary>

```sql
-- Keep the one with smallest id
DELETE e1 FROM employees e1
JOIN employees e2 ON e1.email = e2.email AND e1.id > e2.id;

-- Using CTE (PostgreSQL)
WITH duplicates AS (
    SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM employees
)
DELETE FROM employees WHERE id IN (SELECT id FROM duplicates WHERE rn > 1);
```
</details>

---

## 🔴 Hard

### P15. Median salary
<details><summary>Answer</summary>

```sql
-- Method: Using ROW_NUMBER
WITH ordered AS (
    SELECT salary,
        ROW_NUMBER() OVER (ORDER BY salary) AS rn,
        COUNT(*) OVER () AS total
    FROM employees
)
SELECT AVG(salary) AS median
FROM ordered
WHERE rn IN (FLOOR((total + 1) / 2), CEIL((total + 1) / 2));
```
</details>

### P16. Pivot: Deparment salaries as columns
<details><summary>Answer</summary>

```sql
SELECT 
    SUM(CASE WHEN department = 'Engineering' THEN salary ELSE 0 END) AS engineering,
    SUM(CASE WHEN department = 'Sales' THEN salary ELSE 0 END) AS sales,
    SUM(CASE WHEN department = 'HR' THEN salary ELSE 0 END) AS hr
FROM employees;
```
</details>

### P17. Find gaps in sequential IDs
<details><summary>Answer</summary>

```sql
SELECT t1.id + 1 AS gap_start, MIN(t2.id) - 1 AS gap_end
FROM table1 t1
JOIN table1 t2 ON t2.id > t1.id
WHERE t1.id + 1 NOT IN (SELECT id FROM table1)
GROUP BY t1.id;

-- Using LEAD
WITH gaps AS (
    SELECT id, LEAD(id) OVER (ORDER BY id) AS next_id
    FROM table1
)
SELECT id + 1 AS gap_start, next_id - 1 AS gap_end
FROM gaps
WHERE next_id - id > 1;
```
</details>

### P18. Top product per category by revenue
<details><summary>Answer</summary>

```sql
WITH product_revenue AS (
    SELECT p.category, p.name, SUM(oi.quantity * p.price) AS revenue,
        ROW_NUMBER() OVER (PARTITION BY p.category ORDER BY SUM(oi.quantity * p.price) DESC) AS rn
    FROM products p
    JOIN order_items oi ON p.id = oi.product_id
    GROUP BY p.category, p.name
)
SELECT category, name, revenue
FROM product_revenue
WHERE rn = 1;
```
</details>

### P19. Recursive: Employee hierarchy (all reports under a manager)
<details><summary>Answer</summary>

```sql
WITH RECURSIVE reports AS (
    SELECT id, name, manager_id, 1 AS level
    FROM employees WHERE id = 1  -- starting manager
    
    UNION ALL
    
    SELECT e.id, e.name, e.manager_id, r.level + 1
    FROM employees e
    JOIN reports r ON e.manager_id = r.id
)
SELECT * FROM reports;
```
</details>

### P20. Percentage of total per department
<details><summary>Answer</summary>

```sql
SELECT department, 
    SUM(salary) AS dept_total,
    ROUND(SUM(salary) * 100.0 / (SELECT SUM(salary) FROM employees), 2) AS pct
FROM employees
GROUP BY department;

-- Window function approach
SELECT DISTINCT department,
    SUM(salary) OVER (PARTITION BY department) AS dept_total,
    ROUND(SUM(salary) OVER (PARTITION BY department) * 100.0 
        / SUM(salary) OVER (), 2) AS pct
FROM employees;
```
</details>

---

## Score Tracker

| Difficulty | Questions | Got Right |
|------------|-----------|-----------|
| 🟢 Easy | 6 | __ / 6 |
| 🟡 Medium | 8 | __ / 8 |
| 🔴 Hard | 6 | __ / 6 |
| **Total** | **20** | **__ / 20** |

> [!important] **Target: 16+ / 20. Practice the ones you missed on SQLFiddle or LeetCode.**

---

#sql #practice #placement-arsenal
