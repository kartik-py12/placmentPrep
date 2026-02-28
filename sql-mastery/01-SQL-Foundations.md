# 🧱 SQL Foundations — Theory + Basics

> [!quote] 🎯 Goal
> After this file, you should be able to **explain every SQL concept in an interview** AND **write basic queries from memory**.

---

## 1. What is SQL?

> [!info] 🗣️ Interview Answer
> "SQL — Structured Query Language — is a declarative language used to manage and query relational databases. You tell the database **WHAT** data you want, not **HOW** to get it. The database engine optimizes the execution plan internally."

### SQL vs MySQL vs PostgreSQL

```mermaid
flowchart TD
    SQL["🔤 SQL<br/>The Language<br/>Standard specification"]:::blue
    SQL --> MySQL["🐬 MySQL<br/>Database Software<br/>Oracle-owned, popular"]:::green
    SQL --> PG["🐘 PostgreSQL<br/>Database Software<br/>Open-source, advanced"]:::purple
    SQL --> MSSQL["📊 SQL Server<br/>Database Software<br/>Microsoft"]:::red
    SQL --> SQLite["📱 SQLite<br/>Database Software<br/>Embedded, file-based"]:::amber

    classDef blue fill:#3b82f6,color:#fff,stroke:#1d4ed8,stroke-width:2px
    classDef green fill:#22c55e,color:#000,stroke:#16a34a,stroke-width:2px
    classDef purple fill:#8b5cf6,color:#fff,stroke:#6d28d9,stroke-width:2px
    classDef red fill:#ef4444,color:#fff,stroke:#dc2626,stroke-width:2px
    classDef amber fill:#f59e0b,color:#000,stroke:#d97706,stroke-width:2px
```

---

## 2. ⭐ SQL Execution Order (MOST IMPORTANT)

> [!danger] 🔴 Memorize This
> This is the **#1 reason** people write wrong queries. SQL does NOT execute in the order you write it.

### Written Order vs Execution Order

```mermaid
flowchart TD
    subgraph "📝 How You WRITE It"
        direction TB
        W1["SELECT"]:::write
        W2["FROM"]:::write
        W3["WHERE"]:::write
        W4["GROUP BY"]:::write
        W5["HAVING"]:::write
        W6["ORDER BY"]:::write
        W7["LIMIT"]:::write
    end

    subgraph "⚡ How SQL EXECUTES It"
        direction TB
        E1["1️⃣ FROM / JOIN<br/>Pick the tables"]:::exec1
        --> E2["2️⃣ WHERE<br/>Filter rows"]:::exec2
        --> E3["3️⃣ GROUP BY<br/>Make groups"]:::exec3
        --> E4["4️⃣ HAVING<br/>Filter groups"]:::exec4
        --> E5["5️⃣ SELECT<br/>Pick columns"]:::exec5
        --> E6["6️⃣ DISTINCT<br/>Remove dupes"]:::exec6
        --> E7["7️⃣ ORDER BY<br/>Sort"]:::exec7
        --> E8["8️⃣ LIMIT / OFFSET<br/>Pagination"]:::exec8
    end

    classDef write fill:#6b7280,color:#fff
    classDef exec1 fill:#3b82f6,color:#fff
    classDef exec2 fill:#ef4444,color:#fff
    classDef exec3 fill:#f59e0b,color:#000
    classDef exec4 fill:#f97316,color:#000
    classDef exec5 fill:#22c55e,color:#000
    classDef exec6 fill:#14b8a6,color:#000
    classDef exec7 fill:#8b5cf6,color:#fff
    classDef exec8 fill:#ec4899,color:#fff
```

> [!warning] 💡 Why This Matters
> - You can't use a column **alias** in WHERE (SELECT hasn't run yet!)
> - You CAN use a column alias in ORDER BY (it runs after SELECT)
> - HAVING filters **groups**, WHERE filters **rows** — because WHERE runs before GROUP BY

```sql
-- ❌ WRONG — alias not available in WHERE
SELECT salary * 12 AS annual_salary
FROM employees
WHERE annual_salary > 500000;  -- ERROR!

-- ✅ CORRECT — repeat the expression
SELECT salary * 12 AS annual_salary
FROM employees
WHERE salary * 12 > 500000;

-- ✅ ALSO CORRECT — alias works in ORDER BY
SELECT salary * 12 AS annual_salary
FROM employees
ORDER BY annual_salary DESC;
```

