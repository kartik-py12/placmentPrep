# 🗄️ DBMS — Interview Essentials

---

## 1. Keys

| Key | Definition | Example |
|-----|-----------|---------|
| **Super Key** | Any set of attributes that uniquely identifies a row | {emp_id}, {emp_id, name}, {emp_id, email} |
| **Candidate Key** | Minimal super key (no redundant attributes) | {emp_id}, {email} |
| **Primary Key** | Chosen candidate key. NOT NULL, unique. | emp_id |
| **Foreign Key** | References primary key of another table | dept_id in employees → departments.dept_id |
| **Composite Key** | Primary key with 2+ columns | (student_id, course_id) in enrollments |
| **Alternate Key** | Candidate keys not chosen as primary | email (if emp_id is PK) |

---

## 2. ER Diagram Concepts

| Component | Symbol | Example |
|-----------|--------|---------|
| Entity | Rectangle | Student, Course |
| Attribute | Oval | name, roll_no |
| Relationship | Diamond | "enrolls in" |
| Weak Entity | Double rectangle | Depends on strong entity (no own PK) |
| Derived Attribute | Dashed oval | age (from DOB) |
| Multivalued | Double oval | phone_numbers |

### Cardinality
- **1:1** — One person has one passport
- **1:N** — One department has many employees
- **M:N** — Students enroll in many courses, courses have many students

---

## 3. Normalization

> [!danger] Most Asked Topic
> You WILL get asked "explain 1NF to BCNF with examples"

### Unnormalized (UNF)
| student | subjects |
|---------|----------|
| Amit | Math, Physics, Chemistry |
| Priya | Math, Biology |

### 1NF — Atomic Values
Each cell has ONE value. No repeating groups.

| student | subject |
|---------|---------|
| Amit | Math |
| Amit | Physics |
| Amit | Chemistry |
| Priya | Math |
| Priya | Biology |

### 2NF — No Partial Dependency
Remove partial dependency on a **composite key**. Every non-key attribute depends on the **whole** primary key.

```
Before (PK = student_id + course_id):
| student_id | course_id | student_name | grade |
student_name depends ONLY on student_id → partial dependency!

Fix: Split into two tables:
Students(student_id, student_name)
Enrollments(student_id, course_id, grade)
```

### 3NF — No Transitive Dependency
Non-key attribute should not depend on another non-key attribute.

```
Before:
| emp_id | dept_id | dept_name |
dept_name depends on dept_id (not on emp_id directly) → transitive!

Fix:
Employees(emp_id, dept_id)
Departments(dept_id, dept_name)
```

### BCNF (Boyce-Codd NF)
For every functional dependency X → Y, X must be a **superkey**. Stricter than 3NF.

```
Before:
| student | subject | professor |
subject → professor (professor teaches only one subject)
student + subject → PK

But subject alone determines professor, and subject is NOT a superkey!

Fix: Split into:
StudentSubject(student, subject)
SubjectProfessor(subject, professor)
```

---

## 4. ACID Properties

| Property | Meaning | Example |
|----------|---------|---------|
| **Atomicity** | All or nothing. Transaction fully completes or fully rolls back. | Transfer ₹100: debit AND credit both happen or neither. |
| **Consistency** | Database moves from one valid state to another. Constraints maintained. | Balance can't go negative if CHECK constraint exists. |
| **Isolation** | Concurrent transactions don't interfere. | Two people booking last seat — only one succeeds. |
| **Durability** | Once committed, data survives crashes (written to disk). | After "COMMIT", data persists even if power goes out. |

### Isolation Levels (Low → High isolation)

| Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|-------|-----------|---------------------|-------------|
| Read Uncommitted | ✅ Yes | ✅ Yes | ✅ Yes |
| Read Committed | ❌ No | ✅ Yes | ✅ Yes |
| Repeatable Read | ❌ No | ❌ No | ✅ Yes |
| Serializable | ❌ No | ❌ No | ❌ No |

**Dirty Read**: Reading uncommitted data from another transaction.
**Non-Repeatable Read**: Same query gives different results in same transaction.
**Phantom Read**: New rows appear/disappear between reads in same transaction.

---

## 5. Indexing

### What is an Index?
Data structure (usually **B+ Tree**) that speeds up lookups. Like a book's index — find page without reading every page.

### B+ Tree Index
- Balanced tree. All data in **leaf nodes** (linked for range queries).
- Lookup: O(log n). Range queries efficient.
- Default index type in most RDBMS.

