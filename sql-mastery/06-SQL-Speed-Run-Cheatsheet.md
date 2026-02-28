# ⚡ SQL Speed-Run Cheatsheet — 30 Min Before Interview

> [!quote] 🎯 Purpose
> Read this ONCE before you walk into the interview room. Every pattern, every syntax, one page. No explanations — just reference.

---

## 🔑 Execution Order (Memorize!)

```
FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
```

---

## 📝 Basic Syntax Templates

```sql
-- SELECT with everything
SELECT col1, col2, AGG(col3) AS alias
FROM table1 t1
JOIN table2 t2 ON t1.id = t2.fk_id
WHERE condition
GROUP BY col1, col2
HAVING AGG(col3) > value
ORDER BY col1 DESC
LIMIT 10 OFFSET 5;
```

---

## 🔗 JOIN Templates

```sql
-- INNER JOIN (only matching)
SELECT * FROM A INNER JOIN B ON A.id = B.a_id;

-- LEFT JOIN (all from A, matching from B)
SELECT * FROM A LEFT JOIN B ON A.id = B.a_id;

-- Anti-Join (A with NO match in B)
SELECT * FROM A LEFT JOIN B ON A.id = B.a_id WHERE B.id IS NULL;

-- Self-JOIN (same table twice)
SELECT e.name, m.name AS manager
FROM employees e LEFT JOIN employees m ON e.manager_id = m.id;

-- CROSS JOIN (cartesian product)
SELECT * FROM A CROSS JOIN B;
```

---

## 📊 Aggregates

```sql
COUNT(*) | COUNT(col) | SUM(col) | AVG(col) | MIN(col) | MAX(col)
```

- `COUNT(*)` counts NULLs, `COUNT(col)` skips NULLs
- `AVG` ignores NULLs (affects result!)

---

## 🪟 Window Functions

```sql
-- Syntax
FUNC() OVER (PARTITION BY col ORDER BY col)

-- Ranking
ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC)  -- 1,2,3,4 (unique)
RANK()       OVER (ORDER BY salary DESC)                     -- 1,1,3,4 (gaps)
DENSE_RANK() OVER (ORDER BY salary DESC)                     -- 1,1,2,3 (no gaps)

-- Top N per group
WITH r AS (
    SELECT *, DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk
    FROM employees
) SELECT * FROM r WHERE rnk <= N;

-- Aggregate windows
SUM(amount) OVER (PARTITION BY cust ORDER BY date)  -- running total
AVG(amount) OVER (ORDER BY date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)  -- moving avg

-- LAG / LEAD
LAG(col, 1, default)  OVER (ORDER BY col)  -- previous row
LEAD(col, 1, default) OVER (ORDER BY col)  -- next row

-- NTILE
NTILE(4) OVER (ORDER BY salary)  -- quartiles
```

---

## 🔄 Subquery Patterns

```sql
-- In WHERE (scalar)
SELECT * FROM emp WHERE salary > (SELECT AVG(salary) FROM emp);

-- In WHERE (list)
SELECT * FROM emp WHERE dept_id IN (SELECT id FROM dept WHERE loc = 'Mumbai');

-- Correlated (runs per row)
SELECT * FROM emp e WHERE salary > (SELECT AVG(salary) FROM emp WHERE dept_id = e.dept_id);

-- EXISTS (faster for large tables)
SELECT * FROM customers c WHERE EXISTS (SELECT 1 FROM orders WHERE customer_id = c.id);

-- In FROM (derived table)
SELECT * FROM (SELECT dept_id, AVG(salary) AS avg_sal FROM emp GROUP BY dept_id) t;
```

---

## 📦 CTE (Common Table Expression)

```sql
WITH cte_name AS (
    SELECT ...
)
SELECT * FROM cte_name;

-- Recursive CTE
WITH RECURSIVE tree AS (
    SELECT id, name, 1 AS level FROM emp WHERE manager_id IS NULL    -- base
    UNION ALL
    SELECT e.id, e.name, t.level + 1 FROM emp e JOIN tree t ON e.manager_id = t.id  -- recursive
)
SELECT * FROM tree;
```

---

## 🧩 Set Operations

```sql
SELECT ... UNION     SELECT ...   -- combine + deduplicate
SELECT ... UNION ALL SELECT ...   -- combine + keep dupes (faster)
SELECT ... INTERSECT SELECT ...   -- only common rows
SELECT ... EXCEPT    SELECT ...   -- left minus right
```

---

## 🔤 String Functions

```sql
UPPER('hi')→'HI'   LOWER('HI')→'hi'   LENGTH('Hi')→2   TRIM('  Hi  ')→'Hi'
SUBSTRING('Hello',1,3)→'Hel'   CONCAT('A',' ','B')→'A B'   REPLACE('Hi','i','o')→'Ho'
LEFT('Hello',2)→'He'   RIGHT('Hello',2)→'lo'   REVERSE('Hi')→'iH'
```

---

## 📅 Date Functions