---

## 3. DDL / DML / DCL / TCL

> [!info] 🗣️ Interview Answer
> "SQL commands are categorized into DDL for structure, DML for data manipulation, DCL for permissions, and TCL for transaction control."

```mermaid
flowchart LR
    subgraph DDL["🏗️ DDL — Data Definition"]
        D1["CREATE"]
        D2["ALTER"]
        D3["DROP"]
        D4["TRUNCATE"]
        D5["RENAME"]
    end
    
    subgraph DML["📝 DML — Data Manipulation"]
        M1["SELECT"]
        M2["INSERT"]
        M3["UPDATE"]
        M4["DELETE"]
    end
    
    subgraph DCL["🔐 DCL — Data Control"]
        C1["GRANT"]
        C2["REVOKE"]
    end
    
    subgraph TCL["🔄 TCL — Transaction Control"]
        T1["COMMIT"]
        T2["ROLLBACK"]
        T3["SAVEPOINT"]
    end

    style DDL fill:#3b82f6,color:#fff
    style DML fill:#22c55e,color:#000
    style DCL fill:#ef4444,color:#fff
    style TCL fill:#f59e0b,color:#000
```

### Critical Comparison: DELETE vs TRUNCATE vs DROP

| Feature | `DELETE` | `TRUNCATE` | `DROP` |
|---------|----------|------------|--------|
| What it does | Removes **specific rows** | Removes **all rows** | Removes **entire table** |
| WHERE clause? | ✅ Yes | ❌ No | ❌ N/A |
| Can rollback? | ✅ Yes (logged) | ⚠️ Depends on DB | ❌ No |
| Speed | 🐢 Slow (row by row) | ⚡ Fast (deallocate pages) | ⚡ Fast |
| Auto-increment | Keeps counter | Resets counter | N/A |
| Triggers fire? | ✅ Yes | ❌ No | ❌ No |
| Table structure | Preserved | Preserved | **Destroyed** |

```sql
DELETE FROM employees WHERE dept = 'Sales';  -- Remove Sales employees
TRUNCATE TABLE temp_logs;                     -- Empty entire table, keep structure
DROP TABLE temp_logs;                         -- Nuke the table completely
```

---

## 4. Data Types (MySQL)

> [!tip] 💡 Interview Tip
> You don't need to memorize ALL data types. Know the common ones and **when to choose which**.

### Numeric

| Type | Size | Range | Use When |
|------|------|-------|----------|
| `INT` | 4 bytes | -2.1B to 2.1B | IDs, counts, age |
| `BIGINT` | 8 bytes | ±9.2 quintillion | Large IDs, timestamps |
| `DECIMAL(p,s)` | Variable | Exact precision | 💰 **Money, financial data** |
| `FLOAT` | 4 bytes | ~7 decimal digits | Scientific data (approx OK) |
| `BOOLEAN` | 1 byte | 0 or 1 | Flags (is_active, is_deleted) |

> [!danger] 🔴 Never Use FLOAT for Money
> `FLOAT` has rounding errors: `0.1 + 0.2 = 0.30000000000000004`
> Always use `DECIMAL(10,2)` for money!

### String

| Type | Max Size | Use When |
|------|----------|----------|
| `VARCHAR(n)` | Up to 65,535 | Variable-length strings (name, email) |
| `CHAR(n)` | 255 | Fixed-length (country codes, status codes) |
| `TEXT` | 65,535 | Long text (descriptions, comments) |
| `ENUM('a','b','c')` | Predefined set | Limited fixed options (status, role) |

> [!info] 💡 `CHAR` vs `VARCHAR`
> - `CHAR(10)` stores "Hi" as `"Hi        "` (padded to 10) — faster for fixed-length
> - `VARCHAR(10)` stores "Hi" as `"Hi"` (only 2 chars + length byte) — saves space

### Date/Time

| Type | Format | Example |
|------|--------|---------|
| `DATE` | YYYY-MM-DD | `2026-02-28` |
| `TIME` | HH:MM:SS | `14:30:00` |
| `DATETIME` | YYYY-MM-DD HH:MM:SS | `2026-02-28 14:30:00` |
| `TIMESTAMP` | Same format | Auto-converts to UTC (timezone aware) |

