# Deep Dive: RabbitMQ Hands-On with Node.js 🐰

> *"Let's build a complete order notification pipeline — order placed → email, SMS, push notification, and audit log. All through RabbitMQ with proper error handling."*

---

## 🎯 What We're Building

```mermaid
graph TD
    OS[Order Service] -->|publish| TE[Topic Exchange<br/>shopkart.events]
    
    TE -->|"order.created.*"| Q1[email-notifications]
    TE -->|"order.created.*"| Q2[sms-notifications]
    TE -->|"order.*.premium"| Q3[vip-support]
    TE -->|"#"| Q4[audit-log]
    
    Q1 --> ES[Email Worker]
    Q2 --> SMS[SMS Worker]
    Q3 --> VIP[VIP Worker]
    Q4 --> AUDIT[Audit Worker]
    
    Q1 -.->|failed 3x| DLQ[Dead Letter Queue]
    Q2 -.->|failed 3x| DLQ
    DLQ --> ALERT[Alert Dashboard]
    
    style TE fill:#f59e0b,stroke:#333,color:#000
    style DLQ fill:#ef4444,stroke:#333,color:#fff
```

---

## 📦 Project Setup

```bash
mkdir rabbitmq-notification-pipeline && cd rabbitmq-notification-pipeline
npm init -y
npm install amqplib express uuid winston
```

---

## 🏗️ Connection Manager with Auto-Reconnect

```javascript
// lib/rabbitmq.js
const amqp = require('amqplib');
const EventEmitter = require('events');

class RabbitConnection extends EventEmitter {
  constructor(url) {
    super();
    this.url = url || 'amqp://shopkart:secret@localhost:5672/shopkart';
    this.connection = null;
    this.channel = null;
    this.retries = 0;
  }

  async connect() {
    try {
      this.connection = await amqp.connect(this.url);
      this.channel = await this.connection.createConfirmChannel();
      await this.channel.prefetch(1);
      
      this.connection.on('error', (err) => {
        console.error('🐰 Connection error:', err.message);
      });
      this.connection.on('close', () => {
        console.warn('🐰 Connection closed, reconnecting...');
        setTimeout(() => this.connect(), 5000);
      });

      this.retries = 0;
      this.emit('ready', this.channel);
      console.log('🐰 Connected to RabbitMQ');
      return this.channel;
    } catch (err) {
      this.retries++;
      const delay = Math.min(this.retries * 2000, 30000);
      console.error(`🐰 Connect failed (retry ${this.retries} in ${delay}ms):`, err.message);
      await new Promise(r => setTimeout(r, delay));
      return this.connect();
    }
  }

  async getChannel() {
    if (!this.channel) await this.connect();
    return this.channel;
  }
}

module.exports = new RabbitConnection(process.env.RABBITMQ_URL);
```

---

## 🏗️ Infrastructure Setup — Exchanges, Queues, Bindings

```javascript
// scripts/setup-infrastructure.js
const rabbit = require('../lib/rabbitmq');

async function setup() {
  const ch = await rabbit.connect();

  // 1. Dead Letter Exchange + Queue (setup first — queues reference it)
  await ch.assertExchange('shopkart.dlx', 'direct', { durable: true });
  await ch.assertQueue('dead-letter-queue', {
    durable: true,
    arguments: { 'x-message-ttl': 86400000 },  // 24h retention
  });
  await ch.bindQueue('dead-letter-queue', 'shopkart.dlx', 'dead');

  // 2. Main Topic Exchange
  await ch.assertExchange('shopkart.events', 'topic', { durable: true });

  // 3. Queues with Dead Letter routing
  const queueConfig = {
    durable: true,
    arguments: {
      'x-dead-letter-exchange': 'shopkart.dlx',
      'x-dead-letter-routing-key': 'dead',
    },
  };

  await ch.assertQueue('email-notifications', queueConfig);
  await ch.assertQueue('sms-notifications', queueConfig);
  await ch.assertQueue('vip-support', queueConfig);
  await ch.assertQueue('audit-log', { durable: true });  // No DLQ needed — best effort

  // 4. Bindings
  await ch.bindQueue('email-notifications', 'shopkart.events', 'order.created.*');
  await ch.bindQueue('email-notifications', 'shopkart.events', 'order.shipped.*');
  await ch.bindQueue('sms-notifications', 'shopkart.events', 'order.created.*');
  await ch.bindQueue('vip-support', 'shopkart.events', 'order.*.premium');
  await ch.bindQueue('vip-support', 'shopkart.events', 'payment.failed.premium');
  await ch.bindQueue('audit-log', 'shopkart.events', '#');  // Everything

  console.log('✅ RabbitMQ infrastructure ready');
  console.log('  Exchanges: shopkart.events (topic), shopkart.dlx (direct)');
  console.log('  Queues: email-notifications, sms-notifications, vip-support, audit-log, dead-letter-queue');
  
  process.exit(0);
}

setup().catch(console.error);
```

