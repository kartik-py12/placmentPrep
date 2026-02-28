# Chapter 8: The Message That Never Arrived — RabbitMQ Deep Dive 🐰

> *"A customer placed an order. Payment went through. But the email? Never sent. The inventory? Never updated. Welcome to the world of lost messages."*

---

## 🎬 Previously on ShopKart...

We split our databases. Each service owns its data. The Saga pattern keeps them in sync. But here's the thing — **who's actually delivering these messages?**

We've been using RabbitMQ since Chapter 3, but like a car you've been driving without knowing what's under the hood — it's time to pop it open.

---

## 🧠 What Exactly IS a Message Queue?

Think of it like a **post office**:

```
You (Producer) → Post Office (Queue) → Recipient (Consumer)
```

Even if the recipient isn't home, the letter waits. That's the magic.

```mermaid
graph LR
    A[Order Service<br/>Producer] -->|publish| B[RabbitMQ<br/>Exchange]
    B -->|route| C[Email Queue]
    B -->|route| D[Inventory Queue]
    B -->|route| E[Analytics Queue]
    C --> F[Email Service<br/>Consumer]
    D --> G[Inventory Service<br/>Consumer]
    E --> H[Analytics Service<br/>Consumer]
    style B fill:#f59e0b,stroke:#333,color:#000
    style C fill:#3b82f6,stroke:#333,color:#fff
    style D fill:#3b82f6,stroke:#333,color:#fff
    style E fill:#3b82f6,stroke:#333,color:#fff
```

> [!info] 🗣️ Interview Answer
> "A message queue is a form of asynchronous service-to-service communication. Messages are stored on the queue until they are processed and deleted. Each message is processed only once, by a single consumer. This decouples the producer from the consumer — they don't need to be online at the same time."

---

## 🏗️ RabbitMQ Architecture — The Postal System

### The Core Components

```mermaid
graph TD
    P[Producer] -->|publish| E[Exchange]
    E -->|binding rules| Q1[Queue 1]
    E -->|binding rules| Q2[Queue 2]
    E -->|binding rules| Q3[Queue 3]
    Q1 --> C1[Consumer A]
    Q2 --> C2[Consumer B]
    Q3 --> C3[Consumer C]
    
    style E fill:#ef4444,stroke:#333,color:#fff
    style Q1 fill:#22c55e,stroke:#333,color:#fff
    style Q2 fill:#22c55e,stroke:#333,color:#fff
    style Q3 fill:#22c55e,stroke:#333,color:#fff
```

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(59,130,246,0.2);">
<th style="padding: 12px; text-align: left;">Component</th>
<th style="padding: 12px; text-align: left;">What It Does</th>
<th style="padding: 12px; text-align: left;">Real World Analogy</th>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Producer</b></td>
<td style="padding: 10px;">Sends messages</td>
<td style="padding: 10px;">You writing a letter</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Exchange</b></td>
<td style="padding: 10px;">Routes messages to queues</td>
<td style="padding: 10px;">Post office sorting room</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Queue</b></td>
<td style="padding: 10px;">Stores messages until consumed</td>
<td style="padding: 10px;">Mailbox</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Binding</b></td>
<td style="padding: 10px;">Rules connecting exchange → queue</td>
<td style="padding: 10px;">Address on the letter</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Consumer</b></td>
<td style="padding: 10px;">Reads and processes messages</td>
<td style="padding: 10px;">You opening the mailbox</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Routing Key</b></td>
<td style="padding: 10px;">Label the exchange uses to route</td>
<td style="padding: 10px;">ZIP code on the letter</td>
</tr>
</table>

---

## 🔄 Exchange Types — The Four Routing Strategies

This is where RabbitMQ gets powerful. The **exchange** decides WHERE your message goes.

### 1. Direct Exchange — "Send to exactly this queue"

```mermaid
graph LR
    P[Producer] -->|routing_key: order.created| E[Direct Exchange]
    E -->|order.created| Q1[Order Queue ✅]
    E -.->|payment.done ❌| Q2[Payment Queue]
    style E fill:#ef4444,stroke:#333,color:#fff
```