---

## 5. Constraints

> [!info] 🗣️ Interview Answer
> "Constraints are rules enforced on table columns to maintain data integrity. They ensure the data follows business rules at the database level."

| Constraint | What it does | Example |
|------------|-------------|---------|
| `PRIMARY KEY` | Unique + NOT NULL. One per table. | `id INT PRIMARY KEY` |
| `FOREIGN KEY` | References PK of another table | `REFERENCES departments(id)` |
| `NOT NULL` | Column can't be NULL | `name VARCHAR(100) NOT NULL` |
| `UNIQUE` | No duplicate values (NULLs allowed) | `email VARCHAR(255) UNIQUE` |
| `DEFAULT` | Default value if none provided | `status VARCHAR(20) DEFAULT 'active'` |
| `CHECK` | Custom condition | `CHECK (age >= 18)` |
| `AUTO_INCREMENT` | Auto-generate sequential numbers | `id INT AUTO_INCREMENT` |

### Complete CREATE TABLE Example

```sql
CREATE TABLE employees (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    email       VARCHAR(255) UNIQUE NOT NULL,
    department  VARCHAR(50) DEFAULT 'General',
    salary      DECIMAL(10, 2) CHECK (salary > 0),
    hire_date   DATE NOT NULL,
    manager_id  INT,
    is_active   BOOLEAN DEFAULT TRUE,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (manager_id) REFERENCES employees(id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);
```

### Foreign Key Actions

```mermaid
flowchart TD
    FK["Foreign Key Actions<br/>What happens when parent row is deleted/updated?"]:::blue
    FK --> C["CASCADE<br/>Delete/update child too"]:::green
    FK --> SN["SET NULL<br/>Set FK to NULL"]:::amber
    FK --> R["RESTRICT<br/>Block the operation"]:::red
    FK --> SD["SET DEFAULT<br/>Set FK to default"]:::purple
    FK --> NA["NO ACTION<br/>Same as RESTRICT"]:::gray

    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
    classDef purple fill:#8b5cf6,color:#fff
    classDef gray fill:#6b7280,color:#fff
```

---

## 6. Keys Deep Dive

```mermaid
flowchart TD
    SK["🔑 Super Key<br/>Any set that uniquely identifies<br/>id, id+name, email"]:::blue
    --> CK["🗝️ Candidate Key<br/>Minimal super key<br/>id, email"]:::green
    --> PK["⭐ Primary Key<br/>Chosen candidate key<br/>id"]:::red
    
    CK --> AK["🔓 Alternate Key<br/>Non-chosen candidate keys<br/>email"]:::purple
    
    FK["🔗 Foreign Key<br/>References another table's PK<br/>dept_id → departments.id"]:::amber

    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef red fill:#ef4444,color:#fff
    classDef purple fill:#8b5cf6,color:#fff
    classDef amber fill:#f59e0b,color:#000
```

> [!info] 🗣️ Interview Answer (Natural vs Surrogate Key)
> "A **natural key** uses real-world data (like email or SSN) as the primary key. A **surrogate key** is an artificial auto-generated value (like auto-increment ID). 
> 
> **Surrogate keys are preferred** because:
> 1. Natural keys can change (user changes email)
> 2. Surrogate keys are smaller (INT vs VARCHAR) → faster JOINs
> 3. No business logic dependency"

---

## 7. NULL Handling

> [!danger] ⚠️ NULL is NOT empty string, NOT zero, NOT false
> NULL = **unknown/missing value**. It's its own thing.

### NULL Gotchas

**📋 The Data:**

<table>
<tr><th>id</th><th>name</th><th>manager_id</th></tr>
<tr><td>1</td><td>Amit</td><td>5</td></tr>
<tr><td>2</td><td>Priya</td><td>1</td></tr>
<tr style="background:#f59e0b20"><td>3</td><td>Karan</td><td><b>NULL</b> ← CEO</td></tr>
<tr style="background:#f59e0b20"><td>4</td><td>Neha</td><td><b>NULL</b> ← no manager</td></tr>
</table>

