# 03 — Reliability & Delivery Guarantees

> **Pre-req:** You know exchanges, queues, bindings (files 00-02).  
> **Goal:** Make messages *survive crashes* and never get lost or duplicated.

---

## 1 — The Reliability Problem

```
Producer ──→ RabbitMQ Broker ──→ Consumer
   ↑              ↑                ↑
  Could          Could            Could
  crash          crash            crash
  here           here             here
```

> [!danger] Without reliability setup
> A single restart can lose **thousands** of messages. Production systems MUST address every hop.

---

## 2 — Message Persistence (Surviving Broker Restarts)

### 2.1 — Durable Queues

```js
// Queue survives broker restart
await channel.assertQueue('orders', { durable: true });
```

| Property | `durable: true` | `durable: false` |
|----------|:---:|:---:|
| Survives broker restart | ✅ | ❌ |
| Slightly slower | Yes | No |
| Use in production | **Always** | Never |

### 2.2 — Persistent Messages

```js
// Message written to disk (not just RAM)
channel.sendToQueue('orders', Buffer.from(JSON.stringify(order)), {
  persistent: true   // delivery mode 2
});
```

> [!warning] Both are needed!
> Durable queue + persistent message = survives restart.  
> **Either one alone is NOT enough.**

<table><tr><td style="background:#ef444430; padding:12px;">
<strong>🔴 Common Mistake</strong><br/>
Making queue durable but forgetting <code>persistent: true</code> on messages → messages lost on restart.
</td></tr></table>

### 2.3 — What "Persistent" Actually Does

```
┌─────────────────────────────────────┐
│         RabbitMQ Broker             │
│                                     │
│  Message arrives                    │
│       │                             │
│       ▼                             │
│  persistent: false → RAM only       │
│  persistent: true  → RAM + Disk     │
│       │                             │
│       ▼                             │
│  Disk write is batched (~200ms)     │
│  NOT fsync per message by default   │
└─────────────────────────────────────┘
```

> [!info] Performance Note
> Persistent messages are **batched** to disk every ~200ms. For true durability guarantee, you need **publisher confirms** (Section 4).

---

## 3 — Consumer Acknowledgments

This is the **most critical** reliability feature.

### 3.1 — The Three Modes

```mermaid
graph LR
    A[Message Delivered] --> B{Ack Mode?}
    B -->|Auto Ack| C[Removed from Queue<br/>Immediately]
    B -->|Manual Ack| D[Wait for Consumer<br/>to Confirm]
    B -->|Manual Nack| E[Requeue or<br/>Dead Letter]
```

### 3.2 — Auto Acknowledgment (DANGEROUS)

```js
// ❌ NEVER in production — message lost if consumer crashes mid-processing
channel.consume('orders', (msg) => {
  processOrder(msg);  // if this crashes, message is GONE
}, { noAck: true });
```

### 3.3 — Manual Acknowledgment (PRODUCTION)

```js
// ✅ Message stays in queue until explicitly acknowledged
channel.consume('orders', async (msg) => {
  try {
    await processOrder(JSON.parse(msg.content.toString()));
    
    // Only ack AFTER successful processing
    channel.ack(msg);
    
  } catch (error) {
    // Negative ack — requeue for retry
    channel.nack(msg, false, true);  // (msg, allUpTo, requeue)
  }
}, { noAck: false });  // manual ack mode
```

### 3.4 — ack vs nack vs reject — Complete Reference

| Method | Signature | What it does |
|--------|-----------|-------------|
| `channel.ack(msg)` | Single message | ✅ Remove from queue — successfully processed |
| `channel.ack(msg, true)` | Batch ack | ✅ Ack this AND all previous unacked messages |
| `channel.nack(msg, false, true)` | Single, requeue | 🔄 Put back in queue for retry |
| `channel.nack(msg, false, false)` | Single, discard/DLQ | 💀 Discard (or send to Dead Letter Exchange) |
| `channel.nack(msg, true, true)` | Batch, requeue | 🔄 Nack this AND all previous, requeue all |
| `channel.reject(msg, true)` | Single, requeue | 🔄 Same as nack single requeue |
| `channel.reject(msg, false)` | Single, discard/DLQ | 💀 Same as nack single discard |

> [!tip] Rule of Thumb
> `ack` = done processing. `nack(requeue=true)` = transient error, retry. `nack(requeue=false)` = permanent failure, send to DLQ.

---

## 4 — Publisher Confirms (Producer Reliability)

Without confirms, the producer has **no idea** if the message reached the broker.

### 4.1 — The Problem

```
Producer sends message ──→ Network drops it ──→ Broker never receives
Producer thinks "sent!" ──→ Message is LOST forever
```

