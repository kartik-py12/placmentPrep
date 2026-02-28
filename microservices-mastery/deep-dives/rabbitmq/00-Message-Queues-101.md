# 📬 Message Queues 101 — What, Why, and When

> **Reading path:** `00 → 01 → 02 → 03 → 04`  
> This is file 00. No RabbitMQ knowledge needed.

---

## 🗣️ The Analogy — Post Office

You want to send a letter from Delhi to Mumbai.

**Without a post office (direct call):**
- You drive to Mumbai yourself
- Hand the letter to the person
- Wait until they read it and reply
- Drive back
- If they're not home → trip wasted!

**With a post office (message queue):**
- You drop the letter in the mailbox
- Post office stores it
- Recipient picks it up when they're ready
- You've already moved on with your life

This is what a message queue does — it's the **post office between services.**

---

## 🤔 What Is a Message Queue?

A message queue is a **buffer that stores messages** between a sender (producer) and a receiver (consumer).

```
Producer → [ Queue ] → Consumer

The queue:
  ✅ Stores messages persistently
  ✅ Delivers in order (FIFO)
  ✅ Removes message after consumer confirms receipt
  ✅ Handles failure (redelivery if consumer crashes)
```

### Real-World Example

```
ShopKart checkout:

BEFORE (direct calls):
  Order API ──HTTP──► Email Service (wait 2s)
  Order API ──HTTP──► SMS Service (wait 1s)
  Order API ──HTTP──► Analytics (wait 500ms)
  Total: 3.5 seconds of waiting

AFTER (message queue):
  Order API ──push──► [Queue] → Email picks up later (async)
  Order API ──push──► [Queue] → SMS picks up later (async)
  Order API ──push──► [Queue] → Analytics picks up later (async)
  Order API responds to user immediately! ~50ms
```

---

## ❓ Why Use a Message Queue?

### 1. Decoupling

Without queue: Order Service must know about Email, SMS, Analytics services (imports, URLs, error handling for each).

With queue: Order Service just publishes "OrderCreated" event. It doesn't know or care who receives it.

```
Coupled:                          Decoupled:
Order ──► Email                   Order ──► Queue ──► Email
Order ──► SMS                                   ──► SMS
Order ──► Analytics                              ──► Analytics
Order ──► Warehouse                              ──► Warehouse

Adding new consumer?             Adding new consumer?
Change Order Service code ❌      Just subscribe to queue ✅
```

### 2. Resilience

```
Without queue:
  Order API ──► Email Service DOWN → 500 Error! Customer upset.

With queue:
  Order API ──► Queue (email stored) → Email Service DOWN
  ...
  Email Service comes back UP → picks up queued emails → sends them
  Customer gets email (a bit late, but it arrives!)
```

### 3. Load Leveling (Absorb Spikes)

```
Black Friday sale → 10,000 orders per minute

Without queue:
  Email Service handles 100/min → 9,900 orders pile up → timeout → crash 💀

With queue:
  Orders go into queue → queue absorbs the spike → holds 10,000 messages
  Email Service processes at its own pace (100/min)
  All emails delivered over ~100 minutes
  Nothing crashes! ✅
```

### 4. Guaranteed Delivery

Messages don't disappear. The queue holds them until a consumer successfully processes and acknowledges them.

---

## 📊 Message Queue vs Pub/Sub vs Stream

You saw these in the Kafka section, but let's nail the differences:

<table>
<tr><th>Feature</th><th>Queue (RabbitMQ)</th><th>Pub/Sub (Redis)</th><th>Stream (Kafka)</th></tr>
<tr><td><b>Model</b></td><td>1 message → 1 consumer</td><td>1 message → all subscribers</td><td>1 message → 1 per consumer group</td></tr>
<tr><td><b>After read</b></td><td style="background:#ef444430">Deleted</td><td style="background:#ef444430">Gone</td><td style="background:#22c55e20">Retained</td></tr>
<tr><td><b>Replay?</b></td><td>No</td><td>No</td><td style="background:#22c55e20">Yes</td></tr>
<tr><td><b>Routing</b></td><td style="background:#22c55e20">Flexible (exchanges)</td><td>Topic only</td><td>Topic + partition</td></tr>
<tr><td><b>Message size</b></td><td>Any size</td><td>Small</td><td>Medium (1MB default)</td></tr>
<tr><td><b>Throughput</b></td><td>~10K/sec</td><td>~100K/sec</td><td style="background:#22c55e20">~1M+/sec</td></tr>
<tr><td><b>Best for</b></td><td>Task distribution, routing</td><td>Real-time notifications</td><td>Event streaming, analytics</td></tr>
</table>

---

## 🐰 What Is RabbitMQ?

**RabbitMQ is the most popular open-source message broker.** It implements AMQP (Advanced Message Queuing Protocol).

```
Think of RabbitMQ as a smart post office:

  ┌─────────────────────────────────────────────────┐
  │                  RabbitMQ                         │
  │                                                   │
  │  Producer ──►  [Exchange] ──routing──► [Queue] ──► Consumer
  │                     │                     │        │
  │                     │    ┌───► [Queue 2] ─┼──► Consumer
  │                     └────┤                 │        │
  │                          └───► [Queue 3] ─┼──► Consumer
  │                                            │        │
  └─────────────────────────────────────────────────┘
```

**Key difference from Kafka:** RabbitMQ is a **smart broker** (complex routing, filters messages) while Kafka is a **dumb broker** (just append to a log, consumers figure it out).