```javascript
// direct-exchange-example.js
const amqp = require('amqplib');

async function setupDirectExchange() {
  const conn = await amqp.connect('amqp://shopkart:secret@localhost:5672');
  const channel = await conn.createChannel();

  // Declare the exchange
  const EXCHANGE = 'shopkart.direct';
  await channel.assertExchange(EXCHANGE, 'direct', { durable: true });

  // Declare queues
  await channel.assertQueue('order-processing', { durable: true });
  await channel.assertQueue('payment-processing', { durable: true });
  await channel.assertQueue('email-notifications', { durable: true });

  // Bind queues to exchange with routing keys
  await channel.bindQueue('order-processing', EXCHANGE, 'order.created');
  await channel.bindQueue('payment-processing', EXCHANGE, 'payment.process');
  await channel.bindQueue('email-notifications', EXCHANGE, 'email.send');

  return { conn, channel, EXCHANGE };
}

// PRODUCER: Publish with specific routing key
async function publishOrder(orderData) {
  const { channel, EXCHANGE } = await setupDirectExchange();

  channel.publish(
    EXCHANGE,
    'order.created',  // routing key — goes ONLY to order-processing queue
    Buffer.from(JSON.stringify(orderData)),
    {
      persistent: true,        // survive broker restart
      contentType: 'application/json',
      timestamp: Date.now(),
      messageId: `order-${orderData.orderId}`,
    }
  );

  console.log(`📤 Order ${orderData.orderId} published with key: order.created`);
}

// CONSUMER: Listen on specific queue
async function consumeOrders() {
  const { channel } = await setupDirectExchange();

  // Only get 1 message at a time (fair dispatch)
  await channel.prefetch(1);

  channel.consume('order-processing', async (msg) => {
    if (!msg) return;

    const order = JSON.parse(msg.content.toString());
    console.log(`📥 Processing order: ${order.orderId}`);

    try {
      await processOrder(order);
      channel.ack(msg);  // ✅ Tell RabbitMQ: "Done, delete this message"
      console.log(`✅ Order ${order.orderId} processed and acknowledged`);
    } catch (err) {
      console.error(`❌ Failed to process order ${order.orderId}:`, err.message);
      // Requeue = false → goes to dead letter queue instead of infinite retry
      channel.nack(msg, false, false);
    }
  });
}
```

**Use case:** Order goes to Order Service. Payment goes to Payment Service. Exact routing.

---

### 2. Fanout Exchange — "Send to ALL queues"

```mermaid
graph LR
    P[Producer] -->|order.created| E[Fanout Exchange]
    E --> Q1[Email Queue ✅]
    E --> Q2[Inventory Queue ✅]
    E --> Q3[Analytics Queue ✅]
    E --> Q4[Notification Queue ✅]
    style E fill:#8b5cf6,stroke:#333,color:#fff
```

```javascript
// fanout-exchange-example.js
async function setupFanoutExchange() {
  const conn = await amqp.connect('amqp://shopkart:secret@localhost:5672');
  const channel = await conn.createChannel();

  const EXCHANGE = 'shopkart.order-events';
  await channel.assertExchange(EXCHANGE, 'fanout', { durable: true });

  // Every service that cares about orders gets its own queue
  const queues = [
    'email-on-order',
    'inventory-on-order',
    'analytics-on-order',
    'push-notification-on-order',
  ];

  for (const queue of queues) {
    await channel.assertQueue(queue, { durable: true });
    await channel.bindQueue(queue, EXCHANGE);  // No routing key needed!
  }

  return { conn, channel, EXCHANGE };
}

// PRODUCER: Publish once, everyone gets it
async function broadcastOrderEvent(event) {
  const { channel, EXCHANGE } = await setupFanoutExchange();

  channel.publish(
    EXCHANGE,
    '',  // routing key is IGNORED for fanout
    Buffer.from(JSON.stringify(event)),
    { persistent: true, contentType: 'application/json' }
  );

  console.log(`📢 Broadcasted: ${event.type} to ALL bound queues`);
}

// Usage
broadcastOrderEvent({
  type: 'ORDER_CREATED',
  orderId: 'ORD-2024-1234',
  userId: 'USR-42',
  items: [{ productId: 'PROD-1', quantity: 2 }],
  total: 1499,
  timestamp: new Date().toISOString(),
});
```

