# 🔗 Joins & Subqueries

---

## Join Types — Visual

```mermaid
flowchart LR
    subgraph "INNER JOIN"
        A1["Only matching rows<br/>from BOTH tables"]
    end
    subgraph "LEFT JOIN"
        A2["ALL from left<br/>+ matching from right<br/>NULL if no match"]
    end
    subgraph "RIGHT JOIN"
        A3["ALL from right<br/>+ matching from left"]
    end
    subgraph "FULL OUTER JOIN"
        A4["ALL from both<br/>NULL where no match"]
    end
    subgraph "CROSS JOIN"
        A5["Every row × Every row<br/>(Cartesian product)"]
    end
    
    style A1 fill:#22c55e,color:#000
    style A2 fill:#3b82f6,color:#fff
    style A3 fill:#7c3aed,color:#fff
    style A4 fill:#dc2626,color:#fff
    style A5 fill:#eab308,color:#000
```

---

## 1. INNER JOIN

Returns only rows where there's a match in BOTH tables.

```sql
SELECT e.name, e.salary, d.department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.id;

-- With condition
SELECT e.name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.id
WHERE e.salary > 50000;
```

## 2. LEFT JOIN (LEFT OUTER JOIN)

Returns ALL rows from left table + matching from right. NULL if no match.

```sql
-- All employees, even those without a department
SELECT e.name, d.department_name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id;

-- Find employees WITHOUT a department
SELECT e.name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
WHERE d.id IS NULL;
```

## 3. RIGHT JOIN

All from right table + matching from left.

```sql
-- All departments, even empty ones
SELECT d.department_name, e.name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;
```

## 4. FULL OUTER JOIN

All rows from both tables.

```sql
-- MySQL doesn't support FULL OUTER JOIN directly — use UNION
SELECT e.name, d.department_name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
UNION
SELECT e.name, d.department_name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;
```

## 5. SELF JOIN

Join a table with itself.

```sql
-- Find employees and their managers
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;

-- Find employees earning more than their manager
SELECT e.name AS employee, e.salary, m.name AS manager, m.salary AS mgr_salary
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

## 6. CROSS JOIN

Every combination (Cartesian product). Rarely used, but know it.

```sql
SELECT s.size, c.color
FROM sizes s
CROSS JOIN colors c;
-- 3 sizes × 4 colors = 12 rows
```

## 7. Multi-table Joins

```sql
SELECT 
    e.name,
    d.department_name,
    p.project_name,
    m.name AS manager
FROM employees e
JOIN departments d ON e.department_id = d.id
JOIN projects p ON e.project_id = p.id
LEFT JOIN employees m ON e.manager_id = m.id
WHERE d.department_name = 'Engineering'
ORDER BY e.salary DESC;
```

---

## 8. Subqueries

### In WHERE

```sql
-- Employees earning more than average
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Employees in Engineering department
SELECT name FROM employees
WHERE department_id IN (
    SELECT id FROM departments WHERE department_name = 'Engineering'
);

-- Employees who have placed at least one order
SELECT name FROM employees
WHERE id IN (SELECT DISTINCT employee_id FROM orders);
```

### In FROM (Derived Table)

```sql
-- Average salary per department, then filter
SELECT dept_avg.department, dept_avg.avg_sal
FROM (
    SELECT department, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY department
) AS dept_avg
WHERE dept_avg.avg_sal > 60000;
```

### In SELECT (Scalar Subquery)

```sql
SELECT name, salary,
    (SELECT AVG(salary) FROM employees) AS company_avg,
    salary - (SELECT AVG(salary) FROM employees) AS diff_from_avg
FROM employees;
```

### Correlated Subquery

```sql
-- Employees earning more than their department's average
SELECT e.name, e.salary, e.department
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary) 
    FROM employees e2 
    WHERE e2.department = e.department
);

-- Nth highest salary
SELECT DISTINCT salary
FROM employees e1
WHERE N - 1 = (
    SELECT COUNT(DISTINCT salary) 
    FROM employees e2 
    WHERE e2.salary > e1.salary
);
```

### EXISTS vs IN

```sql
-- EXISTS (usually faster for large subquery results)
SELECT d.department_name
FROM departments d
WHERE EXISTS (
    SELECT 1 FROM employees e WHERE e.department_id = d.id
);

-- NOT EXISTS (departments with no employees)
SELECT d.department_name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1 FROM employees e WHERE e.department_id = d.id
);
```

> [!tip] **EXISTS** stops at first match (short-circuits). **IN** builds full result set. EXISTS is usually faster when the subquery returns many rows.

---

## 9. Set Operations

```sql
-- UNION (remove duplicates)
SELECT name FROM employees
UNION
SELECT name FROM contractors;

-- UNION ALL (keep duplicates — faster)
SELECT name FROM employees
UNION ALL
SELECT name FROM contractors;

-- INTERSECT (common rows)
SELECT name FROM employees
INTERSECT
SELECT name FROM contractors;

-- EXCEPT / MINUS (in left but not in right)
SELECT name FROM employees
EXCEPT
SELECT name FROM contractors;
```

---

## 🔨 TYPE-IT Drills

### Drill 1: Find employees earning more than their department average
<details><summary>Answer</summary>

```sql
SELECT e.name, e.salary, e.department
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department = e.department
);
```
</details>

### Drill 2: Find departments with no employees (using LEFT JOIN)
<details><summary>Answer</summary>

```sql
SELECT d.department_name
FROM departments d
LEFT JOIN employees e ON e.department_id = d.id
WHERE e.id IS NULL;
```
</details>

### Drill 3: Second highest salary
<details><summary>Answer</summary>

```sql
-- Method 1: Subquery
SELECT MAX(salary) FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Method 2: LIMIT/OFFSET
SELECT DISTINCT salary FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;

-- Method 3: Correlated
SELECT DISTINCT salary FROM employees e1
WHERE 1 = (SELECT COUNT(DISTINCT salary) FROM employees e2 WHERE e2.salary > e1.salary);
```
</details>

---

#sql #joins #subqueries #placement-arsenal
