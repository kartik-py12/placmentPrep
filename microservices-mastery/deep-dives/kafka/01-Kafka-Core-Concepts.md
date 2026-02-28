# 📊 Kafka Core Concepts — Topics, Partitions, Offsets Explained Visually

> **Prerequisites:** [[00-Event-Driven-Architecture]]  
> **Level:** Beginner → Intermediate (theory-heavy, visual-heavy)

---

## 🗣️ What Is Kafka, In One Sentence?

**Apache Kafka is a distributed, append-only, commit log for events — built for massive throughput, durability, and replay.**

Think of Kafka as a **newspaper printing press:**
- Producers write articles (events)
- The press organizes them into sections (topics) and pages (partitions)
- Readers (consumers) read at their own pace — the newspaper doesn't disappear after one person reads it
- Old editions are kept for a retention period (days, weeks, forever)

---

## 🏗️ Kafka Architecture — The Big Picture

```
                    ┌─────────────────────────────────┐
                    │         KAFKA CLUSTER            │
                    │                                  │
  Producers         │   ┌──────────┐                   │        Consumers
  ─────────         │   │ Broker 1 │  (Leader for P0)  │        ──────────
                    │   └──────────┘                   │
  Order Service ──► │   ┌──────────┐                   │ ──► Email Service
  Payment Svc ───► │   │ Broker 2 │  (Leader for P1)  │ ──► Analytics
  User Service ──► │   └──────────┘                   │ ──► Inventory
                    │   ┌──────────┐                   │ ──► Warehouse
                    │   │ Broker 3 │  (Leader for P2)  │
                    │   └──────────┘                   │
                    └─────────────────────────────────┘
```

### Component 1: Broker

A **broker** is a single Kafka server. A Kafka **cluster** is multiple brokers working together.

```
Broker = one server running Kafka
Cluster = 3+ brokers (for production — redundancy)

Think of it like:
  Broker = one hard drive
  Cluster = RAID array of hard drives (data replicated, no single point of failure)
```

Each broker stores some partitions. Brokers coordinate automatically — if one dies, others take over.

### Component 2: Topic

A **topic** is a named category/feed of events. Like a database table, but append-only.

```
Topics are like TV channels:
  topic: "order-events"     → All order-related events
  topic: "payment-events"   → All payment-related events  
  topic: "user-events"      → User signups, profile changes
  topic: "email-commands"   → Emails that need to be sent
```

Producers write to a topic. Consumers read from a topic. That's it.

### Component 3: Partition ⭐

This is the **KEY concept** in Kafka. Understanding partitions = understanding Kafka.

A topic is split into **partitions** — ordered, numbered sequences of events.

```
Topic: "order-events" (3 partitions)

Partition 0:  [msg0] [msg1] [msg2] [msg3] [msg4] [msg5]  →
Partition 1:  [msg0] [msg1] [msg2] [msg3]                 →
Partition 2:  [msg0] [msg1] [msg2] [msg3] [msg4]          →
                                                     time →
```

**Why partitions?**

1. **Parallelism** — 3 partitions = 3 consumers can read simultaneously
2. **Scalability** — spread across brokers. More partitions = more throughput
3. **Ordering** — messages within ONE partition are strictly ordered

```
Without partitions (1 queue):
  Consumer reads 100 msg/sec → bottleneck at 100 msg/sec

With 10 partitions:
  10 consumers read in parallel → 1000 msg/sec throughput!
```

**How messages get assigned to partitions:**

```javascript
// Method 1: Round-robin (no key specified) — random partition
produce({ topic: 'orders', value: 'order data' });
// Goes to P0, then P1, then P2, then P0, P1, P2...

// Method 2: Key-based (IMPORTANT for ordering!)
produce({ topic: 'orders', key: 'user-789', value: 'order data' });
// hash('user-789') % 3 = always partition 1
// ALL events for user-789 go to partition 1 → ORDERED!
```

> [!tip] 🎯 The Partition Key Rule
> **Same key = same partition = guaranteed ordering.**  
> Use `userId` as key → all events for a user are in order.  
> Use `orderId` as key → all events for an order are in order.  
> No key → round-robin → no ordering guarantee across partitions.

### Component 4: Offset

An **offset** is the position number of a message within a partition. Think of it as a bookmark.

```
Partition 0:
  Offset: 0    1    2    3    4    5    6    7
          ↑    ↑    ↑    ↑    ↑    ↑    ↑    ↑
         msg  msg  msg  msg  msg  msg  msg  msg

Consumer A has read up to offset 5 (will next read 6)
Consumer B has read up to offset 2 (fell behind, catching up)
New consumer C starts from offset 0 (replay everything!)
```

