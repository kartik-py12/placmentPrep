# ⚡ Event-Driven Architecture — Why Services Need to Talk Without Waiting

> **Reading path:** `00 → 01 → 02 → 03 → 04`  
> This is file 00. Start here — no Kafka knowledge needed.

---

## 🗣️ The Story — "The Checkout That Took 30 Seconds"

ShopKart's checkout flow works like this:

```
User clicks "Place Order"
  → Create order in database
  → Reserve inventory
  → Process payment
  → Send confirmation email
  → Notify warehouse
  → Update analytics
  → Send push notification
  → Response to user: "Order placed!"
```

Every step is a **synchronous HTTP call** — the API waits for each one to finish before continuing.

**What happens:**
- Payment gateway takes 3 seconds
- Email service takes 2 seconds
- Inventory takes 1 second
- Analytics takes 500ms
- Push notification times out... **entire checkout fails!**

> **Total: 7+ seconds for a button click.** And if ANY step fails, the whole thing fails.

The senior dev says: *"We need to make this event-driven."*

---

## 🤔 Synchronous vs Asynchronous Communication

### Synchronous (Request-Response)

```
Order Service → "Hey Payment, charge $50" → Payment Service
Order Service ← "Done, here's the receipt" ← Payment Service
Order Service → "Hey Email, send confirmation" → Email Service
Order Service ← "Done, email sent" ← Email Service
...waits for each one...
```

**Like a phone call:** You call someone, wait on the line until they respond, then call the next person.

**Problems:**
- 🐌 Slow — total time = sum of ALL steps
- 💀 Fragile — one service down = everything fails
- 🔗 Tight coupling — Order Service must know about every downstream service
- 📈 No scalability — can't process more emails without changing Order Service

### Asynchronous (Event-Driven)

```
Order Service → publishes "OrderCreated" event → Message Broker
Order Service → responds to user: "Order placed!" (instant!)

Meanwhile, independently:
  Payment Service ← reads "OrderCreated" → processes payment
  Email Service ← reads "OrderCreated" → sends email
  Inventory Service ← reads "OrderCreated" → reserves stock
  Analytics Service ← reads "OrderCreated" → records metrics
```

**Like sending an email:** You send it and move on. Recipients read and act on their own time.

```mermaid
graph TB
    subgraph Synchronous
        A[Order API] -->|HTTP call, waits| B[Payment]
        B -->|response| A
        A -->|HTTP call, waits| C[Email]
        C -->|response| A
        A -->|HTTP call, waits| D[Inventory]
        D -->|response| A
    end
    
    subgraph Event-Driven
        E[Order API] -->|publish event| F[Message Broker]
        F -->|subscribe| G[Payment]
        F -->|subscribe| H[Email]
        F -->|subscribe| I[Inventory]
        F -->|subscribe| J[Analytics]
    end
    
    style F fill:#f59e0b30,stroke:#f59e0b
```

---

## 📖 Core Concepts — The Building Blocks

### 1. Event

An **event** is a fact that something happened. It's immutable — you can't un-happen it.

```javascript
// This is an event
{
  "eventType": "OrderCreated",
  "timestamp": "2026-02-28T10:30:00Z",
  "data": {
    "orderId": "ORD-12345",
    "userId": "USR-789",
    "items": [{ "productId": "PRD-1", "qty": 2, "price": 29.99 }],
    "total": 59.98
  }
}
```

**Events vs Commands:**

| | Event | Command |
|:---|:---|:---|
| **Tense** | Past tense | Imperative |
| **Example** | `OrderCreated`, `PaymentProcessed` | `CreateOrder`, `ProcessPayment` |
| **Who knows receivers?** | Producer does NOT know | Sender knows the target |
| **Can be rejected?** | No (it already happened) | Yes |
| **Multiple consumers?** | Yes (broadcast) | Usually one target |

### 2. Producer (Publisher)

The service that **creates events** and sends them to the message broker.

```javascript
// Order Service is a producer
async function createOrder(orderData) {
  const order = await db.orders.create(orderData);
  
  // Publish event — "this happened, whoever cares can react"
  await broker.publish('OrderCreated', {
    orderId: order.id,
    userId: order.userId,
    total: order.total
  });
  
  return order;  // Respond immediately, don't wait for downstream
}
```

### 3. Consumer (Subscriber)

A service that **listens for events** and reacts to them.

```javascript
// Email Service is a consumer
broker.subscribe('OrderCreated', async (event) => {
  await sendConfirmationEmail(event.data.userId, event.data.orderId);
});

// Analytics Service is ALSO a consumer of the same event
broker.subscribe('OrderCreated', async (event) => {
  await recordOrderMetric(event.data.total);
});
```

### 4. Message Broker

The **middleman** that receives events from producers and delivers them to consumers.

```
Producer → Message Broker → Consumer(s)

The broker:
  ✅ Stores messages until consumers are ready
  ✅ Routes messages to the right consumers
  ✅ Handles retry if consumers fail
  ✅ Decouples producers from consumers
```

