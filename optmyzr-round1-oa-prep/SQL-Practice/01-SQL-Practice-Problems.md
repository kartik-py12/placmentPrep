# 🏋️ SQL Practice Problems — Solve These Tonight

> [!danger] **1 SQL question guaranteed in OA.** These 15 problems cover every possible pattern.

---

## 📋 Problem Index

| # | Problem | Pattern | Difficulty | Status |
|---|---------|---------|------------|--------|
| 1 | Second Highest Salary | Subquery/LIMIT | Easy | - [ ] |
| 2 | Nth Highest Salary | LIMIT OFFSET | Medium | - [ ] |
| 3 | Combine Two Tables | LEFT JOIN | Easy | - [ ] |
| 4 | Employees > Manager Salary | Self JOIN | Easy | - [ ] |
| 5 | Customers Never Order | LEFT JOIN + NULL | Easy | - [ ] |
| 6 | Duplicate Emails | GROUP BY + HAVING | Easy | - [ ] |
| 7 | Rising Temperature | Self JOIN + Date | Easy | - [ ] |
| 8 | Dept Highest Salary | Window/Subquery | Medium | - [ ] |
| 9 | Delete Duplicates | Self JOIN + DELETE | Easy | - [ ] |
| 10 | Rank Scores | DENSE_RANK | Medium | - [ ] |
| 11 | Consecutive Numbers | Self JOIN | Medium | - [ ] |
| 12 | Dept Top 3 Salaries | Window + Filter | Hard | - [ ] |
| 13 | Avg Salary per Dept | GROUP BY + AVG | Easy | - [ ] |
| 14 | Employees in All Depts | GROUP BY + COUNT | Medium | - [ ] |
| 15 | Running Total | Window SUM | Medium | - [ ] |

---

## Problem 1: Second Highest Salary (LC 176) ⭐

> [!info] **Classic interview favorite. Know ALL 3 methods.**

### Schema
```sql
-- employees(id, name, salary)
```

### Method 1: Subquery

```sql
SELECT MAX(salary) AS SecondHighestSalary
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

### Method 2: LIMIT + OFFSET

```sql
SELECT DISTINCT salary AS SecondHighestSalary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

### Method 3: DENSE_RANK (handles ties, most robust)

```sql
SELECT salary AS SecondHighestSalary
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) ranked
WHERE rnk = 2
LIMIT 1;
```

> [!warning] **Edge case:** What if there IS no second highest? The subquery method returns `NULL`, but LIMIT method returns empty. Wrap in IFNULL if needed:
> ```sql
> SELECT IFNULL((SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1), NULL) AS SecondHighestSalary;
> ```

---

## Problem 2: Nth Highest Salary (LC 177) ⭐

```sql
-- Replace N with actual number
CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
BEGIN
    SET N = N - 1;
    RETURN (
        SELECT DISTINCT salary
        FROM employees
        ORDER BY salary DESC
        LIMIT 1 OFFSET N
    );
END;
```

---

## Problem 3: Combine Two Tables (LC 175) ⭐

### Schema
```sql
-- person(personId, firstName, lastName)
-- address(addressId, personId, city, state)
```

> Person may not have an address → need LEFT JOIN!

```sql
SELECT p.firstName, p.lastName, a.city, a.state
FROM person p
LEFT JOIN address a ON p.personId = a.personId;
```

> [!tip] **LEFT JOIN thinking:** "I want ALL persons, whether they have an address or not."

---

## Problem 4: Employees Earning More Than Manager (LC 181) ⭐

### Schema
```sql
-- employees(id, name, salary, managerId)
```

```sql
SELECT e.name AS Employee
FROM employees e
JOIN employees m ON e.managerId = m.id
WHERE e.salary > m.salary;
```

> [!example]- **Self JOIN visualization (click)**
> ```
> employees table:
> | id | name  | salary | managerId |
> | 1  | Joe   | 70000  | 3         |
> | 2  | Henry | 80000  | 4         |
> | 3  | Sam   | 60000  | NULL      |
> | 4  | Max   | 90000  | NULL      |
> 
> Self JOIN: e.managerId = m.id
> Joe(70k) → manager Sam(60k) → 70k > 60k ✅ → Joe earns more!
> Henry(80k) → manager Max(90k) → 80k < 90k ❌
> ```

---

## Problem 5: Customers Who Never Order (LC 183) ⭐

### Schema
```sql
-- customers(id, name)
-- orders(id, customerId)
```

### Method 1: LEFT JOIN + NULL

