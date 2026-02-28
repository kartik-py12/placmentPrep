# 01 — Consistency Models & Conflict Resolution

> **Pre-req:** [00-ACID-And-Distributed-Problems.md](./00-ACID-And-Distributed-Problems.md) — ACID, CAP, BASE.  
> **Goal:** Understand consistency spectrums, conflict resolution, idempotency, and practical patterns for microservices.

---

## 1 — The Consistency Spectrum

Consistency isn't binary — it's a spectrum from strongest to weakest.

```
STRONGEST ◄──────────────────────────────────────► WEAKEST

Linearizable → Sequential → Causal → Eventual → No Guarantee
     │              │           │          │
  "Behaves       "Same      "Cause     "Will
   like one      order for   before     converge
   machine"      everyone"   effect"    ...sometime"
```

### 1.1 — Detailed Comparison

| Model | Guarantee | Performance | Example System |
|-------|-----------|:---:|---------|
| **Linearizable** | Every read returns most recent write, globally ordered | Slowest | Google Spanner, etcd |
| **Sequential** | All processes see same order (but not necessarily real-time) | Slow | ZooKeeper |
| **Causal** | If A caused B, everyone sees A before B | Medium | MongoDB (causal sessions) |
| **Eventual** | All replicas converge to same state eventually | Fast | Cassandra, DynamoDB |
| **Read-your-writes** | You always see your own writes | Fast | Most practical systems |

---

## 2 — Eventual Consistency In Practice

### 2.1 — The Timeline

```
Client writes "price = 999" to Node 1 at t=0

Timeline:
  t=0ms:     Node 1: price = 999 ✅
  t=0ms:     Node 2: price = 500 ❌ (stale)
  t=0ms:     Node 3: price = 500 ❌ (stale)
  t=50ms:    Replication to Node 2...
  t=50ms:    Node 2: price = 999 ✅
  t=100ms:   Replication to Node 3...
  t=100ms:   Node 3: price = 999 ✅
  t=100ms+:  ALL CONSISTENT ✅
```

### 2.2 — The "Read After Write" Problem

```
ShopKart scenario:

1. Amit updates his profile picture (writes to primary)
2. Page refreshes (reads from replica)  
3. Still shows old picture! 🐛 (replica hasn't synced yet)
4. Amit thinks the update failed → tries again and again

Solution: Read-your-writes consistency
  → After a write, route that user's reads to primary (or wait for sync)
```

### 2.3 — Read-Your-Writes Implementation

```js
// Strategy 1: Read from primary after your own writes
async function getUserProfile(userId, justUpdated = false) {
  if (justUpdated) {
    // Route to primary - guaranteed latest
    return await primaryDB.findUser(userId);
  }
  // Route to replica - faster, may be slightly stale
  return await replicaDB.findUser(userId);
}

// Strategy 2: Version-based
async function getUserProfile(userId, expectedVersion) {
  const user = await replicaDB.findUser(userId);
  
  if (expectedVersion && user.version < expectedVersion) {
    // Replica is stale — fall back to primary
    return await primaryDB.findUser(userId);
  }
  return user;
}
```

---

## 3 — Conflict Resolution

When two writes happen simultaneously, which one wins?

### 3.1 — Last-Write-Wins (LWW)

```
Node 1 at t=100: price = 999 (timestamp: 100)
Node 2 at t=101: price = 799 (timestamp: 101)

Last-Write-Wins: price = 799 (higher timestamp wins)

Problem: 
  Node 1's write is silently LOST.
  Fine for: product prices, user profile updates
  Bad for: bank balances, counters
```

### 3.2 — Version Vectors

```
         Node A          Node B
Start:   {A:0, B:0}     {A:0, B:0}

Node A writes:
         {A:1, B:0}     {A:0, B:0}    ← A:1 > A:0, so A's version is newer

Node B writes (concurrently):
         {A:1, B:0}     {A:0, B:1}    ← CONFLICT! Neither dominates.

{A:1, B:0} vs {A:0, B:1}:
  A:1 > A:0 but B:0 < B:1 → CONCURRENT writes → needs resolution
```

