# 🧠 SQL Theory Blitz — Normalization, ACID, Transactions

> [!quote] 🎯 Goal
> These theory questions are asked in **EVERY** interview alongside coding. Learn them as ready-to-speak answers. This file alone can save you from 50% of rejections.

---

# 📐 PART 1: Normalization (MOST ASKED)

> [!danger] 🔴 If you can't explain 1NF→3NF with examples, you WILL get rejected in theory rounds.

## What is Normalization?

> [!info] 🗣️ Interview Answer
> "Normalization is the process of organizing a database to **reduce redundancy** and **prevent anomalies** (insert, update, delete). We progressively decompose tables into smaller, well-structured tables following normal forms."

## Why Normalize?

```mermaid
flowchart LR
    A["❌ One Big Table<br/>Redundant data everywhere"]:::red
    -->|"Normalize"| B["✅ Multiple Related Tables<br/>No redundancy, no anomalies"]:::green
    
    classDef red fill:#ef4444,color:#fff
    classDef green fill:#22c55e,color:#000
```

### The 3 Anomalies (Why we need normalization)

> [!danger] 🔴 Anomaly = Bad thing that happens with poorly designed tables

**Imagine this UN-normalized table:**

<table>
<tr><th>student_id</th><th>student_name</th><th>course</th><th>instructor</th><th>instructor_phone</th></tr>
<tr><td>1</td><td>Amit</td><td>DBMS</td><td>Prof. Sharma</td><td>9876543210</td></tr>
<tr><td>1</td><td>Amit</td><td>OS</td><td>Prof. Gupta</td><td>9876543211</td></tr>
<tr><td>2</td><td>Priya</td><td>DBMS</td><td>Prof. Sharma</td><td>9876543210</td></tr>
<tr><td>3</td><td>Rahul</td><td>CN</td><td>Prof. Singh</td><td>9876543212</td></tr>
</table>

> [!warning]+ 🔴 Insert Anomaly
> Want to add a new instructor Prof. Verma who teaches ML but **no student enrolled yet**?
> You CAN'T — because student_id is needed. **You can't store instructor data without a student!**

> [!warning]+ 🔴 Update Anomaly
> Prof. Sharma changes phone number? You must update **EVERY row** where Sharma appears.
> Miss one? **Inconsistent data!** Row 1 says "9876543210", Row 3 says "9876543999".

> [!warning]+ 🔴 Delete Anomaly
> Rahul drops CN. Delete his row? **You just lost Prof. Singh's data entirely** — no other row has it!

---

## 1NF — First Normal Form

> [!info] 🗣️ Interview Answer
> "A table is in 1NF if every column contains **atomic (indivisible) values** and there are **no repeating groups**."

### Rule: Each cell = ONE value. No lists, no sets, no comma-separated values.

> [!danger]+ ❌ VIOLATES 1NF
> <table>
> <tr><th>student_id</th><th>name</th><th>courses</th></tr>
> <tr style="background:#ef444430"><td>1</td><td>Amit</td><td><b>DBMS, OS, CN</b> ← multiple values!</td></tr>
> <tr style="background:#ef444430"><td>2</td><td>Priya</td><td><b>DBMS, ML</b> ← multiple values!</td></tr>
> </table>
>
> Problem: How do you `WHERE course = 'DBMS'`? Can't query individual values inside a comma-separated list!

> [!success]+ ✅ Fixed: IN 1NF
> <table>
> <tr><th>student_id</th><th>name</th><th>course</th></tr>
> <tr style="background:#22c55e20"><td>1</td><td>Amit</td><td>DBMS</td></tr>
> <tr style="background:#22c55e20"><td>1</td><td>Amit</td><td>OS</td></tr>
> <tr style="background:#22c55e20"><td>1</td><td>Amit</td><td>CN</td></tr>
> <tr style="background:#22c55e20"><td>2</td><td>Priya</td><td>DBMS</td></tr>
> <tr style="background:#22c55e20"><td>2</td><td>Priya</td><td>ML</td></tr>
> </table>
>
> Each cell has ONE value. Now `WHERE course = 'DBMS'` works perfectly!

