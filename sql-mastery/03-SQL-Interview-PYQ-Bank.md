# 🏢 SQL Interview PYQ Bank — Company + LeetCode

> [!quote] 🎯 Goal
> Solve these and you'll handle 90% of SQL questions thrown at you in interviews. Every problem is tagged by company + difficulty.

---

## 📋 Table Schema (Used Throughout)

```sql
-- Employees
CREATE TABLE employees (
    id INT PRIMARY KEY, name VARCHAR(100), 
    salary DECIMAL(10,2), department_id INT, 
    manager_id INT, hire_date DATE
);

-- Departments  
CREATE TABLE departments (id INT PRIMARY KEY, name VARCHAR(50));

-- Customers
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(100), city VARCHAR(50));

-- Orders
CREATE TABLE orders (
    id INT PRIMARY KEY, customer_id INT, 
    amount DECIMAL(10,2), order_date DATE, status VARCHAR(20)
);

-- Products
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(100), price DECIMAL(10,2), category VARCHAR(50));

-- Order_Items
CREATE TABLE order_items (order_id INT, product_id INT, quantity INT);
```

---

# 🟢 Easy — Build Confidence (15 Problems)

---

### E1. Second Highest Salary 🔥
> **Company**: Amazon, Microsoft, Goldman Sachs | **LC #176**

```sql
-- Find the second highest salary. Return NULL if doesn't exist.
```

<details><summary>💡 Hint</summary>Use LIMIT + OFFSET or subquery with MAX</details>

<details><summary>✅ Solution</summary>

```sql
-- Method 1: LIMIT OFFSET
SELECT DISTINCT salary AS SecondHighestSalary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;

-- Method 2: Subquery (handles NULL if no 2nd)
SELECT MAX(salary) AS SecondHighestSalary
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Method 3: IFNULL wrapper (LC wants NULL not empty)
SELECT IFNULL(
    (SELECT DISTINCT salary FROM employees 
     ORDER BY salary DESC LIMIT 1 OFFSET 1),
    NULL
) AS SecondHighestSalary;
```
</details>

---

### E2. Employees Earning More Than Their Manager
> **Company**: Amazon, Google | **LC #181**

```sql
-- Find employees who earn more than their manager.
```

<details><summary>✅ Solution</summary>

```sql
SELECT e.name AS Employee
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```
</details>

---

### E3. Duplicate Emails
> **Company**: Microsoft, Flipkart | **LC #182**

```sql
-- Find all duplicate emails in a person table.
```

<details><summary>✅ Solution</summary>

```sql
SELECT email
FROM person
GROUP BY email
HAVING COUNT(*) > 1;
```
</details>

---

### E4. Customers Who Never Order
> **Company**: Amazon, Walmart | **LC #183**

```sql
-- Find customers who never placed a single order.
```

<details><summary>✅ Solution</summary>

```sql
-- Method 1: LEFT JOIN + NULL
SELECT c.name AS Customers
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
WHERE o.id IS NULL;

-- Method 2: NOT IN
SELECT name AS Customers 
FROM customers
WHERE id NOT IN (SELECT customer_id FROM orders);

-- Method 3: NOT EXISTS
SELECT name AS Customers FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders WHERE customer_id = c.id);
```
</details>

---

### E5. Delete Duplicate Emails (Keep Lowest ID)
> **Company**: Facebook, Amazon | **LC #196**

```sql
-- Delete duplicates, keep the row with the smallest id.
```

<details><summary>✅ Solution</summary>

```sql
DELETE p1
FROM person p1
JOIN person p2
ON p1.email = p2.email AND p1.id > p2.id;
```
</details>

---

### E6. Rising Temperature
> **Company**: Google, Apple | **LC #197**

```sql
-- Find all dates where temperature was higher than the previous day.
```

<details><summary>✅ Solution</summary>

```sql
SELECT w1.id
FROM weather w1
JOIN weather w2 ON w1.recordDate = DATE_ADD(w2.recordDate, INTERVAL 1 DAY)
WHERE w1.temperature > w2.temperature;
```
</details>