### 3.3 — Conflict Resolution Strategies

| Strategy | How | Use Case |
|----------|-----|----------|
| **Last-Write-Wins** | Higher timestamp wins | Profile updates, settings |
| **Application Logic** | App merges both writes | Shopping cart (union of items) |
| **CRDTs** | Data structures that auto-merge | Counters, sets, text editing |
| **Manual Resolution** | Show both to user, let them choose | Google Docs conflict |

### 3.4 — CRDTs (Conflict-free Replicated Data Types)

```
G-Counter (Grow-only Counter):
  Each node has its own counter.
  
  Node A: {A: 5, B: 0, C: 0}  → total = 5
  Node B: {A: 0, B: 3, C: 0}  → total = 3
  Node C: {A: 0, B: 0, C: 7}  → total = 7

  Merge: {A: max(5,0,0), B: max(0,3,0), C: max(0,0,7)}
       = {A: 5, B: 3, C: 7} → total = 15

  No conflicts! Always converges to correct sum.

Used by: Redis CRDT, Riak, collaborative editing
```

---

## 4 — Idempotency (The Most Important Pattern)

> [!danger] In distributed systems, messages can be delivered MORE THAN ONCE.  
> Your handlers MUST be idempotent — processing the same message twice should have the same effect as once.

### 4.1 — What Is Idempotent?

```
Idempotent: f(x) = f(f(x))
  Doing something once = Doing it multiple times

✅ Idempotent:
  "Set price to 999"     → Always results in price = 999
  "Delete user 42"       → User is deleted (already deleted = no-op)
  HTTP GET, PUT, DELETE   → Same result regardless of repeats

❌ NOT Idempotent:
  "Add ₹500 to balance"  → First: 1500 → Second: 2000 → WRONG!
  "Send email"            → First: 1 email → Second: 2 emails!
  HTTP POST               → Creates new resource each time
```

### 4.2 — Making Operations Idempotent

**Pattern 1: Idempotency Key**

```js
// Client sends a unique key with each request
// POST /api/payments
// X-Idempotency-Key: pay_abc123

async function processPayment(req, res) {
  const idempotencyKey = req.headers['x-idempotency-key'];
  
  if (!idempotencyKey) {
    return res.status(400).json({ error: 'Idempotency key required' });
  }

  // Check if already processed
  const existing = await db.query(
    'SELECT response FROM idempotency_store WHERE key = $1',
    [idempotencyKey]
  );

  if (existing.rows.length > 0) {
    // Already processed — return cached response
    return res.json(JSON.parse(existing.rows[0].response));
  }

  // Process the payment
  const result = await chargeUser(req.body);

  // Store the result with the key
  await db.query(
    'INSERT INTO idempotency_store (key, response, created_at) VALUES ($1, $2, NOW())',
    [idempotencyKey, JSON.stringify(result)]
  );

  res.json(result);
}
```

**Pattern 2: Database Constraints**

```sql
-- Unique constraint prevents duplicates
CREATE TABLE order_events (
  id SERIAL PRIMARY KEY,
  event_id VARCHAR(255) UNIQUE,  -- From message ID
  order_id INTEGER,
  event_type VARCHAR(50),
  processed_at TIMESTAMP DEFAULT NOW()
);

-- INSERT will fail on duplicate event_id
INSERT INTO order_events (event_id, order_id, event_type)
VALUES ('evt_abc123', 42, 'ORDER_CREATED')
ON CONFLICT (event_id) DO NOTHING;  -- Silently skip duplicates
```

**Pattern 3: Conditional Updates**

```sql
-- Instead of: UPDATE accounts SET balance = balance + 500
-- (not idempotent — runs twice = +1000)

-- Use version-based:
UPDATE accounts 
SET balance = balance + 500, version = version + 1
WHERE id = 42 AND version = 5;  -- Only if version matches

-- Second attempt: version is now 6, WHERE clause fails → no-op ✅
```

