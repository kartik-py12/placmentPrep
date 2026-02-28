# ⚡ SQL Queries Masterclass — Learn by Doing

> [!quote] 🎯 Goal
> Every concept is taught through a **problem**. By the end, JOINs, subqueries, and window functions will feel like second nature.

---

## 📊 Sample Database

We'll use these tables throughout. **Visualize them before every problem.**

```mermaid
erDiagram
    employees {
        int id PK
        varchar name
        decimal salary
        int department_id FK
        int manager_id FK
        date hire_date
    }
    departments {
        int id PK
        varchar name
        varchar location
    }
    orders {
        int id PK
        int customer_id FK
        decimal amount
        date order_date
        varchar status
    }
    customers {
        int id PK
        varchar name
        varchar city
        date joined_date
    }
    
    departments ||--o{ employees : "has"
    employees ||--o{ employees : "manages"
    customers ||--o{ orders : "places"
```

---

# 🔗 PART 1: JOINs — The Heart of SQL

> [!danger] 🔴 Most Interview-Critical Topic
> If you can only master ONE thing, master JOINs. They appear in 80%+ of SQL questions.

## Visual Guide to JOINs

```mermaid
flowchart LR
    subgraph INNER["⚡ INNER JOIN<br/>Only matching rows"]
        I1["🟢 🟢 🟢"]
    end
    
    subgraph LEFT["⬅️ LEFT JOIN<br/>All left + matching right"]
        L1["🟢 🟢 🟡"]
    end
    
    subgraph RIGHT["➡️ RIGHT JOIN<br/>All right + matching left"]
        R1["🟡 🟢 🟢"]
    end
    
    subgraph FULL["↔️ FULL JOIN<br/>All from both"]
        F1["🟡 🟢 🟡"]
    end

    style INNER fill:#22c55e,color:#000
    style LEFT fill:#3b82f6,color:#fff
    style RIGHT fill:#8b5cf6,color:#fff
    style FULL fill:#f59e0b,color:#000
```

**Legend:** 🟢 = matched rows, 🟡 = unmatched rows (filled with NULL)

### 📊 See JOINs With Actual Data

**📋 The Tables:**

<table>
<tr><th colspan="3">employees</th><th></th><th colspan="2">departments</th></tr>
<tr><th>id</th><th>name</th><th>dept_id</th><th></th><th>id</th><th>name</th></tr>
<tr><td>1</td><td>Amit</td><td>101</td><td></td><td>101</td><td>Engineering</td></tr>
<tr><td>2</td><td>Priya</td><td>102</td><td></td><td>102</td><td>Design</td></tr>
<tr><td>3</td><td>Rahul</td><td>101</td><td></td><td>103</td><td>Marketing</td></tr>
<tr><td>4</td><td>Neha</td><td>NULL</td><td></td><td></td><td></td></tr>
</table>

> [!success]+ ⚡ INNER JOIN — Only rows that match in BOTH
> <table>
> <tr><th>employee</th><th>dept_id</th><th>→</th><th>department</th><th>status</th></tr>
> <tr style="background:#22c55e20"><td>Amit</td><td>101</td><td>→</td><td>Engineering</td><td>✅ Match!</td></tr>
> <tr style="background:#22c55e20"><td>Priya</td><td>102</td><td>→</td><td>Design</td><td>✅ Match!</td></tr>
> <tr style="background:#22c55e20"><td>Rahul</td><td>101</td><td>→</td><td>Engineering</td><td>✅ Match!</td></tr>
> <tr style="background:#ef444430"><td><s>Neha</s></td><td>NULL</td><td>✘</td><td></td><td>❌ No match</td></tr>
> <tr style="background:#ef444430"><td></td><td></td><td>✘</td><td><s>Marketing</s></td><td>❌ No employee</td></tr>
> </table>
> 
> **Result: 3 rows** — Neha gone (no dept), Marketing gone (no employees)