**Use case:** "Order placed" → email, inventory, analytics, push notification ALL need to know.

> [!tip] 💡 Key Insight
> Fanout = Pub/Sub. Every queue bound to the exchange gets a copy. The routing key is completely ignored.

---

### 3. Topic Exchange — "Pattern-based routing"

This is the **most flexible** and the one you'll use most in production.

```mermaid
graph LR
    P1[Order Service] -->|order.created.premium| E[Topic Exchange]
    P2[Payment Service] -->|payment.failed.premium| E
    E -->|"order.*.premium"| Q1[Premium Queue ✅]
    E -->|"order.created.*"| Q2[Order Queue ✅]
    E -->|"payment.#"| Q3[Payment Queue ✅]
    E -->|"#.premium"| Q4[VIP Queue ✅]
    style E fill:#f59e0b,stroke:#333,color:#000
```

**Pattern matching:**
- `*` → matches **exactly one word** → `order.*.premium` matches `order.created.premium` but NOT `order.created.express.premium`
- `#` → matches **zero or more words** → `payment.#` matches `payment`, `payment.failed`, `payment.failed.premium`

```javascript
// topic-exchange-example.js
async function setupTopicExchange() {
  const conn = await amqp.connect('amqp://shopkart:secret@localhost:5672');
  const channel = await conn.createChannel();

  const EXCHANGE = 'shopkart.events';
  await channel.assertExchange(EXCHANGE, 'topic', { durable: true });

  // Email service wants ALL created events
  await channel.assertQueue('email-created', { durable: true });
  await channel.bindQueue('email-created', EXCHANGE, '*.created.*');
  // Matches: order.created.premium, user.created.basic, payment.created.standard

  // Premium support wants EVERYTHING about premium customers
  await channel.assertQueue('premium-support', { durable: true });
  await channel.bindQueue('premium-support', EXCHANGE, '#.premium');
  // Matches: order.created.premium, payment.failed.premium, user.login.premium

  // Analytics wants EVERYTHING
  await channel.assertQueue('analytics-all', { durable: true });
  await channel.bindQueue('analytics-all', EXCHANGE, '#');
  // Matches: literally everything

  // Payment team wants only payment events
  await channel.assertQueue('payment-monitor', { durable: true });
  await channel.bindQueue('payment-monitor', EXCHANGE, 'payment.#');
  // Matches: payment.success, payment.failed, payment.refund.initiated

  return { conn, channel, EXCHANGE };
}

// Publish events with meaningful routing keys
async function publishEvent(type, tier, data) {
  const { channel, EXCHANGE } = await setupTopicExchange();

  const routingKey = `${data.service}.${type}.${tier}`;
  // e.g., "order.created.premium"

  channel.publish(
    EXCHANGE,
    routingKey,
    Buffer.from(JSON.stringify({ ...data, type, tier })),
    { persistent: true }
  );

  console.log(`📤 Published with key: ${routingKey}`);
}

// This goes to: email-created, premium-support, analytics-all
publishEvent('created', 'premium', {
  service: 'order',
  orderId: 'ORD-5678',
  total: 25000,
});
```

> [!info] 🗣️ Interview Answer
> "Topic exchange is the most versatile routing method in RabbitMQ. It uses dot-separated routing keys with wildcard patterns — `*` matches one word, `#` matches zero or more. This allows services to subscribe to exactly the events they care about without the producer knowing about consumers. We use it at ShopKart for event-driven architecture where different services need different subsets of events."

---

### 4. Headers Exchange — "Route by headers, not routing key"