### 4.2 — Enabling Confirms

```js
// Put channel in confirm mode
await channel.confirmSelect();

// Now every publish returns a callback when broker confirms
channel.sendToQueue('orders', Buffer.from(data), { persistent: true }, 
  (err, ok) => {
    if (err) {
      console.error('Message was NACKED by broker!', err);
      // Retry or store for later
    } else {
      console.log('Message confirmed by broker');
    }
  }
);
```

### 4.3 — Promise-based Confirms (Cleaner)

```js
const amqp = require('amqplib');

async function reliablePublish(channel, queue, data) {
  return new Promise((resolve, reject) => {
    channel.sendToQueue(
      queue,
      Buffer.from(JSON.stringify(data)),
      { persistent: true },
      (err) => {
        if (err) {
          console.error('Broker rejected message:', err);
          reject(err);
        } else {
          resolve();
        }
      }
    );
  });
}

// Usage
await channel.confirmSelect();
try {
  await reliablePublish(channel, 'orders', { orderId: 123, total: 999 });
  console.log('✅ Message safely stored by broker');
} catch (err) {
  // Save to local DB for retry later
  await saveToRetryTable(order);
}
```

### 4.4 — Batch Confirms (High Throughput)

```js
// waitForConfirms waits for ALL pending confirms
await channel.confirmSelect();

for (const order of orderBatch) {
  channel.sendToQueue('orders', Buffer.from(JSON.stringify(order)), {
    persistent: true
  });
}

// Wait for ALL messages in batch to be confirmed
await channel.waitForConfirms();
console.log('✅ Entire batch confirmed');
```

---

## 5 — Prefetch (Backpressure Control)

### 5.1 — The Problem Without Prefetch

```
Consumer has 10,000 unacked messages in memory
       → Out of Memory → Crash → All 10,000 requeued
              → Next consumer picks up 10,000 → Also crashes
                     → INFINITE CRASH LOOP
```

### 5.2 — Setting Prefetch

```js
// Only deliver 10 messages at a time to this consumer
// Won't send message 11 until one of the 10 is acked
await channel.prefetch(10);
```

### 5.3 — Choosing Prefetch Value

| Scenario | Prefetch | Why |
|----------|:---:|-----|
| Fast processing (<10ms) | 50-100 | Keep pipeline full |
| Medium processing (10-100ms) | 10-25 | Balance throughput/memory |
| Slow processing (>100ms) | 1-5 | Don't overwhelm consumer |
| CPU-heavy tasks | 1 | One at a time |
| Network calls (API, DB) | 5-10 | Allow concurrency |

> [!tip] Start with `prefetch(10)` and adjust based on monitoring.

---

## 6 — Dead Letter Exchanges (DLQ)

When a message **can't be processed**, don't just discard it — route it somewhere safe for investigation.

### 6.1 — What Triggers Dead Lettering?

```
Message gets dead-lettered when:
1. Consumer rejects/nacks with requeue=false
2. Message TTL expires
3. Queue max-length exceeded (overflow)
```

### 6.2 — Setting Up DLX

```js
const MAIN_QUEUE = 'orders';
const DLX_EXCHANGE = 'orders.dlx';
const DLQ_QUEUE = 'orders.dead-letter';

// Step 1: Create Dead Letter Exchange and Queue
await channel.assertExchange(DLX_EXCHANGE, 'fanout', { durable: true });
await channel.assertQueue(DLQ_QUEUE, { durable: true });
await channel.bindQueue(DLQ_QUEUE, DLX_EXCHANGE, '');

// Step 2: Create main queue with DLX configured
await channel.assertQueue(MAIN_QUEUE, {
  durable: true,
  arguments: {
    'x-dead-letter-exchange': DLX_EXCHANGE,
    // Optional: override routing key for dead letters
    // 'x-dead-letter-routing-key': 'dead.orders'
  }
});

// Step 3: When consumer nacks without requeue → goes to DLQ
channel.consume(MAIN_QUEUE, async (msg) => {
  try {
    await processOrder(JSON.parse(msg.content.toString()));
    channel.ack(msg);
  } catch (error) {
    console.error('Failed to process:', error.message);
    // requeue=false → message goes to DLX → DLQ
    channel.nack(msg, false, false);
  }
}, { noAck: false });
```

### 6.3 — DLQ Monitor (Alert on Failures)

```js
// Separate consumer that watches the dead letter queue
channel.consume(DLQ_QUEUE, async (msg) => {
  const headers = msg.properties.headers;
  const deathInfo = headers['x-death']?.[0];

  console.error('💀 DEAD LETTER:', {
    originalQueue: deathInfo?.queue,
    reason: deathInfo?.reason,        // rejected | expired | maxlen
    deathCount: deathInfo?.count,
    originalExchange: deathInfo?.exchange,
    timestamp: new Date(deathInfo?.time * 1000),
    payload: msg.content.toString()
  });

  // Alert ops team
  await alertSlack(`Dead letter from ${deathInfo?.queue}: ${msg.content.toString()}`);
  
  channel.ack(msg);
}, { noAck: false });
```