> [!info]+ ⬅️ LEFT JOIN — ALL from left + matching from right
> <table>
> <tr><th>employee</th><th>dept_id</th><th>→</th><th>department</th><th>status</th></tr>
> <tr style="background:#22c55e20"><td>Amit</td><td>101</td><td>→</td><td>Engineering</td><td>✅ Match</td></tr>
> <tr style="background:#22c55e20"><td>Priya</td><td>102</td><td>→</td><td>Design</td><td>✅ Match</td></tr>
> <tr style="background:#22c55e20"><td>Rahul</td><td>101</td><td>→</td><td>Engineering</td><td>✅ Match</td></tr>
> <tr style="background:#f59e0b30"><td>Neha</td><td>NULL</td><td>→</td><td><b>NULL</b></td><td>🟡 Kept with NULLs!</td></tr>
> <tr style="background:#ef444430"><td></td><td></td><td>✘</td><td><s>Marketing</s></td><td>❌ Still dropped</td></tr>
> </table>
> 
> **Result: 4 rows** — Everyone from LEFT table stays, even Neha

> [!warning]+ ➡️ RIGHT JOIN — ALL from right + matching from left
> <table>
> <tr><th>employee</th><th>dept_id</th><th>→</th><th>department</th><th>status</th></tr>
> <tr style="background:#22c55e20"><td>Amit</td><td>101</td><td>→</td><td>Engineering</td><td>✅ Match</td></tr>
> <tr style="background:#22c55e20"><td>Priya</td><td>102</td><td>→</td><td>Design</td><td>✅ Match</td></tr>
> <tr style="background:#22c55e20"><td>Rahul</td><td>101</td><td>→</td><td>Engineering</td><td>✅ Match</td></tr>
> <tr style="background:#ef444430"><td><s>Neha</s></td><td></td><td>✘</td><td></td><td>❌ Dropped</td></tr>
> <tr style="background:#f59e0b30"><td><b>NULL</b></td><td></td><td>→</td><td>Marketing</td><td>🟡 Kept with NULLs!</td></tr>
> </table>
> 
> **Result: 4 rows** — Everyone from RIGHT table stays, Marketing included

---

### Problem 1: Employee + Department Name

> 📋 Show each employee's name, salary, and their department name.

```sql
-- INNER JOIN: Only employees who HAVE a department
SELECT 
    e.name AS employee,
    e.salary,
    d.name AS department
FROM employees e
INNER JOIN departments d ON e.department_id = d.id;
```