```javascript
// headers-exchange-example.js (rarely used but know for interviews)
async function setupHeadersExchange() {
  const conn = await amqp.connect('amqp://shopkart:secret@localhost:5672');
  const channel = await conn.createChannel();

  const EXCHANGE = 'shopkart.headers';
  await channel.assertExchange(EXCHANGE, 'headers', { durable: true });

  // Queue that wants messages where format=pdf AND department=billing
  await channel.assertQueue('billing-pdf', { durable: true });
  await channel.bindQueue('billing-pdf', EXCHANGE, '', {
    'x-match': 'all',         // ALL headers must match
    'format': 'pdf',
    'department': 'billing',
  });

  // Queue that wants messages where format=pdf OR department=billing
  await channel.assertQueue('billing-or-pdf', { durable: true });
  await channel.bindQueue('billing-or-pdf', EXCHANGE, '', {
    'x-match': 'any',         // ANY header match is enough
    'format': 'pdf',
    'department': 'billing',
  });

  return { channel, EXCHANGE };
}

// Publish with headers
async function publishWithHeaders() {
  const { channel, EXCHANGE } = await setupHeadersExchange();

  channel.publish(EXCHANGE, '', Buffer.from('Invoice PDF data'), {
    headers: {
      'format': 'pdf',
      'department': 'billing',
      'priority': 'high',
    },
  });
}
```

**Use case:** When routing logic is too complex for routing keys alone.

---