**1NF Checklist:**
- [ ] Every column has atomic values (no lists)
- [ ] Each row is unique (has a primary key)
- [ ] No repeating column groups (course1, course2, course3)

---

## 2NF — Second Normal Form

> [!info] 🗣️ Interview Answer
> "A table is in 2NF if it's in 1NF AND has **no partial dependencies** — every non-key column depends on the **entire** primary key, not just part of it."

> [!tip] 🔑 Only matters when PK is **composite** (multiple columns). If PK is a single column, 1NF → automatically 2NF.

### What is Partial Dependency?

**Composite PK = (student_id, course)**

<table>
<tr><th style="background:#3b82f620">student_id (PK)</th><th style="background:#3b82f620">course (PK)</th><th>student_name</th><th>instructor</th></tr>
<tr><td>1</td><td>DBMS</td><td>Amit</td><td>Prof. Sharma</td></tr>
<tr><td>1</td><td>OS</td><td>Amit</td><td>Prof. Gupta</td></tr>
<tr><td>2</td><td>DBMS</td><td>Priya</td><td>Prof. Sharma</td></tr>
</table>

```mermaid
flowchart TD
    PK["🔑 PK: (student_id, course)"]:::blue
    PK -->|"student_name depends ONLY on student_id"| PARTIAL["⚠️ PARTIAL dependency!<br/>student_name needs only PART of PK"]:::red
    PK -->|"instructor depends ONLY on course"| PARTIAL2["⚠️ PARTIAL dependency!<br/>instructor needs only PART of PK"]:::red
    
    classDef blue fill:#3b82f6,color:#fff
    classDef red fill:#ef4444,color:#fff
```