---

### E7. Combine Two Tables
> **Company**: Facebook | **LC #175**

```sql
-- Show person name, city, state for each person (even if no address).
```

<details><summary>✅ Solution</summary>

```sql
SELECT p.firstName, p.lastName, a.city, a.state
FROM person p
LEFT JOIN address a ON p.personId = a.personId;
```
</details>

---

### E8. Big Countries
> **Company**: Google | **LC #595**

```sql
-- Find countries with area >= 3000000 OR population >= 25000000
```

<details><summary>✅ Solution</summary>

```sql
SELECT name, population, area
FROM world
WHERE area >= 3000000 OR population >= 25000000;
```
</details>

---

### E9. Classes More Than 5 Students
> **Company**: Amazon | **LC #596**

```sql
-- Find all classes that have at least 5 students.
```

<details><summary>✅ Solution</summary>

```sql
SELECT class
FROM courses
GROUP BY class
HAVING COUNT(DISTINCT student) >= 5;
```
</details>

---

### E10. Not Boring Movies
> **Company**: Flipkart | **LC #620**

```sql
-- Find movies with odd-numbered IDs and description != 'boring'. Order by rating DESC.
```

<details><summary>✅ Solution</summary>

```sql
SELECT * FROM cinema
WHERE id % 2 = 1 AND description != 'boring'
ORDER BY rating DESC;
```
</details>

---

### E11-E15: Quick Fire

<details><summary>E11: Nth Highest Salary (Generic) — LC #177</summary>

```sql
CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
BEGIN
    SET N = N - 1;
    RETURN (
        SELECT DISTINCT salary FROM employees 
        ORDER BY salary DESC 
        LIMIT 1 OFFSET N
    );
END;
```
</details>

<details><summary>E12: Swap Salary — LC #627 (swap m↔f in one UPDATE)</summary>

```sql
UPDATE salary SET sex = IF(sex = 'm', 'f', 'm');
-- OR: CASE WHEN sex = 'm' THEN 'f' ELSE 'm' END
```
</details>

<details><summary>E13: Find the Team Size — LC #1303</summary>

```sql
SELECT employee_id,
    COUNT(*) OVER (PARTITION BY team_id) AS team_size
FROM employee;
```
</details>

<details><summary>E14: Recyclable and Low Fat Products — LC #1757</summary>

```sql
SELECT product_id FROM products
WHERE low_fats = 'Y' AND recyclable = 'Y';
```
</details>

<details><summary>E15: Fix Names (Capitalize First Letter) — LC #1667</summary>

```sql
SELECT user_id, 
    CONCAT(UPPER(LEFT(name, 1)), LOWER(SUBSTRING(name, 2))) AS name
FROM users
ORDER BY user_id;
```
</details>

---

# 🟡 Medium — Interview Level (15 Problems)

---

### M1. Department Highest Salary 🔥
> **Company**: Amazon, Flipkart, Razorpay | **LC #184**

```sql
-- Find the employee with the highest salary in each department.
```

<details><summary>✅ Solution</summary>

```sql
-- Method 1: Window Function
WITH ranked AS (
    SELECT e.name AS Employee, d.name AS Department, e.salary AS Salary,
        RANK() OVER (PARTITION BY e.department_id ORDER BY e.salary DESC) AS rnk
    FROM employees e
    JOIN departments d ON e.department_id = d.id
)
SELECT Department, Employee, Salary FROM ranked WHERE rnk = 1;

-- Method 2: Subquery
SELECT d.name AS Department, e.name AS Employee, e.salary AS Salary
FROM employees e
JOIN departments d ON e.department_id = d.id
WHERE (e.department_id, e.salary) IN (
    SELECT department_id, MAX(salary) FROM employees GROUP BY department_id
);
```
</details>

---

### M2. Rank Scores 🔥
> **Company**: Google, Microsoft | **LC #178**