---

## 📤 Producer — Publishing Order Events

```javascript
// producer/eventPublisher.js
const rabbit = require('../lib/rabbitmq');
const { v4: uuid } = require('uuid');

class EventPublisher {
  async publish(routingKey, data, options = {}) {
    const ch = await rabbit.getChannel();

    const message = {
      eventId: uuid(),
      eventType: routingKey,
      timestamp: new Date().toISOString(),
      data,
    };

    return new Promise((resolve, reject) => {
      ch.publish(
        'shopkart.events',
        routingKey,
        Buffer.from(JSON.stringify(message)),
        {
          persistent: true,
          contentType: 'application/json',
          messageId: message.eventId,
          timestamp: Math.floor(Date.now() / 1000),
          headers: {
            'x-retry-count': 0,
            'x-source-service': 'order-service',
            ...options.headers,
          },
        },
        (err) => {
          if (err) {
            console.error(`📤 Publish FAILED [${routingKey}]:`, err.message);
            reject(err);
          } else {
            console.log(`📤 Published [${routingKey}] id=${message.eventId}`);
            resolve(message);
          }
        }
      );
    });
  }

  async orderCreated(order) {
    const tier = order.isPremium ? 'premium' : 'standard';
    return this.publish(`order.created.${tier}`, order);
  }

  async orderShipped(order) {
    const tier = order.isPremium ? 'premium' : 'standard';
    return this.publish(`order.shipped.${tier}`, order);
  }

  async paymentFailed(payment) {
    const tier = payment.isPremium ? 'premium' : 'standard';
    return this.publish(`payment.failed.${tier}`, payment);
  }
}

module.exports = new EventPublisher();
```

---

## 📥 Workers — Consuming Messages

### Base Worker Class

```javascript
// workers/baseWorker.js
const rabbit = require('../lib/rabbitmq');

class BaseWorker {
  constructor(queueName, options = {}) {
    this.queueName = queueName;
    this.maxRetries = options.maxRetries || 3;
    this.workerName = options.name || queueName;
  }

  async start() {
    const ch = await rabbit.getChannel();
    await ch.prefetch(this.prefetchCount || 1);

    ch.consume(this.queueName, async (msg) => {
      if (!msg) return;

      const data = JSON.parse(msg.content.toString());
      const retryCount = parseInt(msg.properties.headers['x-retry-count'] || '0');
      const eventType = data.eventType;

      console.log(`📥 [${this.workerName}] ${eventType} (attempt ${retryCount + 1})`);

      try {
        await this.process(data, msg);
        ch.ack(msg);
        console.log(`✅ [${this.workerName}] Processed: ${data.eventId}`);
      } catch (err) {
        console.error(`❌ [${this.workerName}] Failed:`, err.message);

        if (retryCount >= this.maxRetries) {
          // Max retries → Dead Letter Queue
          console.error(`💀 [${this.workerName}] → DLQ after ${retryCount} retries`);
          ch.nack(msg, false, false);
        } else {
          // Retry with incremented count and delay
          const delay = Math.pow(2, retryCount) * 1000;
          setTimeout(() => {
            ch.publish(
              'shopkart.events',
              msg.fields.routingKey,
              msg.content,
              {
                ...msg.properties,
                headers: {
                  ...msg.properties.headers,
                  'x-retry-count': retryCount + 1,
                  'x-last-error': err.message,
                },
              }
            );
            ch.ack(msg);
          }, delay);
          console.log(`🔄 [${this.workerName}] Retrying in ${delay}ms`);
        }
      }
    }, { noAck: false });

    console.log(`🟢 [${this.workerName}] Listening on ${this.queueName}`);
  }

  // Override in subclasses
  async process(data, msg) {
    throw new Error('process() not implemented');
  }
}

module.exports = BaseWorker;
```

### Email Worker

```javascript
// workers/emailWorker.js
const BaseWorker = require('./baseWorker');

class EmailWorker extends BaseWorker {
  constructor() {
    super('email-notifications', { name: '📧 Email', maxRetries: 3 });
  }

  async process(data) {
    const { eventType, data: eventData } = data;

    switch (eventType) {
      case 'order.created.standard':
      case 'order.created.premium':
        await this.sendOrderConfirmation(eventData);
        break;
      case 'order.shipped.standard':
      case 'order.shipped.premium':
        await this.sendShippingNotification(eventData);
        break;
      default:
        console.log(`📧 Ignoring: ${eventType}`);
    }
  }

  async sendOrderConfirmation(order) {
    // Simulate email send (replace with nodemailer/SendGrid)
    await new Promise(r => setTimeout(r, 100));
    console.log(`📧 Sent order confirmation to ${order.userId}: Order ${order.orderId}`);
  }

  async sendShippingNotification(order) {
    await new Promise(r => setTimeout(r, 100));
    console.log(`📧 Sent shipping update to ${order.userId}: ${order.trackingNumber}`);
  }
}

module.exports = EmailWorker;
```