> [!danger] ❌ `WHERE manager_id = NULL` → Returns **NOTHING**
> NULL = NULL is NOT true — it's NULL! (unknown compared to unknown = unknown)

> [!success] ✅ `WHERE manager_id IS NULL` → Returns **Karan, Neha**
> `IS NULL` is the **ONLY** way to check for NULL

```sql
-- ❌ This does NOT work
SELECT * FROM employees WHERE manager_id = NULL;     -- Returns NOTHING
SELECT * FROM employees WHERE manager_id != NULL;    -- Returns NOTHING

-- ✅ Use IS NULL / IS NOT NULL
SELECT * FROM employees WHERE manager_id IS NULL;    -- ✅ Correct
SELECT * FROM employees WHERE manager_id IS NOT NULL; -- ✅ Correct
```

### NULL in Operations
```sql
NULL + 5        = NULL    -- Any arithmetic with NULL = NULL
NULL = NULL     = NULL    -- NOT true! NULL is not equal to itself
NULL != NULL    = NULL    -- Also not true!
NULL AND TRUE   = NULL
NULL OR TRUE    = TRUE    -- Only case where NULL doesn't "win"
```

### COALESCE & IFNULL
```sql
-- COALESCE: Returns first non-NULL value
SELECT COALESCE(phone, email, 'No contact') AS contact FROM users;

-- IFNULL (MySQL specific): Replace NULL with default
SELECT IFNULL(manager_id, 0) FROM employees;

-- NULLIF: Returns NULL if two values are equal
SELECT NULLIF(salary, 0);  -- Returns NULL if salary is 0
```

---

## 8. Basic Query Building Blocks

### SELECT + FROM
```sql
-- Select specific columns
SELECT name, salary FROM employees;

-- Select all columns (avoid in production!)
SELECT * FROM employees;

-- Aliases
SELECT 
    name AS employee_name,
    salary * 12 AS annual_salary
FROM employees;
```

### WHERE (Filtering Rows)
```sql
-- Comparison operators
SELECT * FROM employees WHERE salary > 50000;
SELECT * FROM employees WHERE department = 'Engineering';
SELECT * FROM employees WHERE hire_date >= '2025-01-01';

-- AND / OR / NOT
SELECT * FROM employees 
WHERE department = 'Engineering' AND salary > 60000;

SELECT * FROM employees 
WHERE department = 'Engineering' OR department = 'Design';

-- IN (cleaner than multiple ORs)
SELECT * FROM employees 
WHERE department IN ('Engineering', 'Design', 'Product');

-- BETWEEN (inclusive on both sides!)
SELECT * FROM employees 
WHERE salary BETWEEN 50000 AND 80000;
-- Same as: salary >= 50000 AND salary <= 80000

-- LIKE (pattern matching)
SELECT * FROM employees WHERE name LIKE 'A%';     -- Starts with A
SELECT * FROM employees WHERE name LIKE '%kumar';  -- Ends with kumar
SELECT * FROM employees WHERE name LIKE '%raj%';   -- Contains raj
SELECT * FROM employees WHERE name LIKE '_a%';     -- 2nd char is 'a'
-- % = any number of chars, _ = exactly one char

-- IS NULL
SELECT * FROM employees WHERE manager_id IS NULL;
```

### ORDER BY
```sql
-- Ascending (default)
SELECT * FROM employees ORDER BY salary;
SELECT * FROM employees ORDER BY salary ASC;

-- Descending
SELECT * FROM employees ORDER BY salary DESC;

-- Multiple columns
SELECT * FROM employees 
ORDER BY department ASC, salary DESC;

-- By column position (not recommended but asked in interviews)
SELECT name, salary FROM employees ORDER BY 2 DESC;
-- Orders by 2nd column (salary)
```

### LIMIT + OFFSET (Pagination)
```sql
-- First 10 rows
SELECT * FROM employees ORDER BY salary DESC LIMIT 10;

-- Skip first 10, get next 10 (page 2)
SELECT * FROM employees ORDER BY salary DESC LIMIT 10 OFFSET 10;

-- MySQL shorthand
SELECT * FROM employees ORDER BY salary DESC LIMIT 10, 10;
-- LIMIT offset, count
```

---

## 9. Aggregate Functions