### Hash Index
- Key → hash → bucket → record.
- O(1) for exact lookups. Useless for range queries.

### When to Index
- ✅ Columns in WHERE, JOIN, ORDER BY, GROUP BY
- ✅ High cardinality columns (many unique values)
- ✅ Frequently queried, rarely updated
- ❌ Small tables, low cardinality (gender), frequently updated columns

### Clustered vs Non-Clustered
| Feature | Clustered | Non-Clustered |
|---------|-----------|---------------|
| Physical order? | Yes — data sorted on disk | No — separate index structure |
| Per table | Only 1 | Multiple allowed |
| Speed | Faster for range queries | Extra lookup (index → pointer → data) |
| Example | Primary key (auto-created) | CREATE INDEX idx_name ON users(name) |

---

## 6. Transactions & Concurrency Control

### Schedules
- **Serial**: Transactions execute one after another. Always consistent but slow.
- **Serializable**: Concurrent but equivalent to some serial schedule. The goal.

### Conflict Serializability
Two operations conflict if they're from different transactions, access same data, and at least one is WRITE.

### Locking
- **Shared Lock (S)**: Read-only. Multiple transactions can hold.
- **Exclusive Lock (X)**: Read+Write. Only one transaction.
- **2-Phase Locking (2PL)**: Growing phase (acquire locks) → Shrinking phase (release locks). Guarantees serializability.

### Deadlock Handling
- **Prevention**: Timestamp-based (Wait-Die, Wound-Wait)
- **Detection**: Wait-for graph. Cycle = deadlock.
- **Recovery**: Abort one transaction (victim selection).

---

## 7. SQL vs NoSQL

| Feature | SQL (Relational) | NoSQL |
|---------|-------------------|-------|
| Schema | Fixed, predefined | Flexible, schema-less |
| Scaling | Vertical (bigger server) | Horizontal (more servers) |
| ACID | Strong | Eventual consistency (BASE) |
| Data model | Tables/rows/columns | Document, Key-Value, Graph, Column |
| Joins | Powerful joins | Usually no joins (denormalized) |
| Examples | MySQL, PostgreSQL, Oracle | MongoDB, Redis, Cassandra, Neo4j |
| Best for | Complex queries, transactions | High volume, flexible schema, speed |

### NoSQL Types
- **Document**: MongoDB (JSON-like). Flexible schema. Good for content, catalogs.
- **Key-Value**: Redis. Super fast. Caching, sessions.
- **Column-family**: Cassandra. Wide columns. Time-series, IoT.
- **Graph**: Neo4j. Nodes + edges. Social networks, recommendations.

### CAP Theorem
Pick 2 of 3 (can't have all in distributed system):
- **Consistency**: Every read gets most recent write
- **Availability**: Every request gets a response
- **Partition Tolerance**: System works despite network failures

In practice: Network partitions happen, so choose CP or AP.
- CP: MongoDB, Redis (sacrifice availability)
- AP: Cassandra, DynamoDB (sacrifice consistency)

---

## 8. Stored Procedures vs Functions vs Triggers vs Views

| Feature | Stored Procedure | Function | Trigger | View |
|---------|-----------------|----------|---------|------|
| Returns | Optional (OUT params) | Must return value | No return | Result set |
| Called by | CALL/EXEC | SELECT/expressions | Automatic (event) | SELECT |
| DML allowed? | Yes | Limited (implementation varies) | Yes | Depends |
| Use case | Business logic | Compute values | Audit, auto-update | Virtual table |

---

## Quick Answer Bank

| Question | Answer |
|----------|--------|
| Schema vs Instance? | Schema = design/structure (constant). Instance = data at a point in time (changes). |
| DDL vs DML vs DCL? | DDL: CREATE/ALTER/DROP. DML: SELECT/INSERT/UPDATE/DELETE. DCL: GRANT/REVOKE. |
| DELETE vs TRUNCATE vs DROP? | DELETE: row-by-row, logged, WHERE allowed. TRUNCATE: all rows, minimal logging, faster. DROP: removes table entirely. |
| Natural vs Surrogate Key? | Natural: real-world (email). Surrogate: artificial (auto-increment id). Surrogate preferred — stable, simple. |
| Denormalization? | Adding redundancy intentionally for read performance. Trade-off: faster reads, slower writes, data inconsistency risk. |
| ORM? | Object-Relational Mapping. Maps DB tables to code objects. Examples: Mongoose, Sequelize, Prisma. |

---

#dbms #database #placement-arsenal
