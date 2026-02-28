# 00 — ACID Transactions & Why Distributed Is Hard

> **Pre-req:** Basic database knowledge (SQL, tables, queries).  
> **Goal:** Understand ACID guarantees, why they break across services, and the fundamental challenges of distributed data.

---

## 1 — ACID — The Foundation

Every database course teaches ACID but most people can't explain it well in interviews.

### 1.1 — The Four Properties

| Property | Meaning | Bank Transfer Example |
|----------|---------|----------------------|
| **A**tomicity | All-or-nothing — entire transaction succeeds or entirely rolls back | ₹500 debited from A AND credited to B, or NEITHER happens |
| **C**onsistency | DB moves from one valid state to another — all rules/constraints are met | Total money across accounts stays the same |
| **I**solation | Concurrent transactions don't interfere with each other | Two transfers to account B don't overwrite each other |
| **D**urability | Once committed, data survives crashes (written to disk) | After "transfer success", restarting DB still shows the transfer |

### 1.2 — ACID in SQL

```sql
-- Transfer ₹500 from account A to account B
BEGIN TRANSACTION;

  -- Debit from A
  UPDATE accounts SET balance = balance - 500 WHERE id = 'A';
  
  -- Credit to B  
  UPDATE accounts SET balance = balance + 500 WHERE id = 'B';
  
  -- Check constraint
  -- If A's balance went negative, this would fail
  
COMMIT;  -- Both changes are now permanent

-- If ANYTHING fails between BEGIN and COMMIT → ROLLBACK
-- Neither change takes effect → Atomicity!
```

### 1.3 — What Happens Without ACID?

```
Without Atomicity:
  ₹500 debited from A  ← succeeded
  Server crashes
  ₹500 NOT credited to B  ← never executed
  Result: ₹500 disappeared! 💸

Without Isolation:
  Transaction 1: Read A.balance = 1000, subtract 500 = 500
  Transaction 2: Read A.balance = 1000, subtract 300 = 700  (stale read!)
  Transaction 1: Write A.balance = 500
  Transaction 2: Write A.balance = 700  (overwrites T1!)
  Result: A should have 200, but has 700 → LOST UPDATE!
```

---

## 2 — Isolation Levels (Deep Dive)

### 2.1 — The Concurrency Problems

| Problem | What Happens | Example |
|---------|-------------|---------|
| **Dirty Read** | Read uncommitted data from another transaction | T1 sets price=999 (uncommitted). T2 reads 999. T1 rolls back. T2 used a price that never existed. |
| **Non-Repeatable Read** | Same row returns different values in same transaction | T1 reads price=500. T2 updates price=999 and commits. T1 reads again → 999. |
| **Phantom Read** | New rows appear in a repeated query | T1: `SELECT * WHERE price > 100` → 5 rows. T2 inserts a new row. T1 same query → 6 rows. |
| **Lost Update** | Two transactions overwrite each other | Both read balance=1000, both subtract, last write wins. |

### 2.2 — Isolation Levels

| Level | Dirty Read | Non-Repeatable | Phantom | Performance |
|-------|:---:|:---:|:---:|:---:|
| **READ UNCOMMITTED** | ❌ Possible | ❌ Possible | ❌ Possible | Fastest |
| **READ COMMITTED** | ✅ Prevented | ❌ Possible | ❌ Possible | Fast |
| **REPEATABLE READ** | ✅ Prevented | ✅ Prevented | ❌ Possible | Medium |
| **SERIALIZABLE** | ✅ Prevented | ✅ Prevented | ✅ Prevented | Slowest |

```sql
-- Set isolation level in PostgreSQL
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
BEGIN;
  SELECT balance FROM accounts WHERE id = 'A';
  -- Even if another transaction changes A's balance and commits,
  -- this transaction will still see the original value
COMMIT;
```

> [!info] Defaults
> PostgreSQL: READ COMMITTED. MySQL (InnoDB): REPEATABLE READ.  
> Most production systems use READ COMMITTED — good balance of safety vs performance.

---

## 3 — The Microservices Data Problem

### 3.1 — Monolith: Everything Is Easy

```
┌─────────────────────────────────┐
│         Monolith                │
│                                 │
│  BEGIN TRANSACTION;             │
│    deduct_inventory(item, 1);   │  ← All in one DB
│    charge_payment(user, 999);   │  ← Same transaction
│    create_order(user, item);    │  ← ACID guaranteed
│  COMMIT;                        │
│                                 │
│  ┌─────────────────────────┐   │
│  │     Single Database      │   │
│  │  orders │ inventory │ $  │   │
│  └─────────────────────────┘   │
└─────────────────────────────────┘
```

### 3.2 — Microservices: Everything Is Hard

```
┌──────────┐    ┌──────────┐    ┌──────────┐
│  Order    │    │ Inventory│    │ Payment  │
│  Service  │    │ Service  │    │ Service  │
│           │    │          │    │          │
│  ┌─────┐ │    │ ┌─────┐  │    │ ┌─────┐  │
│  │ DB1 │ │    │ │ DB2 │  │    │ │ DB3 │  │
│  └─────┘ │    │ └─────┘  │    │ └─────┘  │
└──────────┘    └──────────┘    └──────────┘

You CANNOT do: BEGIN TRANSACTION across DB1, DB2, DB3!
Each database has its own ACID — no cross-DB transactions.
```