> [!tip] 💡 When to use which JOIN?
> - **INNER JOIN**: "Show only rows that match in BOTH tables"
> - **LEFT JOIN**: "Show ALL from left table, even if no match in right"
> - **RIGHT JOIN**: "Show ALL from right table" (rarely used — just swap table order and use LEFT)
> - **FULL JOIN**: "Show everything from both" (MySQL doesn't support directly — use UNION)

---

### Problem 2: Employees WITHOUT a Department

> 📋 Find employees who aren't assigned to any department.

```sql
SELECT e.name, e.department_id
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
WHERE d.id IS NULL;
```

> [!info] 🧠 Pattern: LEFT JOIN + WHERE IS NULL
> This "anti-join" pattern finds rows in the left table with NO match in the right table. 
> **Extremely common in interviews!**

> [!example] 📊 Visualize the Anti-Join
> <table>
> <tr><th>employee</th><th>dept_id</th><th>→</th><th>dept match?</th><th>d.id</th></tr>
> <tr style="background:#22c55e20"><td>Amit</td><td>101</td><td>→</td><td>Engineering</td><td>101 (NOT null)</td></tr>
> <tr style="background:#22c55e20"><td>Priya</td><td>102</td><td>→</td><td>Design</td><td>102 (NOT null)</td></tr>
> <tr style="background:#22c55e20"><td>Rahul</td><td>101</td><td>→</td><td>Engineering</td><td>101 (NOT null)</td></tr>
> <tr style="background:#f59e0b30"><td><b>Neha</b></td><td>NULL</td><td>✘</td><td>(no match)</td><td><b>NULL ✅ CAUGHT!</b></td></tr>
> </table>
> 
> LEFT JOIN keeps Neha (with NULLs on right side)
> `WHERE d.id IS NULL` → catches exactly the "no match" rows

---

### Problem 3: Departments with NO Employees

> 📋 Find departments that have zero employees.

```sql
SELECT d.name AS department
FROM departments d
LEFT JOIN employees e ON d.id = e.department_id
WHERE e.id IS NULL;
```

---

### Problem 4: Self JOIN — Employee and Their Manager

> 📋 Show each employee alongside their manager's name.

```sql
SELECT 
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
-- LEFT JOIN because CEO has no manager (manager_id = NULL)
```

> [!info] 🧠 Self JOIN Pattern
> When a table references itself (like employee → manager), join the table to itself with different aliases.

> [!example] 📊 Visualize Self-JOIN
> Same `employees` table used **TWICE** with different aliases:
> <table>
> <tr><th colspan="2">AS 'e' (employee)</th><th></th><th colspan="2">AS 'm' (manager)</th><th></th></tr>
> <tr><th>name</th><th>mgr_id</th><th>→</th><th>id</th><th>name</th><th>meaning</th></tr>
> <tr style="background:#3b82f620"><td>Amit</td><td>5</td><td>→</td><td>5</td><td>Karan</td><td>Amit's boss is Karan</td></tr>
> <tr style="background:#8b5cf620"><td>Priya</td><td>5</td><td>→</td><td>5</td><td>Karan</td><td>Priya's boss is Karan</td></tr>
> <tr style="background:#22c55e20"><td>Rahul</td><td>1</td><td>→</td><td>1</td><td>Amit</td><td>Rahul's boss is Amit</td></tr>
> <tr style="background:#f59e0b30"><td>Karan</td><td>NULL</td><td>✘</td><td></td><td>NULL</td><td>CEO — no boss</td></tr>
> </table>
> 
> The `ON` clause: `e.manager_id = m.id` links each row to its manager row in the **same table**.

---

### Problem 5: Multi-Table JOIN

> 📋 Show customer name, order amount, and order date for all orders.

```sql
SELECT 
    c.name AS customer,
    o.amount,
    o.order_date
FROM orders o
INNER JOIN customers c ON o.customer_id = c.id
ORDER BY o.order_date DESC;
```

---

### Problem 6: CROSS JOIN

> 📋 Generate all possible employee-department combinations.

```sql
-- Every employee paired with every department
SELECT e.name, d.name
FROM employees e
CROSS JOIN departments d;
-- If 10 employees × 5 departments = 50 rows
```

**Use case**: Generate test data, calendar grids, size × color combos.

---

### ⌨️ JOIN Drill

Type from memory:
1. All employees with their department names (include employees without departments)
2. Departments that have no employees
3. Each employee with their manager's name
4. Customers who have never placed an order

<details><summary>✅ Answers</summary>

```sql
-- 1
SELECT e.name, d.name AS dept
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id;

-- 2
SELECT d.name FROM departments d
LEFT JOIN employees e ON d.id = e.department_id
WHERE e.id IS NULL;

-- 3
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;

-- 4
SELECT c.name FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
WHERE o.id IS NULL;
```
</details>

---

# 🔄 PART 2: Subqueries

```mermaid
flowchart TD
    SQ["Subqueries"]:::blue
    SQ --> W["In WHERE<br/>most common"]:::green
    SQ --> F["In FROM<br/>derived table"]:::amber
    SQ --> S["In SELECT<br/>scalar"]:::red
    SQ --> C["Correlated<br/>references outer"]:::purple

    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
    classDef purple fill:#8b5cf6,color:#fff
```

---

### Problem 7: Subquery in WHERE

> 📋 Find employees who earn more than the average salary.

```sql
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

---

### Problem 8: Subquery with IN

> 📋 Find employees in departments located in 'Mumbai'.

```sql
SELECT name 
FROM employees
WHERE department_id IN (
    SELECT id FROM departments WHERE location = 'Mumbai'
);
```

---

### Problem 9: Correlated Subquery

> 📋 Find employees who earn more than the average salary of THEIR OWN department.

```sql
SELECT e.name, e.salary, e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary) 
    FROM employees e2 
    WHERE e2.department_id = e.department_id  -- references outer query!
);
```

> [!warning] ⚡ Correlated vs Non-Correlated
> - **Non-correlated**: Inner query runs ONCE, independently
> - **Correlated**: Inner query runs ONCE PER ROW of outer query (slower!)
> - If inner query references outer query's columns → it's correlated

> [!example] 📊 Visualize Correlated Subquery (runs per row)
> The outer query scans employees **one by one**, and the inner query re-runs each time:
> <table>
> <tr><th>name</th><th>dept</th><th>salary</th><th>inner → AVG(their dept)</th><th>compare</th></tr>
> <tr style="background:#ef444430"><td>Amit</td><td>Eng</td><td>80K</td><td>AVG(Eng) = (80+70+90)K÷3 = 80K</td><td>80K > 80K? ❌</td></tr>
> <tr style="background:#ef444430"><td>Rahul</td><td>Eng</td><td>70K</td><td>AVG(Eng) = 80K</td><td>70K > 80K? ❌</td></tr>
> <tr style="background:#22c55e20"><td><b>Karan</b></td><td>Eng</td><td><b>90K</b></td><td>AVG(Eng) = 80K</td><td>90K > 80K? ✅</td></tr>
> <tr style="background:#ef444430"><td>Priya</td><td>Des</td><td>60K</td><td>AVG(Des) = (60+65)K÷2 = 62.5K</td><td>60K > 62.5K? ❌</td></tr>
> <tr style="background:#22c55e20"><td><b>Neha</b></td><td>Des</td><td><b>65K</b></td><td>AVG(Des) = 62.5K</td><td>65K > 62.5K? ✅</td></tr>
> </table>
>
> **Result:** Karan (90K), Neha (65K) — they beat their own department's average
> ⚠️ The inner query **re-runs for EACH row**, using that row's department!

---

### Problem 10: Subquery in FROM (Derived Table)

> 📋 Find the department with the highest average salary.

```sql
SELECT department_id, avg_sal
FROM (
    SELECT department_id, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY department_id
) AS dept_avg
ORDER BY avg_sal DESC
LIMIT 1;
```

---

### Problem 11: EXISTS vs IN

> 📋 Find customers who have placed at least one order.

```sql
-- Using IN
SELECT name FROM customers
WHERE id IN (SELECT customer_id FROM orders);