```sql
-- Rank scores. Consecutive ranks (no gaps). Same score = same rank.
```

<details><summary>✅ Solution</summary>

```sql
SELECT score,
    DENSE_RANK() OVER (ORDER BY score DESC) AS 'rank'
FROM scores;
```
</details>

---

### M3. Consecutive Numbers
> **Company**: Facebook, Uber | **LC #180**

```sql
-- Find all numbers that appear at least 3 times consecutively.
```

<details><summary>✅ Solution</summary>

```sql
-- Method 1: Self JOIN
SELECT DISTINCT l1.num AS ConsecutiveNums
FROM logs l1
JOIN logs l2 ON l1.id = l2.id - 1
JOIN logs l3 ON l1.id = l3.id - 2
WHERE l1.num = l2.num AND l2.num = l3.num;

-- Method 2: LAG/LEAD
SELECT DISTINCT num AS ConsecutiveNums
FROM (
    SELECT num,
        LAG(num) OVER (ORDER BY id) AS prev,
        LEAD(num) OVER (ORDER BY id) AS next
    FROM logs
) t
WHERE num = prev AND num = next;
```
</details>

---

### M4. Department Top 3 Salaries 🔥🔥
> **Company**: Amazon, Google, Flipkart | **LC #185**

```sql
-- Find employees who earn one of the top 3 unique salaries in their department.
```

<details><summary>✅ Solution</summary>

```sql
WITH ranked AS (
    SELECT e.name AS Employee, d.name AS Department, e.salary AS Salary,
        DENSE_RANK() OVER (PARTITION BY e.department_id ORDER BY e.salary DESC) AS rnk
    FROM employees e
    JOIN departments d ON e.department_id = d.id
)
SELECT Department, Employee, Salary
FROM ranked
WHERE rnk <= 3;
```
</details>

---

### M5. Product Sales Analysis — Revenue per Category
> **Company**: Razorpay, Swiggy, Zomato

```sql
-- Find total revenue per product category, ordered by revenue DESC.
```

<details><summary>✅ Solution</summary>

```sql
SELECT 
    p.category,
    SUM(p.price * oi.quantity) AS total_revenue
FROM products p
JOIN order_items oi ON p.id = oi.product_id
GROUP BY p.category
ORDER BY total_revenue DESC;
```
</details>

---

### M6. Active Users (Consecutive Login Days)
> **Company**: Facebook, Microsoft | **LC #1454 variant**

```sql
-- Find users who logged in for at least 3 consecutive days.
```

<details><summary>✅ Solution</summary>

```sql
-- Gaps & Islands technique
WITH numbered AS (
    SELECT user_id, login_date,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) AS rn
    FROM (SELECT DISTINCT user_id, login_date FROM logins) t
),
grouped AS (
    SELECT user_id, login_date,
        DATE_SUB(login_date, INTERVAL rn DAY) AS grp
    FROM numbered
)
SELECT DISTINCT user_id
FROM grouped
GROUP BY user_id, grp
HAVING COUNT(*) >= 3;
```

> [!info] 🧠 Gaps & Islands Technique
> Subtract row_number from date → consecutive dates get the SAME group value.
> `Jan 1 - 1 = Dec 31`, `Jan 2 - 2 = Dec 31`, `Jan 3 - 3 = Dec 31` → all same group!
</details>

---

### M7. Median Salary per Department
> **Company**: Google, Goldman Sachs

```sql
-- Find the median salary for each department.
```

<details><summary>✅ Solution</summary>

```sql
WITH ranked AS (
    SELECT department_id, salary,
        ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary) AS rn,
        COUNT(*) OVER (PARTITION BY department_id) AS cnt
    FROM employees
)
SELECT department_id, AVG(salary) AS median_salary
FROM ranked
WHERE rn IN (FLOOR((cnt + 1) / 2), CEIL((cnt + 1) / 2))
GROUP BY department_id;
```
</details>

---

### M8. Customers with Increasing Orders
> **Company**: Amazon

```sql
-- Find customers whose total order amount increased each year.
```

