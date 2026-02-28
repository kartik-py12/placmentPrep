# 🔀 RabbitMQ Core Concepts — Exchanges, Bindings & The Routing Engine

> **Prerequisites:** [[00-Message-Queues-101]]  
> **Level:** Beginner → Intermediate

---

## 🗣️ The Big Picture — How Messages Flow

In the "Hello World" example, we sent directly to a queue. But that's not how RabbitMQ is designed to work. The full flow is:

```
Producer → Exchange → Binding → Queue → Consumer

  1. Producer publishes message to an EXCHANGE
  2. Exchange looks at BINDINGS (rules) to decide which QUEUE(s) to route to
  3. Message lands in the QUEUE
  4. Consumer picks up the message from the QUEUE
```

```
                          ┌────────────────────────────────┐
                          │           RabbitMQ              │
                          │                                 │
Producer ────message────► │  [Exchange] ──binding──► [Queue] │ ────► Consumer
                          │       │     ──binding──► [Queue] │ ────► Consumer
                          │       └───────binding──► [Queue] │ ────► Consumer
                          │                                 │
                          └────────────────────────────────┘
```

**The post office analogy, upgraded:**
- **Exchange** = the sorting facility (decides where mail goes)
- **Binding** = the routing rule (zip code → local post office)
- **Queue** = the mailbox (stores until recipient picks up)
- **Routing Key** = the address label on the envelope

---

## 📦 Exchanges — The Message Router

An exchange receives messages and routes them to queues based on **exchange type** and **routing key**.

### The 4 Exchange Types

```
┌──────────────────────────────────────────────────────────┐
│                    Exchange Types                          │
├──────────┬──────────┬──────────┬──────────────────────────┤
│  Direct  │  Fanout  │  Topic   │  Headers                 │
│  (exact  │  (broad- │  (pattern│  (header-based           │
│   match) │   cast)  │   match) │   routing)               │
└──────────┴──────────┴──────────┴──────────────────────────┘
```

---

### 1. Direct Exchange — "Exact Address Match"

Routes messages where **routing key exactly matches** the binding key.

```
Producer sends:  routing_key = "payment"

Exchange (direct):
  Binding: "payment" → payment-queue     ✅ Match!
  Binding: "email"   → email-queue       ❌ No match
  Binding: "sms"     → sms-queue         ❌ No match

Result: Message goes to payment-queue only.
```

```javascript
// Producer sends to 'direct-exchange' with routing key 'payment'
channel.publish('order-exchange', 'payment', Buffer.from(JSON.stringify({
  orderId: 'ORD-123',
  amount: 59.99
})));

// Consumer binds to 'payment' routing key
await channel.assertExchange('order-exchange', 'direct', { durable: true });
await channel.assertQueue('payment-queue', { durable: true });
await channel.bindQueue('payment-queue', 'order-exchange', 'payment');

// Only gets messages with routing key = 'payment'
channel.consume('payment-queue', (msg) => {
  console.log('Processing payment:', JSON.parse(msg.content.toString()));
  channel.ack(msg);
});
```

**Use case:** When you know exactly which queue should handle which message type.

```
                         order-exchange (direct)
                              │
  key: "payment"  ────────────┼──► payment-queue ──► Payment Service
  key: "email"    ────────────┼──► email-queue   ──► Email Service  
  key: "inventory"────────────┼──► inv-queue     ──► Inventory Service
```

---

### 2. Fanout Exchange — "Broadcast to Everyone"

Ignores routing key. Sends message to **ALL bound queues**.

```
Producer sends: (routing key doesn't matter)

Exchange (fanout):
  Binding → email-queue      ✅ Gets it
  Binding → analytics-queue  ✅ Gets it
  Binding → audit-queue      ✅ Gets it

ALL queues get EVERY message.
```