<table><tr><td style="background:#ef444430; padding:12px;">
<strong>🔴 The Fundamental Problem</strong><br/>
In microservices, each service owns its data. There's <strong>no single transaction</strong> that spans multiple services. If Order Service succeeds but Payment Service fails, you have an <strong>inconsistent state</strong>.
</td></tr></table>

### 3.3 — What Can Go Wrong

```
ShopKart checkout flow:

1. Order Service:    Create order        ✅ Success
2. Inventory Service: Reserve item       ✅ Success  
3. Payment Service:   Charge user        ❌ FAILS (card declined)

Now what?
  - Order exists but shouldn't
  - Inventory is reserved but shouldn't be
  - We need to UNDO steps 1 and 2
  - But what if UNDO for step 2 also fails? 😱
```

---

## 4 — Two-Phase Commit (2PC)

The "textbook" solution for distributed transactions. Important to know, but rarely used in microservices.

### 4.1 — How It Works

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Order DB
    participant B as Payment DB

    Note over C,B: Phase 1: PREPARE (Voting)
    C->>A: "Can you commit?"
    C->>B: "Can you commit?"
    A-->>C: "Yes, I'm prepared" (locks held)
    B-->>C: "Yes, I'm prepared" (locks held)

    Note over C,B: Phase 2: COMMIT
    C->>A: "COMMIT"
    C->>B: "COMMIT"
    A-->>C: "Done"
    B-->>C: "Done"
```

### 4.2 — The Problems with 2PC

| Problem | Description |
|---------|------------|
| **Blocking** | If coordinator crashes in Phase 2, ALL participants are stuck holding locks waiting forever |
| **Single Point of Failure** | Coordinator crash = entire system stuck |
| **Performance** | Locks held across network calls = very slow |
| **Availability** | All participants must be online at the same time |
| **Not microservice-friendly** | Requires tight coupling between databases |

<table><tr><td style="background:#f59e0b30; padding:12px;">
<strong>⚠️ 2PC in Practice</strong><br/>
Used in: Traditional enterprise systems, databases on the same network (XA transactions).<br/>
NOT used in: Microservices, cloud-native systems, high-availability systems.<br/>
Interview answer: "I know 2PC, but for microservices we use the Saga pattern instead."
</td></tr></table>

---

## 5 — The CAP Theorem

### 5.1 — The Three Properties

| Property | Meaning |
|----------|---------|
| **C**onsistency | Every read receives the most recent write (all nodes see same data) |
| **A**vailability | Every request gets a response (even if stale) |
| **P**artition Tolerance | System works even if network between nodes fails |

### 5.2 — The Theorem

> In a distributed system, when a network partition occurs, you must choose **either Consistency or Availability** — you cannot have both.

```
Normal operation: You have all three (C + A + P)

Network partition happens (P is forced):
  ┌──────────┐    ✂️ NETWORK DOWN    ┌──────────┐
  │  Node 1   │ ✂️✂️✂️✂️✂️✂️✂️✂️✂️✂️ │  Node 2   │
  │ data: v1  │                      │ data: v1  │
  └──────────┘                      └──────────┘

Client writes v2 to Node 1. What does Node 2 do?

Choice 1 — CONSISTENCY (CP):
  Node 2 refuses reads until it syncs with Node 1
  → Consistent but UNAVAILABLE

Choice 2 — AVAILABILITY (AP):
  Node 2 serves stale data (v1) to readers
  → Available but INCONSISTENT
```

### 5.3 — Real Systems

| System | Type | Trade-off |
|--------|:---:|---------|
| PostgreSQL (single) | CA | No partition tolerance (single node) |
| MongoDB (w majority) | CP | Refuses writes if can't reach majority |
| Cassandra | AP | Always available, may serve stale data |
| Redis Cluster | AP | Available, eventually consistent |
| etcd / ZooKeeper | CP | Consistent, may be unavailable during partition |
| DynamoDB | **Tunable** | Can choose per-query! |

> [!tip] Interview Tip
> CAP is about trade-offs during partitions. In normal operation, you get all three. The question is: what do you sacrifice when things go wrong?

---

## 6 — BASE vs ACID

Microservices often follow BASE instead of ACID.

| ACID | BASE |
|------|------|
| **A**tomicity | **B**asically **A**vailable |
| **C**onsistency | **S**oft state |
| **I**solation | **E**ventual consistency |
| **D**urability | |
| Strong consistency | Eventual consistency |
| Pessimistic (lock everything) | Optimistic (handle conflicts) |
| Traditional databases | Distributed systems |

### 6.1 — Eventual Consistency

```
Write to Order Service:
  t=0:  Order Service DB: status = "CREATED"
  t=0:  Inventory Service DB: stock = 100  (not yet updated)

  t=100ms: Event arrives at Inventory Service
  t=100ms: Inventory Service DB: stock = 99

  t=200ms: Both services are consistent again

