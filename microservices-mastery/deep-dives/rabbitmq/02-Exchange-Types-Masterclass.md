# 🎯 Exchange Types Masterclass — Hands-On Code for Every Pattern

> **Prerequisites:** [[00-Message-Queues-101]], [[01-Core-Concepts]]  
> **Level:** Intermediate (code-heavy)

---

## 🔧 Setup (Same for All Examples)

```bash
# Make sure RabbitMQ is running
docker compose up -d rabbitmq

# Project setup
mkdir rabbitmq-exchanges && cd rabbitmq-exchanges
npm init -y
npm install amqplib
```

Helper function used across all examples:

```javascript
// helper.js
const amqp = require('amqplib');

async function getChannel() {
  const conn = await amqp.connect('amqp://guest:guest@localhost:5672');
  const channel = await conn.createChannel();
  return { conn, channel };
}

module.exports = { getChannel };
```

---

## 1️⃣ Direct Exchange — ShopKart Task Router

**Scenario:** Orders need to be processed differently by type:
- `standard` orders → standard-processing queue
- `express` orders → express-processing queue (priority handling)
- `international` orders → international-processing queue (customs check)

### Setup & Producer

```javascript
// direct-producer.js
const { getChannel } = require('./helper');

async function main() {
  const { conn, channel } = await getChannel();
  const exchange = 'order-routing';
  
  // Declare direct exchange
  await channel.assertExchange(exchange, 'direct', { durable: true });
  
  // Simulate orders
  const orders = [
    { routing: 'standard', data: { orderId: 'ORD-001', type: 'standard', total: 29.99 } },
    { routing: 'express', data: { orderId: 'ORD-002', type: 'express', total: 49.99 } },
    { routing: 'standard', data: { orderId: 'ORD-003', type: 'standard', total: 15.00 } },
    { routing: 'international', data: { orderId: 'ORD-004', type: 'international', total: 199.00 } },
    { routing: 'express', data: { orderId: 'ORD-005', type: 'express', total: 89.50 } },
  ];
  
  for (const order of orders) {
    channel.publish(
      exchange,
      order.routing,     // Routing key = order type
      Buffer.from(JSON.stringify(order.data)),
      { persistent: true }
    );
    console.log(`Published ${order.data.orderId} → routing key: "${order.routing}"`);
  }
  
  setTimeout(() => { conn.close(); process.exit(0); }, 500);
}

main().catch(console.error);
```

### Consumer

```javascript
// direct-consumer.js
const { getChannel } = require('./helper');

async function consume(queueName, routingKey) {
  const { channel } = await getChannel();
  const exchange = 'order-routing';
  
  await channel.assertExchange(exchange, 'direct', { durable: true });
  await channel.assertQueue(queueName, { durable: true });
  await channel.bindQueue(queueName, exchange, routingKey);
  
  channel.prefetch(1);
  console.log(`[${queueName}] Waiting for "${routingKey}" orders...`);
  
  channel.consume(queueName, (msg) => {
    const order = JSON.parse(msg.content.toString());
    console.log(`[${queueName}] Processing ${order.orderId} (${order.type}) - $${order.total}`);
    
    // Simulate work
    setTimeout(() => {
      channel.ack(msg);
      console.log(`[${queueName}] ✅ Done: ${order.orderId}`);
    }, 1000);
  });
}

// Get routing key from command line: node direct-consumer.js standard
const routingKey = process.argv[2] || 'standard';
const queueName = `${routingKey}-processing`;
consume(queueName, routingKey);
```

### Run

```bash
# Terminal 1: Standard orders consumer
node direct-consumer.js standard

# Terminal 2: Express orders consumer
node direct-consumer.js express

# Terminal 3: International orders consumer
node direct-consumer.js international

# Terminal 4: Publish orders
node direct-producer.js
```

**Result:** Each order goes to exactly one queue based on its type.

---

## 2️⃣ Fanout Exchange — System Notification Broadcast

**Scenario:** When an order is confirmed, ALL notification channels must fire:
- Email service
- SMS service
- Push notification service
- Audit logging service

### Producer

```javascript
// fanout-producer.js
const { getChannel } = require('./helper');

async function main() {
  const { conn, channel } = await getChannel();
  const exchange = 'order-confirmed';
  
  // Declare fanout exchange
  await channel.assertExchange(exchange, 'fanout', { durable: true });
  
  const notification = {
    orderId: 'ORD-789',
    userId: 'USR-456',
    email: 'john@example.com',
    phone: '+91-9876543210',
    total: 1299.00,
    items: ['MacBook Pro case', 'USB-C Hub'],
    confirmedAt: new Date().toISOString()
  };
  
  // Routing key is '' because fanout ignores it
  channel.publish(exchange, '', Buffer.from(JSON.stringify(notification)), {
    persistent: true
  });
  
  console.log(`Broadcast: Order ${notification.orderId} confirmed!`);
  setTimeout(() => { conn.close(); process.exit(0); }, 500);
}

main().catch(console.error);
```