### Why RabbitMQ?

- **Flexible routing** — route messages by type, priority, content
- **Multiple protocols** — AMQP, MQTT, STOMP
- **Management UI** — visual dashboard to monitor queues
- **Mature** — battle-tested since 2007
- **Lower complexity** — easier to set up than Kafka
- **Per-message acknowledgment** — precise control over delivery

---

## 🐳 RabbitMQ Setup with Docker

```yaml
# docker-compose.yml
services:
  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "5672:5672"     # AMQP protocol (your app connects here)
      - "15672:15672"   # Management UI (browser)
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    volumes:
      - rabbitmqdata:/var/lib/rabbitmq
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  rabbitmqdata:
```

```bash
docker compose up -d

# Open Management UI: http://localhost:15672
# Login: guest / guest

# You'll see:
# - Overview (message rates, connections)
# - Queues (list, depth, consumers)
# - Exchanges (routing endpoints)
# - Connections (who's connected)
```

---

## 🟢 Your First Queue — Hello World

### Setup
```bash
mkdir rabbitmq-hello && cd rabbitmq-hello
npm init -y
npm install amqplib
```

### Producer (send.js)
```javascript
// send.js — sends a message to a queue
const amqp = require('amqplib');

async function send() {
  // 1. Connect to RabbitMQ
  const connection = await amqp.connect('amqp://guest:guest@localhost:5672');
  
  // 2. Create a channel (like a session)
  const channel = await connection.createChannel();
  
  // 3. Declare a queue (creates it if it doesn't exist)
  const queue = 'hello';
  await channel.assertQueue(queue, { durable: true });
  
  // 4. Send a message
  const message = { text: 'Hello, RabbitMQ!', timestamp: new Date().toISOString() };
  channel.sendToQueue(queue, Buffer.from(JSON.stringify(message)));
  console.log(`Sent: ${JSON.stringify(message)}`);
  
  // 5. Close connection
  setTimeout(() => {
    connection.close();
    process.exit(0);
  }, 500);
}

send().catch(console.error);
```

### Consumer (receive.js)
```javascript
// receive.js — reads messages from a queue
const amqp = require('amqplib');

async function receive() {
  // 1. Connect
  const connection = await amqp.connect('amqp://guest:guest@localhost:5672');
  const channel = await connection.createChannel();
  
  // 2. Declare the same queue
  const queue = 'hello';
  await channel.assertQueue(queue, { durable: true });
  
  // 3. Only process 1 message at a time (fair dispatch)
  channel.prefetch(1);
  
  console.log('Waiting for messages...');
  
  // 4. Consume messages
  channel.consume(queue, (msg) => {
    if (msg === null) return;
    
    const content = JSON.parse(msg.content.toString());
    console.log(`Received: ${JSON.stringify(content)}`);
    
    // 5. Acknowledge — "I've processed this, you can delete it"
    channel.ack(msg);
  });
}

receive().catch(console.error);
```

### Run It
```bash
# Terminal 1: Start consumer
node receive.js
# Waiting for messages...

# Terminal 2: Send messages
node send.js
# Sent: {"text":"Hello, RabbitMQ!","timestamp":"2026-02-28T10:30:00.000Z"}

# Terminal 1 shows:
# Received: {"text":"Hello, RabbitMQ!","timestamp":"2026-02-28T10:30:00.000Z"}
```

**What happened:**
1. Producer connects → declares queue → sends message → disconnects
2. Consumer connects → declares queue → waits → receives message → acknowledges
3. RabbitMQ deletes the message after acknowledgment

---

## 🔑 Key Concepts Explained Simply

### Connection vs Channel

```
Connection = TCP connection to RabbitMQ (expensive, reuse it)
Channel = virtual connection inside a connection (cheap, use many)

Your app:
  1 Connection (TCP socket to RabbitMQ)
    ├── Channel 1 (producer)
    ├── Channel 2 (consumer for queue A)
    └── Channel 3 (consumer for queue B)
```

**Rule:** One connection per app, one channel per thread/task.

### Durable vs Non-durable

```javascript
// Durable queue — survives RabbitMQ restart
await channel.assertQueue('orders', { durable: true });

// Non-durable — lost if RabbitMQ restarts
await channel.assertQueue('temp', { durable: false });
```

### Acknowledgment (ack/nack)

```javascript
// ACK — "I processed this message successfully, delete it"
channel.ack(msg);

// NACK — "I failed, put it back in the queue for retry"
channel.nack(msg, false, true);   // (message, allUpTo, requeue)

// REJECT — "I failed, DON'T requeue (discard or DLQ)"
channel.nack(msg, false, false);
```

```
Producer → [Queue: msg1, msg2, msg3] → Consumer
                                        │
                                   Process msg1
                                        │
                                   ┌────┴────┐
                                 Success    Failure
                                   │           │
                                ack(msg1)   nack(msg1)
                                   │           │
                              msg1 deleted  msg1 back in queue
```

---

## ✅ Self-Check Before Moving On

- [ ] I can explain what a message queue is using a real-world analogy
- [ ] I know the 4 benefits: decoupling, resilience, load leveling, guaranteed delivery
- [ ] I have RabbitMQ running with Docker
- [ ] I can produce and consume a simple message with Node.js
- [ ] I understand Connection vs Channel, durable vs non-durable, ack vs nack

---

**Next:** [[01-Core-Concepts]] — Exchanges, Bindings, Routing Keys — The Smart Routing Engine