> [!info] 🗣️ Interview Answer
> "Aggregate functions operate on a **set of rows** and return a **single value**. They're used with GROUP BY to get summaries per group."

| Function | Does | NULL handling |
|----------|------|---------------|
| `COUNT(*)` | Count all rows | Counts NULLs too |
| `COUNT(col)` | Count non-NULL values | ⚠️ Skips NULLs |
| `SUM(col)` | Sum of values | Ignores NULLs |
| `AVG(col)` | Average | Ignores NULLs (⚠️ affects result!) |
| `MIN(col)` | Minimum value | Ignores NULLs |
| `MAX(col)` | Maximum value | Ignores NULLs |

### 📊 Visualize: How Aggregates Work on Data

<table>
<tr><th>name</th><th>department</th><th>salary</th></tr>
<tr><td>Amit</td><td>Engineering</td><td>80,000</td></tr>
<tr><td>Priya</td><td>Design</td><td>60,000</td></tr>
<tr><td>Rahul</td><td>Engineering</td><td>70,000</td></tr>
<tr><td>Neha</td><td>Design</td><td>65,000</td></tr>
<tr><td>Karan</td><td>Engineering</td><td>90,000</td></tr>
<tr><td>Sneha</td><td>Marketing</td><td>55,000</td></tr>
</table>

> [!example] 🔧 `SELECT COUNT(*), AVG(salary), MAX(salary) FROM employees;`
> All 6 rows collapse into **ONE**:
> 
> | Aggregate | Calculation | Result |
> |-----------|-------------|--------|
> | `COUNT(*)` | count all rows | **6** |
> | `AVG(salary)` | (80+60+70+65+90+55)K ÷ 6 | **70,000** |
> | `MAX(salary)` | highest value | **90,000** |

> [!warning] ⚠️ COUNT(*) vs COUNT(column)
> ```sql
> -- Table: [100, 200, NULL, 400, NULL]
> SELECT COUNT(*)       -- Returns 5 (counts all rows)
> SELECT COUNT(salary)  -- Returns 3 (skips NULLs!)
> ```

### GROUP BY + HAVING

 > [!important] 🧩 Visualize GROUP BY as a Sorting Machine
> Imagine dumping all rows onto a table, then **physically pushing rows into piles** based on one column. Each pile becomes ONE output row.

**📋 Starting data (6 rows):**

<table>
<tr><th>name</th><th>department</th><th>salary</th></tr>
<tr><td>Amit</td><td style="background:#3b82f620">Engineering</td><td>80,000</td></tr>
<tr><td>Priya</td><td style="background:#f59e0b20">Design</td><td>60,000</td></tr>
<tr><td>Rahul</td><td style="background:#3b82f620">Engineering</td><td>70,000</td></tr>
<tr><td>Neha</td><td style="background:#f59e0b20">Design</td><td>65,000</td></tr>
<tr><td>Karan</td><td style="background:#3b82f620">Engineering</td><td>90,000</td></tr>
<tr><td>Sneha</td><td style="background:#8b5cf620">Marketing</td><td>55,000</td></tr>
</table>

> [!info]+ 🗂️ Pile 1: Engineering (blue rows)
> | name | salary |
> |------|--------|
> | Amit | 80,000 |
> | Rahul | 70,000 |
> | Karan | 90,000 |
> 
> 📦 COUNT = 3 · 💰 SUM = 240,000 · 📊 AVG = 80,000 · ⬆️ MAX = 90,000

> [!tip]+ 🗂️ Pile 2: Design (yellow rows)
> | name | salary |
> |------|--------|
> | Priya | 60,000 |
> | Neha | 65,000 |
> 
> 📦 COUNT = 2 · 💰 SUM = 125,000 · 📊 AVG = 62,500 · ⬆️ MAX = 65,000

> [!abstract]+ 🗂️ Pile 3: Marketing (purple rows)
> | name | salary |
> |------|--------|
> | Sneha | 55,000 |
> 
> 📦 COUNT = 1 · 💰 SUM = 55,000 · 📊 AVG = 55,000 · ⬆️ MAX = 55,000

**Each pile COLLAPSES into one row → 3 output rows**