### Consumers (each is a different notification channel)

```javascript
// fanout-consumer.js
const { getChannel } = require('./helper');

async function consume(serviceName) {
  const { channel } = await getChannel();
  const exchange = 'order-confirmed';
  
  await channel.assertExchange(exchange, 'fanout', { durable: true });
  
  // Each service has its own queue
  const queue = `${serviceName}-notifications`;
  await channel.assertQueue(queue, { durable: true });
  await channel.bindQueue(queue, exchange, '');  // No routing key for fanout
  
  console.log(`[${serviceName}] Listening for order confirmations...`);
  
  channel.consume(queue, (msg) => {
    const data = JSON.parse(msg.content.toString());
    
    switch (serviceName) {
      case 'email':
        console.log(`[EMAIL] Sending confirmation to ${data.email} for order ${data.orderId}`);
        break;
      case 'sms':
        console.log(`[SMS] Texting ${data.phone}: "Order ${data.orderId} confirmed!"`);
        break;
      case 'push':
        console.log(`[PUSH] Notification to user ${data.userId}: Order confirmed!`);
        break;
      case 'audit':
        console.log(`[AUDIT] Logged: Order ${data.orderId} confirmed at ${data.confirmedAt}`);
        break;
    }
    
    channel.ack(msg);
  });
}

const service = process.argv[2] || 'email';
consume(service);
```

### Run

```bash
# Start 4 consumers (4 terminals)
node fanout-consumer.js email
node fanout-consumer.js sms
node fanout-consumer.js push
node fanout-consumer.js audit

# Publish one message
node fanout-producer.js

# ALL 4 consumers receive the SAME message!
```

---

## 3️⃣ Topic Exchange — ShopKart Event Router ⭐

**Scenario:** ShopKart has many event types. Different services care about different patterns:

```
Events published:
  order.created       order.paid          order.shipped
  order.cancelled     payment.processed   payment.failed
  user.signup         user.profile.updated
  inventory.low       inventory.restocked
```

Different services subscribe to patterns:
- **Order Processing:** `order.*`
- **Payment:** `payment.*`
- **Email:** `order.created`, `order.shipped`, `user.signup` → `*.created` + `order.shipped`
- **Alerts:** `*.failed` + `inventory.low`
- **Audit:** EVERYTHING → `#`

### Producer

```javascript
// topic-producer.js
const { getChannel } = require('./helper');

async function main() {
  const { conn, channel } = await getChannel();
  const exchange = 'shopkart-events';
  
  await channel.assertExchange(exchange, 'topic', { durable: true });
  
  const events = [
    { key: 'order.created', data: { orderId: 'ORD-1', total: 59.99 } },
    { key: 'order.paid', data: { orderId: 'ORD-1', paymentId: 'PAY-1' } },
    { key: 'payment.processed', data: { paymentId: 'PAY-1', amount: 59.99 } },
    { key: 'order.shipped', data: { orderId: 'ORD-1', tracking: 'TRK-123' } },
    { key: 'user.signup', data: { userId: 'USR-NEW', email: 'new@example.com' } },
    { key: 'payment.failed', data: { orderId: 'ORD-2', error: 'Card declined' } },
    { key: 'inventory.low', data: { productId: 'PRD-5', remaining: 3 } },
  ];
  
  for (const event of events) {
    channel.publish(exchange, event.key, Buffer.from(JSON.stringify(event.data)), {
      persistent: true,
      headers: { 'event-type': event.key, 'timestamp': new Date().toISOString() }
    });
    console.log(`Published: ${event.key}`);
  }
  
  setTimeout(() => { conn.close(); process.exit(0); }, 500);
}

main().catch(console.error);
```

### Consumers

