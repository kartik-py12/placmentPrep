# 🚀 Advanced SQL — Window Functions, CTEs, Indexing, Normalization

---

## 1. Window Functions (MOST ASKED in interviews)

Window functions perform calculations **across a set of rows** without collapsing them (unlike GROUP BY).

```sql
-- Syntax
SELECT column,
    FUNCTION() OVER (
        [PARTITION BY column]
        [ORDER BY column]
        [ROWS BETWEEN ... AND ...]
    )
FROM table;
```

### ROW_NUMBER, RANK, DENSE_RANK

```sql
SELECT name, department, salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
    RANK()       OVER (ORDER BY salary DESC) AS rnk,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rnk
FROM employees;
```

| name | salary | row_num | rank | dense_rank |
|------|--------|---------|------|------------|
| Alice | 100000 | 1 | 1 | 1 |
| Bob | 90000 | 2 | 2 | 2 |
| Charlie | 90000 | 3 | 2 | 2 |
| David | 80000 | 4 | 4 | **3** |

> **ROW_NUMBER**: Unique numbers (no ties). **RANK**: Ties get same rank, skips next. **DENSE_RANK**: Ties get same, no skip.

### PARTITION BY (Group within window)

```sql
-- Rank employees within EACH department
SELECT name, department, salary,
    RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
FROM employees;

-- Top earner per department
SELECT * FROM (
    SELECT name, department, salary,
        ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS rn
    FROM employees
) ranked
WHERE rn = 1;
```

### Running Totals & Aggregates

```sql
-- Running total
SELECT date, amount,
    SUM(amount) OVER (ORDER BY date) AS running_total
FROM transactions;

-- Moving average (last 3 rows)
SELECT date, amount,
    AVG(amount) OVER (ORDER BY date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS moving_avg
FROM transactions;

-- Cumulative count
SELECT department, name,
    COUNT(*) OVER (PARTITION BY department ORDER BY hire_date) AS running_count
FROM employees;
```

### LAG & LEAD (Previous/Next row)

```sql
-- Compare salary with previous employee
SELECT name, salary,
    LAG(salary, 1) OVER (ORDER BY salary) AS prev_salary,
    LEAD(salary, 1) OVER (ORDER BY salary) AS next_salary,
    salary - LAG(salary, 1) OVER (ORDER BY salary) AS diff
FROM employees;

-- Month-over-month growth
SELECT month, revenue,
    revenue - LAG(revenue) OVER (ORDER BY month) AS growth,
    ROUND((revenue - LAG(revenue) OVER (ORDER BY month)) * 100.0 / LAG(revenue) OVER (ORDER BY month), 2) AS growth_pct
FROM monthly_sales;
```

### NTILE (Divide into N groups)

```sql
-- Divide employees into 4 salary quartiles
SELECT name, salary,
    NTILE(4) OVER (ORDER BY salary) AS quartile
FROM employees;
```

---

## 2. Common Table Expressions (CTEs)

```sql
-- Named temp result set (more readable than subqueries)
WITH dept_stats AS (
    SELECT department, AVG(salary) AS avg_sal, COUNT(*) AS cnt
    FROM employees
    GROUP BY department
)
SELECT e.name, e.salary, d.avg_sal
FROM employees e
JOIN dept_stats d ON e.department = d.department
WHERE e.salary > d.avg_sal;

-- Multiple CTEs
WITH 
active_users AS (
    SELECT * FROM users WHERE active = TRUE
),
user_orders AS (
    SELECT user_id, COUNT(*) AS order_count, SUM(total) AS total_spent
    FROM orders
    GROUP BY user_id
)
SELECT a.name, COALESCE(o.order_count, 0) AS orders, COALESCE(o.total_spent, 0) AS spent
FROM active_users a
LEFT JOIN user_orders o ON a.id = o.user_id;

-- Recursive CTE (hierarchical data)
WITH RECURSIVE org_chart AS (
    -- Base case: CEO (no manager)
    SELECT id, name, manager_id, 0 AS level
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive: employees reporting to previous level
    SELECT e.id, e.name, e.manager_id, oc.level + 1
    FROM employees e
    JOIN org_chart oc ON e.manager_id = oc.id
)
SELECT * FROM org_chart ORDER BY level, name;
```