> [!warning] 🔴 The GROUP BY Rule
> After GROUP BY, you can ONLY select:
> 1. The column(s) you grouped by
> 2. Aggregate functions (COUNT, SUM, AVG, MAX, MIN)
>
> `SELECT name, department, COUNT(*)` → ❌ ERROR! Which name from the pile?

```sql
-- Average salary per department
SELECT 
    department,
    COUNT(*) AS emp_count,
    AVG(salary) AS avg_salary,
    MAX(salary) AS max_salary
FROM employees
GROUP BY department;
```

**Output (the collapsed piles):**
| department | emp_count | avg_salary | max_salary |
|-----------|-----------|-----------|------------|
| Engineering | 3 | 80000 | 90000 |
| Design | 2 | 62500 | 65000 |
| Marketing | 1 | 55000 | 55000 |

```sql
-- Only departments with avg salary > 60000
SELECT 
    department,
    AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 60000;
-- ⚠️ Can't use alias in HAVING in most databases
-- ⚠️ WHERE filters rows BEFORE grouping
-- ⚠️ HAVING filters groups AFTER grouping
```

### WHERE vs HAVING — Visual

```mermaid
flowchart LR
    A["All Rows<br/>1000 rows"]:::gray
    -->|"WHERE salary > 30000<br/>filters individual rows"| B["Filtered Rows<br/>600 rows"]:::blue
    -->|"GROUP BY department"| C["Groups<br/>5 departments"]:::green
    -->|"HAVING COUNT > 50<br/>filters groups"| D["Final Groups<br/>3 departments"]:::red

    classDef gray fill:#6b7280,color:#fff
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef red fill:#ef4444,color:#fff
```

> [!tip] 🔍 Step-by-Step Data Walkthrough: WHERE + GROUP BY + HAVING

**Problem: "Departments with more than 1 employee earning above 55000"**

> [!abstract]+ 📋 STEP 1 — START: All 6 rows
> <table>
> <tr><th>name</th><th>department</th><th>salary</th><th></th></tr>
> <tr><td>Amit</td><td>Engineering</td><td>80,000</td><td></td></tr>
> <tr><td>Priya</td><td>Design</td><td>60,000</td><td></td></tr>
> <tr><td>Rahul</td><td>Engineering</td><td>70,000</td><td></td></tr>
> <tr><td>Neha</td><td>Design</td><td>65,000</td><td></td></tr>
> <tr><td>Karan</td><td>Engineering</td><td>90,000</td><td></td></tr>
> <tr><td>Sneha</td><td>Marketing</td><td>55,000</td><td></td></tr>
> </table>

> [!warning]+ 📋 STEP 2 — `WHERE salary > 55000` (bouncer removes rows)
> <table>
> <tr><th>name</th><th>department</th><th>salary</th><th>status</th></tr>
> <tr style="background:#22c55e20"><td>Amit</td><td>Engineering</td><td>80,000</td><td>✅ kept</td></tr>
> <tr style="background:#22c55e20"><td>Priya</td><td>Design</td><td>60,000</td><td>✅ kept</td></tr>
> <tr style="background:#22c55e20"><td>Rahul</td><td>Engineering</td><td>70,000</td><td>✅ kept</td></tr>
> <tr style="background:#22c55e20"><td>Neha</td><td>Design</td><td>65,000</td><td>✅ kept</td></tr>
> <tr style="background:#22c55e20"><td>Karan</td><td>Engineering</td><td>90,000</td><td>✅ kept</td></tr>
> <tr style="background:#ef444430"><td><s>Sneha</s></td><td><s>Marketing</s></td><td><s>55,000</s></td><td>❌ GONE (55000 is NOT > 55000)</td></tr>
> </table>
> 
> **→ 5 rows remain**

> [!info]+ 📋 STEP 3 — `GROUP BY department` (make piles from remaining 5 rows)
> 
> > [!example] 🗂️ Engineering pile (3 members)
> > Amit, Rahul, Karan
> 
> > [!example] 🗂️ Design pile (2 members)
> > Priya, Neha
> 
> ⚠️ Marketing has **0 left** (Sneha was removed by WHERE) → no pile!

> [!danger]+ 📋 STEP 4 — `HAVING COUNT(*) > 1` (inspect piles)
> 
> | Pile | COUNT | > 1? | Verdict |
> |------|-------|------|---------|
> | Engineering | 3 | ✅ Yes | **KEPT** |
> | Design | 2 | ✅ Yes | **KEPT** |