**Each consumer tracks its own offset.** Kafka stores this (in a special topic called `__consumer_offsets`):

```
Consumer Group: "email-service"
  Partition 0: committed offset = 5  (next: read 6)
  Partition 1: committed offset = 3  (next: read 4)
  Partition 2: committed offset = 7  (next: read 8)
```

If the email service crashes and restarts, it resumes from offset 5/3/7 — no missed messages, no reprocessing.

### Component 5: Consumer Group ⭐

A **consumer group** is a set of consumers that cooperate to read a topic. Each partition is assigned to exactly ONE consumer in the group.

```
Topic: "order-events" (4 partitions)

Consumer Group: "email-service" (2 consumers)
  Consumer A reads: P0, P1
  Consumer B reads: P2, P3

Consumer Group: "analytics" (4 consumers)
  Consumer C reads: P0
  Consumer D reads: P1
  Consumer E reads: P2
  Consumer F reads: P3
```

**Rules:**
- Each partition → max ONE consumer per group
- Each consumer → can handle multiple partitions
- More consumers than partitions → some consumers sit idle

```
Scaling scenarios (4 partitions):

1 consumer  → reads P0, P1, P2, P3 (all by itself)
2 consumers → each reads 2 partitions (balanced)
4 consumers → each reads 1 partition (max parallelism!)
5 consumers → 4 active + 1 IDLE (useless! can't exceed partition count)
```

**The magic:** Different consumer GROUPS are independent. The email group and analytics group BOTH read ALL messages — they don't interfere.

```
                    ┌──────────────────┐
                    │  order-events    │
                    │  P0  P1  P2  P3  │
                    └──────┬───────────┘
                           │
              ┌────────────┼─────────────┐
              ▼            ▼             ▼
    ┌─────────────┐  ┌──────────┐  ┌──────────┐
    │email-service│  │analytics │  │warehouse │  ← 3 consumer groups
    │ (2 members) │  │(4 members│  │(1 member)│
    │ C1: P0,P1   │  │ C1: P0   │  │ C1: all  │  ← Each reads ALL
    │ C2: P2,P3   │  │ C2: P1   │  │          │     messages
    └─────────────┘  │ C3: P2   │  └──────────┘
                     │ C4: P3   │
                     └──────────┘
```

> [!info] 🗣️ Interview Answer
> "A consumer group allows horizontal scaling of consumption. Partitions are distributed across consumers in a group — each message is processed by exactly ONE consumer in the group. Different groups read independently, enabling multiple services to process the same events. The number of partitions sets the maximum parallelism per group."

---

## 🔄 Replication — No Data Loss

Every partition is **replicated** across multiple brokers:

```
Topic: "orders", Partition 0, Replication Factor: 3

  Broker 1: P0 (LEADER)     ← Producers write here, consumers read here
  Broker 2: P0 (FOLLOWER)   ← Syncs from leader
  Broker 3: P0 (FOLLOWER)   ← Syncs from leader

If Broker 1 dies:
  Broker 2: P0 (NEW LEADER) ← Automatically promoted!
  Broker 3: P0 (FOLLOWER)   ← Still syncing
  
  Zero data loss. Zero downtime.
```

**ISR (In-Sync Replicas):** Followers that are caught up with the leader. A message is "committed" only when ALL ISRs have it.

```
Producer → writes to Leader → Leader replicates to ISR → Commit → ACK to producer
                                                              ↑
                                                     "Your message is safe"
```

**Replication factor guidelines:**
- Development: 1 (no replication, single broker)
- Production: 3 (survives 2 broker failures)
- Critical data: 3 with `min.insync.replicas=2`

---

## ⏰ Retention — How Long Kafka Keeps Messages

Unlike RabbitMQ (messages deleted after consumption), Kafka **retains messages** based on:

```yaml
# Time-based retention
log.retention.hours: 168        # Keep for 7 days (default)
log.retention.hours: -1         # Keep FOREVER

# Size-based retention
log.retention.bytes: 1073741824  # Keep up to 1GB per partition

# Topic-level override
# "audit-events" topic: keep for 365 days
# "logs" topic: keep for 24 hours
```

**Why retention matters:**
- New service deployed? Replay last 30 days of events to build its state
- Bug found? Replay events to see what happened
- Analytics? Process events from any point in history

---

## 📊 The Complete Message Lifecycle