```javascript
// Setup
await channel.assertExchange('notifications', 'fanout', { durable: true });
await channel.assertQueue('email-notifications', { durable: true });
await channel.assertQueue('sms-notifications', { durable: true });
await channel.assertQueue('push-notifications', { durable: true });

// Bind all queues (routing key '' because fanout ignores it)
await channel.bindQueue('email-notifications', 'notifications', '');
await channel.bindQueue('sms-notifications', 'notifications', '');
await channel.bindQueue('push-notifications', 'notifications', '');

// Publish — all 3 queues get this message
channel.publish('notifications', '', Buffer.from(JSON.stringify({
  type: 'order-confirmed',
  userId: 'user-789',
  orderId: 'ORD-123'
})));
```

**Use case:** Broadcast — every subscriber must see every message. System-wide announcements, cache invalidation.

```
                        notifications (fanout)
                              │
  any message ────────────────┼──► email-queue      ──► Email Service
                              ├──► sms-queue        ──► SMS Service
                              └──► push-queue       ──► Push Service
```

---

### 3. Topic Exchange — "Pattern Matching" ⭐ Most Used

Routes based on **pattern matching** with the routing key.

Routing keys are dot-separated words: `order.created`, `order.paid`, `payment.failed`

Binding patterns use wildcards:
- `*` = exactly one word
- `#` = zero or more words

```
Routing keys:
  "order.created"       → matches: "order.*", "#", "order.#"
  "order.payment.failed" → matches: "order.#", "#", "order.payment.*"
  "user.signup"         → matches: "user.*", "user.#", "#"

DOES NOT match:
  "order.created"       ✗ "payment.*"  (different first word)
  "order.created"       ✗ "order.*.paid"  (wrong structure)
```

```javascript
// Setup
await channel.assertExchange('events', 'topic', { durable: true });

// Bind queues with patterns
await channel.bindQueue('order-processing', 'events', 'order.*');           // order.created, order.cancelled
await channel.bindQueue('payment-processing', 'events', 'payment.*');       // payment.processed, payment.failed
await channel.bindQueue('all-events-audit', 'events', '#');                 // EVERYTHING
await channel.bindQueue('email-queue', 'events', '*.created');              // order.created, user.created
await channel.bindQueue('alert-queue', 'events', '*.failed');               // payment.failed, delivery.failed

// Publish
channel.publish('events', 'order.created', Buffer.from(JSON.stringify({
  orderId: 'ORD-123', total: 59.99
})));
// → Goes to: order-processing, all-events-audit, email-queue

channel.publish('events', 'payment.failed', Buffer.from(JSON.stringify({
  orderId: 'ORD-123', error: 'Insufficient funds'
})));
// → Goes to: payment-processing, all-events-audit, alert-queue
```

**This is the most powerful and commonly used exchange type.**

```
                            events (topic)
                              │
  "order.*"       ────────────┼──► order-queue
  "payment.*"     ────────────┼──► payment-queue
  "#"             ────────────┼──► audit-queue (gets EVERYTHING)
  "*.created"     ────────────┼──► email-queue
  "*.failed"      ────────────┼──► alert-queue

  Publish "order.created":
    → order-queue ✅ (matches "order.*")
    → audit-queue ✅ (matches "#")
    → email-queue ✅ (matches "*.created")
    → payment-queue ❌
    → alert-queue ❌
```

---

### 4. Headers Exchange — "Match by Message Headers"

Routes based on **message headers** instead of routing key. Rarely used.

```javascript
await channel.assertExchange('header-exchange', 'headers', { durable: true });

// Bind with header matching
await channel.bindQueue('premium-queue', 'header-exchange', '', {
  'x-match': 'all',           // 'all' = AND, 'any' = OR
  'priority': 'high',
  'customer-type': 'premium'
});

// Publish with headers
channel.publish('header-exchange', '', Buffer.from('message'), {
  headers: {
    'priority': 'high',
    'customer-type': 'premium'
  }
});
// → Routes to premium-queue because BOTH headers match
```

**Use case:** When routing logic is too complex for string patterns.

---

## 📊 Exchange Type Comparison