-- Using EXISTS (generally faster for large datasets)
SELECT c.name FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.id
);
```

> [!tip] 💡 IN vs EXISTS
> - **IN**: Better when subquery result is small
> - **EXISTS**: Better when outer table is small but subquery table is large
> - **EXISTS** stops at first match (short-circuits). **IN** fetches all results first.

---

# 📊 PART 3: Window Functions (The Interview Differentiator)

> [!danger] 🏆 The Secret Weapon
> 70% of candidates can write JOINs. Only ~20% can confidently use window functions.
> Master this section and you'll **stand out**.

## What Are Window Functions?

Regular aggregates collapse rows → one result. Window functions **keep all rows** but add a computed column.

```mermaid
flowchart LR
    subgraph "GROUP BY (collapses rows)"
        direction TB
        G1["Engineering → 75000"]
        G2["Design → 65000"]
    end
    
    subgraph "Window Function (keeps rows)"
        direction TB
        W1["Alice | Eng | 80K | avg=75K"]
        W2["Bob | Eng | 70K | avg=75K"]
        W3["Carol | Des | 65K | avg=65K"]
    end

    style G1 fill:#ef4444,color:#fff
    style G2 fill:#ef4444,color:#fff
    style W1 fill:#22c55e,color:#000
    style W2 fill:#22c55e,color:#000
    style W3 fill:#22c55e,color:#000
```

> [!example] 📊 GROUP BY vs Window Function — Side by Side
> **Starting table:**
> 
> | name | dept | salary |
> |------|------|--------|
> | Alice | Eng | 80,000 |
> | Bob | Eng | 70,000 |
> | Carol | Des | 65,000 |
> | Dave | Des | 60,000 |
>
> ---
>
> **`GROUP BY dept, AVG(salary)`** — collapses:
> <table>
> <tr><th>dept</th><th>avg_salary</th></tr>
> <tr><td>Eng</td><td>75,000</td></tr>
> <tr><td>Des</td><td>62,500</td></tr>
> </table>
> ↑ **2 rows** — individual names lost!
>
> ---
>
> **`AVG(salary) OVER (PARTITION BY dept)`** — keeps all rows:
> <table>
> <tr><th>name</th><th>dept</th><th>salary</th><th style="background:#22c55e30">avg (window)</th></tr>
> <tr><td>Alice</td><td>Eng</td><td>80K</td><td style="background:#22c55e30">75K</td></tr>
> <tr><td>Bob</td><td>Eng</td><td>70K</td><td style="background:#22c55e30">75K</td></tr>
> <tr><td>Carol</td><td>Des</td><td>65K</td><td style="background:#22c55e30">62.5K</td></tr>
> <tr><td>Dave</td><td>Des</td><td>60K</td><td style="background:#22c55e30">62.5K</td></tr>
> </table>
> ↑ **4 rows** — all kept! Average added as extra column

### Syntax

```sql
window_function() OVER (
    PARTITION BY column    -- like GROUP BY but no collapsing
    ORDER BY column        -- ordering within each partition
    ROWS/RANGE frame       -- optional: which rows to consider
)
```

---

### Problem 12: ROW_NUMBER

> 📋 Assign a row number to each employee ordered by salary (highest first), within each department.

```sql
SELECT 
    name,
    department_id,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department_id 
        ORDER BY salary DESC
    ) AS row_num