```javascript
// topic-consumer.js
const { getChannel } = require('./helper');

const SERVICES = {
  'order-processing': {
    queue: 'order-processing-queue',
    patterns: ['order.*']
  },
  'payment-processing': {
    queue: 'payment-processing-queue',
    patterns: ['payment.*']
  },
  'email-service': {
    queue: 'email-queue',
    patterns: ['order.created', 'order.shipped', 'user.signup']
  },
  'alert-service': {
    queue: 'alert-queue',
    patterns: ['*.failed', 'inventory.low']
  },
  'audit-service': {
    queue: 'audit-queue',
    patterns: ['#']     // Everything!
  }
};

async function consume(serviceName) {
  const { channel } = await getChannel();
  const exchange = 'shopkart-events';
  const config = SERVICES[serviceName];
  
  if (!config) {
    console.error(`Unknown service: ${serviceName}`);
    console.log('Available:', Object.keys(SERVICES).join(', '));
    process.exit(1);
  }
  
  await channel.assertExchange(exchange, 'topic', { durable: true });
  await channel.assertQueue(config.queue, { durable: true });
  
  // Bind all patterns
  for (const pattern of config.patterns) {
    await channel.bindQueue(config.queue, exchange, pattern);
    console.log(`  Bound: ${config.queue} ← "${pattern}"`);
  }
  
  channel.prefetch(5);
  console.log(`\n[${serviceName}] Listening...\n`);
  
  channel.consume(config.queue, (msg) => {
    const eventType = msg.fields.routingKey;
    const data = JSON.parse(msg.content.toString());
    console.log(`[${serviceName}] Event: ${eventType} | Data:`, data);
    channel.ack(msg);
  });
}

const service = process.argv[2] || 'audit-service';
consume(service);
```

### Run & Observe

```bash
# Start services
node topic-consumer.js order-processing
node topic-consumer.js email-service
node topic-consumer.js alert-service
node topic-consumer.js audit-service

# Publish events
node topic-producer.js
```

**Expected routing:**

| Event | order-processing | email-service | alert-service | audit-service |
|:---|:---:|:---:|:---:|:---:|
| `order.created` | ✅ `order.*` | ✅ exact match | ❌ | ✅ `#` |
| `order.paid` | ✅ `order.*` | ❌ | ❌ | ✅ `#` |
| `payment.processed` | ❌ | ❌ | ❌ | ✅ `#` |
| `order.shipped` | ✅ `order.*` | ✅ exact match | ❌ | ✅ `#` |
| `user.signup` | ❌ | ✅ exact match | ❌ | ✅ `#` |
| `payment.failed` | ❌ | ❌ | ✅ `*.failed` | ✅ `#` |
| `inventory.low` | ❌ | ❌ | ✅ exact match | ✅ `#` |

---

## 4️⃣ Work Queues — Competing Consumers

**Not an exchange type**, but an essential pattern: multiple consumers sharing ONE queue.

```
Producer → [Queue: email-jobs] → Consumer A picks msg 1
                                → Consumer B picks msg 2  
                                → Consumer A picks msg 3 (finished msg 1)
                                → Consumer C picks msg 4
```

```javascript
// work-queue-consumer.js
const { getChannel } = require('./helper');

async function worker(workerId) {
  const { channel } = await getChannel();
  const queue = 'email-jobs';
  
  await channel.assertQueue(queue, { durable: true });
  
  // CRITICAL: prefetch(1) = only give me 1 message at a time
  // Without this, RabbitMQ round-robins and a slow consumer gets overloaded
  channel.prefetch(1);
  
  console.log(`[Worker ${workerId}] Ready.`);
  
  channel.consume(queue, async (msg) => {
    const job = JSON.parse(msg.content.toString());
    const processingTime = Math.random() * 3000;  // 0-3 seconds
    
    console.log(`[Worker ${workerId}] Processing email to ${job.to}...`);
    
    await new Promise(r => setTimeout(r, processingTime));
    
    console.log(`[Worker ${workerId}] ✅ Sent email to ${job.to} (${Math.round(processingTime)}ms)`);
    channel.ack(msg);
  });
}

const id = process.argv[2] || '1';
worker(id);
```

```bash
# Start 3 workers
node work-queue-consumer.js 1
node work-queue-consumer.js 2
node work-queue-consumer.js 3

# Push 10 emails — they'll be distributed across workers
# Each email processed by exactly ONE worker
```

---

## 📊 Pattern Decision Matrix

```
Need to route to ONE specific queue?
  → Direct Exchange

Need ALL consumers to get every message?
  → Fanout Exchange

Need flexible pattern-based routing?
  → Topic Exchange

Need routing based on message metadata?
  → Headers Exchange (rare)

Need to distribute work across workers?
  → Work Queues (one queue, multiple consumers, prefetch=1)
```

---

## ✅ Self-Check Before Moving On

- [ ] I wrote and ran direct exchange code (routing by exact key)
- [ ] I wrote and ran fanout exchange code (broadcast)
- [ ] I wrote and ran topic exchange code (pattern routing)
- [ ] I understand competing consumers with prefetch
- [ ] I can use the Management UI (http://localhost:15672) to inspect queues and bindings
- [ ] I can choose the right exchange type for a given scenario

---

**Next:** [[03-Reliability-And-Delivery]] — Acknowledgments, Persistence, Dead Letter Queues, Poison Messages