### 4.3 — Idempotency in Message Consumers

```js
// Kafka/RabbitMQ consumer with idempotency
async function handleOrderCreated(message) {
  const eventId = message.headers['message-id'] || message.offset;
  const order = JSON.parse(message.value);

  // Idempotency check
  const processed = await redis.get(`processed:${eventId}`);
  if (processed) {
    console.log(`Event ${eventId} already processed, skipping`);
    return;
  }

  // Process
  await createInvoice(order);
  await sendConfirmationEmail(order);

  // Mark as processed (expire after 7 days)
  await redis.set(`processed:${eventId}`, 'true', 'EX', 604800);
}
```

---

## 5 — Distributed Locks

When you absolutely need to prevent concurrent access across services.

### 5.1 — Redis Distributed Lock (Redlock)

```js
const Redis = require('ioredis');
const redis = new Redis();

class DistributedLock {
  constructor(redis) {
    this.redis = redis;
  }

  async acquire(lockKey, ttlMs = 5000) {
    const lockValue = `${Date.now()}-${Math.random()}`;

    // SET NX = Set if Not eXists, EX = with expiry
    const acquired = await this.redis.set(
      `lock:${lockKey}`,
      lockValue,
      'PX',      // milliseconds
      ttlMs,     // auto-expire (prevents deadlock)
      'NX'       // only if doesn't exist
    );

    if (acquired === 'OK') {
      return lockValue;  // Lock acquired
    }
    return null;  // Lock held by someone else
  }

  async release(lockKey, lockValue) {
    // Lua script: only delete if we own the lock
    const script = `
      if redis.call("get", KEYS[1]) == ARGV[1] then
        return redis.call("del", KEYS[1])
      else
        return 0
      end
    `;
    await this.redis.eval(script, 1, `lock:${lockKey}`, lockValue);
  }
}

// Usage: Prevent double-booking
const lock = new DistributedLock(redis);

async function bookSeat(seatId, userId) {
  const lockValue = await lock.acquire(`seat:${seatId}`, 10000);
  
  if (!lockValue) {
    throw new Error('Seat is being booked by another user, try again');
  }

  try {
    // Check if seat is available
    const seat = await db.findSeat(seatId);
    if (seat.booked) throw new Error('Seat already booked');

    // Book the seat
    await db.bookSeat(seatId, userId);
    return { success: true, seat: seatId };
  } finally {
    // ALWAYS release the lock
    await lock.release(`seat:${seatId}`, lockValue);
  }
}
```

### 5.2 — Lock Comparison

| Approach | Pros | Cons |
|----------|------|------|
| **Redis SET NX** | Simple, fast | Single Redis = SPOF |
| **Redlock** (multi-node) | Fault-tolerant | Complex, debated correctness |
| **ZooKeeper** | Strong guarantees, ephemeral nodes | Complex setup, slower |
| **DB Advisory Locks** | Simple if already using DB | Bound to single DB |

---

## 6 — Ordering Guarantees

### 6.1 — The Problem

```
Events published:
  1. order.created    (t=100)
  2. order.paid       (t=200)
  3. order.shipped    (t=300)

Events received (out of order due to network/retries):
  1. order.paid       ← Before created? That makes no sense!
  2. order.created
  3. order.shipped
```

### 6.2 — Solutions

| Solution | How | Trade-off |
|----------|-----|-----------|
| **Kafka partitioning** | Same order_id → same partition → guaranteed order | Limits parallelism per key |
| **Sequence numbers** | Each event has a sequence number, consumer enforces order | Buffer out-of-order events |
| **Event timestamp + reorder buffer** | Wait for events within a time window, then process in order | Adds latency |
| **State machine** | Only accept valid transitions (CREATED → PAID, not PAID → CREATED) | Reject out-of-order events |

