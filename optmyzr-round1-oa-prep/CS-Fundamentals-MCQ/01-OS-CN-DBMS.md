# 💾 OS + CN + DBMS — Quick MCQ Prep

> [!info] Some Glassdoor reviews mention OS/CN/DBMS MCQs in Optmyzr OAs. This is a rapid-fire prep — 15 min read, covers the most likely MCQ topics.

---

## 🖥️ Operating Systems — Key Concepts

### Process vs Thread

| Feature | Process | Thread |
|---------|---------|--------|
| Memory | ==Separate== address space | ==Shared== address space |
| Communication | IPC (pipes, sockets) | Direct shared memory |
| Creation cost | Heavy | Light |
| Crash impact | Isolated | ==Can crash entire process== |
| Context switch | Expensive | Cheaper |

> [!tip] **Memory hook:** Thread = "lightweight process" that shares its parent's memory.

### CPU Scheduling Algorithms

| Algorithm | Type | Starvation? | Key Property |
|-----------|------|-------------|-------------|
| **FCFS** | Non-preemptive | No | Convoy effect (long waits behind long jobs) |
| **SJF** | Non-preemptive | ==Yes== | Optimal average wait time |
| **SRTF** | Preemptive SJF | ==Yes== | Preempts when shorter job arrives |
| **Round Robin** | Preemptive | No | ==Time quantum== based, fair |
| **Priority** | Both | ==Yes== | Solved by ==aging== |

> [!warning] **MCQ trap:** SJF has minimum average waiting time but causes starvation!

### Deadlock — 4 Necessary Conditions

> [!danger] ALL 4 must be present simultaneously for deadlock:
> 1. **Mutual Exclusion** — resource can't be shared
> 2. **Hold and Wait** — process holds one resource, waits for another
> 3. **No Preemption** — resource can't be forcibly taken
> 4. **Circular Wait** — circular chain of processes waiting

> **Memory trick:** ==M-H-N-C== → "**M**y **H**ands **N**ever **C**ircle"

### Memory Management

| Concept | Meaning |
|---------|---------|
| **Paging** | Fixed-size memory blocks (pages). ==No external fragmentation==. |
| **Segmentation** | Variable-size blocks. Can have external fragmentation. |
| **Virtual Memory** | Uses disk as extension of RAM. Allows running processes larger than physical memory. |
| **Page Fault** | Requested page not in RAM → load from disk |
| **Thrashing** | Too many page faults → CPU spends more time swapping than executing |

### Page Replacement Algorithms

