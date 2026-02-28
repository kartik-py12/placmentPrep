# 🧠 SQL Visual Thinking — See The Data Transform

> [!danger] 🎯 THE Point of This File
> After this, when you read ANY SQL problem, you should be able to:
> 1. **Picture the starting table(s)** in your head
> 2. **See each operation transform the data** step by step
> 3. **Know exactly which clauses you need** and in what order

---

# 🔥 LEVEL 1: GROUP BY — The Grouping Machine

## The Mental Model

> [!important] 🧠 Think of GROUP BY as a **sorting machine**
> Imagine dumping all your rows onto a table, then **physically pushing rows into piles** based on one column. Each pile becomes ONE row in the output.

### 📊 Starting Table: `employees`

| id | name | department | salary |
|----|------|-----------|--------|
| 1 | Amit | Engineering | 80000 |
| 2 | Priya | Design | 60000 |
| 3 | Rahul | Engineering | 70000 |
| 4 | Neha | Design | 65000 |
| 5 | Karan | Engineering | 90000 |
| 6 | Sneha | Marketing | 55000 |

---

### Problem: "How many employees in each department?"

**Step 1: Visualize the PILES**

> [!info]+ 🗂️ Engineering pile
> | name | salary |
> |------|--------|
> | Amit | 80,000 |
> | Rahul | 70,000 |
> | Karan | 90,000 |
> 
> 📦 3 items · 💰 Total: 240,000 · 📊 Avg: 80,000 · ⬆️ Max: 90,000

> [!tip]+ 🗂️ Design pile
> | name | salary |
> |------|--------|
> | Priya | 60,000 |
> | Neha | 65,000 |
> 
> 📦 2 items · 💰 Total: 125,000 · 📊 Avg: 62,500 · ⬆️ Max: 65,000

> [!abstract]+ 🗂️ Marketing pile
> | name | salary |
> |------|--------|
> | Sneha | 55,000 |
> 
> 📦 1 item · 💰 Total: 55,000 · 📊 Avg: 55,000 · ⬆️ Max: 55,000

**Step 2: Each pile collapses into ONE row**

```sql
SELECT department, COUNT(*) AS emp_count
FROM employees
GROUP BY department;
```

| department | emp_count |
|-----------|-----------|
| Engineering | 3 |
| Design | 2 |
| Marketing | 1 |

> [!warning] 🔴 The Rule You Must Remember
> After GROUP BY, you can ONLY select:
> 1. The column(s) you grouped by
> 2. Aggregate functions (COUNT, SUM, AVG, MAX, MIN)
> 
> You CANNOT do `SELECT name, department, COUNT(*)` — which "name" from the pile would it pick?? There are 3 names in Engineering!

---

### More GROUP BY Examples (Same Table)

**"Average salary per department"**
```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department;
```
| department | avg_salary |
|-----------|-----------|
| Engineering | 80000 |
| Design | 62500 |
| Marketing | 55000 |

**"Highest salary in each department"**
```sql
SELECT department, MAX(salary) AS top_salary
FROM employees
GROUP BY department;
```
| department | top_salary |
|-----------|-----------|
| Engineering | 90000 |
| Design | 65000 |
| Marketing | 55000 |

---

# 🔥 LEVEL 2: WHERE vs HAVING — When to Filter?

> [!important] 🧠 The Mental Model
> - **WHERE** = bouncer at the door → filters rows BEFORE they enter the piles
> - **HAVING** = inspector after piling → filters the PILES themselves

### Visual Flow

```mermaid
flowchart TD
    A["📋 ALL ROWS (6 rows)"]:::gray
    -->|"WHERE salary > 55000"| B["🚪 Sneha REJECTED<br/>5 rows remain"]:::red
    --> C["📦 GROUP BY department<br/>Eng(3), Des(2), Mkt(0!)"]:::blue
    -->|"HAVING COUNT > 1"| D["🔍 Marketing REMOVED<br/>Eng(3), Des(2)"]:::green
    --> E["✅ RESULT: 2 groups"]:::success

    classDef gray fill:#6b7280,color:#fff
    classDef red fill:#ef4444,color:#fff
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef success fill:#14b8a6,color:#000
```

