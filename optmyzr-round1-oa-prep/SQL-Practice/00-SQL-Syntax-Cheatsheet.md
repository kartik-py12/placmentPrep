# 📖 SQL Syntax Cheatsheet — Everything You Need for Tomorrow

> [!quote] "You use NoSQL daily. SQL is just... structured NoSQL. With vibes."

> [!danger] **1 SQL question is confirmed in the OA.** This is your highest-confidence section. FREE POINTS.

---

## 🗺️ SQL Command Hierarchy

```mermaid
flowchart TD
    A["SQL"] --> B["DDL<br/>CREATE, ALTER, DROP"]
    A --> C["DML<br/>INSERT, UPDATE, DELETE"]
    A --> D["DQL<br/>SELECT 👈 OA focus"]
    A --> E["DCL<br/>GRANT, REVOKE"]
    A --> F["TCL<br/>COMMIT, ROLLBACK"]
    
    style D fill:#22c55e,color:#000
```

---

## 📝 SELECT Query Execution Order

> [!warning] **SQL doesn't execute in the order you WRITE it!** Execution order:

```mermaid
flowchart TD
    A["1. FROM + JOIN<br/>Get the data source"] --> B["2. WHERE<br/>Filter rows"]
    B --> C["3. GROUP BY<br/>Group rows"]
    C --> D["4. HAVING<br/>Filter groups"]
    D --> E["5. SELECT<br/>Choose columns"]
    E --> F["6. DISTINCT<br/>Remove duplicates"]
    F --> G["7. ORDER BY<br/>Sort results"]
    G --> H["8. LIMIT / OFFSET<br/>Pagination"]
    
    style A fill:#ef4444,color:#fff
    style E fill:#22c55e,color:#000
```

> [!tip] **Memory trick:** ==F-W-G-H-S-D-O-L== → "**F**rom **W**here **G**rouped **H**aving **S**elected **D**istinct **O**rdered **L**imited"

---

## 🔑 Core SQL Syntax — Quick Reference

### SELECT Basics

```sql
-- Basic SELECT
SELECT column1, column2 FROM table_name;

-- All columns
SELECT * FROM employees;

-- With alias
SELECT name AS employee_name, salary * 12 AS annual_salary
FROM employees;

-- DISTINCT — remove duplicates
SELECT DISTINCT department FROM employees;
```

### WHERE — Filtering Rows

```sql
-- Comparison operators
SELECT * FROM employees WHERE salary > 50000;
SELECT * FROM employees WHERE department = 'Engineering';

-- AND, OR, NOT
SELECT * FROM employees 
WHERE salary > 50000 AND department = 'Engineering';

-- IN — multiple values
SELECT * FROM employees WHERE department IN ('HR', 'Sales', 'Engineering');

-- BETWEEN — range (inclusive)
SELECT * FROM employees WHERE salary BETWEEN 40000 AND 80000;

-- LIKE — pattern matching
SELECT * FROM employees WHERE name LIKE 'A%';    -- starts with A
SELECT * FROM employees WHERE name LIKE '%son';   -- ends with son
SELECT * FROM employees WHERE name LIKE '_a%';    -- 2nd char is 'a'

-- IS NULL / IS NOT NULL
SELECT * FROM employees WHERE manager_id IS NULL;
```

### ORDER BY — Sorting

```sql
-- Ascending (default)
SELECT * FROM employees ORDER BY salary;

-- Descending
SELECT * FROM employees ORDER BY salary DESC;

-- Multiple columns
SELECT * FROM employees ORDER BY department ASC, salary DESC;
```

### LIMIT & OFFSET

```sql
-- Top 5 highest paid
SELECT * FROM employees ORDER BY salary DESC LIMIT 5;

-- Skip first 5, get next 5 (pagination)
SELECT * FROM employees ORDER BY salary DESC LIMIT 5 OFFSET 5;

-- Nth highest salary trick
SELECT salary FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET N-1;  -- Replace N with actual number
```

---

## 📊 Aggregate Functions — GROUP BY & HAVING

> [!abstract] **The rules:**
> - `GROUP BY` → groups rows with same value
> - Aggregate functions (`COUNT`, `SUM`, `AVG`, `MAX`, `MIN`) work on groups
> - `HAVING` → filters groups (like `WHERE` but for groups)
> - `WHERE` filters rows **before** grouping, `HAVING` filters **after** grouping

```sql
-- Count employees per department
SELECT department, COUNT(*) AS emp_count
FROM employees
GROUP BY department;

-- Average salary per department, only departments with avg > 50k
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;

-- Department with highest total salary
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY total_salary DESC
LIMIT 1;
```