---

## 3. Indexes

```sql
-- Create index
CREATE INDEX idx_employees_email ON employees(email);
CREATE INDEX idx_emp_dept_sal ON employees(department, salary);  -- composite
CREATE UNIQUE INDEX idx_email ON employees(email);                -- unique

-- Drop index
DROP INDEX idx_employees_email ON employees;

-- View indexes
SHOW INDEX FROM employees;
```

### When to Index
| Index ON | WHY |
|----------|-----|
| PRIMARY KEY | Auto-indexed |
| Foreign keys | Speed up JOINs |
| WHERE clause columns | Speed up filtering |
| ORDER BY columns | Speed up sorting |
| Frequently searched columns | Speed up lookups |

### When NOT to Index
- Small tables (full scan is fast enough)
- Columns with low cardinality (gender: M/F)
- Heavily written tables (writes update indexes)
- Columns rarely in WHERE/JOIN/ORDER BY

---

## 4. Normalization

```mermaid
flowchart TD
    UNF["Unnormalized"] --> NF1["1NF: Atomic values<br/>No repeating groups"]
    NF1 --> NF2["2NF: 1NF + No partial<br/>dependencies"]
    NF2 --> NF3["3NF: 2NF + No transitive<br/>dependencies"]
    NF3 --> BCNF["BCNF: Every determinant<br/>is a candidate key"]
    
    style NF1 fill:#22c55e,color:#000
    style NF2 fill:#3b82f6,color:#fff
    style NF3 fill:#eab308,color:#000
```

| Normal Form | Rule | Example Violation |
|---|---|---|
| **1NF** | Atomic values, no repeating groups | `skills = "JS, React, Node"` (should be separate table) |
| **2NF** | No partial dependency on composite key | `{student_id, course_id} → student_name` (depends only on student_id) |
| **3NF** | No transitive dependency | `emp_id → dept_id → dept_name` (dept_name depends on dept_id, not emp_id) |

> [!tip] **Interview shortcut**: "Every non-key column must depend on the key, the whole key, and nothing but the key."

### Denormalization
Intentionally adding redundancy (duplicate data) for **read performance**. Common in read-heavy systems, analytics, NoSQL.

---

## 5. Transactions & ACID

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;

-- If both succeed:
COMMIT;

-- If something fails:
ROLLBACK;
```

### ACID Properties
| Property | Meaning |
|----------|---------|
| **Atomicity** | All or nothing — if one part fails, entire transaction rolls back |
| **Consistency** | DB goes from one valid state to another |
| **Isolation** | Concurrent transactions don't interfere |
| **Durability** | Committed data survives crashes |

---

## 6. Views

```sql
-- Create view (virtual table)
CREATE VIEW high_earners AS
SELECT name, salary, department
FROM employees
WHERE salary > 80000;

-- Use like a table
SELECT * FROM high_earners WHERE department = 'Engineering';

-- Drop
DROP VIEW high_earners;
```

---

## 🔨 TYPE-IT Drills

### Drill 1: Nth highest salary using window function
<details><summary>Answer</summary>

```sql
SELECT salary FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) ranked
WHERE rnk = N;
```
</details>

### Drill 2: Running total of sales by date
<details><summary>Answer</summary>

```sql
SELECT date, amount,
    SUM(amount) OVER (ORDER BY date) AS running_total
FROM sales;
```
</details>

### Drill 3: Top 2 earners per department using CTE
<details><summary>Answer</summary>

```sql
WITH ranked AS (
    SELECT name, department, salary,
        ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS rn
    FROM employees
)
SELECT name, department, salary
FROM ranked
WHERE rn <= 2;
```
</details>

---

#sql #advanced #window-functions #placement-arsenal