> [!warning]+ 🚪 STEP 1: WHERE salary > 55000 (bouncer at the door)
> <table>
> <tr><th>name</th><th>department</th><th>salary</th><th>verdict</th></tr>
> <tr style="background:#22c55e20"><td>Amit</td><td>Engineering</td><td>80,000</td><td>✅ kept</td></tr>
> <tr style="background:#22c55e20"><td>Priya</td><td>Design</td><td>60,000</td><td>✅ kept</td></tr>
> <tr style="background:#22c55e20"><td>Rahul</td><td>Engineering</td><td>70,000</td><td>✅ kept</td></tr>
> <tr style="background:#22c55e20"><td>Neha</td><td>Design</td><td>65,000</td><td>✅ kept</td></tr>
> <tr style="background:#22c55e20"><td>Karan</td><td>Engineering</td><td>90,000</td><td>✅ kept</td></tr>
> <tr style="background:#ef444430"><td><s>Sneha</s></td><td><s>Marketing</s></td><td><s>55,000</s></td><td>❌ REJECTED (not > 55000)</td></tr>
> </table>

> [!info]+ 📦 STEP 2: GROUP BY department (make piles)
> Engineering: Amit, Rahul, Karan (3 members)
> Design: Priya, Neha (2 members)
> Marketing: **0 left** (Sneha was already removed!) → no pile

> [!danger]+ 🔍 STEP 3: HAVING COUNT(*) > 1 (inspect piles)
> | Pile | Count | > 1? | Verdict |
> |------|-------|------|---------|
> | Engineering | 3 | ✅ | **KEPT** |
> | Design | 2 | ✅ | **KEPT** |

### The Query

```sql
SELECT department, COUNT(*) AS emp_count, AVG(salary) AS avg_sal
FROM employees
WHERE salary > 55000          -- Step 1: Remove Sneha (row-level filter)
GROUP BY department            -- Step 2: Make piles
HAVING COUNT(*) > 1;          -- Step 3: Only piles with 2+ members
```

| department | emp_count | avg_sal |
|-----------|-----------|---------|
| Engineering | 3 | 80000 |
| Design | 2 | 62500 |

> [!tip] 🗣️ How to Decide: WHERE or HAVING?
> Ask yourself: **"Am I filtering individual ROWS or entire GROUPS?"**
> - "employees with salary > 50000" → **WHERE** (row-level)
> - "departments with more than 5 employees" → **HAVING** (group-level)
> - "departments where average salary > 70000" → **HAVING** (needs aggregation)

---

# 🔥 LEVEL 3: JOINs — Combining Tables

> [!important] 🧠 The Mental Model
> Imagine you have two **separate spreadsheets**. A JOIN is like **looking up info from Sheet 2 and pasting it next to matching rows in Sheet 1**.

### 📊 Two Tables

**employees**
| id | name | dept_id | salary |
|----|------|---------|--------|
| 1 | Amit | 101 | 80000 |
| 2 | Priya | 102 | 60000 |
| 3 | Rahul | 101 | 70000 |
| 4 | Neha | NULL | 65000 |

**departments**
| id | dept_name |
|----|-----------|
| 101 | Engineering |
| 102 | Design |
| 103 | Marketing |

---

### INNER JOIN — "Only rows that match in BOTH"

> [!success] ⚡ INNER JOIN Result
> <table>
> <tr><th>employee</th><th>dept_id</th><th>→</th><th>department</th><th></th></tr>
> <tr style="background:#22c55e20"><td>Amit</td><td>101</td><td>→</td><td>Engineering</td><td>✅ Match!</td></tr>
> <tr style="background:#22c55e20"><td>Priya</td><td>102</td><td>→</td><td>Design</td><td>✅ Match!</td></tr>
> <tr style="background:#22c55e20"><td>Rahul</td><td>101</td><td>→</td><td>Engineering</td><td>✅ Match!</td></tr>
> <tr style="background:#ef444430"><td><s>Neha</s></td><td>NULL</td><td>✘</td><td></td><td>❌ No match</td></tr>
> <tr style="background:#ef444430"><td></td><td></td><td>✘</td><td><s>Marketing (103)</s></td><td>❌ No employee</td></tr>
> </table>

