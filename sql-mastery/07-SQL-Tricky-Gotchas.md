# 🧩 SQL Tricky Gotchas — Questions That Trip Everyone

> [!quote] 🎯 Goal
> These are the sneaky questions interviewers love. If you know ALL of these, you'll seem like you've been writing SQL for years. Each gotcha has a "wrong instinct" and the correct answer.

---

## 🔥 Section 1: NULL Nightmares

### G1. What does this return?

```sql
SELECT * FROM employees WHERE salary != 50000;
```

> [!danger]+ ❌ Your instinct: "Everyone except salary=50000"
> **WRONG!** Employees with `salary = NULL` are also **excluded**.
> `NULL != 50000` evaluates to NULL, not TRUE.
> 
> ✅ To include NULLs: `WHERE salary != 50000 OR salary IS NULL`

---

### G2. What does this return?

```sql
SELECT * FROM employees WHERE salary NOT IN (50000, 60000, NULL);
```

> [!danger]+ ❌ Your instinct: "Everyone except 50K and 60K"
> **Returns ZERO rows!** 
> `NOT IN` with a NULL in the list ALWAYS returns empty.
> Because: `salary != NULL` → NULL → the whole AND chain becomes NULL.
> 
> ✅ Fix: Filter NULLs from the subquery: `WHERE salary NOT IN (SELECT sal FROM t WHERE sal IS NOT NULL)`

---

### G3. What is `NULL + 100`?

> [!warning]+ Answer
> **NULL.** Any arithmetic with NULL = NULL.
> - `NULL + 100 = NULL`
> - `NULL * 0 = NULL`
> - `CONCAT('Hello', NULL) = NULL` (in most DBs; MySQL returns NULL)

---

### G4. How many rows? Table has: [100, 200, NULL, 400, NULL]

```sql
SELECT COUNT(*) FROM t;         -- ?
SELECT COUNT(salary) FROM t;    -- ?
SELECT SUM(salary) FROM t;      -- ?
SELECT AVG(salary) FROM t;      -- ?
```

> [!success]+ Answer
> | Function | Result | Why |
> |----------|--------|-----|
> | `COUNT(*)` | **5** | Counts all rows including NULLs |
> | `COUNT(salary)` | **3** | Skips NULLs |
> | `SUM(salary)` | **700** | Ignores NULLs: 100+200+400 |
> | `AVG(salary)` | **233.33** | 700 ÷ **3** (not 5!) — NULLs excluded from count |
> 
> ⚠️ `AVG` ignoring NULLs is a common interview trap!

---

## 🔥 Section 2: GROUP BY Gotchas

### G5. Can you use GROUP BY without an aggregate function?

```sql
SELECT department FROM employees GROUP BY department;
```

> [!success]+ Answer
> **YES! It works like DISTINCT.**
> This returns unique department values.
> `GROUP BY department` ≈ `SELECT DISTINCT department`
> 
> But it's not idiomatic — use DISTINCT for this purpose.

---

### G6. Can you use HAVING without GROUP BY?

```sql
SELECT COUNT(*) AS total FROM employees HAVING COUNT(*) > 5;
```

> [!success]+ Answer
> **YES! When there's no GROUP BY, the entire table is treated as ONE group.**
> This returns the count only IF total employees > 5. Otherwise returns empty result.

---

### G7. Can you use a column alias in WHERE?

```sql
SELECT salary * 12 AS annual_salary
FROM employees
WHERE annual_salary > 500000;
```

> [!danger]+ Answer
> **NO! Error.** WHERE runs before SELECT, so alias doesn't exist yet.
> 
> ✅ Fix: `WHERE salary * 12 > 500000`
> ✅ Or: Use a subquery/CTE

---

### G8. Can you use a column alias in ORDER BY?

```sql
SELECT salary * 12 AS annual_salary
FROM employees
ORDER BY annual_salary DESC;
```