Popular message brokers:

<table>
<tr><th>Broker</th><th>Best For</th><th>Model</th><th>Used By</th></tr>
<tr><td style="background:#22c55e20"><b>RabbitMQ</b></td><td>Task queues, routing, traditional messaging</td><td>Message Queue</td><td>Many enterprises</td></tr>
<tr><td style="background:#3b82f620"><b>Apache Kafka</b></td><td>Event streaming, high throughput, replay</td><td>Event Log</td><td>LinkedIn, Uber, Netflix</td></tr>
<tr><td style="background:#f59e0b30"><b>Amazon SQS</b></td><td>Simple cloud queue, zero ops</td><td>Message Queue</td><td>AWS users</td></tr>
<tr><td style="background:#8b5cf620"><b>Redis Pub/Sub</b></td><td>Simple real-time, no persistence needed</td><td>Pub/Sub</td><td>Chat, notifications</td></tr>
<tr><td style="background:#f59e0b30"><b>Amazon SNS</b></td><td>Fan-out notifications</td><td>Pub/Sub</td><td>AWS users</td></tr>
</table>

---

## 🧠 Three Patterns — Queue, Pub/Sub, Event Stream

### Pattern 1: Message Queue (Point-to-Point)

**One producer → Queue → One consumer** (per message)

```
Producer → [ Queue: emails-to-send ] → Consumer A picks message
                                      → Consumer B picks next message
                                      → Consumer C picks next one

Each message processed by EXACTLY ONE consumer.
Like a ticket counter — each customer served by one clerk.
```

**Use case:** Task distribution. You have 1000 emails to send and 3 workers. Each worker picks emails from the queue. No duplicates.

**Tools:** RabbitMQ, Amazon SQS, Redis Lists

### Pattern 2: Pub/Sub (Publish-Subscribe)

**One producer → Topic → ALL consumers** get every message

```
Producer → [ Topic: order-events ] → Consumer A gets the message
                                    → Consumer B gets the message
                                    → Consumer C gets the message

Each message delivered to ALL subscribers.
Like a radio broadcast — everyone tuned in hears it.
```

**Use case:** When multiple services need to react to the same event. Order created → email service AND inventory service AND analytics ALL get notified.

**Tools:** RabbitMQ (fanout exchange), Redis Pub/Sub, Amazon SNS

### Pattern 3: Event Streaming (The Log)

**Producers → Append-only Log → Consumers read at their own pace**

```
Producer writes events to a log:
  [0] OrderCreated  [1] PaymentProcessed  [2] OrderShipped  [3] OrderCreated ...

Consumer A is at position 2 (fast)
Consumer B is at position 0 (slow, catching up)
Consumer C starts from 0 (replay all history!)

Messages are NOT deleted after reading. They stay in the log.
Like a Netflix show — everyone can watch from any episode, at any speed.
```

**Use case:** When you need:
- Event replay (new service? replay all historical events)
- Audit trail (what happened and when)
- High throughput (millions of events/second)
- Multiple consumer groups (each group reads independently)

**Tools:** Apache Kafka, Amazon Kinesis, Apache Pulsar

### Pattern Comparison

<table>
<tr><th>Feature</th><th>Message Queue</th><th>Pub/Sub</th><th>Event Stream</th></tr>
<tr><td><b>Message consumed by</b></td><td>One consumer</td><td>All subscribers</td><td>Consumer groups (configurable)</td></tr>
<tr><td><b>After reading</b></td><td style="background:#ef444430">Deleted</td><td style="background:#ef444430">Gone (fire-and-forget)</td><td style="background:#22c55e20">Still there (retained)</td></tr>
<tr><td><b>Replay possible?</b></td><td>No</td><td>No</td><td style="background:#22c55e20">Yes!</td></tr>
<tr><td><b>Ordering</b></td><td>Per queue</td><td>No guarantee</td><td style="background:#22c55e20">Per partition</td></tr>
<tr><td><b>Throughput</b></td><td>Medium</td><td>Medium</td><td style="background:#22c55e20">Extremely high</td></tr>
<tr><td><b>Main tool</b></td><td>RabbitMQ</td><td>Redis/SNS</td><td>Kafka</td></tr>
</table>

---

## 🏗️ Event-Driven Architecture Patterns

### Pattern 1: Event Notification

Simplest pattern. Service publishes an event, other services react.

```javascript
// Order Service publishes
await publish('OrderCreated', { orderId: '123', userId: '789' });

// Email Service reacts
subscribe('OrderCreated', async (event) => {
  const order = await fetch(`http://order-service/orders/${event.orderId}`);
  await sendEmail(order);  // Has to call back to get full data!
});
```

**Note:** The event has minimal data — consumers might need to call back to get details. This creates coupling but keeps events small.

### Pattern 2: Event-Carried State Transfer

Event includes ALL the data consumers need — no callbacks.

```javascript
// Order Service publishes EVERYTHING
await publish('OrderCreated', {
  orderId: '123',
  userId: '789',
  userEmail: 'john@example.com',      // Email service needs this
  items: [...],                         // Inventory service needs this
  total: 59.98,                        // Analytics needs this
  shippingAddress: { ... }             // Warehouse needs this
});