```sql
SELECT e.name, d.dept_name, e.salary
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id;
```

| name | dept_name | salary |
|------|-----------|--------|
| Amit | Engineering | 80000 |
| Priya | Design | 60000 |
| Rahul | Engineering | 70000 |

> Neha is gone (no matching dept). Marketing is gone (no employees).

---

### LEFT JOIN — "ALL from left + matching from right"

> [!info] ⬅️ LEFT JOIN Result
> <table>
> <tr><th>employee</th><th>dept_id</th><th>→</th><th>department</th><th></th></tr>
> <tr style="background:#22c55e20"><td>Amit</td><td>101</td><td>→</td><td>Engineering</td><td>✅ Match</td></tr>
> <tr style="background:#22c55e20"><td>Priya</td><td>102</td><td>→</td><td>Design</td><td>✅ Match</td></tr>
> <tr style="background:#22c55e20"><td>Rahul</td><td>101</td><td>→</td><td>Engineering</td><td>✅ Match</td></tr>
> <tr style="background:#f59e0b30"><td>Neha</td><td>NULL</td><td>→</td><td><b>NULL</b></td><td>🟡 Kept! (with NULLs)</td></tr>
> <tr style="background:#ef444430"><td></td><td></td><td>✘</td><td><s>Marketing</s></td><td>❌ Still dropped</td></tr>
> </table>

```sql
SELECT e.name, d.dept_name, e.salary
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;
```

| name | dept_name | salary |
|------|-----------|--------|
| Amit | Engineering | 80000 |
| Priya | Design | 60000 |
| Rahul | Engineering | 70000 |
| Neha | **NULL** | 65000 |

