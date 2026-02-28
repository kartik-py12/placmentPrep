# 📝 SQL Fundamentals — Syntax Muscle Memory

---

## Execution Order (MEMORIZE THIS!)

```mermaid
flowchart TD
    A["1. FROM / JOIN"] --> B["2. WHERE"]
    B --> C["3. GROUP BY"]
    C --> D["4. HAVING"]
    D --> E["5. SELECT"]
    E --> F["6. DISTINCT"]
    F --> G["7. ORDER BY"]
    G --> H["8. LIMIT / OFFSET"]
    
    style A fill:#dc2626,color:#fff
    style E fill:#3b82f6,color:#fff
    style G fill:#22c55e,color:#000
```

> [!danger] **WHERE filters ROWS before grouping. HAVING filters GROUPS after grouping.** This is the #1 mistake.

---

## 1. SELECT Basics

```sql
-- All columns
SELECT * FROM employees;

-- Specific columns
SELECT name, salary, department FROM employees;

-- Aliasing
SELECT name AS employee_name, salary * 12 AS annual_salary FROM employees;

-- Distinct
SELECT DISTINCT department FROM employees;

-- Limit
SELECT * FROM employees LIMIT 10;          -- MySQL
SELECT * FROM employees LIMIT 10 OFFSET 20; -- skip 20, get 10
SELECT TOP 10 * FROM employees;            -- SQL Server
```

---

## 2. WHERE — Filtering

```sql
-- Comparison
SELECT * FROM employees WHERE salary > 50000;
SELECT * FROM employees WHERE department = 'Engineering';
SELECT * FROM employees WHERE salary BETWEEN 40000 AND 80000;
SELECT * FROM employees WHERE department IN ('HR', 'Sales', 'Engineering');

-- Pattern matching
SELECT * FROM employees WHERE name LIKE 'K%';    -- starts with K
SELECT * FROM employees WHERE name LIKE '%kumar';  -- ends with kumar
SELECT * FROM employees WHERE name LIKE '%art%';   -- contains art
SELECT * FROM employees WHERE name LIKE '_a%';     -- second char is 'a'

-- NULL handling
SELECT * FROM employees WHERE manager_id IS NULL;
SELECT * FROM employees WHERE manager_id IS NOT NULL;

-- AND / OR / NOT
SELECT * FROM employees 
WHERE department = 'Engineering' 
  AND salary > 50000 
  AND hire_date >= '2020-01-01';

SELECT * FROM employees
WHERE department = 'Sales' OR department = 'Marketing';
```

---

## 3. ORDER BY

```sql
SELECT * FROM employees ORDER BY salary DESC;                    -- highest first
SELECT * FROM employees ORDER BY department ASC, salary DESC;    -- multi-sort
SELECT * FROM employees ORDER BY hire_date DESC LIMIT 5;         -- 5 most recent
```

---

## 4. Aggregate Functions

```sql
SELECT COUNT(*) FROM employees;                    -- total rows
SELECT COUNT(DISTINCT department) FROM employees;  -- unique departments
SELECT SUM(salary) FROM employees;
SELECT AVG(salary) FROM employees;
SELECT MIN(salary), MAX(salary) FROM employees;
```

---

## 5. GROUP BY & HAVING

```sql
-- Count employees per department
SELECT department, COUNT(*) AS emp_count
FROM employees
GROUP BY department;

-- Average salary per department, only where avg > 50000
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;

-- Department with most employees
SELECT department, COUNT(*) AS cnt
FROM employees
GROUP BY department
ORDER BY cnt DESC
LIMIT 1;

-- Multiple aggregates
SELECT 
    department,
    COUNT(*) AS total,
    AVG(salary) AS avg_sal,
    MIN(salary) AS min_sal,
    MAX(salary) AS max_sal,
    SUM(salary) AS total_sal
FROM employees
GROUP BY department;
```

---

## 6. INSERT / UPDATE / DELETE

```sql
-- INSERT
INSERT INTO employees (name, email, salary, department)
VALUES ('Kartik', 'k@k.com', 60000, 'Engineering');

-- Insert multiple
INSERT INTO employees (name, salary) VALUES
    ('Alice', 50000),
    ('Bob', 55000),
    ('Charlie', 60000);

-- UPDATE
UPDATE employees SET salary = 70000 WHERE id = 1;
UPDATE employees SET salary = salary * 1.10 WHERE department = 'Engineering';

-- DELETE
DELETE FROM employees WHERE id = 1;
DELETE FROM employees WHERE department = 'Temp' AND hire_date < '2020-01-01';

-- TRUNCATE (delete ALL rows, faster, can't rollback)
TRUNCATE TABLE temp_logs;
```

---

## 7. String Functions

```sql
UPPER(name)                    -- 'KARTIK'
LOWER(name)                    -- 'kartik'
LENGTH(name)                   -- 6
CONCAT(first_name, ' ', last_name)  -- 'Kartik Kumar'
SUBSTRING(name, 1, 3)         -- 'Kar'
TRIM('  hello  ')             -- 'hello'
REPLACE(name, 'old', 'new')
LEFT(name, 3)                 -- 'Kar'
RIGHT(name, 3)                -- 'tik'
```

## 8. Date Functions

```sql
-- Current date/time
NOW()                          -- 2024-01-15 10:30:00
CURDATE() / CURRENT_DATE      -- 2024-01-15
CURTIME() / CURRENT_TIME      -- 10:30:00

-- Extract
YEAR(hire_date)                -- 2024
MONTH(hire_date)               -- 1
DAY(hire_date)                 -- 15

-- Difference
DATEDIFF(NOW(), hire_date)     -- days between
TIMESTAMPDIFF(MONTH, hire_date, NOW())  -- months between

-- Format
DATE_FORMAT(hire_date, '%Y-%m-%d')   -- MySQL
```

## 9. CASE WHEN (Conditional Logic)

```sql
SELECT name, salary,
    CASE
        WHEN salary >= 100000 THEN 'Senior'
        WHEN salary >= 60000 THEN 'Mid'
        ELSE 'Junior'
    END AS level
FROM employees;

-- Count by category
SELECT
    SUM(CASE WHEN salary >= 80000 THEN 1 ELSE 0 END) AS high_earners,
    SUM(CASE WHEN salary < 80000 THEN 1 ELSE 0 END) AS others
FROM employees;
```

---

## 10. CREATE TABLE & Constraints

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    salary DECIMAL(10, 2) DEFAULT 0,
    department_id INT,
    hire_date DATE DEFAULT CURRENT_DATE,
    FOREIGN KEY (department_id) REFERENCES departments(id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);
```

### Constraints
| Constraint | Purpose |
|-----------|---------|
| PRIMARY KEY | Unique + NOT NULL identifier |
| FOREIGN KEY | Reference to another table |
| UNIQUE | No duplicate values |
| NOT NULL | Can't be NULL |
| DEFAULT | Default value if not provided |
| CHECK | Custom validation (`CHECK (age >= 0)`) |

---

## 🔨 TYPE-IT Drill

### Drill: Write a query to get top 3 departments by average salary, only including departments with 5+ employees
<details><summary>Answer</summary>

```sql
SELECT department, AVG(salary) AS avg_salary, COUNT(*) AS emp_count
FROM employees
GROUP BY department
HAVING COUNT(*) >= 5
ORDER BY avg_salary DESC
LIMIT 3;
```
</details>

---

#sql #fundamentals #placement-arsenal