> [!success]+ Answer
> **YES!** ORDER BY runs AFTER SELECT, so the alias exists.

---

### G9. Can you use a column alias in GROUP BY?

```sql
SELECT YEAR(hire_date) AS hire_year, COUNT(*)
FROM employees
GROUP BY hire_year;
```

> [!warning]+ Answer
> **Depends on the DB!**
> - MySQL: ✅ Yes (non-standard but works)
> - PostgreSQL: ❌ No (standard SQL — use the expression)
> - Safe approach: `GROUP BY YEAR(hire_date)`

---

### G10. What does GROUP BY 1, 2 mean?

```sql
SELECT department, YEAR(hire_date), COUNT(*)
FROM employees
GROUP BY 1, 2;
```

> [!success]+ Answer
> Groups by the **1st and 2nd columns** in the SELECT list.
> `1` = `department`, `2` = `YEAR(hire_date)`
> 
> ⚠️ Works in MySQL, PostgreSQL. Not recommended for production code (fragile if SELECT order changes).

---

### G11. What happens if SELECT has a non-aggregated column NOT in GROUP BY?

```sql
SELECT name, department, COUNT(*)
FROM employees
GROUP BY department;
```

> [!danger]+ Answer
> - **MySQL** (with ONLY_FULL_GROUP_BY off): Returns "random" name from each group. **Dangerous!**
> - **MySQL** (with ONLY_FULL_GROUP_BY on, default since 5.7): **ERROR!**
> - **PostgreSQL**: **ERROR!** Every non-aggregated column MUST be in GROUP BY.
> - **Correct SQL**: `GROUP BY name, department` OR remove `name` from SELECT.

---

## 🔥 Section 3: JOIN Surprises

### G12. What if the ON condition matches multiple rows?

```sql
-- employees: 3 rows with dept_id = 101
-- departments: 1 row with id = 101
SELECT * FROM employees e JOIN departments d ON e.dept_id = d.id;
```

> [!success]+ Answer
> **3 rows.** Each employee row matches the department row separately.
> JOINs produce one output row **per match**. If 3 employees match 1 department = 3 result rows.

---

### G13. What's the difference between `ON` and `WHERE` in a LEFT JOIN?

```sql
-- Query A:
SELECT * FROM employees e LEFT JOIN departments d ON e.dept_id = d.id AND d.name = 'Engineering';

-- Query B:
SELECT * FROM employees e LEFT JOIN departments d ON e.dept_id = d.id WHERE d.name = 'Engineering';
```

> [!danger]+ Answer — They are VERY different!
> 
> **Query A (condition in ON):**
> LEFT JOIN keeps ALL employees. The ON condition only affects which department rows match.
> Non-Engineering employees still appear with NULL department columns.
> 
> **Query B (condition in WHERE):**
> LEFT JOIN happens first (all employees + matching depts). THEN WHERE removes rows where `d.name != 'Engineering'`.
> Non-Engineering employees are **eliminated**, including those with NULL departments.
> 
> **Query B effectively becomes an INNER JOIN!**
> 
> ⚠️ This is one of the most common interview tricks!

---

### G14. Can you JOIN a table to itself?

> [!success]+ Answer
> **YES — it's called a Self-JOIN.** Must use different aliases.
> ```sql
> SELECT e.name, m.name AS manager
> FROM employees e JOIN employees m ON e.manager_id = m.id;
> ```

---

### G15. FULL OUTER JOIN in MySQL?

> [!warning]+ Answer
> **MySQL doesn't support FULL OUTER JOIN directly!**
> Workaround:
> ```sql
> SELECT * FROM A LEFT JOIN B ON A.id = B.a_id
> UNION
> SELECT * FROM A RIGHT JOIN B ON A.id = B.a_id;
> ```

---

## 🔥 Section 4: Subquery & CTE Traps

### G16. IN vs EXISTS — When does it matter?