---

## 7 — TTL (Time-To-Live)

### 7.1 — Per-Queue TTL

```js
// ALL messages in this queue expire after 30 seconds
await channel.assertQueue('flash-deals', {
  durable: true,
  arguments: {
    'x-message-ttl': 30000  // milliseconds
  }
});
```

### 7.2 — Per-Message TTL

```js
// Only THIS message expires in 10 seconds
channel.sendToQueue('notifications', Buffer.from(data), {
  persistent: true,
  expiration: '10000'  // STRING, not number! (milliseconds)
});
```

### 7.3 — TTL + DLX = Delayed Retry

```js
// Retry queue: messages wait 5 seconds then go back to main queue
await channel.assertQueue('orders.retry', {
  durable: true,
  arguments: {
    'x-message-ttl': 5000,                    // Wait 5 seconds
    'x-dead-letter-exchange': '',              // Default exchange
    'x-dead-letter-routing-key': 'orders'      // Back to main queue
  }
});

// In consumer: on failure, send to retry queue instead of nacking
channel.consume('orders', async (msg) => {
  try {
    await processOrder(JSON.parse(msg.content.toString()));
    channel.ack(msg);
  } catch (error) {
    channel.ack(msg); // ack from main queue
    // Republish to retry queue → waits 5s → returns to 'orders'
    channel.sendToQueue('orders.retry', msg.content, {
      persistent: true,
      headers: {
        'x-retry-count': (msg.properties.headers?.['x-retry-count'] || 0) + 1
      }
    });
  }
}, { noAck: false });
```

---

## 8 — Poison Message Handling

A **poison message** is one that will always fail — retrying it forever is pointless.

### 8.1 — Retry with Max Attempts

```js
const MAX_RETRIES = 3;

channel.consume('orders', async (msg) => {
  const retryCount = msg.properties.headers?.['x-retry-count'] || 0;

  try {
    await processOrder(JSON.parse(msg.content.toString()));
    channel.ack(msg);
  } catch (error) {
    channel.ack(msg);

    if (retryCount >= MAX_RETRIES) {
      // ☠️ Poison message — send to DLQ permanently
      console.error(`Poison message after ${retryCount} retries:`, error.message);
      channel.sendToQueue('orders.dead-letter', msg.content, {
        persistent: true,
        headers: {
          ...msg.properties.headers,
          'x-final-error': error.message,
          'x-death-time': new Date().toISOString()
        }
      });
    } else {
      // 🔄 Retry with exponential backoff via TTL queues
      const delay = Math.pow(2, retryCount) * 1000; // 1s, 2s, 4s
      channel.sendToQueue(`orders.retry.${delay}`, msg.content, {
        persistent: true,
        headers: {
          ...msg.properties.headers,
          'x-retry-count': retryCount + 1
        }
      });
    }
  }
}, { noAck: false });
```

### 8.2 — Exponential Backoff Retry Queues

```js
// Create retry queues with different delays
async function setupRetryQueues(channel) {
  const delays = [1000, 2000, 4000]; // 1s, 2s, 4s

  for (const delay of delays) {
    await channel.assertQueue(`orders.retry.${delay}`, {
      durable: true,
      arguments: {
        'x-message-ttl': delay,
        'x-dead-letter-exchange': '',
        'x-dead-letter-routing-key': 'orders'
      }
    });
  }
}
```

### 8.3 — The Complete Flow

```mermaid
graph TD
    P[Producer] -->|publish| Q[orders queue]
    Q -->|consume| C{Process OK?}
    C -->|Yes| ACK[✅ Ack]
    C -->|No, retry < 3| R1[orders.retry.1000]
    C -->|No, retry < 3| R2[orders.retry.2000]
    C -->|No, retry < 3| R3[orders.retry.4000]
    R1 -->|TTL expires| Q
    R2 -->|TTL expires| Q
    R3 -->|TTL expires| Q
    C -->|No, retry >= 3| DLQ[💀 orders.dead-letter]
    DLQ -->|Monitor| ALERT[Slack Alert + Log]
```

---

## 9 — Connection Recovery

Connections WILL drop in production. Handle it.

### 9.1 — Automatic Reconnection