```js
// State machine approach
const validTransitions = {
  'CREATED':   ['PAID', 'CANCELLED'],
  'PAID':      ['SHIPPED', 'REFUNDED'],
  'SHIPPED':   ['DELIVERED'],
  'DELIVERED': [],
  'CANCELLED': [],
  'REFUNDED':  []
};

async function handleOrderEvent(event) {
  const order = await db.findOrder(event.orderId);
  
  if (!validTransitions[order.status]?.includes(event.newStatus)) {
    console.warn(`Invalid transition: ${order.status} → ${event.newStatus}`);
    // Queue for later retry, or skip
    return;
  }

  await db.updateOrderStatus(event.orderId, event.newStatus);
}
```

---

## 7 — Practical Decision Guide

### 7.1 — Choosing Consistency Level

```mermaid
graph TD
    A[What are you building?] --> B{Financial/booking<br/>transaction?}
    B -->|Yes| C[Strong consistency<br/>DB transaction +<br/>distributed lock]
    B -->|No| D{User-facing<br/>data?}
    D -->|Yes| E{User wrote<br/>this data?}
    E -->|Yes| F[Read-your-writes<br/>read from primary]
    E -->|No| G[Eventual consistency<br/>OK with short lag]
    D -->|No| H[Eventual consistency<br/>analytics, feeds, counts]
```

### 7.2 — Pattern Decision Matrix

| Scenario | Pattern | Why |
|----------|---------|-----|
| Money transfer | Saga + idempotency key | Can't lose money, must compensate |
| Product inventory | Optimistic locking | Occasional conflict, retry is cheap |
| Seat booking | Distributed lock | Can't double-book, need exclusivity |
| Social media feed | Eventual consistency | Slight delay is fine |
| Shopping cart | Redis with TTL | Ephemeral, per-user, fast |
| Order status updates | Event sourcing + state machine | Audit trail, ordered transitions |
| Email notifications | At-least-once + idempotency | Sending twice is bad, losing is worse |

---

## 8 — Interview Quick-Fire

<table><tr><td style="background:#f59e0b30; padding:12px;">

**Q: What is eventual consistency?**  
All replicas will converge to the same state given enough time. During the convergence window, reads may return stale data. Used when availability matters more than instant consistency.

**Q: How do you handle duplicate messages?**  
Idempotency. Use a unique message ID, store processed IDs in DB/Redis, check before processing. Database unique constraints can also prevent duplicates.

**Q: What is a distributed lock?**  
A mechanism to ensure only one process across multiple machines can access a resource. Redis SET NX with TTL is common. Always set expiry to prevent deadlocks.

**Q: Optimistic vs Pessimistic locking?**  
Optimistic: read data + version, check version on write, retry on conflict. Best for low-contention. Pessimistic: lock the row first, then work. Best for high-contention (seat booking).

**Q: How do you ensure message ordering?**  
Kafka: use partition key (same key → same partition → ordered). State machine: only accept valid transitions. Sequence numbers: buffer and reorder.

**Q: What are CRDTs?**  
Conflict-free Replicated Data Types. Data structures that can be merged without conflicts. G-Counter (grow-only counter), OR-Set (add/remove set). Used in collaborative editing.

</td></tr></table>

---

## Self-Check

- [ ] I can explain the consistency spectrum (linearizable → eventual)
- [ ] I understand read-your-writes consistency and how to implement it
- [ ] I know conflict resolution strategies (LWW, version vectors, CRDTs)
- [ ] I can implement idempotent operations (idempotency key, DB constraints)
- [ ] I understand distributed locks and when to use them
- [ ] I can implement a Redis-based distributed lock
- [ ] I know how to handle message ordering in event-driven systems
- [ ] I can choose the right consistency level for different scenarios

---

**Next →** [02-Saga-Pattern-Implementation.md](./02-Saga-Pattern-Implementation.md) — Orchestration and choreography sagas with full ShopKart implementation