> [!success]+ Answer
> 
> | Scenario | Use | Why |
> |----------|-----|-----|
> | Subquery returns **few** rows | `IN` | Small list comparison is fast |
> | Outer table is **small**, subquery table is **large** | `EXISTS` | EXISTS stops at first match |
> | Subquery might return **NULL** | `EXISTS` | IN with NULL = problems (see G2) |

---

### G17. Can a CTE reference itself?

> [!success]+ Answer
> **YES — that's a Recursive CTE.** Must use `WITH RECURSIVE` and have a `UNION ALL` between base case and recursive case.

---

### G18. Can you use a CTE in UPDATE/DELETE?

```sql
WITH duplicates AS (
    SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM users
)
DELETE FROM users WHERE id IN (SELECT id FROM duplicates WHERE rn > 1);
```

> [!success]+ Answer
> **YES!** CTEs work with INSERT, UPDATE, DELETE — not just SELECT.

---

## 🔥 Section 5: Window Function Tricks

### G19. ROW_NUMBER vs RANK vs DENSE_RANK with ties?

Salaries: 90K, 90K, 80K, 70K

> [!success]+ Answer
> | Function | Result | After tie... |
> |----------|--------|-------------|
> | ROW_NUMBER | 1, 2, 3, 4 | Always unique (breaks ties arbitrarily) |
> | RANK | 1, 1, **3**, 4 | **Skips** to position |
> | DENSE_RANK | 1, 1, **2**, 3 | **No skip** |

---

### G20. Can you filter on a window function in WHERE?

```sql
SELECT *, ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn
FROM employees
WHERE rn <= 3;  -- ❌
```

> [!danger]+ Answer
> **NO!** Window functions execute during SELECT. WHERE runs before SELECT.
> ✅ Fix: Wrap in a subquery or CTE:
> ```sql
> WITH ranked AS (
>     SELECT *, ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn FROM employees
> ) SELECT * FROM ranked WHERE rn <= 3;
> ```

---

### G21. What does PARTITION BY do without ORDER BY?

```sql
SELECT name, dept, AVG(salary) OVER (PARTITION BY dept) AS dept_avg FROM employees;
```

> [!success]+ Answer
> It computes the aggregate over the **entire partition** (all rows in that dept get the same avg).
> Without ORDER BY, there's no "running" calculation — it's the full group aggregate **placed on every row**.

---

## 🔥 Section 6: Miscellaneous Killers

### G22. BETWEEN is inclusive or exclusive?

```sql
SELECT * FROM employees WHERE salary BETWEEN 50000 AND 80000;
```

> [!success]+ Answer
> **INCLUSIVE on BOTH sides.** Same as `salary >= 50000 AND salary <= 80000`.

---

### G23. UNION vs UNION ALL?

> [!success]+ Answer
> | | UNION | UNION ALL |
> |-|-------|-----------|
> | Duplicates | ❌ Removes | ✅ Keeps |
> | Speed | 🐢 Slower (sorts to deduplicate) | ⚡ Faster |
> | Use when | Need unique results | Know there are no dupes, or want all |

---

### G24. What does LIKE '%' match?

```sql
SELECT * FROM employees WHERE name LIKE '%';
```

> [!warning]+ Answer
> Matches any string **including empty string**. But does **NOT match NULL!**
> NULL LIKE '%' = NULL (not TRUE).

---

### G25. Can you do UPDATE with a JOIN?

> [!success]+ Answer
> **YES!** (MySQL syntax)
> ```sql
> UPDATE employees e
> JOIN departments d ON e.dept_id = d.id
> SET e.salary = e.salary * 1.1
> WHERE d.name = 'Engineering';
> ```

---

### G26. TRUNCATE vs DELETE — Can you rollback?