The system was INCONSISTENT for 100-200ms but eventually became consistent.
For most use cases, this is FINE.
```

### 6.2 — When Eventual Consistency Is OK

<table>
<tr><td style="background:#22c55e20; padding:12px;">
<strong>✅ OK with eventual consistency:</strong><br/>
• Social media likes/follower counts<br/>
• Product reviews and ratings<br/>
• Inventory counts (approximate is fine for display)<br/>
• Email notifications<br/>
• Analytics and reporting
</td></tr>
<tr><td style="background:#ef444430; padding:12px;">
<strong>❌ Need strong consistency:</strong><br/>
• Bank account balance (during transfer)<br/>
• Seat booking (double-booking is catastrophic)<br/>
• Stock trading (price must be exact)<br/>
• Distributed locks
</td></tr>
</table>

---

## 7 — Solutions for Distributed Data (Overview)

| Pattern | How | Consistency | Complexity |
|---------|-----|:---:|:---:|
| **2PC** | Coordinator + prepare/commit | Strong | High |
| **Saga** | Chain of local transactions + compensations | Eventual | Medium |
| **Outbox Pattern** | Write event + data in same local transaction | At-least-once | Medium |
| **Event Sourcing** | Store events, not state | Eventual | High |
| **CQRS** | Separate read/write models | Eventual | High |

> [!info] Next Files
> The Saga pattern is covered in detail in [02-Saga-Pattern-Implementation.md](./02-Saga-Pattern-Implementation.md).  
> Consistency models are covered in [01-Consistency-Models.md](./01-Consistency-Models.md).

---

## 8 — The Outbox Pattern (Quick Introduction)

The most practical pattern for reliable event publishing.

```
Problem:
  1. Save order to DB           ← What if this succeeds...
  2. Publish event to Kafka     ← ...but this fails?

  DB is updated but event is lost. Other services never know.

Outbox solution:
  1. Save order + event in the SAME DB transaction (atomicity!)
  2. Separate process reads outbox table → publishes to Kafka
  3. Marks event as published
```

```sql
-- Single atomic transaction
BEGIN;
  INSERT INTO orders (id, user_id, status, total)
    VALUES (1, 42, 'CREATED', 999);
  
  INSERT INTO outbox (event_type, payload, published)
    VALUES ('order.created', '{"orderId": 1, "total": 999}', false);
COMMIT;
-- Both succeed or both fail — ACID!
```

```js
// Separate poller/CDC process
async function publishOutboxEvents() {
  const events = await db.query(
    'SELECT * FROM outbox WHERE published = false ORDER BY created_at LIMIT 100'
  );

  for (const event of events.rows) {
    await kafka.send({
      topic: event.event_type,
      messages: [{ value: event.payload }]
    });
    await db.query('UPDATE outbox SET published = true WHERE id = $1', [event.id]);
  }
}

// Run every second
setInterval(publishOutboxEvents, 1000);
```

---

## 9 — Interview Quick-Fire

<table><tr><td style="background:#f59e0b30; padding:12px;">

**Q: What is ACID?**  
Atomicity (all or nothing), Consistency (valid state to valid state), Isolation (concurrent transactions don't interfere), Durability (committed data survives crashes).

**Q: Why can't we use normal transactions across microservices?**  
Each service has its own database. Databases can't participate in a single transaction across network boundaries without 2PC, which is blocking and impractical for microservices.

**Q: What is 2PC and why isn't it used in microservices?**  
Two-Phase Commit: coordinator asks all to prepare, then commit. Problems: blocking (if coordinator fails, all stuck), slow (locks across network), and poor availability. Microservices use Saga instead.

**Q: Explain CAP theorem.**  
In a distributed system during a network partition, you must choose Consistency (all nodes see same data) or Availability (all nodes respond). In normal operation you have both. P is not optional — networks WILL partition.

**Q: ACID vs BASE?**  
ACID = strong consistency, pessimistic, traditional DB. BASE = eventual consistency, optimistic, distributed systems. Microservices typically follow BASE — accept temporary inconsistency for availability and scalability.

**Q: What is the Outbox pattern?**  
Write data AND event in the same local DB transaction (atomicity). A separate process reads the outbox table and publishes events to the message broker. Guarantees at-least-once event delivery.

</td></tr></table>

---

## Self-Check

- [ ] I can explain each ACID property with examples
- [ ] I know the 4 isolation levels and what problems each prevents
- [ ] I understand why distributed transactions are fundamentally hard
- [ ] I can explain 2PC and its problems
- [ ] I know the CAP theorem and can categorize real systems
- [ ] I understand ACID vs BASE and when to use each
- [ ] I can explain eventual consistency with a real scenario
- [ ] I know the Outbox pattern for reliable event publishing

---

**Next →** [01-Consistency-Models.md](./01-Consistency-Models.md) — Deep dive into consistency models, conflict resolution, and idempotency