<details><summary>✅ Solution</summary>

```sql
WITH yearly AS (
    SELECT customer_id, YEAR(order_date) AS yr, SUM(amount) AS total
    FROM orders
    GROUP BY customer_id, YEAR(order_date)
),
with_prev AS (
    SELECT *, LAG(total) OVER (PARTITION BY customer_id ORDER BY yr) AS prev_total
    FROM yearly
)
SELECT customer_id
FROM with_prev
GROUP BY customer_id
HAVING SUM(CASE WHEN prev_total IS NOT NULL AND total <= prev_total THEN 1 ELSE 0 END) = 0
AND COUNT(*) > 1;
```
</details>

---

### M9. Pivot — Monthly Sales per Category
> **Company**: Flipkart, Razorpay

```sql
-- Show categories as rows, months as columns, total sales as values.
```

<details><summary>✅ Solution</summary>

```sql
SELECT 
    p.category,
    SUM(CASE WHEN MONTH(o.order_date) = 1 THEN p.price * oi.quantity ELSE 0 END) AS Jan,
    SUM(CASE WHEN MONTH(o.order_date) = 2 THEN p.price * oi.quantity ELSE 0 END) AS Feb,
    SUM(CASE WHEN MONTH(o.order_date) = 3 THEN p.price * oi.quantity ELSE 0 END) AS Mar
    -- ... extend for all months
FROM products p
JOIN order_items oi ON p.id = oi.product_id
JOIN orders o ON oi.order_id = o.id
GROUP BY p.category;
```
</details>

---

### M10-M15: Quick Fire

<details><summary>M10: Second Highest in Each Department</summary>

```sql
WITH ranked AS (
    SELECT *, DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT * FROM ranked WHERE rnk = 2;
```
</details>

<details><summary>M11: Employees Hired in Last 6 Months per Department</summary>

```sql
SELECT department_id, COUNT(*) AS recent_hires
FROM employees
WHERE hire_date >= DATE_SUB(CURDATE(), INTERVAL 6 MONTH)
GROUP BY department_id
ORDER BY recent_hires DESC;
```
</details>

<details><summary>M12: Running Percentage of Total Orders</summary>

```sql
SELECT order_date, amount,
    ROUND(SUM(amount) OVER (ORDER BY order_date) / SUM(amount) OVER () * 100, 2) AS running_pct
FROM orders;
```
</details>

<details><summary>M13: Find Gaps in Sequential IDs</summary>

```sql
SELECT id + 1 AS gap_start
FROM employees e
WHERE NOT EXISTS (SELECT 1 FROM employees WHERE id = e.id + 1)
AND id < (SELECT MAX(id) FROM employees);
```
</details>

<details><summary>M14: Customers in Top 10% by Spending</summary>

```sql
WITH spending AS (
    SELECT customer_id, SUM(amount) AS total,
        NTILE(10) OVER (ORDER BY SUM(amount) DESC) AS decile
    FROM orders GROUP BY customer_id
)
SELECT * FROM spending WHERE decile = 1;
```
</details>

<details><summary>M15: Year-over-Year Growth</summary>

```sql
WITH yearly AS (
    SELECT YEAR(order_date) AS yr, SUM(amount) AS revenue
    FROM orders GROUP BY YEAR(order_date)
)
SELECT yr, revenue,
    LAG(revenue) OVER (ORDER BY yr) AS prev_year,
    ROUND((revenue - LAG(revenue) OVER (ORDER BY yr)) / LAG(revenue) OVER (ORDER BY yr) * 100, 2) AS yoy_growth
FROM yearly;
```
</details>

---

# 🔴 Hard — Stand Out (5 Problems)

---

### H1. Trips and Users (Cancellation Rate) 🔥
> **Company**: Uber, Ola | **LC #262**

```sql
-- Find cancellation rate of non-banned users per day (Oct 1-3).
```

<details><summary>✅ Solution</summary>