### SMS Worker

```javascript
// workers/smsWorker.js
const BaseWorker = require('./baseWorker');

class SmsWorker extends BaseWorker {
  constructor() {
    super('sms-notifications', { name: '📱 SMS', maxRetries: 2 });
  }

  async process(data) {
    const { data: eventData } = data;
    await new Promise(r => setTimeout(r, 50));
    console.log(`📱 SMS sent to ${eventData.phone || eventData.userId}: Order ${eventData.orderId} confirmed`);
  }
}

module.exports = SmsWorker;
```

### Audit Worker

```javascript
// workers/auditWorker.js
const BaseWorker = require('./baseWorker');
const fs = require('fs').promises;

class AuditWorker extends BaseWorker {
  constructor() {
    super('audit-log', { name: '📋 Audit', maxRetries: 1 });
    this.prefetchCount = 10;  // Process in batches
  }

  async process(data, msg) {
    const logEntry = {
      eventId: data.eventId,
      eventType: data.eventType,
      timestamp: data.timestamp,
      routingKey: msg.fields.routingKey,
      orderId: data.data?.orderId,
      userId: data.data?.userId,
    };

    // In production: write to Elasticsearch or a time-series DB
    await fs.appendFile(
      'audit.log',
      JSON.stringify(logEntry) + '\n'
    );

    console.log(`📋 Audit: ${data.eventType} → ${data.data?.orderId}`);
  }
}

module.exports = AuditWorker;
```

---

## 🚀 Main Entry Point

```javascript
// index.js
const EmailWorker = require('./workers/emailWorker');
const SmsWorker = require('./workers/smsWorker');
const AuditWorker = require('./workers/auditWorker');
const publisher = require('./producer/eventPublisher');

async function main() {
  // Start all workers
  const email = new EmailWorker();
  const sms = new SmsWorker();
  const audit = new AuditWorker();

  await Promise.all([email.start(), sms.start(), audit.start()]);

  // Simulate events after workers are ready
  setTimeout(async () => {
    console.log('\n=== Simulating Events ===\n');

    await publisher.orderCreated({
      orderId: 'ORD-001',
      userId: 'USER-42',
      phone: '+91-9876543210',
      items: [{ product: 'iPhone 15', qty: 1 }],
      total: 79999,
      isPremium: false,
    });

    await publisher.orderCreated({
      orderId: 'ORD-002',
      userId: 'USER-VIP',
      phone: '+91-9000000001',
      items: [{ product: 'MacBook Pro', qty: 1 }],
      total: 249999,
      isPremium: true,
    });

    await publisher.paymentFailed({
      orderId: 'ORD-003',
      userId: 'USER-VIP',
      amount: 15000,
      reason: 'Insufficient funds',
      isPremium: true,
    });
  }, 2000);
}

main().catch(console.error);
```

**Expected output:**
```
🟢 [📧 Email] Listening on email-notifications
🟢 [📱 SMS] Listening on sms-notifications
🟢 [📋 Audit] Listening on audit-log

=== Simulating Events ===

📤 Published [order.created.standard] id=abc-123
📥 [📧 Email] order.created.standard (attempt 1)
📧 Sent order confirmation to USER-42: Order ORD-001
✅ [📧 Email] Processed: abc-123
📥 [📱 SMS] order.created.standard (attempt 1)
📱 SMS sent to +91-9876543210: Order ORD-001 confirmed
✅ [📱 SMS] Processed: abc-123
📥 [📋 Audit] order.created.standard (attempt 1)
📋 Audit: order.created.standard → ORD-001

📤 Published [order.created.premium] id=def-456
  → Goes to: email, sms, vip-support, AND audit (4 queues!)

📤 Published [payment.failed.premium] id=ghi-789
  → Goes to: vip-support AND audit
```

---

## 📊 Monitoring Dead Letter Queue

```javascript
// scripts/check-dlq.js
const rabbit = require('../lib/rabbitmq');

async function checkDLQ() {
  const ch = await rabbit.connect();
  
  const info = await ch.checkQueue('dead-letter-queue');
  console.log(`💀 Dead Letter Queue: ${info.messageCount} messages, ${info.consumerCount} consumers`);

  // Peek at messages without consuming
  const msg = await ch.get('dead-letter-queue', { noAck: false });
  if (msg) {
    const data = JSON.parse(msg.content.toString());
    console.log('💀 First DLQ message:', {
      eventType: data.eventType,
      eventId: data.eventId,
      lastError: msg.properties.headers['x-last-error'],
      retryCount: msg.properties.headers['x-retry-count'],
    });
    ch.nack(msg, false, true);  // Put it back
  }

  process.exit(0);
}

checkDLQ().catch(console.error);
```

---

| [← Kafka Hands-On](02-Kafka-Hands-On-NodeJS.md) | [Dashboard](../00-Dashboard.md) | [Saga Pattern →](04-Saga-Pattern-Implementation.md) |
|:--|:--:|--:|