## ⚡ Exchange Type Cheat Sheet

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(139,92,246,0.2);">
<th style="padding: 12px;">Exchange Type</th>
<th style="padding: 12px;">Routing Logic</th>
<th style="padding: 12px;">Use When</th>
<th style="padding: 12px;">ShopKart Example</th>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Direct</b></td>
<td style="padding: 10px;">Exact routing key match</td>
<td style="padding: 10px;">One message → one specific queue</td>
<td style="padding: 10px;">Order → Order Processing</td>
</tr>
<tr style="background: rgba(245,158,11,0.1);">
<td style="padding: 10px;"><b>Fanout</b></td>
<td style="padding: 10px;">Broadcast to ALL bound queues</td>
<td style="padding: 10px;">Every consumer needs the same message</td>
<td style="padding: 10px;">Order event → Email + Inventory + Analytics</td>
</tr>
<tr style="background: rgba(59,130,246,0.1);">
<td style="padding: 10px;"><b>Topic</b></td>
<td style="padding: 10px;">Pattern matching (* and #)</td>
<td style="padding: 10px;">Selective routing based on event hierarchy</td>
<td style="padding: 10px;">payment.failed.premium → VIP support</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Headers</b></td>
<td style="padding: 10px;">Match on message headers</td>
<td style="padding: 10px;">Complex multi-attribute routing</td>
<td style="padding: 10px;">PDF billing reports → finance</td>
</tr>
</table>

---

## 💀 Dead Letter Queues — Where Failed Messages Go to Live

**The Problem:** A message fails processing 50 times. Without a DLQ, it loops forever (poison message).

```mermaid
graph LR
    P[Producer] --> E[Exchange]
    E --> Q[Main Queue]
    Q -->|success| C[Consumer ✅]
    Q -->|"nack / TTL expired / max retries"| DLX[Dead Letter<br/>Exchange]
    DLX --> DLQ[Dead Letter<br/>Queue]
    DLQ --> M[Manual Review /<br/>Alert / Retry Logic]
    
    style DLX fill:#ef4444,stroke:#333,color:#fff
    style DLQ fill:#ef4444,stroke:#333,color:#fff
```

```javascript
// dead-letter-queue-setup.js
const amqp = require('amqplib');

async function setupWithDeadLetterQueue() {
  const conn = await amqp.connect('amqp://shopkart:secret@localhost:5672');
  const channel = await conn.createChannel();

  // 1. Create the Dead Letter Exchange + Queue
  await channel.assertExchange('shopkart.dlx', 'direct', { durable: true });
  await channel.assertQueue('dead-letter-queue', {
    durable: true,
    arguments: {
      'x-message-ttl': 86400000,  // Messages in DLQ expire after 24 hours
    },
  });
  await channel.bindQueue('dead-letter-queue', 'shopkart.dlx', 'dead');

  // 2. Create the Main Queue that routes failures to DLX
  await channel.assertExchange('shopkart.direct', 'direct', { durable: true });
  await channel.assertQueue('order-processing', {
    durable: true,
    arguments: {
      'x-dead-letter-exchange': 'shopkart.dlx',      // Where to send failed msgs
      'x-dead-letter-routing-key': 'dead',             // Routing key for DLX
      'x-message-ttl': 300000,                          // 5 min TTL, then → DLX
      'x-max-length': 10000,                            // Max 10k msgs, overflow → DLX
    },
  });
  await channel.bindQueue('order-processing', 'shopkart.direct', 'order.created');

  return { conn, channel };
}

// Consumer with retry logic
async function consumeWithRetry() {
  const { channel } = await setupWithDeadLetterQueue();
  await channel.prefetch(1);

  channel.consume('order-processing', async (msg) => {
    if (!msg) return;

    const order = JSON.parse(msg.content.toString());
    const retryCount = (msg.properties.headers['x-retry-count'] || 0);

    console.log(`📥 Processing order ${order.orderId} (attempt ${retryCount + 1})`);

    try {
      await processOrder(order);
      channel.ack(msg);
    } catch (err) {
      console.error(`❌ Attempt ${retryCount + 1} failed:`, err.message);

      if (retryCount >= 3) {
        // Max retries exceeded → send to DLQ
        console.error(`💀 Order ${order.orderId} → Dead Letter Queue after 3 retries`);
        channel.nack(msg, false, false);  // requeue: false → goes to DLX
      } else {
        // Retry with exponential backoff
        const delay = Math.pow(2, retryCount) * 1000; // 1s, 2s, 4s
        setTimeout(() => {
          channel.publish(
            'shopkart.direct',
            'order.created',
            msg.content,
            {
              persistent: true,
              headers: { 'x-retry-count': retryCount + 1 },
            }
          );
          channel.ack(msg);  // Ack original, republished with incremented count
        }, delay);
      }
    }
  });
}
```

> [!warning] ⚠️ The Poison Message Problem
> Without DLQ: message fails → requeues → fails → requeues → infinite loop → CPU at 100% → service crashes.
> With DLQ: message fails 3 times → goes to dead letter queue → alert fires → you inspect and fix.

---

## 🔒 Message Acknowledgment — The Safety Net

Three modes, and getting this wrong is the #1 cause of message loss:

```javascript
// acknowledgment-modes.js

// ❌ AUTO-ACK: Message deleted the MOMENT it's delivered (dangerous!)
channel.consume('my-queue', (msg) => {
  // If your code crashes HERE, message is GONE forever
  processMessage(msg);
}, { noAck: true });  // noAck: true = auto-ack = dangerous

// ✅ MANUAL ACK: You decide when message is safe to delete
channel.consume('my-queue', async (msg) => {
  try {
    await processMessage(msg);   // Do the work first
    channel.ack(msg);            // THEN tell RabbitMQ "I'm done"
  } catch (err) {
    channel.nack(msg, false, true);  // Requeue for retry
  }
}, { noAck: false });  // noAck: false = manual ack = safe

// ✅ BATCH ACK: Acknowledge multiple messages at once
channel.consume('my-queue', async (msg) => {
  await processMessage(msg);
  // true = ack this message AND all previous unacked messages
  channel.ack(msg, true);
}, { noAck: false });
```

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(59,130,246,0.2);">
<th style="padding: 10px;">Mode</th>
<th style="padding: 10px;">Risk</th>
<th style="padding: 10px;">Use When</th>
</tr>
<tr style="background: rgba(239,68,68,0.15);">
<td style="padding: 10px;"><b>Auto Ack (noAck: true)</b></td>
<td style="padding: 10px;">🔴 Message loss on crash</td>
<td style="padding: 10px;">Logging, analytics — loss is OK</td>
</tr>
<tr style="background: rgba(34,197,94,0.15);">
<td style="padding: 10px;"><b>Manual Ack</b></td>
<td style="padding: 10px;">🟢 Safe — process then ack</td>
<td style="padding: 10px;">Orders, payments — loss is NOT OK</td>
</tr>
<tr style="background: rgba(245,158,11,0.15);">
<td style="padding: 10px;"><b>Batch Ack</b></td>
<td style="padding: 10px;">🟡 Moderate — efficient but riskier</td>
<td style="padding: 10px;">High-throughput non-critical events</td>
</tr>
</table>

---

## ⚙️ Prefetch — Fair Dispatch & Backpressure

**The Problem:** Consumer A is fast, Consumer B is slow. Without prefetch, RabbitMQ sends messages round-robin — Consumer A finishes fast, sits idle. Consumer B is overwhelmed.

```javascript
// prefetch-example.js

// BAD: No prefetch — RabbitMQ sends ALL messages to any available consumer
// Consumer with 500ms processing time gets same load as consumer with 50ms

// GOOD: Prefetch = 1 — "Don't give me a new message until I ack the current one"
await channel.prefetch(1);

// BALANCED: Prefetch = 10 — Buffer 10 messages, good for batch processing
await channel.prefetch(10);

// PER-CHANNEL vs PER-CONSUMER
await channel.prefetch(5, false);  // Per consumer (default)
await channel.prefetch(5, true);   // Per channel (all consumers on this channel)
```

> [!info] 🗣️ Interview Answer
> "Prefetch count is RabbitMQ's way of implementing backpressure. Setting `prefetch(1)` means the broker won't deliver a new message to a consumer until it has acknowledged the previous one. This ensures fair load distribution across multiple consumers and prevents slow consumers from being overwhelmed. For our order processing at ShopKart, we use `prefetch(1)` because each order takes significant processing time and we can't afford to lose any."

---

## 🏭 Production RabbitMQ — The ShopKart Setup

### Docker Compose for RabbitMQ

```yaml
# docker-compose.rabbitmq.yml
version: '3.8'

services:
  rabbitmq:
    image: rabbitmq:3.12-management-alpine
    container_name: shopkart-rabbitmq
    hostname: shopkart-rabbit
    ports:
      - "5672:5672"     # AMQP protocol
      - "15672:15672"   # Management UI
    environment:
      RABBITMQ_DEFAULT_USER: shopkart
      RABBITMQ_DEFAULT_PASS: secret
      RABBITMQ_DEFAULT_VHOST: shopkart
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
      - ./rabbitmq/rabbitmq.conf:/etc/rabbitmq/rabbitmq.conf
      - ./rabbitmq/definitions.json:/etc/rabbitmq/definitions.json
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "check_port_connectivity"]
      interval: 30s
      timeout: 10s
      retries: 5
    restart: unless-stopped
    networks:
      - shopkart-network

volumes:
  rabbitmq_data:

networks:
  shopkart-network:
    driver: bridge
```

### Robust Connection Manager

```javascript
// lib/rabbitmq.js — Production-grade connection
const amqp = require('amqplib');
const EventEmitter = require('events');

class RabbitMQManager extends EventEmitter {
  constructor(config) {
    super();
    this.config = {
      url: config.url || 'amqp://shopkart:secret@localhost:5672/shopkart',
      reconnectDelay: config.reconnectDelay || 5000,
      maxRetries: config.maxRetries || 10,
    };
    this.connection = null;
    this.channel = null;
    this.retryCount = 0;
    this.isConnecting = false;
  }

  async connect() {
    if (this.isConnecting) return;
    this.isConnecting = true;

    try {
      console.log('🐰 Connecting to RabbitMQ...');
      this.connection = await amqp.connect(this.config.url);
      this.channel = await this.connection.createConfirmChannel();

      // Handle connection events
      this.connection.on('error', (err) => {
        console.error('🐰 Connection error:', err.message);
        this.reconnect();
      });

      this.connection.on('close', () => {
        console.warn('🐰 Connection closed');
        this.reconnect();
      });

      this.retryCount = 0;
      this.isConnecting = false;
      this.emit('connected');
      console.log('🐰 ✅ Connected to RabbitMQ');
      return this.channel;
    } catch (err) {
      this.isConnecting = false;
      console.error('🐰 ❌ Connection failed:', err.message);
      await this.reconnect();
    }
  }

  async reconnect() {
    if (this.retryCount >= this.config.maxRetries) {
      console.error('🐰 💀 Max retries reached. Giving up.');
      this.emit('failed');
      process.exit(1);  // Let Docker restart the container
    }

    this.retryCount++;
    const delay = this.config.reconnectDelay * this.retryCount;
    console.log(`🐰 Reconnecting in ${delay}ms (attempt ${this.retryCount})...`);

    await new Promise(resolve => setTimeout(resolve, delay));
    return this.connect();
  }

  async publish(exchange, routingKey, data, options = {}) {
    if (!this.channel) await this.connect();

    const message = Buffer.from(JSON.stringify(data));
    const publishOptions = {
      persistent: true,
      contentType: 'application/json',
      timestamp: Date.now(),
      messageId: options.messageId || `msg-${Date.now()}-${Math.random().toString(36).slice(2)}`,
      ...options,
    };

    return new Promise((resolve, reject) => {
      this.channel.publish(exchange, routingKey, message, publishOptions, (err) => {
        if (err) {
          console.error('🐰 Publish failed:', err);
          reject(err);
        } else {
          resolve();
        }
      });
    });
  }

  async consume(queue, handler, options = {}) {
    if (!this.channel) await this.connect();

    await this.channel.prefetch(options.prefetch || 1);

    this.channel.consume(queue, async (msg) => {
      if (!msg) return;

      const data = JSON.parse(msg.content.toString());
      const meta = {
        messageId: msg.properties.messageId,
        timestamp: msg.properties.timestamp,
        routingKey: msg.fields.routingKey,
        exchange: msg.fields.exchange,
        redelivered: msg.fields.redelivered,
        headers: msg.properties.headers || {},
      };

      try {
        await handler(data, meta);
        this.channel.ack(msg);
      } catch (err) {
        console.error(`🐰 Consumer error [${queue}]:`, err.message);
        const retryCount = (meta.headers['x-retry-count'] || 0);
        
        if (retryCount >= (options.maxRetries || 3)) {
          this.channel.nack(msg, false, false); // → DLQ
        } else {
          this.channel.nack(msg, false, true);  // → requeue
        }
      }
    }, { noAck: false });

    console.log(`🐰 👂 Consuming from: ${queue}`);
  }

  async close() {
    if (this.channel) await this.channel.close();
    if (this.connection) await this.connection.close();
    console.log('🐰 Connection closed gracefully');
  }
}

// Singleton instance
const rabbit = new RabbitMQManager({
  url: process.env.RABBITMQ_URL || 'amqp://shopkart:secret@localhost:5672/shopkart',
});

module.exports = rabbit;
```

### Using the Manager in Services

```javascript
// order-service/events/publisher.js
const rabbit = require('../lib/rabbitmq');

async function init() {
  const channel = await rabbit.connect();
  
  // Setup exchanges and queues
  await channel.assertExchange('shopkart.events', 'topic', { durable: true });
}

async function publishOrderCreated(order) {
  await rabbit.publish('shopkart.events', 'order.created.standard', {
    event: 'ORDER_CREATED',
    data: {
      orderId: order.id,
      userId: order.userId,
      items: order.items,
      total: order.total,
    },
    timestamp: new Date().toISOString(),
  });
}

module.exports = { init, publishOrderCreated };
```

```javascript
// email-service/events/consumer.js
const rabbit = require('../lib/rabbitmq');
const { sendEmail } = require('../services/emailService');

async function startConsuming() {
  const channel = await rabbit.connect();

  // Setup
  await channel.assertExchange('shopkart.events', 'topic', { durable: true });
  await channel.assertQueue('email-order-events', {
    durable: true,
    arguments: {
      'x-dead-letter-exchange': 'shopkart.dlx',
      'x-dead-letter-routing-key': 'email.dead',
    },
  });
  await channel.bindQueue('email-order-events', 'shopkart.events', 'order.*.*');

  // Consume
  await rabbit.consume('email-order-events', async (data, meta) => {
    console.log(`📧 Email event received: ${data.event} [${meta.routingKey}]`);

    switch (data.event) {
      case 'ORDER_CREATED':
        await sendEmail({
          to: data.data.userId,
          template: 'order-confirmation',
          data: data.data,
        });
        break;
      case 'ORDER_SHIPPED':
        await sendEmail({
          to: data.data.userId,
          template: 'order-shipped',
          data: data.data,
        });
        break;
      default:
        console.log(`📧 Ignoring event: ${data.event}`);
    }
  }, { prefetch: 5, maxRetries: 3 });
}

module.exports = { startConsuming };
```

---

## 📊 RabbitMQ Management UI

Access at `http://localhost:15672` (user: shopkart, pass: secret)

What you can see:
1. **Queues** — message count, consumer count, message rates
2. **Exchanges** — which exchanges exist, their bindings
3. **Connections** — who's connected, bandwidth
4. **Channels** — active channels, prefetch settings

> [!tip] 💡 Pro Tip
> In production, monitor these metrics:
> - **Queue depth** — messages waiting. If growing, consumers are too slow
> - **Unacked messages** — consumers got them but haven't acked. If high, consumers are stuck
> - **Memory usage** — RabbitMQ stores messages in memory by default. Lazy queues store on disk

---

## 🧪 ShopKart's Complete RabbitMQ Architecture

```mermaid
graph TD
    subgraph Producers
        OS[Order Service]
        PS[Payment Service]
        IS[Inventory Service]
    end
    
    subgraph "RabbitMQ Broker"
        TE[Topic Exchange<br/>shopkart.events]
        DE[Direct Exchange<br/>shopkart.direct]
        DLX[Dead Letter<br/>Exchange]
        
        Q1[email-events]
        Q2[inventory-events]
        Q3[analytics-events]
        Q4[payment-processing]
        Q5[notification-events]
        DLQ[dead-letter-queue]
    end
    
    subgraph Consumers
        ES[Email Service]
        INV[Inventory Service]
        AS[Analytics Service]
        PAY[Payment Service]
        NS[Notification Service]
        ALERT[Alert System]
    end
    
    OS -->|order.*.*| TE
    PS -->|payment.*.*| TE
    IS -->|inventory.*.*| TE
    
    TE -->|order.*.*| Q1
    TE -->|order.created.*| Q2
    TE -->|#| Q3
    
    OS -->|payment.process| DE
    DE --> Q4
    
    TE -->|"*.created.*"| Q5
    
    Q1 --> ES
    Q2 --> INV
    Q3 --> AS
    Q4 --> PAY
    Q5 --> NS
    
    Q1 -.->|failed| DLX
    Q4 -.->|failed| DLX
    DLX --> DLQ
    DLQ --> ALERT
    
    style TE fill:#f59e0b,stroke:#333,color:#000
    style DE fill:#ef4444,stroke:#333,color:#fff
    style DLX fill:#ef4444,stroke:#333,color:#fff
    style DLQ fill:#ef4444,stroke:#333,color:#fff
```

---

## 🎯 Self-Test Checklist

> [!check] ✅ Can You Answer These?
> - [ ] What are the 4 exchange types and when to use each?
> - [ ] What happens if you use `noAck: true` and the consumer crashes?
> - [ ] How does prefetch prevent consumer overload?
> - [ ] What is a dead letter queue and why do you need one?
> - [ ] Difference between `channel.ack()`, `channel.nack()`, and `channel.reject()`?
> - [ ] How would you implement retry with exponential backoff in RabbitMQ?
> - [ ] What's the difference between `*` and `#` in topic exchange routing?
> - [ ] Why use `persistent: true` when publishing messages?

---

| [← Ch 7: Database Per Service](07-Database-Per-Service.md) | [Dashboard](00-Dashboard.md) | [Ch 9: Kafka Deep Dive →](09-Event-Streaming-Kafka.md) |
|:--|:--:|--:|