> [!warning] **Classic mistake: Using aggregate in WHERE**
> ```sql
> -- ❌ WRONG
> SELECT department, COUNT(*) FROM employees
> WHERE COUNT(*) > 5 GROUP BY department;
> 
> -- ✅ CORRECT
> SELECT department, COUNT(*) FROM employees
> GROUP BY department HAVING COUNT(*) > 5;
> ```

---

## 🔗 JOINs — The Most Important Topic

```mermaid
flowchart LR
    subgraph "INNER JOIN"
    A["Only matching<br/>rows from BOTH"]
    end
    subgraph "LEFT JOIN"
    B["All from LEFT +<br/>matching from RIGHT<br/>(NULL if no match)"]
    end
    subgraph "RIGHT JOIN"
    C["All from RIGHT +<br/>matching from LEFT"]
    end
    subgraph "FULL OUTER JOIN"
    D["All from BOTH<br/>NULL where no match"]
    end
```

### Visual JOIN Diagram

```
Table A: employees          Table B: departments
+----+-------+--------+    +----+-----------+
| id | name  | dept_id|    | id | dept_name |
+----+-------+--------+    +----+-----------+
| 1  | Alice | 10     |    | 10 | HR        |
| 2  | Bob   | 20     |    | 20 | Eng       |
| 3  | Carol | 30     |    | 40 | Sales     |
| 4  | Dave  | NULL   |    +----+-----------+
+----+-------+--------+

INNER JOIN (dept_id = id):  Alice-HR, Bob-Eng       (only matches)
LEFT JOIN:                  Alice-HR, Bob-Eng, Carol-NULL, Dave-NULL
RIGHT JOIN:                 Alice-HR, Bob-Eng, NULL-Sales
FULL OUTER:                 All 5 rows with NULLs where no match
```

### JOIN Syntax

```sql
-- INNER JOIN (most common)
SELECT e.name, d.dept_name
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id;

-- LEFT JOIN (all employees, even without department)
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;

-- Self JOIN (compare rows in same table)
SELECT e.name AS employee, m.name AS manager
FROM employees e
JOIN employees m ON e.manager_id = m.id;
```

---

## 📦 Subqueries

```sql
-- Scalar subquery (returns single value)
SELECT name FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- IN subquery (returns list)
SELECT name FROM employees
WHERE dept_id IN (SELECT id FROM departments WHERE dept_name = 'Eng');

-- EXISTS subquery
SELECT name FROM employees e
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.employee_id = e.id);

-- Subquery in FROM (derived table)
SELECT dept, avg_sal FROM (
    SELECT department AS dept, AVG(salary) AS avg_sal
    FROM employees GROUP BY department
) sub
WHERE avg_sal > 60000;
```

---

## 🪟 Window Functions (Bonus — might appear)

```sql
-- RANK — gaps in ranking (1, 2, 2, 4)
SELECT name, salary,
    RANK() OVER (ORDER BY salary DESC) AS rank
FROM employees;

-- DENSE_RANK — no gaps (1, 2, 2, 3)
SELECT name, salary,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rank
FROM employees;

-- ROW_NUMBER — unique numbers (1, 2, 3, 4)
SELECT name, salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num
FROM employees;

-- Partition BY — rank within each department
SELECT name, department, salary,
    RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
FROM employees;
```

> [!tip] **RANK vs DENSE_RANK vs ROW_NUMBER**
> 
> | Salary | RANK | DENSE_RANK | ROW_NUMBER |
> |--------|------|------------|------------|
> | 100k | 1 | 1 | 1 |
> | 100k | 1 | 1 | 2 |
> | 80k | ==3== | ==2== | 3 |
> | 70k | 4 | 3 | 4 |
> 
> RANK skips, DENSE_RANK doesn't, ROW_NUMBER is always unique.

---

## 🧑‍💻 NULL Handling

```sql
-- NULL comparisons always use IS / IS NOT
WHERE column IS NULL
WHERE column IS NOT NULL

-- COALESCE — return first non-NULL
SELECT COALESCE(bonus, 0) AS bonus FROM employees;

-- IFNULL (MySQL specific)
SELECT IFNULL(bonus, 0) AS bonus FROM employees;
```

---

## ⚡ Quick Syntax Gotchas

> [!warning] **Common OA traps:**
> 
> | Trap | Wrong | Right |
> |------|-------|-------|
> | NULL comparison | `WHERE x = NULL` | `WHERE x IS NULL` |
> | Aggregate in WHERE | `WHERE COUNT(*) > 5` | `HAVING COUNT(*) > 5` |
> | String quotes | `"Engineering"` | `'Engineering'` |
> | Alias in WHERE | `WHERE annual > 50k` | Use HAVING or subquery |
> | GROUP BY required | `SELECT dept, COUNT(*)` | Must add `GROUP BY dept` |

---

> [!success] **Syntax loaded. Now practice →** [[01-SQL-Practice-Problems]]

#sql #cheatsheet #joins #optmyzr