<table>
<tr><th>Type</th><th>Routing</th><th>Use Case</th><th>Frequency</th></tr>
<tr><td style="background:#3b82f620"><b>Direct</b></td><td>Exact routing key match</td><td>Known destinations (payment → payment queue)</td><td>Common</td></tr>
<tr><td style="background:#22c55e20"><b>Fanout</b></td><td>Broadcast to all</td><td>Notifications, cache invalidation</td><td>Common</td></tr>
<tr><td style="background:#f59e0b30"><b>Topic</b></td><td>Pattern matching (* and #)</td><td>Event routing, flexible patterns</td><td style="background:#22c55e20"><b>Most used</b></td></tr>
<tr><td style="background:#64748b30"><b>Headers</b></td><td>Match message headers</td><td>Complex routing rules</td><td>Rare</td></tr>
</table>

---

## 🔗 Bindings — The Routing Rules

A binding connects an exchange to a queue with a routing rule.

```javascript
// Syntax: bindQueue(queue, exchange, routingPattern)
await channel.bindQueue('email-queue', 'order-exchange', 'order.created');
```

**One queue can bind to multiple exchanges:**
```javascript
// email-queue listens to order events AND user events
await channel.bindQueue('email-queue', 'order-exchange', 'order.created');
await channel.bindQueue('email-queue', 'user-exchange', 'user.signup');
```

**One exchange can route to multiple queues:**
```javascript
// order.created goes to 3 different queues
await channel.bindQueue('email-queue', 'events', 'order.created');
await channel.bindQueue('inventory-queue', 'events', 'order.created');
await channel.bindQueue('analytics-queue', 'events', 'order.created');
```

---

## 🏪 Virtual Hosts (vhosts) — Multi-tenancy

RabbitMQ supports **virtual hosts** — isolated environments within one RabbitMQ server.

```
RabbitMQ Server:
  ├── vhost: /production    (production queues, exchanges)
  ├── vhost: /staging       (staging queues, exchanges)
  └── vhost: /development   (dev queues, exchanges)

Each vhost has its own:
  - Exchanges
  - Queues
  - Bindings
  - Users/permissions

They're completely isolated — production can't accidentally read staging queues.
```

```javascript
// Connect to a specific vhost
const conn = await amqp.connect('amqp://user:pass@localhost:5672/production');
```

---

## 🗺️ Complete Message Journey

```
1. CONNECT
   App opens TCP connection → creates channel

2. DECLARE
   channel.assertExchange('events', 'topic')
   channel.assertQueue('email-queue', { durable: true })
   channel.bindQueue('email-queue', 'events', 'order.*')

3. PUBLISH
   channel.publish('events', 'order.created', Buffer.from(data))
   
4. ROUTE
   Exchange 'events' checks bindings:
     'order.*' matches 'order.created' → route to email-queue

5. STORE
   Message stored in email-queue (on disk if durable + persistent)

6. DELIVER
   RabbitMQ pushes message to connected consumer

7. PROCESS
   Consumer receives message, processes it

8. ACKNOWLEDGE
   channel.ack(msg)  →  RabbitMQ deletes message from queue

9. DONE
```

---

## 🧠 Interview Quick-Fire

> **Q: What's the difference between an exchange and a queue?**  
> Exchange is the router — it receives messages and decides where they go. Queue is the storage — it holds messages until consumers process them. Producers never publish directly to queues; they publish to exchanges.

> **Q: When would you use a topic exchange over a direct exchange?**  
> Topic exchange when I need pattern-based routing — one message can match multiple patterns. For example, `order.created` can route to both `order.*` (order processing) and `*.created` (email notifications). Direct exchange when routing is simple 1:1 mapping.

> **Q: Can a queue receive messages from multiple exchanges?**  
> Yes. A queue can be bound to multiple exchanges with different routing keys. This lets you aggregate messages from different sources into one processing queue.

---

## ✅ Self-Check Before Moving On

- [ ] I can draw the flow: Producer → Exchange → Binding → Queue → Consumer
- [ ] I know all 4 exchange types and when to use each
- [ ] I understand `*` (one word) vs `#` (zero or more) in topic patterns
- [ ] I can explain what a binding is and how it works
- [ ] I know what virtual hosts are for

---

**Next:** [[02-Exchange-Types-Masterclass]] — Hands-on Code for Every Exchange Type