```sql
NOW()  CURDATE()  YEAR(d)  MONTH(d)  DAY(d)
DATEDIFF(d1, d2)                -- days between
DATE_ADD(d, INTERVAL 7 DAY)    -- add time
DATE_SUB(d, INTERVAL 1 MONTH)  -- subtract time
DATE_FORMAT(d, '%Y-%m-%d')     -- format
```

---

## ❓ NULL Rules

```sql
NULL = NULL   → NULL (not TRUE!)
NULL + 5      → NULL
IS NULL       -- only way to check
IS NOT NULL
COALESCE(a, b, c)   -- first non-NULL
IFNULL(col, default) -- MySQL specific
```

---

## 🔀 CASE WHEN

```sql
SELECT name,
    CASE 
        WHEN salary >= 100000 THEN 'High'
        WHEN salary >= 50000  THEN 'Medium'
        ELSE 'Low'
    END AS tier
FROM employees;

-- In aggregation (pivot)
SELECT dept,
    COUNT(CASE WHEN salary >= 70000 THEN 1 END) AS high,
    COUNT(CASE WHEN salary < 70000 THEN 1 END) AS low
FROM employees GROUP BY dept;
```

---

## 🏗️ DDL Quick Reference

```sql
CREATE TABLE t (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(100) NOT NULL, 
    email VARCHAR(255) UNIQUE, salary DECIMAL(10,2) CHECK(salary>0), 
    dept_id INT, FOREIGN KEY (dept_id) REFERENCES dept(id) ON DELETE SET NULL);

ALTER TABLE t ADD COLUMN col TYPE;
ALTER TABLE t DROP COLUMN col;
ALTER TABLE t MODIFY COLUMN col NEW_TYPE;
DROP TABLE t;
TRUNCATE TABLE t;   -- empty table, keep structure, reset auto-increment
```

---

## 🗃️ DML Quick Reference

```sql
INSERT INTO t (col1, col2) VALUES ('a', 'b'), ('c', 'd');
UPDATE t SET col = val WHERE condition;   -- ⚠️ always use WHERE!
DELETE FROM t WHERE condition;            -- ⚠️ always use WHERE!
```

---

## 📊 Index Quick Reference

```sql
CREATE INDEX idx_name ON table(col);
CREATE INDEX idx_name ON table(col1, col2);  -- composite: leftmost prefix rule
SHOW INDEX FROM table;
EXPLAIN SELECT ...;   -- see execution plan
```

**Leftmost prefix**: Index `(A,B,C)` helps A ✅, A+B ✅, A+B+C ✅, B ❌, C ❌

---

## 🧠 Interview Pattern Recognition

| Problem Says... | You Write... |
|----------------|-------------|
| "how many / total / average per X" | `GROUP BY X` + aggregate |
| "more than N" after grouping | `HAVING COUNT/SUM > N` |
| "who have NEVER / NO" | `LEFT JOIN + WHERE IS NULL` |
| "top N per group" | `DENSE_RANK() OVER (PARTITION BY)` + CTE |
| "more than their manager" | Self-JOIN |
| "consecutive" | `LAG/LEAD` or self-join on `id+1` |
| "running total" | `SUM() OVER (ORDER BY)` |
| "Nth highest" | `DENSE_RANK` or `LIMIT 1 OFFSET N-1` |
| "duplicate" | `GROUP BY + HAVING COUNT > 1` |
| "month-over-month" | `LAG()` on monthly aggregated CTE |
| "percentage of total" | `SUM() OVER() / SUM() OVER ()` |
| "pivot / crosstab" | `CASE WHEN` inside aggregate |

---

## 🧠 Theory One-Liners (Rapid Fire)

| Topic | Answer |
|-------|--------|
| Execution order | FROM→WHERE→GROUP BY→HAVING→SELECT→DISTINCT→ORDER BY→LIMIT |
| WHERE vs HAVING | WHERE=before grouping (rows), HAVING=after grouping (groups) |
| DELETE vs TRUNCATE vs DROP | DELETE=rows+logged, TRUNCATE=all rows+reset, DROP=destroys table |
| 1NF / 2NF / 3NF | Atomic / No partial dep / No transitive dep |
| ACID | Atomicity, Consistency, Isolation, Durability |
| Clustered vs Non-clustered | Clustered=physical order(1/table), Non-clustered=separate pointer(many/table) |
| View | Virtual table from stored query. No data stored. |
| Stored Procedure | Pre-compiled SQL program. Can modify data. Called with CALL. |
| Trigger | Auto-fires on INSERT/UPDATE/DELETE. For audit/validation. |
| Deadlock | Two transactions waiting for each other's lock. DB kills one. |
| SQL Injection | Malicious SQL in input. Fix: prepared statements. |
| IN vs EXISTS | IN when subquery is small. EXISTS when outer table is small (short-circuits). |
| Correlated subquery | Inner query references outer query. Runs once per row. Slower. |

---

#sql #cheatsheet #interview #quick-reference