```
1. PRODUCE
   Producer creates message with (key, value, topic)
   Key: "user-789"  Value: {"orderId":"123", ...}  Topic: "order-events"
         │
2. PARTITION
   Kafka hashes the key → partition assignment
   hash("user-789") % 3 = Partition 1
         │
3. REPLICATE
   Leader for Partition 1 (Broker 2) receives the write
   Replicates to ISR followers (Broker 1, Broker 3)
         │
4. COMMIT
   All ISRs have the message → committed
   Offset 42 assigned in Partition 1
   Producer receives ACK
         │
5. CONSUME
   Consumer Group "email-service" → Consumer B handles Partition 1
   Consumer B reads offset 42 → processes email → commits offset
         │
6. RETAIN
   Message stays at offset 42 for the retention period
   Other consumer groups can read it independently
   After retention expires → deleted
```

---

## 🧪 Visual Quiz — Test Your Understanding

### Question 1: How many consumers are IDLE?

```
Topic: "payments" — 3 partitions
Consumer Group: "payment-processor" — 5 consumers
```

> [!tip]- Answer
> **2 consumers are idle.** Max consumers in a group = number of partitions. 3 partitions → 3 active consumers, 2 sit idle doing nothing. Add more partitions or move idle consumers to another group.

### Question 2: Can these two services see the same messages?

```
Service A: Consumer Group "service-a" reads "order-events"
Service B: Consumer Group "service-b" reads "order-events"
```

> [!tip]- Answer
> **Yes!** Different consumer groups are completely independent. Both "service-a" and "service-b" will read ALL messages from "order-events". Each group maintains its own offsets.

### Question 3: Are these messages guaranteed in order?

```
Producer sends:
  { key: "order-1", value: "created" }
  { key: "order-2", value: "created" }
  { key: "order-1", value: "paid" }
  { key: "order-2", value: "shipped" }
```

> [!tip]- Answer
> **Order-1 events are ordered relative to each other** (created before paid) because same key → same partition. **Order-2 events are also ordered** (created before shipped). But **order-1 and order-2 have NO ordering guarantee** between them — they may be on different partitions.

---

## 🆚 Kafka vs Traditional Message Queues

<table>
<tr><th>Feature</th><th>Message Queue (RabbitMQ)</th><th>Event Stream (Kafka)</th></tr>
<tr><td><b>After consumption</b></td><td style="background:#ef444430">Message deleted</td><td style="background:#22c55e20">Message retained</td></tr>
<tr><td><b>Replay</b></td><td style="background:#ef444430">Not possible</td><td style="background:#22c55e20">Any offset, any time</td></tr>
<tr><td><b>Consumer groups</b></td><td>Competing consumers</td><td style="background:#22c55e20">Independent groups + competing within group</td></tr>
<tr><td><b>Throughput</b></td><td>~10K msg/sec</td><td style="background:#22c55e20">~1M+ msg/sec</td></tr>
<tr><td><b>Ordering</b></td><td>Per queue</td><td>Per partition</td></tr>
<tr><td><b>Message routing</b></td><td style="background:#22c55e20">Flexible (exchanges, routing keys)</td><td>Topic + partition only</td></tr>
<tr><td><b>Latency</b></td><td style="background:#22c55e20">Lower (ms)</td><td>Higher (10-100ms)</td></tr>
<tr><td><b>Complexity</b></td><td style="background:#22c55e20">Simpler to operate</td><td>Complex (clusters, partitions, replication)</td></tr>
</table>

---

## 🧠 Key Terms Cheatsheet

| Term | One-Liner |
|:---|:---|
| **Broker** | One Kafka server in a cluster |
| **Cluster** | Group of brokers working together |
| **Topic** | Named category of events (like a database table) |
| **Partition** | Ordered, append-only sequence within a topic |
| **Offset** | Position number of a message in a partition |
| **Producer** | Writes events to topics |
| **Consumer** | Reads events from topics |
| **Consumer Group** | Set of consumers sharing the work of reading a topic |
| **Replication Factor** | How many copies of each partition exist |
| **Leader** | The broker that handles reads/writes for a partition |
| **Follower** | Replica that syncs from the leader |
| **ISR** | In-Sync Replicas — followers caught up with the leader |
| **Retention** | How long Kafka keeps messages (time or size based) |
| **KRaft** | Kafka's new consensus protocol (replaces ZooKeeper) |

---

## ✅ Self-Check Before Moving On

- [ ] I can draw the relationship between Topic → Partitions → Offsets
- [ ] I understand why partition keys matter for ordering
- [ ] I know how consumer groups distribute partitions
- [ ] I can explain what happens when a consumer or broker fails
- [ ] I know when Kafka is better than RabbitMQ (and vice versa)
- [ ] I understand replication and why ISR matters

---

**Next:** [[02-Setup-And-First-Message]] — Installing Kafka with Docker & Sending Your First Event