```sql
SELECT c.name AS Customers
FROM customers c
LEFT JOIN orders o ON c.id = o.customerId
WHERE o.customerId IS NULL;
```

### Method 2: NOT IN

```sql
SELECT name AS Customers
FROM customers
WHERE id NOT IN (SELECT customerId FROM orders);
```

### Method 3: NOT EXISTS

```sql
SELECT name AS Customers
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customerId = c.id);
```

> [!tip] **All 3 do the same thing.** LEFT JOIN + NULL is usually fastest and most readable for OA.

---

## Problem 6: Duplicate Emails (LC 182)

```sql
SELECT email
FROM person
GROUP BY email
HAVING COUNT(*) > 1;
```

---

## Problem 7: Rising Temperature (LC 197) ⭐

### Schema
```sql
-- weather(id, recordDate, temperature)
```

Find days where temp is higher than yesterday:

```sql
SELECT w1.id
FROM weather w1
JOIN weather w2 ON DATEDIFF(w1.recordDate, w2.recordDate) = 1
WHERE w1.temperature > w2.temperature;
```

> [!tip] Alternative for databases without DATEDIFF:
> ```sql
> JOIN weather w2 ON w1.recordDate = DATE_ADD(w2.recordDate, INTERVAL 1 DAY)
> ```

---

## Problem 8: Department Highest Salary (LC 184)

```sql
SELECT d.name AS Department, e.name AS Employee, e.salary AS Salary
FROM employees e
JOIN departments d ON e.departmentId = d.id
WHERE (e.departmentId, e.salary) IN (
    SELECT departmentId, MAX(salary)
    FROM employees
    GROUP BY departmentId
);
```

---

## Problem 9: Delete Duplicate Emails (LC 196)

```sql
DELETE p1
FROM person p1
JOIN person p2
    ON p1.email = p2.email AND p1.id > p2.id;
```

> Keep the row with the smallest `id`, delete the rest.

---

## Problem 10: Rank Scores (LC 178)

```sql
SELECT score,
    DENSE_RANK() OVER (ORDER BY score DESC) AS 'rank'
FROM scores;
```

---

## Problem 11: Consecutive Numbers (LC 180)

Find numbers appearing at least 3 times consecutively.

```sql
SELECT DISTINCT l1.num AS ConsecutiveNums
FROM logs l1
JOIN logs l2 ON l1.id = l2.id - 1
JOIN logs l3 ON l1.id = l3.id - 2
WHERE l1.num = l2.num AND l2.num = l3.num;
```

---

## Problem 12: Department Top 3 Salaries (LC 185) — Hard

```sql
SELECT d.name AS Department, e.name AS Employee, e.salary AS Salary
FROM (
    SELECT *, DENSE_RANK() OVER (PARTITION BY departmentId ORDER BY salary DESC) AS rnk
    FROM employees
) e
JOIN departments d ON e.departmentId = d.id
WHERE e.rnk <= 3;
```

---

## Problem 13: Average Salary per Department

```sql
SELECT department, ROUND(AVG(salary), 2) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000
ORDER BY avg_salary DESC;
```

---

## Problem 14: Count Employees per Department (Min 3)

```sql
SELECT d.dept_name, COUNT(e.id) AS emp_count
FROM departments d
LEFT JOIN employees e ON d.id = e.dept_id
GROUP BY d.dept_name
HAVING COUNT(e.id) >= 3
ORDER BY emp_count DESC;
```

---

## Problem 15: Running Total (Window Function)

```sql
SELECT id, name, salary,
    SUM(salary) OVER (ORDER BY id) AS running_total
FROM employees;
```

---

## 🧩 Pattern Summary — SQL Problem Types

| Pattern | Problems | Key Syntax |
|---------|----------|------------|
| **Nth value** | #1, #2 | `ORDER BY DESC LIMIT 1 OFFSET N-1` |
| **LEFT JOIN + NULL** | #3, #5 | `LEFT JOIN ... WHERE x IS NULL` |
| **Self JOIN** | #4, #7, #11 | `JOIN same_table ON condition` |
| **GROUP BY + HAVING** | #6, #13, #14 | `GROUP BY col HAVING aggregate > val` |
| **Window Functions** | #10, #12, #15 | `RANK/DENSE_RANK OVER (PARTITION BY ... ORDER BY ...)` |
| **DELETE with JOIN** | #9 | `DELETE t1 FROM t1 JOIN t2 ...` |

---

> [!success] **SQL practice done! Now →** [[../DSA-Theory-MCQ/00-Complexity-and-DS-Theory]]

#sql #practice #leetcode #optmyzr