FROM employees;
```

**Result:**
| name | department_id | salary | row_num |
|------|--------------|--------|---------|
| Alice | 1 | 90000 | 1 |
| Bob | 1 | 75000 | 2 |
| Carol | 2 | 85000 | 1 |
| Dave | 2 | 70000 | 2 |

---

### Problem 13: ROW_NUMBER vs RANK vs DENSE_RANK

> 📋 Show the difference when there are ties.

```sql
SELECT 
    name,
    salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
    RANK()       OVER (ORDER BY salary DESC) AS rnk,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rnk
FROM employees;
```

| name | salary | row_num | rank | dense_rank |
|------|--------|---------|------|------------|
| Alice | 90000 | 1 | 1 | 1 |
| Bob | 90000 | 2 | 1 | 1 |
| Carol | 80000 | 3 | **3** | **2** |
| Dave | 70000 | 4 | 4 | 3 |

> [!info] 🧠 The Difference
> - **ROW_NUMBER**: Always unique (1, 2, 3, 4). Breaks ties arbitrarily.
> - **RANK**: Same rank for ties, **skips** next (1, 1, 3, 4)
> - **DENSE_RANK**: Same rank for ties, **no skip** (1, 1, 2, 3)

---

### Problem 14: Top N per Group 🔥

> 📋 Find the top 2 highest-paid employees in each department.

```sql
WITH ranked AS (
    SELECT 
        name, 
        department_id, 
        salary,
        DENSE_RANK() OVER (
            PARTITION BY department_id 
            ORDER BY salary DESC
        ) AS rnk
    FROM employees
)
SELECT * FROM ranked WHERE rnk <= 2;
```

> [!danger] 🔴 This is the #1 Most Asked Window Function Question
> "Top N per group" — appears at Amazon, Google, Flipkart, Razorpay. Know this cold.

> [!example]+ 📊 Visualize: Top 2 Per Department
> **Step 1:** `PARTITION BY department` → separate "windows":
>
> > [!info] 🗂️ Engineering Window
> > | name | salary | → rank |
> > |------|--------|--------|
> > | Alice | 90K | **1** |
> > | Bob | 75K | **2** |
> > | Eve | 60K | ~~3~~ |
>
> > [!tip] 🗂️ Design Window
> > | name | salary | → rank |
> > |------|--------|--------|
> > | Carol | 85K | **1** |
> > | Dave | 70K | **2** |
> > | Frank | 55K | ~~3~~ |
>
> **Step 2:** `WHERE rnk <= 2` → keep only ranks 1-2:
> - ✅ Alice(1), Bob(2) · ✅ Carol(1), Dave(2)
> - ❌ Eve(3) dropped · ❌ Frank(3) dropped
>
> `PARTITION BY` = "reset the ranking for each group" — like GROUP BY but **without collapsing**!

---

### Problem 15: Running Total

> 📋 Show cumulative order amount over time for each customer.

```sql
SELECT 
    customer_id,
    order_date,
    amount,
    SUM(amount) OVER (
        PARTITION BY customer_id 
        ORDER BY order_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM orders;
```

---

### Problem 16: LAG and LEAD

> 📋 Show each order alongside the previous and next order amounts.

```sql
SELECT 
    customer_id,
    order_date,
    amount,
    LAG(amount, 1, 0)  OVER (PARTITION BY customer_id ORDER BY order_date) AS prev_amount,
    LEAD(amount, 1, 0) OVER (PARTITION BY customer_id ORDER BY order_date) AS next_amount
FROM orders;
```

> [!info] 🧠 LAG/LEAD Syntax
> `LAG(column, offset, default)` — looks **backward** N rows
> `LEAD(column, offset, default)` — looks **forward** N rows
> Default value is returned when there's no previous/next row.

> [!example] 📊 Visualize LAG and LEAD
> Ordered rows for `customer_id = 1`:
> <table>
> <tr><th>row</th><th>date</th><th>amount</th><th style="background:#3b82f620">← LAG (prev)</th><th style="background:#8b5cf620">LEAD (next) →</th></tr>
> <tr><td>1</td><td>Jan-01</td><td>₹500</td><td style="background:#f59e0b20">0 (no previous)</td><td style="background:#8b5cf620">₹800</td></tr>
> <tr><td>2</td><td>Feb-15</td><td>₹800</td><td style="background:#3b82f620">₹500</td><td style="background:#8b5cf620">₹1200</td></tr>
> <tr><td>3</td><td>Mar-20</td><td>₹1200</td><td style="background:#3b82f620">₹800</td><td style="background:#8b5cf620">₹300</td></tr>
> <tr><td>4</td><td>Apr-05</td><td>₹300</td><td style="background:#3b82f620">₹1200</td><td style="background:#f59e0b20">0 (no next)</td></tr>
> </table>
>
> `LAG(amount, 1, 0)` = "amount from 1 row **BEFORE**, else 0"
> `LEAD(amount, 1, 0)` = "amount from 1 row **AFTER**, else 0"

---

### Problem 17: Month-over-Month Growth

> 📋 Calculate the percentage change in total revenue month over month.

```sql
WITH monthly AS (
    SELECT 
        DATE_FORMAT(order_date, '%Y-%m') AS month,
        SUM(amount) AS revenue
    FROM orders
    GROUP BY DATE_FORMAT(order_date, '%Y-%m')
)
SELECT 
    month,
    revenue,
    LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
    ROUND(
        (revenue - LAG(revenue) OVER (ORDER BY month)) 
        / LAG(revenue) OVER (ORDER BY month) * 100, 
        2
    ) AS growth_pct
FROM monthly;
```

---

### Problem 18: NTILE (Bucketing)

> 📋 Divide employees into 4 salary quartiles.

```sql
SELECT 
    name,
    salary,
    NTILE(4) OVER (ORDER BY salary) AS quartile
FROM employees;
-- Quartile 1 = lowest 25%, Quartile 4 = highest 25%
```

---

### Problem 19: Running Average (Moving Window)

> 📋 Show 3-day moving average of order amounts.

```sql
SELECT 
    order_date,
    amount,
    AVG(amount) OVER (
        ORDER BY order_date 
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_avg_3
FROM orders;
```

---

# 🔄 PART 4: CTEs (Common Table Expressions)

```sql
-- CTE syntax
WITH cte_name AS (
    SELECT ... 
)
SELECT * FROM cte_name;
```

### Problem 20: Remove Duplicates (Keep Latest)

> 📋 Delete duplicate emails, keeping only the row with the smallest id.

```sql
-- Find duplicates first
WITH ranked AS (
    SELECT 
        id, 
        email,
        ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM users
)
DELETE FROM users WHERE id IN (
    SELECT id FROM ranked WHERE rn > 1
);
```

---

### Problem 21: Recursive CTE — Org Hierarchy

> 📋 Show the full management chain from CEO to every employee.

```sql
WITH RECURSIVE org_tree AS (
    -- Base case: CEO (no manager)
    SELECT id, name, manager_id, 1 AS level, 
           CAST(name AS CHAR(500)) AS chain
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive case: find reports
    SELECT e.id, e.name, e.manager_id, ot.level + 1,
           CONCAT(ot.chain, ' → ', e.name)
    FROM employees e
    INNER JOIN org_tree ot ON e.manager_id = ot.id
)
SELECT * FROM org_tree ORDER BY level, name;
```

---

# 🧩 PART 5: Set Operations

```mermaid
flowchart LR
    U["UNION<br/>Combine + deduplicate"]:::blue
    UA["UNION ALL<br/>Combine + keep dupes"]:::green
    I["INTERSECT<br/>Only common rows"]:::amber
    E["EXCEPT<br/>Left minus right"]:::red

    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
```

```sql
-- Customers from Mumbai OR who placed orders > 10000
SELECT name FROM customers WHERE city = 'Mumbai'
UNION
SELECT c.name FROM customers c JOIN orders o ON c.id = o.customer_id WHERE o.amount > 10000;

-- EXCEPT: Customers who never ordered (MySQL: use NOT IN or LEFT JOIN)
-- MySQL doesn't support EXCEPT directly
SELECT name FROM customers
WHERE id NOT IN (SELECT DISTINCT customer_id FROM orders);
```

---

# 🏗️ PART 6: Indexing Essentials

### What is an Index?

> [!info] 🗣️ Interview Answer
> "An index is a data structure — usually a B+ Tree — that speeds up data retrieval. Like a book's index: instead of scanning every page, you look up the topic and jump to the right page. The trade-off is slower writes and extra storage."

```mermaid
flowchart TD
    subgraph "Without Index 🐢"
        A1["Scan all 1M rows<br/>O(n) — SLOW"]
    end
    
    subgraph "With B+ Tree Index ⚡"
        B1["Root"] --> B2["Branch"]
        B2 --> B3["Leaf → Data<br/>O(log n) — FAST"]
    end

    style A1 fill:#ef4444,color:#fff
    style B3 fill:#22c55e,color:#000
```

### When to Create Indexes

| ✅ DO Index | ❌ DON'T Index |
|------------|---------------|
| Columns in WHERE | Small tables (< 1000 rows) |
| Columns in JOIN ON | Low cardinality (gender, boolean) |
| Columns in ORDER BY / GROUP BY | Frequently updated columns |
| High cardinality (unique-ish values) | Wide columns (TEXT, BLOB) |

```sql
-- Create index
CREATE INDEX idx_emp_dept ON employees(department_id);
CREATE INDEX idx_emp_salary ON employees(salary);

-- Composite index (order matters!)
CREATE INDEX idx_emp_dept_salary ON employees(department_id, salary);
-- ☝️ This helps: WHERE department_id = 1 AND salary > 50000
-- ☝️ Also helps: WHERE department_id = 1 (leftmost prefix)
-- ❌ Does NOT help: WHERE salary > 50000 (skips first column)

-- Show indexes
SHOW INDEX FROM employees;

-- See if query uses index
EXPLAIN SELECT * FROM employees WHERE department_id = 1;
```

> [!warning] ⚡ Composite Index Rule: Leftmost Prefix
> Index on `(A, B, C)` helps queries filtering on:
> - A ✅
> - A, B ✅
> - A, B, C ✅
> - B alone ❌
> - C alone ❌
> - B, C alone ❌

---

## 🗣️ Concepts Quick-Fire (Speak These)

| Topic | One-liner |
|-------|-----------|
| Clustered Index | Determines physical row order on disk. 1 per table. Usually the primary key. |
| Non-clustered | Separate structure pointing to rows. Multiple allowed per table. |
| EXPLAIN | Shows query execution plan — which indexes are used, how many rows scanned. |
| Full table scan | No index used. Reads every row. Bad for large tables. |
| Covering index | Index contains ALL columns needed by query → no table lookup needed. Fastest. |
| Index selectivity | Ratio of distinct values to total rows. Higher = better for indexing. |

---

## ⌨️ Final Drill — Write These From Memory

1. Top 3 highest-paid employees per department
2. Running total of order amounts per customer
3. Employees who earn more than their department's average
4. Month-over-month revenue growth percentage
5. Customers who placed orders in Jan but NOT in Feb

<details><summary>✅ Answers</summary>

```sql
-- 1. Top 3 per department
WITH ranked AS (
    SELECT *, DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT * FROM ranked WHERE rnk <= 3;

-- 2. Running total
SELECT customer_id, order_date, amount,
    SUM(amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS running_total
FROM orders;

-- 3. More than dept average (correlated subquery)
SELECT e.name, e.salary, e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(salary) FROM employees WHERE department_id = e.department_id
);

-- 4. MoM growth
WITH monthly AS (
    SELECT DATE_FORMAT(order_date, '%Y-%m') AS month, SUM(amount) AS rev
    FROM orders GROUP BY 1
)
SELECT month, rev,
    ROUND((rev - LAG(rev) OVER (ORDER BY month)) / LAG(rev) OVER (ORDER BY month) * 100, 2) AS growth_pct
FROM monthly;

-- 5. Jan but not Feb
SELECT DISTINCT customer_id FROM orders 
WHERE MONTH(order_date) = 1 AND YEAR(order_date) = 2026
AND customer_id NOT IN (
    SELECT customer_id FROM orders 
    WHERE MONTH(order_date) = 2 AND YEAR(order_date) = 2026
);
```
</details>

---

#sql #queries #window-functions #joins #placement