```sql
SELECT 
    t.request_at AS Day,
    ROUND(
        SUM(CASE WHEN t.status LIKE 'cancelled%' THEN 1 ELSE 0 END) 
        / COUNT(*), 
        2
    ) AS 'Cancellation Rate'
FROM trips t
JOIN users u1 ON t.client_id = u1.users_id AND u1.banned = 'No'
JOIN users u2 ON t.driver_id = u2.users_id AND u2.banned = 'No'
WHERE t.request_at BETWEEN '2013-10-01' AND '2013-10-03'
GROUP BY t.request_at;
```
</details>

---

### H2. Human Traffic of Stadium 🔥
> **Company**: Google | **LC #601**

```sql
-- Find rows where 3+ consecutive rows all had >= 100 visitors.
```

<details><summary>✅ Solution</summary>

```sql
WITH consecutive AS (
    SELECT *,
        id - ROW_NUMBER() OVER (ORDER BY id) AS grp
    FROM stadium
    WHERE people >= 100
)
SELECT id, visit_date, people
FROM consecutive
WHERE grp IN (SELECT grp FROM consecutive GROUP BY grp HAVING COUNT(*) >= 3)
ORDER BY visit_date;
```
</details>

---

### H3. Recursive: Employee Hierarchy with Total Reports
> **Company**: Amazon, Google

<details><summary>✅ Solution</summary>

```sql
WITH RECURSIVE hierarchy AS (
    SELECT id, name, manager_id, 0 AS level
    FROM employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.id, e.name, e.manager_id, h.level + 1
    FROM employees e JOIN hierarchy h ON e.manager_id = h.id
)
SELECT h.name, h.level,
    (SELECT COUNT(*) FROM hierarchy h2 WHERE h2.level > h.level 
     AND h2.id IN (
         WITH RECURSIVE sub AS (
             SELECT id FROM employees WHERE manager_id = h.id
             UNION ALL
             SELECT e.id FROM employees e JOIN sub s ON e.manager_id = s.id
         ) SELECT id FROM sub
     )) AS total_reports
FROM hierarchy h;
```
</details>

---

### H4. Cumulative Distribution — Salary Percentile
> **Company**: Goldman Sachs

<details><summary>✅ Solution</summary>

```sql
SELECT 
    name, salary,
    ROUND(
        PERCENT_RANK() OVER (ORDER BY salary) * 100, 
        2
    ) AS percentile
FROM employees;
```
</details>

---

### H5. Island Detection — Find Consecutive Date Ranges
> **Company**: Facebook

<details><summary>✅ Solution</summary>

```sql
WITH numbered AS (
    SELECT *, 
        DATE_SUB(login_date, INTERVAL ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) DAY) AS island
    FROM (SELECT DISTINCT user_id, login_date FROM logins) t
)
SELECT user_id, 
    MIN(login_date) AS streak_start,
    MAX(login_date) AS streak_end,
    DATEDIFF(MAX(login_date), MIN(login_date)) + 1 AS streak_length
FROM numbered
GROUP BY user_id, island
HAVING streak_length >= 3
ORDER BY user_id, streak_start;
```
</details>

---

# 🧐 "Explain This Query" Section

> [!danger] Interview Power Move
> Interviewers often show you a query and ask you to explain what it does. Practice these.

### Query 1: What does this do?
```sql
SELECT a.name
FROM employee a, employee b
WHERE a.manager_id = b.id AND a.salary > b.salary;
```

<details><summary>✅ Answer</summary>
Finds employees who earn more than their manager. Uses implicit JOIN (old-style comma syntax). `a` is the employee, `b` is the manager.
</details>

### Query 2: What does this do?
```sql
SELECT department_id, salary
FROM (
    SELECT department_id, salary, 
           ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rn
    FROM employees
) t
WHERE rn = 1;
```

<details><summary>✅ Answer</summary>
Finds the highest salary in each department. Uses window function ROW_NUMBER to rank salaries within each department, then picks rank 1. Note: If there's a tie, only ONE row is returned per department (because ROW_NUMBER doesn't handle ties — use RANK for ties).
</details>