| Algorithm | Description |
|-----------|-------------|
| **FIFO** | Replace oldest page |
| **LRU** | Replace ==least recently used== |
| **Optimal** | Replace page not needed for longest time (theoretical, can't implement) |

> [!warning] **Belady's Anomaly:** In FIFO, ==more frames can cause MORE page faults!== LRU and Optimal don't suffer from this.

### Semaphore & Mutex

| Feature | Mutex | Semaphore |
|---------|-------|-----------|
| Values | 0 or 1 (binary) | 0 to N (counting) |
| Purpose | ==Mutual exclusion== | Resource counting / signaling |
| Owner | Yes (only owner can unlock) | No owner |

---

## 🌐 Computer Networks — Key Concepts

### OSI Model — 7 Layers

```
7. Application    (HTTP, FTP, SMTP, DNS)  ← User interacts here
6. Presentation   (Encryption, Compression, SSL/TLS)
5. Session        (Session management, authentication)
4. Transport      (TCP, UDP)  ← Port numbers
3. Network        (IP, ICMP, Routing)  ← IP addresses
2. Data Link      (MAC, Ethernet, Switch)  ← MAC addresses  
1. Physical       (Cables, Signals, Hub)  ← Bits
```

> **Memory trick:** "**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing" (top→bottom)
> Or bottom-up: "**P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way"

### TCP vs UDP

| Feature | TCP | UDP |
|---------|-----|-----|
| Connection | ==Connection-oriented== | ==Connectionless== |
| Reliability | Reliable (ACK, retransmission) | Unreliable |
| Ordering | Guarantees order | No ordering |
| Speed | Slower | ==Faster== |
| Header size | 20 bytes | 8 bytes |
| Use cases | HTTP, FTP, Email | DNS, Video streaming, Gaming |

### TCP 3-Way Handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN (seq=x)
    S->>C: SYN-ACK (seq=y, ack=x+1)
    C->>S: ACK (ack=y+1)
    Note over C,S: Connection Established!
```

### IP Addressing

| Class | Range | Default Mask | Networks | Hosts |
|-------|-------|--------------|----------|-------|
| A | 1-126 | 255.0.0.0 | 126 | ~16M |
| B | 128-191 | 255.255.0.0 | ~16K | ~65K |
| C | 192-223 | 255.255.255.0 | ~2M | 254 |

> [!info] **Private IP Ranges:**
> - 10.0.0.0/8 (Class A)
> - 172.16.0.0/12 (Class B)
> - 192.168.0.0/16 (Class C)

### Key Protocols

| Protocol | Port | Layer | Purpose |
|----------|------|-------|----------|
| HTTP | 80 | Application | Web pages |
| HTTPS | 443 | Application | Secure web |
| FTP | 20/21 | Application | File transfer |
| SSH | 22 | Application | Secure shell |
| DNS | 53 | Application | Domain → IP |
| SMTP | 25 | Application | Send email |
| DHCP | 67/68 | Application | Auto IP assignment |

### Network Devices

| Device | Layer | Function |
|--------|-------|----------|
| **Hub** | Physical (1) | Broadcasts to all ports |
| **Switch** | Data Link (2) | Uses MAC address, sends to correct port |
| **Router** | Network (3) | Uses IP address, routes between networks |

---

## 🗄️ DBMS — Key Concepts

### ACID Properties (Transaction)

| Letter | Property | Meaning |
|--------|----------|---------|
| **A** | Atomicity | All or nothing — transaction fully completes or fully rolls back |
| **C** | Consistency | DB goes from one valid state to another |
| **I** | Isolation | Concurrent transactions don't interfere |
| **D** | Durability | Once committed, changes survive crashes |

### Normalization

| Normal Form | Rule | Eliminates |
|-------------|------|-----------|
| **1NF** | No multi-valued attributes | Repeating groups |
| **2NF** | 1NF + No partial dependency | Partial dependency on composite key |
| **3NF** | 2NF + No transitive dependency | A→B→C (remove B→C) |
| **BCNF** | Every determinant is a candidate key | Edge cases of 3NF |

> [!example]- **Quick example (click)**
> ```
> NOT 1NF:
> | StudentID | Courses      |
> | 1         | Math, Physics|  ← Multi-valued!
> 
> 1NF:
> | StudentID | Course  |
> | 1         | Math    |
> | 1         | Physics |
> ```

### Keys

| Key Type | Definition |
|----------|-----------|
| **Primary Key** | Uniquely identifies each row. Not NULL. |
| **Candidate Key** | All possible primary keys |
| **Foreign Key** | References primary key of another table |
| **Super Key** | Any set of columns that uniquely identifies rows |
| **Composite Key** | Primary key made of 2+ columns |

### Joins (Quick Visual)

```
INNER JOIN: Only matching rows from both tables
LEFT JOIN:  All from left + matching from right (NULL if no match)
RIGHT JOIN: All from right + matching from left
FULL OUTER: All from both (NULL where no match)
CROSS JOIN: Cartesian product (every row × every row)
```

### Indexing

> [!info] **Index = data structure that speeds up searches (like book index)**
> - **B-Tree Index:** Default, good for range queries and equality
> - **Hash Index:** Only for equality (exact match), O(1) average
> - **Clustered Index:** Data stored in index order (only 1 per table)
> - **Non-clustered:** Pointer to data rows (can have multiple)

### SQL vs NoSQL

| Feature | SQL (Relational) | NoSQL |
|---------|------------------|-------|
| Schema | Fixed schema | ==Dynamic/flexible== |
| Scaling | Vertical | ==Horizontal== |
| ACID | Strong | Eventual consistency |
| Examples | MySQL, PostgreSQL | MongoDB, Redis, Cassandra |
| Best for | Structured, relationships | Unstructured, high scale |

---

## 🧩 Quick-Fire MCQ Practice (15 Questions)

### Q1. Which scheduling algorithm can cause starvation?
> [!example]- **Answer**
> **SJF (Shortest Job First)** and **Priority Scheduling** — long/low-priority jobs may never run.

### Q2. What causes thrashing?
> [!example]- **Answer**
> **High degree of multiprogramming** — too many processes, not enough frames, excessive page faults.

### Q3. TCP is ___, UDP is ___.
> [!example]- **Answer**
> TCP = **connection-oriented, reliable**. UDP = **connectionless, unreliable (but faster)**.

### Q4. Which layer does a Router operate at?
> [!example]- **Answer**
> **Network layer (Layer 3)** — uses IP addresses for routing.

### Q5. What are ACID properties?
> [!example]- **Answer**
> **Atomicity, Consistency, Isolation, Durability** — properties of database transactions.

### Q6. Primary key vs Foreign key?
> [!example]- **Answer**
> - **Primary key:** Uniquely identifies a row in its own table. Cannot be NULL.
> - **Foreign key:** References the primary key of another table. Can be NULL.

### Q7. 3NF eliminates:
> [!example]- **Answer**
> **Transitive dependencies.** If A→B and B→C, remove the transitive path.

### Q8. DNS port number?
> [!example]- **Answer**
> **53** (uses both TCP and UDP).

### Q9. What is a deadlock?
> [!example]- **Answer**
> When two or more processes are waiting for each other's resources, and none can proceed. Requires all 4 conditions: Mutual Exclusion, Hold & Wait, No Preemption, Circular Wait.

### Q10. Belady's Anomaly occurs in which algorithm?
> [!example]- **Answer**
> **FIFO** page replacement. More frames can cause more page faults.

### Q11. What does ARP do?
> [!example]- **Answer**
> **Address Resolution Protocol** — maps IP address → MAC address.

### Q12. Clustered vs Non-clustered index?
> [!example]- **Answer**
> - **Clustered:** Data rows physically sorted by index. Only 1 per table.
> - **Non-clustered:** Separate structure pointing to data. Multiple allowed.

### Q13. What is a semaphore?
> [!example]- **Answer**
> A synchronization tool with a counter. Binary semaphore (0/1) works like mutex. Counting semaphore allows N concurrent accesses.

### Q14. HTTP uses which protocol?
> [!example]- **Answer**
> **TCP** (port 80 for HTTP, port 443 for HTTPS). Needs reliable delivery.

### Q15. What is view in SQL?
> [!example]- **Answer**
> A **virtual table** based on a SELECT query. Doesn't store data itself, just stores the query. Can be used for security (restrict column access) and simplification.

---

> [!success] **CS Fundamentals done! Final stop →** [[../Aptitude/00-Quick-Aptitude]]

#os #cn #dbms #fundamentals #optmyzr