> [!success]+ 📋 FINAL OUTPUT
> | department | emp_count |
> |------------|-----------|
> | Engineering | 3 |
> | Design | 2 |

```sql
-- The query that does all that:
SELECT department, COUNT(*) AS emp_count
FROM employees
WHERE salary > 55000
GROUP BY department
HAVING COUNT(*) > 1;
```

> [!danger] 🔑 WHERE vs HAVING Decision Rule
> - **"employees with salary > 50000"** → WHERE (filtering individual rows)
> - **"departments with count > 5"** → HAVING (filtering groups)
> - **"departments where AVG salary > 70000"** → HAVING (needs aggregation)

---

## 10. INSERT / UPDATE / DELETE

### INSERT
```sql
-- Single row
INSERT INTO employees (name, email, salary, department)
VALUES ('Rahul Kumar', 'rahul@email.com', 55000, 'Engineering');

-- Multiple rows
INSERT INTO employees (name, email, salary, department)
VALUES 
    ('Priya Sharma', 'priya@email.com', 60000, 'Design'),
    ('Amit Singh', 'amit@email.com', 70000, 'Engineering'),
    ('Neha Gupta', 'neha@email.com', 65000, 'Product');

-- Insert from another table
INSERT INTO archive_employees 
SELECT * FROM employees WHERE is_active = FALSE;
```

### UPDATE
```sql
-- Update specific rows
UPDATE employees 
SET salary = salary * 1.10  -- 10% raise
WHERE department = 'Engineering';

-- Update multiple columns
UPDATE employees 
SET salary = 75000, department = 'Senior Engineering'
WHERE id = 42;

-- ⚠️ ALWAYS use WHERE! Without it, updates ALL rows!
UPDATE employees SET is_active = FALSE;  -- 💀 Updates EVERYONE
```

### DELETE
```sql
-- Delete specific rows
DELETE FROM employees WHERE id = 42;

-- Delete with condition
DELETE FROM employees 
WHERE is_active = FALSE AND hire_date < '2020-01-01';

-- ⚠️ ALWAYS use WHERE! Without it, deletes ALL rows!
DELETE FROM employees;  -- 💀 Deletes EVERYONE
```

---

## 11. ALTER TABLE

```sql
-- Add column
ALTER TABLE employees ADD COLUMN phone VARCHAR(15);

-- Drop column
ALTER TABLE employees DROP COLUMN phone;

-- Modify column type
ALTER TABLE employees MODIFY COLUMN name VARCHAR(200);

-- Rename column
ALTER TABLE employees RENAME COLUMN name TO full_name;

-- Add constraint
ALTER TABLE employees ADD CONSTRAINT unique_email UNIQUE (email);

-- Drop constraint
ALTER TABLE employees DROP INDEX unique_email;
```

---

## 12. String Functions (Commonly Asked)

```sql
SELECT 
    UPPER('hello')              AS upper_case,       -- 'HELLO'
    LOWER('HELLO')              AS lower_case,       -- 'hello'
    LENGTH('Hello')             AS len,              -- 5
    TRIM('  Hello  ')           AS trimmed,          -- 'Hello'
    SUBSTRING('Hello World', 1, 5) AS sub,           -- 'Hello'
    CONCAT('Hello', ' ', 'World') AS combined,       -- 'Hello World'
    REPLACE('Hello', 'l', 'r')  AS replaced,         -- 'Herro'
    REVERSE('Hello')            AS reversed,         -- 'olleH'
    LEFT('Hello', 3)            AS left3,            -- 'Hel'
    RIGHT('Hello', 3)           AS right3;           -- 'llo'
```

---

## 13. Date Functions (Commonly Asked)

```sql
SELECT
    NOW()                                   AS current_datetime,
    CURDATE()                               AS today,
    YEAR('2026-02-28')                      AS yr,          -- 2026
    MONTH('2026-02-28')                     AS mon,         -- 2
    DAY('2026-02-28')                       AS dy,          -- 28
    DATEDIFF('2026-03-01', '2026-02-28')    AS diff_days,   -- 1
    DATE_ADD('2026-02-28', INTERVAL 7 DAY)  AS next_week,   -- 2026-03-07
    DATE_SUB('2026-02-28', INTERVAL 1 MONTH) AS last_month, -- 2026-01-28
    DATE_FORMAT('2026-02-28', '%d-%m-%Y')    AS formatted;  -- 28-02-2026
```