// Email Service — no callback needed!
subscribe('OrderCreated', async (event) => {
  await sendEmail(event.data.userEmail, event.data.orderId);
});
```

**Trade-off:** Larger events but fully decoupled consumers. This is what Kafka excels at.

### Pattern 3: Event Sourcing

Instead of storing current state, store ALL events that led to the current state.

```
Traditional (store current state):
  orders table: { id: 123, status: "shipped", total: 59.98 }

Event Sourcing (store all events):
  [0] OrderCreated { id: 123, items: [...], total: 59.98 }
  [1] PaymentProcessed { id: 123, transactionId: "txn_abc" }
  [2] OrderConfirmed { id: 123 }
  [3] OrderShipped { id: 123, trackingNumber: "TRK-456" }

Current state = replay all events from the beginning
```

**Why?** 
- Complete audit trail
- Can rebuild state at any point in time
- Can create new "views" of data by replaying events differently

**Used by:** Banking systems, stock exchanges, booking systems — anywhere you need perfect auditability.

### Pattern 4: CQRS (Command Query Responsibility Segregation)

Separate the **write model** (commands) from the **read model** (queries).

```
Write Side:                          Read Side:
  CreateOrder →                       GetOrderDetails
  Order Service →                     → Optimized read DB
  Event published →                   (denormalized, fast)
  "OrderCreated"
         │
         └──────► Read Model Updater ──► Read Database
                  (consumes events,      (MongoDB, Elasticsearch,
                   builds read views)    Redis — whatever's fast)
```

**Why?** Write and read have different needs:
- Write: consistency, validation, business rules
- Read: speed, denormalization, different shapes of data

---

## ⚠️ Challenges of Event-Driven Architecture

It's not all sunshine. Here are the real problems:

### 1. Eventual Consistency

```
User places order → OrderCreated event published
User immediately checks order status → "Order not found" 😱

Why? The event hasn't been processed yet. The order exists
in the write database but not in the read database.
```

**Solution:** Accept eventual consistency + communicate it to users ("Your order is being processed...").

### 2. Event Ordering

```
Events published:
  [0] ItemAddedToCart { productId: "A", qty: 2 }
  [1] ItemRemovedFromCart { productId: "A" }

What if consumer processes [1] before [0]?
  → Tries to remove item that doesn't exist yet!
```

**Solution:** Use Kafka partitions with consistent keys (same `cartId` goes to same partition → ordered).

### 3. Duplicate Events (Idempotency)

```
Network hiccup → broker retries → consumer gets the same event TWICE
  → Charges the customer TWICE! 😱
```

**Solution:** Make consumers **idempotent** — processing the same event twice has the same effect as once.

```javascript
// Idempotent: uses eventId to prevent double-processing
subscribe('PaymentRequested', async (event) => {
  const existing = await db.payments.findOne({ eventId: event.id });
  if (existing) return;  // Already processed — skip!
  
  await processPayment(event.data);
  await db.payments.create({ eventId: event.id, status: 'processed' });
});
```

### 4. Debugging Is Harder

Synchronous: Request → Response. Easy to trace with a debugger.  
Event-driven: Event published → consumed 5 minutes later → triggers another event → consumed by 3 services...

**Solution:** Correlation IDs and distributed tracing (covered in [[../../../11-Observability-Stack]]).

---

## 🗺️ When to Use What — Decision Guide

```
Is the consumer response needed for the API response?
├── YES → Synchronous (HTTP/gRPC)
│         e.g., "Get user profile" — you need the data back NOW
│
└── NO → Asynchronous (Events/Messages)
         ├── Does ONE consumer process each message?
         │   ├── YES → Message Queue (RabbitMQ)
         │   │         e.g., Send email, process payment
         │   │
         │   └── NO (multiple consumers) →
         │       ├── Need replay / retention?
         │       │   ├── YES → Event Stream (Kafka)
         │       │   │         e.g., Analytics, audit trail
         │       │   │
         │       │   └── NO → Pub/Sub (Redis/SNS)
         │       │             e.g., Real-time notifications
```

---

## ✅ Self-Check Before Moving On

- [ ] I can explain sync vs async communication with a real example
- [ ] I know the difference between Event, Queue, and Stream
- [ ] I understand Producer, Consumer, and Broker roles
- [ ] I can explain Event Sourcing and CQRS at interview level
- [ ] I know the challenges: eventual consistency, ordering, idempotency
- [ ] I can decide when to use HTTP vs RabbitMQ vs Kafka

---

**Next:** [[01-Kafka-Core-Concepts]] — Topics, Partitions, Offsets, Consumer Groups Explained Visually