> [!warning]+ Answer
> | | DELETE | TRUNCATE |
> |-|--------|----------|
> | MySQL (InnoDB) | ✅ Can rollback | ⚠️ Auto-commits (can't rollback) |
> | PostgreSQL | ✅ Can rollback | ✅ Can rollback (within transaction) |
> | SQL Server | ✅ Can rollback | ✅ Can rollback (within transaction) |
> 
> ⚠️ In MySQL, TRUNCATE is essentially a DDL statement (implicit COMMIT).

---

### G27. What happens with duplicate column names in a JOIN?

```sql
SELECT * FROM employees e JOIN departments d ON e.dept_id = d.id;
-- Both tables have 'id' and 'name' columns
```

> [!warning]+ Answer
> The result has **duplicate column names** (id, id, name, name).
> In code this causes ambiguity errors.
> ✅ Always use aliases: `SELECT e.id, e.name, d.name AS dept_name`

---

### G28. What's the difference between WHERE 1=1 and WHERE 1=0?

> [!success]+ Answer
> - `WHERE 1=1` → Always true → returns ALL rows (used in dynamic SQL building)
> - `WHERE 1=0` → Always false → returns ZERO rows (used to copy table structure without data)
> ```sql
> CREATE TABLE t2 AS SELECT * FROM t1 WHERE 1=0;  -- empty copy of structure
> ```

---

### G29. ORDER BY in a subquery?

```sql
SELECT * FROM (SELECT * FROM employees ORDER BY salary DESC) t;
```

> [!warning]+ Answer
> **ORDER BY in a subquery is IGNORED** by most databases (MySQL, PostgreSQL).
> The outer query doesn't guarantee the order from the inner query.
> ✅ Always put ORDER BY in the **outermost query**.
> 
> Exception: When combined with LIMIT in the subquery, ORDER BY is respected.

---

### G30. Can WHERE reference a column from another table without a JOIN?

```sql
SELECT * FROM employees
WHERE department_id = (SELECT id FROM departments WHERE name = 'Engineering');
```

> [!success]+ Answer
> **YES — this is a subquery**, not a JOIN. The inner SELECT returns a value used by the outer WHERE.
> Works when subquery returns exactly ONE value (scalar subquery).

---

## 🔥 Section 7: Output Prediction (Interview Favorite)

### G31. What's the output?

```sql
SELECT 1 + '2';           -- ?
SELECT CONCAT(1, 2);      -- ?
SELECT 1 = 1;             -- ?
SELECT 1 = '1';           -- ?
SELECT NULL = NULL;        -- ?
SELECT '' IS NULL;         -- ?
```

> [!success]+ Answer (MySQL)
> | Expression | Result | Why |
> |-----------|--------|-----|
> | `1 + '2'` | **3** | MySQL auto-casts string to number |
> | `CONCAT(1, 2)` | **'12'** | Both cast to string, concatenated |
> | `1 = 1` | **1** | TRUE (1 in MySQL) |
> | `1 = '1'` | **1** | String '1' cast to number 1 |
> | `NULL = NULL` | **NULL** | NULL is never equal to anything |
> | `'' IS NULL` | **0** | Empty string is NOT NULL! They're different. |

---

### G32. What does this return?

```sql
SELECT * FROM employees ORDER BY salary DESC LIMIT 3, 2;
```

> [!success]+ Answer
> **Skips first 3, returns next 2.** MySQL `LIMIT offset, count` syntax.
> Same as `LIMIT 2 OFFSET 3`.
> Returns the **4th and 5th** highest salary employees.

---

## ✅ Gotcha Score Card

Count how many you got right WITHOUT looking at the answer:

| Score | Verdict |
|-------|---------|
| 28+ / 32 | 🏆 SQL master. You'll impress interviewers. |
| 22-27 / 32 | ✅ Strong. Review the ones you missed. |
| 15-21 / 32 | ⚠️ Decent but gaps. Re-read Foundations + this file. |
| < 15 / 32 | 🔴 Go back to 01-Foundations and 04-Visual-Thinking first. |

---

#sql #gotchas #tricky #interview #placement