---

## 14. CASE WHEN (SQL's IF-ELSE)

> [!example] 📊 Visualize: CASE WHEN transforms each row
> <table>
> <tr><th>name</th><th>salary</th><th>CASE checks…</th><th>salary_tier</th></tr>
> <tr><td>Amit</td><td>120,000</td><td>120K ≥ 100K? <b>YES →</b></td><td style="background:#22c55e30">🟢 High</td></tr>
> <tr><td>Karan</td><td>90,000</td><td>90K ≥ 100K? NO → 90K ≥ 50K? <b>YES →</b></td><td style="background:#f59e0b30">🟡 Medium</td></tr>
> <tr><td>Sneha</td><td>35,000</td><td>35K ≥ 100K? NO → 35K ≥ 50K? NO → <b>ELSE →</b></td><td style="background:#ef444430">🔴 Low</td></tr>
> </table>
>
> It's an IF-ELSE running on **every row**, adding a new column.

```sql
SELECT 
    name,
    salary,
    CASE 
        WHEN salary >= 100000 THEN '🟢 High'
        WHEN salary >= 50000  THEN '🟡 Medium'
        ELSE '🔴 Low'
    END AS salary_tier
FROM employees;

-- Used in aggregation (pivot-like)
SELECT 
    department,
    COUNT(CASE WHEN salary >= 70000 THEN 1 END) AS high_earners,
    COUNT(CASE WHEN salary < 70000  THEN 1 END) AS regular_earners
FROM employees
GROUP BY department;
```

---

## ⌨️ TYPE-IT Drill

> [!warning] 🚫 No Copy-Paste
> Open MySQL Workbench / DBeaver / LeetCode and TYPE these from memory:

1. **Create a table** `students` with id (PK, auto-increment), name (not null), email (unique), gpa (decimal, check > 0), enrolled_date (date, default today)
2. **Insert 3 students**
3. **Update** all students with GPA < 3.0 → set a column `status = 'probation'`
4. **Select** students enrolled in the last 6 months, ordered by GPA descending
5. **Count** students per status, only show statuses with more than 5 students

<details><summary>✅ Answers</summary>

```sql
-- 1
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    gpa DECIMAL(3,2) CHECK (gpa > 0),
    enrolled_date DATE DEFAULT (CURRENT_DATE),
    status VARCHAR(20) DEFAULT 'active'
);

-- 2
INSERT INTO students (name, email, gpa) VALUES
    ('Rahul', 'rahul@email.com', 3.5),
    ('Priya', 'priya@email.com', 2.8),
    ('Amit', 'amit@email.com', 3.9);

-- 3
UPDATE students SET status = 'probation' WHERE gpa < 3.0;

-- 4
SELECT * FROM students 
WHERE enrolled_date >= DATE_SUB(CURDATE(), INTERVAL 6 MONTH)
ORDER BY gpa DESC;

-- 5
SELECT status, COUNT(*) AS cnt 
FROM students 
GROUP BY status 
HAVING COUNT(*) > 5;
```
</details>

---

## 🗣️ Theory Quick-Fire (Speak These Out Loud)

| Question | Your Answer Should Be... |
|----------|------------------------|
| What is a database? | Organized collection of structured data stored electronically, managed by a DBMS. |
| RDBMS vs DBMS? | RDBMS stores data in tables with relationships (FK). DBMS is broader (includes file-based). |
| What is a schema? | Blueprint/structure of a database — tables, columns, types, relationships. |
| What is a constraint? | Rules enforced on columns to maintain data integrity (PK, FK, NOT NULL, UNIQUE, CHECK). |
| What is normalization? | Organizing data to reduce redundancy and improve integrity by splitting into related tables. |
| SQL execution order? | FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT |
| NULL = NULL? | NO. NULL is unknown. NULL compared to anything is NULL, not TRUE. Use IS NULL. |

---

#sql #foundations #theory #placement