> [!danger]+ ❌ VIOLATES 2NF — Partial Dependencies
> 
> - `student_name` depends only on `student_id` (doesn't need `course`)
> - `instructor` depends only on `course` (doesn't need `student_id`)
> 
> Both depend on only **PART** of the composite PK → **Partial dependency!**

> [!success]+ ✅ Fixed: Split into tables where each non-key depends on FULL PK
> 
> **Table 1: students**
> | student_id (PK) | student_name |
> |-----------------|-------------|
> | 1 | Amit |
> | 2 | Priya |
> 
> **Table 2: courses**
> | course (PK) | instructor |
> |-------------|-----------|
> | DBMS | Prof. Sharma |
> | OS | Prof. Gupta |
> 
> **Table 3: enrollments**
> | student_id (FK) | course (FK) |
> |-----------------|------------|
> | 1 | DBMS |
> | 1 | OS |
> | 2 | DBMS |
> 
> Now `student_name` depends fully on `students.student_id`. `instructor` depends fully on `courses.course`. No partial dependencies!

---

## 3NF — Third Normal Form

> [!info] 🗣️ Interview Answer
> "A table is in 3NF if it's in 2NF AND has **no transitive dependencies** — no non-key column depends on another non-key column."

### What is Transitive Dependency?

<table>
<tr><th style="background:#3b82f620">employee_id (PK)</th><th>name</th><th>dept_id</th><th>dept_name</th><th>dept_location</th></tr>
<tr><td>1</td><td>Amit</td><td>101</td><td>Engineering</td><td>Mumbai</td></tr>
<tr><td>2</td><td>Priya</td><td>102</td><td>Design</td><td>Bangalore</td></tr>
<tr><td>3</td><td>Rahul</td><td>101</td><td>Engineering</td><td>Mumbai</td></tr>
</table>

```mermaid
flowchart LR
    PK["🔑 employee_id"]:::blue
    PK --> DI["dept_id"]:::green
    DI --> DN["dept_name"]:::red
    DI --> DL["dept_location"]:::red
    
    PK -.->|"Transitive!"| DN
    PK -.->|"Transitive!"| DL
    
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef red fill:#ef4444,color:#fff
```

> [!danger]+ ❌ VIOLATES 3NF — Transitive Dependency
> 
> - `employee_id` → `dept_id` → `dept_name` (transitive chain!)
> - `dept_name` doesn't depend on PK directly. It depends on `dept_id` which is a non-key column.
> - **Problem**: "Engineering" is stored 2x. Update one, miss the other → inconsistency.

> [!success]+ ✅ Fixed: Remove transitive dependencies by splitting
> 
> **Table 1: employees**
> | employee_id (PK) | name | dept_id (FK) |
> |-----------------|------|-------------|
> | 1 | Amit | 101 |
> | 2 | Priya | 102 |
> | 3 | Rahul | 101 |
> 
> **Table 2: departments**
> | dept_id (PK) | dept_name | dept_location |
> |-------------|-----------|--------------|
> | 101 | Engineering | Mumbai |
> | 102 | Design | Bangalore |
> 
> `dept_name` now depends directly on `dept_id` (its own PK). No transitive chain!

---

## BCNF — Boyce-Codd Normal Form

> [!info] 🗣️ Interview Answer
> "BCNF is a stricter version of 3NF. A table is in BCNF if for **every functional dependency X → Y**, X must be a **super key**. In 3NF, X can be a candidate key OR Y can be a prime attribute — BCNF removes that exception."

> [!tip] 💡 In practice
> 3NF ≈ BCNF for 99% of cases. They differ only when:
> - Table has **multiple candidate keys**
> - Those candidate keys are **composite** and **overlapping**

### Quick Example

| student | subject | professor |
|---------|---------|-----------|
| Amit | Java | Prof.X |
| Priya | Java | Prof.X |
| Amit | DBMS | Prof.Y |

- Candidate Key: (student, subject) — uniquely identifies each row
- FD: professor → subject (each professor teaches only one subject)
- **Problem**: professor is NOT a super key but determines subject → violates BCNF

**Fix**: Split into `(professor, subject)` and `(student, professor)`.

---

## Normalization Summary

```mermaid
flowchart TD
    UNF["Unnormalized<br/>Repeating groups, multi-valued cells"]:::gray
    -->|"Remove multi-valued cells"| NF1["1NF ✅<br/>Atomic values only"]:::blue
    -->|"Remove partial dependencies"| NF2["2NF ✅<br/>Full dependency on entire PK"]:::green
    -->|"Remove transitive dependencies"| NF3["3NF ✅<br/>No non-key → non-key"]:::amber
    -->|"Every determinant is a super key"| BCNF["BCNF ✅<br/>Strictest practical form"]:::red
    
    classDef gray fill:#6b7280,color:#fff
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
```

> [!abstract] 🏆 Interview One-Liner
> **1NF** = atomic values · **2NF** = no partial dependency · **3NF** = no transitive dependency · **BCNF** = every determinant is a super key

---

## Denormalization

> [!info] 🗣️ Interview Answer
> "Denormalization is intentionally adding redundancy back. We do it for **read performance** — fewer JOINs = faster queries. Common in data warehouses and when you need speed over perfect structure."

| When to Normalize | When to Denormalize |
|-------------------|---------------------|
| OLTP (transactional apps) | OLAP (analytics, dashboards) |
| Data integrity matters most | Read speed matters most |
| Frequent writes/updates | Mostly reads |
| Banking, inventory | Reporting, recommendation engines |

---

# 🔒 PART 2: ACID Properties

> [!danger] 🔴 "What are ACID properties?" — Literally asked in every single DBMS interview.

> [!info] 🗣️ Interview Answer
> "ACID ensures database transactions are reliable even in case of errors or failures."

```mermaid
flowchart LR
    A["🔤 Atomicity<br/>All or nothing"]:::blue
    C["🔒 Consistency<br/>Valid state → Valid state"]:::green
    I["🔐 Isolation<br/>Transactions don't interfere"]:::amber
    D["💾 Durability<br/>Committed = permanent"]:::red
    
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
```

### A — Atomicity

> [!example]+ 💰 Bank Transfer Example
> Transfer ₹1000 from Amit → Priya:
> 
> ```sql
> BEGIN TRANSACTION;
>     UPDATE accounts SET balance = balance - 1000 WHERE name = 'Amit';
>     UPDATE accounts SET balance = balance + 1000 WHERE name = 'Priya';
> COMMIT;
> ```
> 
> <table>
> <tr><th>Step</th><th>Amit's Balance</th><th>Priya's Balance</th><th>Status</th></tr>
> <tr><td>Before</td><td>₹5000</td><td>₹3000</td><td></td></tr>
> <tr style="background:#22c55e20"><td>Both succeed</td><td>₹4000</td><td>₹4000</td><td>✅ COMMIT</td></tr>
> <tr style="background:#ef444430"><td>Server crashes after step 1</td><td>₹5000</td><td>₹3000</td><td>🔄 ROLLBACK — both revert!</td></tr>
> </table>
> 
> **Atomicity = "All or nothing".** Either BOTH updates happen, or NEITHER does. No partial state.

### C — Consistency

> "The database goes from one **valid state** to another **valid state**."
> 
> If there's a constraint `CHECK (balance >= 0)` and Amit only has ₹500, transferring ₹1000 would violate it → transaction is **rejected entirely**.

### I — Isolation

> "Concurrent transactions don't see each other's intermediate states."
> 
> If Amit transfers ₹1000 to Priya while Rahul queries Amit's balance — Rahul sees either ₹5000 (before) or ₹4000 (after), **never** ₹4000 with Priya still at ₹3000.

### D — Durability

> "Once a transaction is committed, it survives system crashes, power failures, etc."
> 
> After `COMMIT`, the data is written to **non-volatile storage** (disk). Even if the server crashes 1ms later, the data is safe.

---

# 🔐 PART 3: Transaction Isolation Levels

> [!info] 🗣️ Interview Answer
> "Isolation levels define how much one transaction can see changes made by other concurrent transactions. Higher isolation = more correct but slower."

### The 3 Problems

> [!warning]+ 👻 Dirty Read
> Transaction A reads data that Transaction B **hasn't committed yet**. If B rolls back, A read "phantom" data.
> 
> <table>
> <tr><th>Time</th><th>Transaction A</th><th>Transaction B</th></tr>
> <tr><td>T1</td><td></td><td>UPDATE salary = 90K (not committed)</td></tr>
> <tr style="background:#ef444430"><td>T2</td><td>SELECT salary → reads <b>90K</b> 👻</td><td></td></tr>
> <tr><td>T3</td><td></td><td>ROLLBACK → salary back to 80K</td></tr>
> <tr style="background:#ef444430"><td>T4</td><td>A thinks salary is 90K but it's actually 80K!</td><td></td></tr>
> </table>

> [!warning]+ 🔄 Non-Repeatable Read
> Transaction A reads the same row twice and gets **different values** because Transaction B modified it in between.
> 
> <table>
> <tr><th>Time</th><th>Transaction A</th><th>Transaction B</th></tr>
> <tr><td>T1</td><td>SELECT salary → 80K</td><td></td></tr>
> <tr><td>T2</td><td></td><td>UPDATE salary = 90K; COMMIT;</td></tr>
> <tr style="background:#ef444430"><td>T3</td><td>SELECT salary → <b>90K</b> 😱 (different!)</td><td></td></tr>
> </table>

> [!warning]+ 👻 Phantom Read
> Transaction A runs the same query twice and gets **different number of rows** because Transaction B inserted/deleted rows.
> 
> <table>
> <tr><th>Time</th><th>Transaction A</th><th>Transaction B</th></tr>
> <tr><td>T1</td><td>SELECT COUNT → 5 employees</td><td></td></tr>
> <tr><td>T2</td><td></td><td>INSERT new employee; COMMIT;</td></tr>
> <tr style="background:#ef444430"><td>T3</td><td>SELECT COUNT → <b>6 employees</b> 👻</td><td></td></tr>
> </table>

### Isolation Levels

<table>
<tr><th>Level</th><th>Dirty Read</th><th>Non-Repeatable</th><th>Phantom</th><th>Speed</th></tr>
<tr style="background:#ef444420"><td><b>READ UNCOMMITTED</b></td><td>⚠️ Possible</td><td>⚠️ Possible</td><td>⚠️ Possible</td><td>⚡ Fastest</td></tr>
<tr style="background:#f59e0b20"><td><b>READ COMMITTED</b></td><td>✅ Prevented</td><td>⚠️ Possible</td><td>⚠️ Possible</td><td>🔥 Fast</td></tr>
<tr style="background:#3b82f620"><td><b>REPEATABLE READ</b></td><td>✅ Prevented</td><td>✅ Prevented</td><td>⚠️ Possible</td><td>🐢 Slower</td></tr>
<tr style="background:#22c55e20"><td><b>SERIALIZABLE</b></td><td>✅ Prevented</td><td>✅ Prevented</td><td>✅ Prevented</td><td>🐌 Slowest</td></tr>
</table>

> [!tip] 💡 Defaults
> - **MySQL (InnoDB)**: REPEATABLE READ
> - **PostgreSQL**: READ COMMITTED
> - **SQL Server**: READ COMMITTED

```sql
-- Set isolation level
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- In MySQL
SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

---

# 🔧 PART 4: Views

> [!info] 🗣️ Interview Answer
> "A view is a **virtual table** based on a stored SELECT query. It doesn't store data itself — it runs the query each time you access it."

```sql
-- Create a view
CREATE VIEW high_earners AS
SELECT name, salary, department_id
FROM employees
WHERE salary > 80000;

-- Use it like a table
SELECT * FROM high_earners;
SELECT * FROM high_earners WHERE department_id = 1;

-- Drop a view
DROP VIEW high_earners;
```

### Why Use Views?

| Benefit | Example |
|---------|---------|
| **Simplify complex queries** | `SELECT * FROM monthly_revenue` instead of a 20-line query |
| **Security** | Show employees their own data, hide salary column |
| **Consistency** | Same business logic everywhere (don't repeat complex JOINs) |
| **Abstraction** | Change underlying tables without changing app queries |

### Updatable vs Non-Updatable Views

| ✅ Updatable | ❌ NOT Updatable |
|-------------|-----------------|
| Simple SELECT from single table | Contains JOINs |
| No GROUP BY, HAVING | Has aggregate functions |
| No DISTINCT | Has DISTINCT |
| No subqueries in SELECT | Has subqueries |

### Materialized View (PostgreSQL)

> [!tip] 💡 Materialized View
> Unlike regular views, a **materialized view** stores the query result physically. Faster reads, but must be manually refreshed.
> 
> ```sql
> -- PostgreSQL only
> CREATE MATERIALIZED VIEW mv_monthly_sales AS
> SELECT DATE_FORMAT(order_date, '%Y-%m') AS month, SUM(amount) AS total
> FROM orders GROUP BY 1;
> 
> -- Refresh when data changes
> REFRESH MATERIALIZED VIEW mv_monthly_sales;
> ```
> 
> **MySQL doesn't have materialized views** — use a regular table + manual refresh as workaround.

---

# ⚡ PART 5: Stored Procedures & Functions

> [!info] 🗣️ Interview Answer
> "A stored procedure is a **pre-compiled SQL program** stored in the database. It takes parameters, executes logic, and can return results. Benefits: performance (pre-compiled), reusability, security (no direct table access)."

```sql
-- Create a stored procedure
DELIMITER //
CREATE PROCEDURE get_dept_employees(IN dept_name VARCHAR(50))
BEGIN
    SELECT e.name, e.salary
    FROM employees e
    JOIN departments d ON e.department_id = d.id
    WHERE d.name = dept_name
    ORDER BY e.salary DESC;
END //
DELIMITER ;

-- Call it
CALL get_dept_employees('Engineering');
```

### Stored Procedure vs Function

| Feature | Stored Procedure | Function |
|---------|-----------------|----------|
| Returns | 0 or more result sets | Exactly 1 value |
| Called with | `CALL proc_name()` | Used in `SELECT func()` |
| Can modify data? | ✅ Yes (INSERT/UPDATE/DELETE) | ❌ No (read-only in MySQL) |
| Use in WHERE? | ❌ No | ✅ Yes |
| Transaction control? | ✅ Can COMMIT/ROLLBACK | ❌ No |

```sql
-- Create a function
DELIMITER //
CREATE FUNCTION get_annual_salary(emp_id INT) 
RETURNS DECIMAL(12,2)
DETERMINISTIC
BEGIN
    DECLARE salary DECIMAL(10,2);
    SELECT e.salary INTO salary FROM employees e WHERE e.id = emp_id;
    RETURN salary * 12;
END //
DELIMITER ;

-- Use in a query
SELECT name, get_annual_salary(id) AS annual FROM employees;
```

---

# 🔔 PART 6: Triggers

> [!info] 🗣️ Interview Answer
> "A trigger is a stored program that **automatically fires** when a specific event (INSERT, UPDATE, DELETE) happens on a table. Used for auditing, validation, and maintaining data consistency."

```sql
-- Create an audit trigger
DELIMITER //
CREATE TRIGGER salary_audit
AFTER UPDATE ON employees
FOR EACH ROW
BEGIN
    IF OLD.salary != NEW.salary THEN
        INSERT INTO salary_changes (emp_id, old_salary, new_salary, changed_at)
        VALUES (OLD.id, OLD.salary, NEW.salary, NOW());
    END IF;
END //
DELIMITER ;
```

### When Triggers Fire

```mermaid
flowchart LR
    B["BEFORE Trigger<br/>Can modify NEW values<br/>Can prevent operation"]:::amber
    --> OP["INSERT / UPDATE / DELETE<br/>The actual operation"]:::blue
    --> A["AFTER Trigger<br/>Can audit/log<br/>Can't modify current op"]:::green
    
    classDef amber fill:#f59e0b,color:#000
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
```

| Type | Use Case |
|------|----------|
| `BEFORE INSERT` | Validate data, set defaults, modify NEW values |
| `AFTER INSERT` | Audit logging, update related tables |
| `BEFORE UPDATE` | Prevent invalid updates, modify NEW values |
| `AFTER UPDATE` | Audit trail of changes |
| `BEFORE DELETE` | Prevent deletion of critical records |
| `AFTER DELETE` | Cascade custom cleanup, archive |

> [!warning] ⚠️ Trigger Caution
> - Don't put heavy logic in triggers (hidden performance cost)
> - Triggers calling other triggers = debugging nightmare
> - Can't call stored procedures in MySQL triggers easily
> - Consider application-level logic instead for complex cases

---

# 🛡️ PART 7: SQL Injection

> [!danger] 🔴 Not just theory — this shows you understand **real-world security**.

> [!info] 🗣️ Interview Answer
> "SQL injection is an attack where malicious SQL code is inserted into input fields and executed by the database. It happens when user input is **directly concatenated** into SQL queries without sanitization."

### How it Works

```
Username field: admin' --
Password field: anything

Resulting query:
SELECT * FROM users WHERE username = 'admin' --' AND password = 'anything'
                                        ↑ everything after -- is a comment!
```

The attacker bypasses the password check entirely!

### Prevention

```sql
-- ❌ VULNERABLE (string concatenation)
query = "SELECT * FROM users WHERE name = '" + userInput + "'"

-- ✅ SAFE (parameterized query / prepared statement)
query = "SELECT * FROM users WHERE name = ?"
-- The database engine escapes the input automatically
```

| Prevention Method | How |
|-------------------|-----|
| **Prepared Statements** | Use `?` placeholders — DB engine handles escaping |
| **Input Validation** | Whitelist allowed characters, reject special chars |
| **ORM** | Sequelize/Prisma generate safe queries automatically |
| **Least Privilege** | DB user used by app should ONLY have needed permissions |
| **WAF** | Web Application Firewall blocks common injection patterns |

---

# 🔄 PART 8: Locking & Deadlocks

> [!info] 🗣️ Interview Answer
> "Locks prevent multiple transactions from modifying the same data simultaneously. A deadlock occurs when two transactions are each waiting for the lock the other holds."

### Lock Types

| Lock | Also Called | Allows |
|------|-----------|--------|
| **Shared Lock (S)** | Read Lock | Other transactions can READ but NOT write |
| **Exclusive Lock (X)** | Write Lock | NO other transaction can read OR write |

### Deadlock Visual

```mermaid
flowchart LR
    T1["Transaction A<br/>Holds Lock on Row 1<br/>Wants Lock on Row 2"]:::blue
    T2["Transaction B<br/>Holds Lock on Row 2<br/>Wants Lock on Row 1"]:::red
    
    T1 -->|"⏳ Waiting for Row 2"| T2
    T2 -->|"⏳ Waiting for Row 1"| T1
    
    classDef blue fill:#3b82f6,color:#fff
    classDef red fill:#ef4444,color:#fff
```

> **Neither can proceed → DEADLOCK!**
> Database detects it and kills one transaction (victim), rolling it back.

### How to Prevent Deadlocks

| Method | How |
|--------|-----|
| **Consistent ordering** | Always lock tables/rows in same order (A→B, never B→A) |
| **Short transactions** | The shorter the transaction, the less chance of deadlock |
| **Timeout** | Set lock wait timeout — give up instead of waiting forever |
| **Avoid user interaction** | Don't keep locks while waiting for user input |

---

# 🆚 PART 9: SQL vs NoSQL (Quick Comparison)

> [!info] 🗣️ Interview Answer
> "SQL databases are relational, use structured schemas, and are best for complex queries and ACID transactions. NoSQL databases are non-relational, schema-flexible, and optimized for horizontal scaling and specific data patterns."

<table>
<tr><th>Feature</th><th style="background:#3b82f620">SQL (MySQL, PostgreSQL)</th><th style="background:#22c55e20">NoSQL (MongoDB, Redis)</th></tr>
<tr><td><b>Schema</b></td><td>Fixed, predefined</td><td>Dynamic, flexible</td></tr>
<tr><td><b>Data Model</b></td><td>Tables with rows & columns</td><td>Documents, key-value, graph, wide-column</td></tr>
<tr><td><b>Scaling</b></td><td>Vertical (bigger server)</td><td>Horizontal (more servers)</td></tr>
<tr><td><b>Transactions</b></td><td>Strong ACID</td><td>Eventual consistency (usually)</td></tr>
<tr><td><b>Joins</b></td><td>Native, optimized</td><td>Manual / aggregation pipeline</td></tr>
<tr><td><b>Best For</b></td><td>Banking, e-commerce, relationships</td><td>Real-time, IoT, content management</td></tr>
<tr><td><b>Query Language</b></td><td>SQL (standardized)</td><td>Proprietary (MongoDB query syntax, etc.)</td></tr>
</table>

> [!tip] 💡 Use SQL when: complex relationships, ACID needed, structured data
> 💡 Use NoSQL when: massive scale, flexible schema, specific access patterns (cache, graph, time-series)

---

# 🗣️ Theory Quick-Fire — Speak These Out Loud

| Question | Your Answer |
|----------|-------------|
| What is normalization? | Process of organizing DB to reduce redundancy, prevent anomalies. Split into related tables. |
| Explain 1NF, 2NF, 3NF | 1NF=atomic values, 2NF=no partial deps, 3NF=no transitive deps |
| What are ACID properties? | Atomicity(all-or-nothing), Consistency(valid states), Isolation(no interference), Durability(permanent after commit) |
| What is a deadlock? | Two transactions each waiting for the other's lock. DB kills one to resolve. |
| View vs Table? | View is virtual (stored query, no data). Table stores actual data. |
| Stored Procedure vs Function? | SP can modify data + return multiple results. Function returns 1 value, used in SELECT. |
| What is SQL injection? | Malicious SQL in user input. Prevent with prepared statements. |
| Trigger? | Auto-fires on INSERT/UPDATE/DELETE. Used for auditing, validation. |
| SQL vs NoSQL? | SQL=structured/ACID/vertical-scaling. NoSQL=flexible/eventual-consistency/horizontal-scaling. |
| Isolation levels? | READ UNCOMMITTED < READ COMMITTED < REPEATABLE READ < SERIALIZABLE. Higher=safer+slower. |
| What are dirty/phantom reads? | Dirty=reading uncommitted data. Phantom=getting different row count on re-query. |
| Shared vs Exclusive lock? | Shared=read lock, multiple allowed. Exclusive=write lock, only one. |

---

#sql #theory #normalization #acid #transactions #placement