### Query 3: What does this do?
```sql
SELECT id FROM 
(SELECT id, 
    LAG(num) OVER (ORDER BY id) AS prev,
    num AS curr,
    LEAD(num) OVER (ORDER BY id) AS next
FROM logs) t
WHERE prev = curr AND curr = next;
```

<details><summary>✅ Answer</summary>
Finds IDs where the same number appears 3 consecutive times. LAG gets previous row's num, LEAD gets next row's num. If all three match → 3 consecutive same numbers.
</details>

### Query 4: What does this do?
```sql
DELETE p1 FROM person p1, person p2
WHERE p1.email = p2.email AND p1.id > p2.id;
```

<details><summary>✅ Answer</summary>
Deletes duplicate emails, keeping only the row with the smallest id. Joins person to itself on email, deletes the one with the higher id.
</details>

---

# 📊 LeetCode SQL Must-Do List

> [!tip] Solve in This Order
> Start Easy, build to Medium. Do 2-3 per day on LeetCode.

### 🟢 Easy (Do ALL)
| # | Problem | Key Concept |
|---|---------|-------------|
| 175 | Combine Two Tables | LEFT JOIN |
| 176 | Second Highest Salary | LIMIT OFFSET / Subquery |
| 181 | Employees Earning More Than Managers | Self JOIN |
| 182 | Duplicate Emails | GROUP BY + HAVING |
| 183 | Customers Who Never Order | LEFT JOIN + IS NULL |
| 196 | Delete Duplicate Emails | Self JOIN + DELETE |
| 197 | Rising Temperature | Date JOIN |
| 595 | Big Countries | Basic WHERE |
| 596 | Classes More Than 5 Students | GROUP BY + HAVING |
| 620 | Not Boring Movies | WHERE + ORDER BY |
| 627 | Swap Salary | UPDATE + CASE |
| 1757 | Recyclable and Low Fat Products | Basic filtering |

### 🟡 Medium (Do ALL)
| # | Problem | Key Concept |
|---|---------|-------------|
| 177 | Nth Highest Salary | Function + LIMIT OFFSET |
| 178 | Rank Scores | DENSE_RANK |
| 180 | Consecutive Numbers | Self JOIN / LAG-LEAD |
| 184 | Department Highest Salary | Window Function / Subquery |
| 185 | Department Top 3 Salaries | DENSE_RANK + PARTITION |
| 550 | Game Play Analysis IV | Consecutive days |
| 570 | Find Managers with 5+ Reports | GROUP BY + HAVING + JOIN |
| 585 | Investments in 2016 | Window function + subquery |
| 602 | Friend Requests II | UNION ALL + GROUP BY |
| 1164 | Product Price at Given Date | Subquery + COALESCE |
| 1174 | Immediate Food Delivery II | Conditional aggregation |
| 1193 | Monthly Transactions I | DATE_FORMAT + CASE |
| 1321 | Restaurant Growth | Moving average window |
| 1341 | Movie Rating | UNION ALL + ranking |
| 1393 | Capital Gain/Loss | Conditional SUM |

### 🔴 Hard (Do Top 5)
| # | Problem | Key Concept |
|---|---------|-------------|
| 185 | Dept Top 3 Salaries | DENSE_RANK |
| 262 | Trips and Users | Cancellation rate + multi-JOIN |
| 601 | Human Traffic | Consecutive rows with condition |
| 1369 | Get Latest Order | Window + ranking |
| 1454 | Active Users | Gaps & Islands |

---

## ✅ Progress Tracker

| Category | Total | Solved |
|----------|-------|--------|
| 🟢 Easy | 12 | ___/12 |
| 🟡 Medium | 15 | ___/15 |
| 🔴 Hard | 5 | ___/5 |
| **Total** | **32** | ___/32 |

> [!success] 🏁 When you hit 25+, you're interview-ready for SQL.

---

#sql #pyq #leetcode #interview #placement