```js
const amqp = require('amqplib');

class ResilientConnection {
  constructor(url) {
    this.url = url;
    this.connection = null;
    this.channel = null;
    this.reconnectDelay = 1000;
  }

  async connect() {
    try {
      this.connection = await amqp.connect(this.url);
      this.channel = await this.connection.createConfirmChannel();
      this.reconnectDelay = 1000; // Reset delay on success

      console.log('✅ Connected to RabbitMQ');

      // Handle connection errors
      this.connection.on('error', (err) => {
        console.error('Connection error:', err.message);
      });

      this.connection.on('close', () => {
        console.warn('Connection closed. Reconnecting...');
        setTimeout(() => this.connect(), this.reconnectDelay);
      });

      // Handle channel errors
      this.channel.on('error', (err) => {
        console.error('Channel error:', err.message);
      });

      this.channel.on('close', () => {
        console.warn('Channel closed. Will reconnect with connection...');
      });

      return this.channel;
    } catch (err) {
      console.error(`Connection failed. Retrying in ${this.reconnectDelay}ms...`);
      this.reconnectDelay = Math.min(this.reconnectDelay * 2, 30000); // Max 30s
      setTimeout(() => this.connect(), this.reconnectDelay);
    }
  }

  async close() {
    try {
      await this.channel?.close();
      await this.connection?.close();
    } catch (err) {
      // Already closed
    }
  }
}

// Usage
const rabbit = new ResilientConnection('amqp://localhost');
const channel = await rabbit.connect();
```

---

## 10 — Complete Reliability Checklist

<table><tr><td style="background:#22c55e20; padding:16px;">
<strong>✅ Production Reliability Checklist</strong>

<strong>Broker Side:</strong>
- [ ] Queues are <code>durable: true</code>
- [ ] Messages are <code>persistent: true</code>
- [ ] DLX configured on every queue
- [ ] Appropriate TTLs set
- [ ] Queue max-length limits (prevent unbounded growth)

<strong>Producer Side:</strong>
- [ ] Publisher confirms enabled (<code>confirmSelect</code>)
- [ ] Failed publishes saved to retry table
- [ ] Connection recovery with backoff

<strong>Consumer Side:</strong>
- [ ] Manual acknowledgment (<code>noAck: false</code>)
- [ ] Prefetch set appropriately
- [ ] Try/catch around processing
- [ ] Retry with max attempts
- [ ] Poison messages routed to DLQ
- [ ] Connection recovery with backoff
- [ ] Graceful shutdown (drain + ack pending)

<strong>Monitoring:</strong>
- [ ] DLQ consumer that alerts on failures
- [ ] Queue depth metrics (Prometheus/Grafana)
- [ ] Consumer lag tracking
- [ ] Connection/channel count monitoring
</td></tr></table>

---

## 11 — Delivery Guarantee Comparison

| Guarantee | How | Trade-off |
|-----------|-----|-----------|
| **At most once** | `noAck: true`, no persistence | Fast, may lose messages |
| **At least once** | Manual ack + persistence + confirms | Safe, may duplicate (consumer must be idempotent!) |
| **Exactly once** | At-least-once + idempotent consumer | Safest, requires idempotency key in DB |

### Idempotent Consumer Pattern

```js
channel.consume('orders', async (msg) => {
  const order = JSON.parse(msg.content.toString());
  
  try {
    // Use messageId as idempotency key
    const messageId = msg.properties.messageId;
    
    // Check if already processed (DB unique constraint)
    const exists = await db.query(
      'SELECT 1 FROM processed_messages WHERE message_id = $1',
      [messageId]
    );
    
    if (exists.rows.length > 0) {
      console.log('Already processed, skipping:', messageId);
      channel.ack(msg);
      return;
    }

    // Process in a transaction
    await db.query('BEGIN');
    await processOrder(order);
    await db.query(
      'INSERT INTO processed_messages (message_id, processed_at) VALUES ($1, NOW())',
      [messageId]
    );
    await db.query('COMMIT');
    
    channel.ack(msg);
  } catch (error) {
    await db.query('ROLLBACK');
    channel.nack(msg, false, true);
  }
}, { noAck: false });
```

---

## Self-Check

- [ ] I know the difference between durable queue and persistent message
- [ ] I can explain why both are needed together
- [ ] I understand ack, nack, reject and when to use each
- [ ] I can set up publisher confirms for producer reliability
- [ ] I know what prefetch does and how to choose a value
- [ ] I can implement a DLX/DLQ pattern
- [ ] I can handle poison messages with max retries
- [ ] I understand TTL + DLX = delayed retry trick
- [ ] I can explain at-most-once vs at-least-once vs exactly-once
- [ ] I know how to make consumers idempotent

---

**Next →** [04-Production-Pipeline.md](./04-Production-Pipeline.md) — Full ShopKart production pipeline with all reliability patterns combined