> Neha stays! Her dept_name is NULL because no match exists.
> Marketing still not shown (it's not in the LEFT table).

---

### RIGHT JOIN — "ALL from right + matching from left"

```sql
SELECT e.name, d.dept_name
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.id;
```

| name | dept_name |
|------|-----------|
| Amit | Engineering |
| Rahul | Engineering |
| Priya | Design |
| **NULL** | Marketing |

> Marketing stays! No employee for it, so name is NULL.
> Neha is dropped (she's from the LEFT table with no match).

---

### FULL OUTER JOIN — "Everything from both"

```sql
-- MySQL doesn't support FULL JOIN directly, use UNION:
SELECT e.name, d.dept_name
FROM employees e LEFT JOIN departments d ON e.dept_id = d.id
UNION
SELECT e.name, d.dept_name
FROM employees e RIGHT JOIN departments d ON e.dept_id = d.id;
```

| name | dept_name |
|------|-----------|
| Amit | Engineering |
| Rahul | Engineering |
| Priya | Design |
| Neha | NULL |
| NULL | Marketing |

> Everyone is included. NULLs fill the gaps.

---

### 🧠 The JOIN Decision Cheatsheet

> [!tip] Quick Decision
> **"Show employees WITH their department info"**
> → Do ALL employees need to show, even without a department?
> - YES → **LEFT JOIN**
> - NO (only those with departments) → **INNER JOIN**
>
> **"Show departments that have no employees"**
> → **LEFT JOIN** departments → employees, `WHERE employee.id IS NULL`
>
> **"Show ONLY matching rows from both sides"**
> → **INNER JOIN**

---

# 🔥 LEVEL 4: JOINs + GROUP BY Together

> [!important] 🧠 The Mental Model
> First JOIN creates a **big combined table**. Then GROUP BY **piles up** that combined table.

### Problem: "How many employees in each department? Show department NAME."

**Step 1: JOIN creates the combined table**

| e.name | d.dept_name | e.salary |
|--------|------------|----------|
| Amit | Engineering | 80000 |
| Rahul | Engineering | 70000 |
| Priya | Design | 60000 |

**Step 2: GROUP BY dept_name creates piles**

> [!abstract]+ 📦 Pile: **Engineering** (2 items)
> | name | salary |
> |------|--------|
> | Amit | 80000 |
> | Rahul | 70000 |
> 
> COUNT = **2**, AVG = **75000**

> [!abstract]+ 📦 Pile: **Design** (1 item)
> | name | salary |
> |------|--------|
> | Priya | 60000 |
> 
> COUNT = **1**, AVG = **60000**

**Step 3: Collapse piles**

```sql
SELECT d.dept_name, COUNT(*) AS emp_count, AVG(e.salary) AS avg_sal
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id
GROUP BY d.dept_name;
```

| dept_name | emp_count | avg_sal |
|-----------|-----------|---------|
| Engineering | 2 | 75000 |
| Design | 1 | 60000 |

---

### Problem: "Departments where average salary > 70000"

```sql
SELECT d.dept_name, AVG(e.salary) AS avg_sal
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id
GROUP BY d.dept_name
HAVING AVG(e.salary) > 70000;
```

| dept_name | avg_sal |
|-----------|---------|
| Engineering | 75000 |

Think it through:
1. **FROM + JOIN** → Combined table (3 rows)
2. **GROUP BY** → Make piles (Engineering pile, Design pile)
3. **HAVING AVG > 70000** → Engineering=75000 ✅, Design=60000 ❌
4. **SELECT** → Show surviving piles

---

# 🔥 LEVEL 5: The "Problem → Query" Translation System

> [!danger] 🏆 This is the Most Important Section
> Learn this 5-step system and you'll NEVER stare at a problem wondering "where do I start?"

## The 5-Step Translation

> [!info]+ 📝 STEP 1 → `FROM / JOIN`
> **What tables do I need?**
> Look for: multiple entities mentioned, "with their", "from table X and Y"

> [!warning]+ 📝 STEP 2 → `WHERE`
> **What rows do I want to exclude?**
> Look for: "only", "above/below", "where salary >", conditions on INDIVIDUAL rows

> [!tip]+ 📝 STEP 3 → `GROUP BY`
> **Do I need to group/summarize?**
> Look for: "per", "each", "how many", "total", "average"

> [!danger]+ 📝 STEP 4 → `HAVING`
> **Filter on groups?**
> Look for: "more than N" AFTER grouping, conditions on COUNT/SUM/AVG

> [!success]+ 📝 STEP 5 → `SELECT`
> **What columns to show?**
> Look for: "show", "display", "find" — these hint at your output columns

---

### Example 1: "Find departments with more than 2 employees who earn above 50000"

**Talk through it out loud:**

| Step | Question | Answer | SQL |
|------|----------|--------|-----|
| 1 | What tables? | employees + departments (need dept name) | `FROM employees e JOIN departments d ON e.dept_id = d.id` |
| 2 | Filter rows? | Yes — only employees earning > 50000 | `WHERE e.salary > 50000` |
| 3 | Grouping? | Yes — "departments with more than 2" means group by dept | `GROUP BY d.dept_name` |
| 4 | Filter groups? | Yes — only groups with count > 2 | `HAVING COUNT(*) > 2` |
| 5 | What to show? | Department name and count | `SELECT d.dept_name, COUNT(*)` |

```sql
SELECT d.dept_name, COUNT(*) AS emp_count
FROM employees e
JOIN departments d ON e.dept_id = d.id
WHERE e.salary > 50000
GROUP BY d.dept_name
HAVING COUNT(*) > 2;
```

---

### Example 2: "Find the second highest salary"

**Talk through it:**

| Step | Question | Answer | SQL |
|------|----------|--------|-----|
| 1 | What tables? | Just employees | `FROM employees` |
| 2 | Filter rows? | No specific filter | — |
| 3 | Grouping? | No — we want a single value | — |
| 4 | Filter groups? | No | — |
| 5 | What to show? | One salary value | `SELECT DISTINCT salary` |
| 6 | Special? | "Second" = skip first, take next | `ORDER BY salary DESC LIMIT 1 OFFSET 1` |

```sql
SELECT DISTINCT salary 
FROM employees 
ORDER BY salary DESC 
LIMIT 1 OFFSET 1;
```

---

### Example 3: "Show customers who have placed more than 3 orders, and their total spending"

**Tables:**

**customers**: id, name, city
**orders**: id, customer_id, amount, order_date

| Step | Question | Answer | SQL |
|------|----------|--------|-----|
| 1 | Tables? | customers + orders | `FROM customers c JOIN orders o ON c.id = o.customer_id` |
| 2 | Filter rows? | No | — |
| 3 | Group? | Yes — per customer | `GROUP BY c.id, c.name` |
| 4 | Filter groups? | Yes — more than 3 orders | `HAVING COUNT(*) > 3` |
| 5 | Show? | Customer name, order count, total spend | `SELECT c.name, COUNT(*), SUM(o.amount)` |

```sql
SELECT c.name, COUNT(*) AS order_count, SUM(o.amount) AS total_spent
FROM customers c
JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name
HAVING COUNT(*) > 3;
```

---

### Example 4: "Find employees who earn more than their manager"

**Talk through it:**

| Step | Question | Answer |
|------|----------|--------|
| 1 | Tables? | employees TWICE (employee + their manager) — SELF JOIN |
| 2 | How to connect? | employee's manager_id = manager's id |
| 3 | Filter? | employee.salary > manager.salary |
| 4 | Group? | No — want individual employees |

```sql
SELECT e.name AS employee, e.salary, m.name AS manager, m.salary AS mgr_salary
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

**Visualize the self-join:**

> [!example] 📊 Self-JOIN: Same table used twice
> <table>
> <tr><th colspan="3">AS 'e' (employee)</th><th></th><th colspan="2">AS 'm' (manager)</th><th></th></tr>
> <tr><th>name</th><th>salary</th><th>mgr_id</th><th>→</th><th>id</th><th>name</th><th>salary > mgr?</th></tr>
> <tr style="background:#ef444430"><td>Amit</td><td>80K</td><td>5</td><td>→</td><td>5</td><td>Karan</td><td>80K > 90K? ❌</td></tr>
> <tr style="background:#ef444430"><td>Rahul</td><td>70K</td><td>1</td><td>→</td><td>1</td><td>Amit</td><td>70K > 80K? ❌</td></tr>
> <tr style="background:#22c55e20"><td><b>Priya</b></td><td><b>95K</b></td><td>1</td><td>→</td><td>1</td><td>Amit</td><td>95K > 80K? ✅</td></tr>
> </table>

---

### Example 5: "Find customers who have NEVER placed an order"

**The "anti-join" pattern — MEMORIZE THIS**

| Step | Question | Answer |
|------|----------|--------|
| 1 | Tables? | customers + orders |
| 2 | Connection? | LEFT JOIN (keep ALL customers) |
| 3 | How to find "never"? | After LEFT JOIN, unmatched rows have NULL |

```sql
SELECT c.name
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
WHERE o.id IS NULL;
```

**Visualize:**

> [!example] 📊 Anti-Join: LEFT JOIN + IS NULL
> <table>
> <tr><th>customer</th><th>→</th><th>order match?</th><th>o.id</th></tr>
> <tr style="background:#22c55e20"><td>Amit</td><td>→</td><td>order #101</td><td>101 (NOT null)</td></tr>
> <tr style="background:#22c55e20"><td>Priya</td><td>→</td><td>order #102</td><td>102 (NOT null)</td></tr>
> <tr style="background:#f59e0b30"><td><b>Neha</b></td><td>✘</td><td>(nothing)</td><td><b>NULL ✅ CAUGHT!</b></td></tr>
> </table>
>
> LEFT JOIN keeps everyone. `WHERE o.id IS NULL` catches the "never ordered" rows.

---

# 🔥 LEVEL 6: Practice — Read Problem, Write Query

> [!warning] 🚫 Rules
> 1. Read the problem
> 2. Do the 5-step analysis IN YOUR HEAD (or on paper)
> 3. Write the query BEFORE looking at the answer
> 4. Only THEN check

### Tables for Practice

```sql
-- students(id, name, class, marks, teacher_id)
-- teachers(id, name, subject)
-- attendance(student_id, date, status) -- status: 'present' or 'absent'
```

---

### P1: "Show each student's name with their teacher's name"

<details><summary>🧠 Think first, then check</summary>

| Step | Answer |
|------|--------|
| Tables? | students + teachers |
| Join on? | students.teacher_id = teachers.id |
| Filter? | None |
| Group? | None |

```sql
SELECT s.name AS student, t.name AS teacher
FROM students s
JOIN teachers t ON s.teacher_id = t.id;
```
</details>

---

### P2: "How many students per class?"

<details><summary>🧠 Think first</summary>

| Step | Answer |
|------|--------|
| Tables? | students only |
| Filter? | None |
| Group? | By class |

```sql
SELECT class, COUNT(*) AS student_count
FROM students
GROUP BY class;
```
</details>

---

### P3: "Classes where average marks > 75"

<details><summary>🧠 Think first</summary>

| Step | Answer |
|------|--------|
| Tables? | students |
| Filter rows? | None |
| Group? | By class |
| Filter groups? | AVG(marks) > 75 |

```sql
SELECT class, AVG(marks) AS avg_marks
FROM students
GROUP BY class
HAVING AVG(marks) > 75;
```
</details>

---

### P4: "Teachers who have more than 10 students scoring above 80"

<details><summary>🧠 Think first</summary>

| Step | Answer |
|------|--------|
| Tables? | students + teachers |
| Filter rows? | marks > 80 (before grouping!) |
| Group? | By teacher |
| Filter groups? | COUNT > 10 |

```sql
SELECT t.name, COUNT(*) AS top_students
FROM students s
JOIN teachers t ON s.teacher_id = t.id
WHERE s.marks > 80
GROUP BY t.id, t.name
HAVING COUNT(*) > 10;
```
</details>

---

### P5: "Students who were absent more than 5 days"

<details><summary>🧠 Think first</summary>

| Step | Answer |
|------|--------|
| Tables? | students + attendance |
| Filter rows? | status = 'absent' |
| Group? | By student |
| Filter groups? | COUNT > 5 |

```sql
SELECT s.name, COUNT(*) AS absent_days
FROM students s
JOIN attendance a ON s.id = a.student_id
WHERE a.status = 'absent'
GROUP BY s.id, s.name
HAVING COUNT(*) > 5;
```
</details>

---

### P6: "Students who have NO attendance records"

<details><summary>🧠 Think first</summary>

Anti-join pattern!

```sql
SELECT s.name
FROM students s
LEFT JOIN attendance a ON s.id = a.student_id
WHERE a.student_id IS NULL;
```
</details>

---

### P7: "For each teacher, show how many students passed (marks >= 40) and how many failed"

<details><summary>🧠 Think first</summary>

Conditional aggregation with CASE!

```sql
SELECT 
    t.name AS teacher,
    COUNT(CASE WHEN s.marks >= 40 THEN 1 END) AS passed,
    COUNT(CASE WHEN s.marks < 40 THEN 1 END) AS failed
FROM teachers t
JOIN students s ON t.id = s.teacher_id
GROUP BY t.id, t.name;
```
</details>

---

### P8: "Top 2 students by marks in each class"

<details><summary>🧠 Think first</summary>

Window function! "Top N per group" pattern.

```sql
WITH ranked AS (
    SELECT name, class, marks,
        DENSE_RANK() OVER (PARTITION BY class ORDER BY marks DESC) AS rnk
    FROM students
)
SELECT name, class, marks FROM ranked WHERE rnk <= 2;
```
</details>

---

# 📌 Quick Reference: Pattern Recognition

| When you see... | You need... |
|----------------|-------------|
| "how many / total / average per X" | GROUP BY X + aggregate |
| "more than N" after grouping | HAVING COUNT/SUM/AVG > N |
| "only rows where value > X" | WHERE |
| "with their [other table] info" | JOIN |
| "who have NEVER / NO" | LEFT JOIN + WHERE IS NULL |
| "top N per group" | DENSE_RANK() + PARTITION BY |
| "more than their manager" | Self JOIN |
| "consecutive" | LAG/LEAD or self-join on id+1 |
| "running total" | SUM() OVER (ORDER BY) |
| "second/Nth highest" | DENSE_RANK or LIMIT OFFSET |

---

#sql #visual #thinking #placement
