# ✂️ Chapter 3: Your First Microservice

> *"You don't refactor the whole house. You start with one room."*
> We're extracting the Notification Service. It caused 3 outages. It dies today.

---

## 📖 The Scene

The plan is set. Step 1: Extract Notification Service out of the monolith.

Why notifications first?
1. It's **fire and forget** — placing an order shouldn't fail if email sending fails.
2. It has **no return value** the caller needs — orders don't wait for "email sent" response.
3. It's **read-only** from the main DB perspective — it doesn't write to orders or payments tables.
4. It's the easiest to extract. If we screw this up, worst case: emails are delayed.

---

## 🏗️ Before: Notifications Inside Monolith

```javascript
// BEFORE — inside the monolith (modules/orders/orders.service.js)
const { sendOrderConfirmation } = require('../notifications/notifications.service');

async placeOrder(userId, items, total) {
  const order = await OrderModel.create({ userId, items, total });
  
  // ⚠️ This is SYNCHRONOUS — if email fails, order fails
  await sendOrderConfirmation(order); // 💀 If SMTP is down → 500 error
  
  return order;
}
```

## 🏗️ After: Notification Service Extracted

```mermaid
flowchart LR
    subgraph Monolith["Monolith (still has auth, products, orders, payments)"]
        OS[Order Service]
    end
    
    OS -->|order.placed event| RMQ[RabbitMQ]
    
    subgraph New["Notification Service (separate process)"]
        NS[notification-service<br/>Port 3005]
        NS --> SMTP[SMTP Server<br/>SendGrid / SES]
        NS --> SMS[SMS Provider<br/>Twilio]
    end
    
    RMQ --> NS
    
    style New fill:#22c55e20,stroke:#22c55e
    style RMQ fill:#8b5cf620,stroke:#8b5cf6
```

---

## 📦 Project Structure

```
shopkart/
├── monolith/                    ← Existing (shrinking) monolith
│   ├── server.js
│   ├── modules/
│   │   ├── auth/
│   │   ├── products/
│   │   ├── orders/
│   │   └── payments/
│   ├── package.json
│   └── Dockerfile
│
├── notification-service/        ← ✨ NEW — Independent service
│   ├── src/
│   │   ├── index.js            ← Service entry point
│   │   ├── consumers/
│   │   │   ├── orderConsumer.js
│   │   │   └── paymentConsumer.js
│   │   ├── services/
│   │   │   ├── emailService.js
│   │   │   └── smsService.js
│   │   ├── templates/
│   │   │   ├── orderConfirmation.html
│   │   │   └── paymentReceipt.html
│   │   └── config/
│   │       └── rabbitmq.js
│   ├── package.json             ← Its OWN dependencies
│   ├── Dockerfile               ← Its OWN container
│   └── .env
│
└── docker-compose.yml           ← Runs everything together
```

---

## 🔧 Let's Build It — Step by Step

### Step 1: Set Up the Notification Service

```bash
mkdir notification-service && cd notification-service
npm init -y
npm install amqplib nodemailer dotenv express
```

```javascript
// notification-service/src/index.js
require('dotenv').config();
const express = require('express');
const { connectRabbitMQ, consumeMessages } = require('./config/rabbitmq');
const { handleOrderPlaced } = require('./consumers/orderConsumer');
const { handlePaymentCompleted, handlePaymentFailed } = require('./consumers/paymentConsumer');

const app = express();
app.use(express.json());

// Health check endpoint (critical for Docker/K8s)
app.get('/health', (req, res) => {
  res.json({ status: 'ok', service: 'notification-service', uptime: process.uptime() });
});

async function start() {
  // Connect to RabbitMQ
  const channel = await connectRabbitMQ();
  
  // Subscribe to events we care about
  await consumeMessages(channel, 'order.placed', handleOrderPlaced);
  await consumeMessages(channel, 'payment.completed', handlePaymentCompleted);
  await consumeMessages(channel, 'payment.failed', handlePaymentFailed);
  
  console.log('📧 Notification Service: Listening for events...');
  
  // Health check server
  app.listen(3005, () => {
    console.log('📧 Notification Service: Health check on port 3005');
  });
}

start().catch(err => {
  console.error('Failed to start notification service:', err);
  process.exit(1);
});
```

### Step 2: RabbitMQ Connection

```javascript
// notification-service/src/config/rabbitmq.js
const amqp = require('amqplib');

let connection = null;
let channel = null;

async function connectRabbitMQ() {
  const url = process.env.RABBITMQ_URL || 'amqp://localhost:5672';
  
  // Retry logic — RabbitMQ might not be ready yet (Docker startup order)
  let retries = 10;
  while (retries > 0) {
    try {
      connection = await amqp.connect(url);
      channel = await connection.createChannel();
      
      // Declare the exchange (topic-based routing)
      await channel.assertExchange('shopkart.events', 'topic', { durable: true });
      
      console.log('✅ Connected to RabbitMQ');
      
      // Handle connection loss
      connection.on('close', () => {
        console.error('❌ RabbitMQ connection lost. Reconnecting...');
        setTimeout(connectRabbitMQ, 5000);
      });
      
      return channel;
    } catch (err) {
      retries--;
      console.log(`RabbitMQ not ready, retrying... (${retries} left)`);
      await new Promise(r => setTimeout(r, 3000));
    }
  }
  
  throw new Error('Could not connect to RabbitMQ after 10 retries');
}

async function consumeMessages(channel, routingKey, handler) {
  // Create a queue for this consumer
  const queueName = `notification.${routingKey}`;
  
  await channel.assertQueue(queueName, { 
    durable: true,         // Survives RabbitMQ restart
    deadLetterExchange: 'shopkart.dlx'  // Failed messages go here
  });
  
  // Bind queue to exchange with routing key
  await channel.bindQueue(queueName, 'shopkart.events', routingKey);
  
  // Prefetch 1 — process one message at a time (backpressure)
  await channel.prefetch(1);
  
  // Start consuming
  channel.consume(queueName, async (msg) => {
    if (!msg) return;
    
    try {
      const data = JSON.parse(msg.content.toString());
      console.log(`📨 Received [${routingKey}]:`, data);
      
      await handler(data);
      
      // Acknowledge — message processed successfully
      channel.ack(msg);
    } catch (err) {
      console.error(`❌ Error processing [${routingKey}]:`, err);
      
      // Negative acknowledge — send to dead letter queue
      channel.nack(msg, false, false);
    }
  });
}

module.exports = { connectRabbitMQ, consumeMessages };
```

### Step 3: Event Handlers (Consumers)

```javascript
// notification-service/src/consumers/orderConsumer.js
const { sendEmail } = require('../services/emailService');

async function handleOrderPlaced(data) {
  /**
   * data = {
   *   orderId: 'ORD_123',
   *   userId: 'USR_456',
   *   userEmail: 'user@example.com',
   *   items: [{name: 'iPhone', qty: 1, price: 79999}],
   *   total: 79999,
   *   timestamp: 1704067200
   * }
   */
  
  await sendEmail({
    to: data.userEmail,
    subject: `Order #${data.orderId} Placed Successfully! 🎉`,
    html: `
      <h1>Thanks for your order!</h1>
      <p>Order ID: ${data.orderId}</p>
      <p>Total: ₹${(data.total / 100).toFixed(2)}</p>
      <h3>Items:</h3>
      <ul>
        ${data.items.map(i => `<li>${i.name} × ${i.qty} — ₹${(i.price / 100).toFixed(2)}</li>`).join('')}
      </ul>
      <p>We'll notify you when payment is confirmed.</p>
    `
  });
  
  console.log(`✅ Order confirmation email sent for ${data.orderId}`);
}

module.exports = { handleOrderPlaced };
```

```javascript
// notification-service/src/consumers/paymentConsumer.js
const { sendEmail } = require('../services/emailService');

async function handlePaymentCompleted(data) {
  await sendEmail({
    to: data.userEmail,
    subject: `Payment Confirmed for Order #${data.orderId} ✅`,
    html: `
      <h1>Payment Received!</h1>
      <p>Amount: ₹${(data.amount / 100).toFixed(2)}</p>
      <p>Payment ID: ${data.paymentId}</p>
      <p>Your order is being processed!</p>
    `
  });
}

async function handlePaymentFailed(data) {
  await sendEmail({
    to: data.userEmail,
    subject: `Payment Failed for Order #${data.orderId} ❌`,
    html: `
      <h1>Payment Issue</h1>
      <p>We couldn't process your payment for Order #${data.orderId}.</p>
      <p>Reason: ${data.error}</p>
      <p><a href="https://shopkart.com/orders/${data.orderId}/retry">Retry Payment</a></p>
    `
  });
}

module.exports = { handlePaymentCompleted, handlePaymentFailed };
```

### Step 4: Email Service

```javascript
// notification-service/src/services/emailService.js
const nodemailer = require('nodemailer');

const transporter = nodemailer.createTransport({
  host: process.env.SMTP_HOST || 'smtp.mailtrap.io',
  port: process.env.SMTP_PORT || 587,
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});

async function sendEmail({ to, subject, html }) {
  try {
    const info = await transporter.sendMail({
      from: '"ShopKart" <noreply@shopkart.com>',
      to,
      subject,
      html,
    });
    console.log(`📧 Email sent: ${info.messageId}`);
    return info;
  } catch (err) {
    console.error(`❌ Email failed to ${to}:`, err.message);
    throw err; // Let the consumer handler decide (nack → dead letter)
  }
}

module.exports = { sendEmail };
```

---

## 🔄 Updating the Monolith — Publishing Events

Now the monolith needs to **publish events** instead of calling notification functions directly.

```javascript
// monolith/modules/orders/orders.service.js — UPDATED

// ❌ OLD: Direct function call
// const { sendOrderConfirmation } = require('../notifications/notifications.service');

// ✅ NEW: Publish event to RabbitMQ
const { publishEvent } = require('../../shared/rabbitmq');

class OrderService {
  async placeOrder(userId, items, total) {
    const order = await OrderModel.create({ userId, items, total, status: 'PENDING' });
    
    // ✅ Fire and forget — if RabbitMQ is down, order still succeeds
    await publishEvent('order.placed', {
      orderId: order.id,
      userId,
      userEmail: await getUserEmail(userId),
      items,
      total,
      timestamp: Date.now()
    });
    
    // Order is created regardless of whether email is sent
    return order;
  }
}
```

```javascript
// monolith/shared/rabbitmq.js — Publisher module for the monolith
const amqp = require('amqplib');

let channel = null;

async function connect() {
  const connection = await amqp.connect(process.env.RABBITMQ_URL || 'amqp://localhost:5672');
  channel = await connection.createChannel();
  await channel.assertExchange('shopkart.events', 'topic', { durable: true });
  console.log('✅ Monolith connected to RabbitMQ');
}

async function publishEvent(routingKey, data) {
  if (!channel) await connect();
  
  const message = Buffer.from(JSON.stringify(data));
  
  channel.publish('shopkart.events', routingKey, message, {
    persistent: true,     // Survives RabbitMQ restart
    contentType: 'application/json',
    timestamp: Date.now()
  });
  
  console.log(`📤 Published [${routingKey}]:`, data);
}

module.exports = { connect, publishEvent };
```

---

## 🐳 Docker Setup — Running Both Together

```dockerfile
# notification-service/Dockerfile
FROM node:20-alpine

WORKDIR /app

# Copy package files first (Docker layer caching)
COPY package*.json ./
RUN npm ci --only=production

# Copy source
COPY src/ ./src/

# Healthcheck
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -qO- http://localhost:3005/health || exit 1

EXPOSE 3005

CMD ["node", "src/index.js"]
```

```yaml
# docker-compose.yml (at root level)
version: '3.8'

services:
  # --- Infrastructure ---
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"     # AMQP port
      - "15672:15672"   # Management UI (guest/guest)
    environment:
      RABBITMQ_DEFAULT_USER: shopkart
      RABBITMQ_DEFAULT_PASS: shopkart123
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    healthcheck:
      test: rabbitmq-diagnostics -q ping
      interval: 10s
      timeout: 5s
      retries: 5

  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: shopkart
      POSTGRES_USER: shopkart
      POSTGRES_PASSWORD: shopkart123
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  # --- Monolith (shrinking) ---
  monolith:
    build: ./monolith
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://shopkart:shopkart123@postgres:5432/shopkart
      RABBITMQ_URL: amqp://shopkart:shopkart123@rabbitmq:5672
    depends_on:
      rabbitmq:
        condition: service_healthy
      postgres:
        condition: service_started

  # --- Extracted Service ---
  notification-service:
    build: ./notification-service
    ports:
      - "3005:3005"
    environment:
      RABBITMQ_URL: amqp://shopkart:shopkart123@rabbitmq:5672
      SMTP_HOST: mailhog
      SMTP_PORT: 1025
    depends_on:
      rabbitmq:
        condition: service_healthy

  # --- Dev Tool: Fake SMTP ---
  mailhog:
    image: mailhog/mailhog
    ports:
      - "8025:8025"   # Web UI to see captured emails
      - "1025:1025"   # SMTP port

volumes:
  rabbitmq_data:
  postgres_data:
```

### Running It

```bash
# Start everything with one command
docker-compose up -d

# Check all services are running
docker-compose ps

# Watch notification service logs
docker-compose logs -f notification-service

# Open MailHog UI to see emails: http://localhost:8025
# Open RabbitMQ UI: http://localhost:15672 (shopkart/shopkart123)
```

---

## 🧪 Testing the Flow

```bash
# 1. Place an order (hits monolith)
curl -X POST http://localhost:3000/api/orders/place \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <jwt_token>" \
  -d '{
    "items": [{"product_id": "p1", "name": "iPhone 15", "qty": 1, "price": 79999}],
    "total": 79999
  }'

# Expected flow:
# 1. Monolith creates order in Postgres
# 2. Monolith publishes "order.placed" to RabbitMQ
# 3. Notification Service consumes the event
# 4. Notification Service sends email via MailHog
# 5. Check MailHog UI → email is there! 🎉
```

---

## 🤔 What Changed? — Before vs After

<table>
<tr><th>Aspect</th><th>Before (Monolith)</th><th>After (Service Extracted)</th></tr>
<tr style="background:#22c55e20"><td><strong>Email failure</strong></td><td>Order fails → user angry</td><td>Order succeeds, email retried later ✅</td></tr>
<tr style="background:#22c55e20"><td><strong>Email service crash</strong></td><td>Entire app down</td><td>Only emails stop. Shopping continues ✅</td></tr>
<tr style="background:#22c55e20"><td><strong>Deploy notifications fix</strong></td><td>Redeploy everything. 1 hour.</td><td>Redeploy only notification-service. 30 seconds. ✅</td></tr>
<tr style="background:#22c55e20"><td><strong>Scale email sending</strong></td><td>Scale entire monolith</td><td>Run 5 notification-service instances ✅</td></tr>
<tr style="background:#f59e0b30"><td><strong>Complexity</strong></td><td>Simple function call</td><td>RabbitMQ + Docker + network ⚠️</td></tr>
<tr style="background:#f59e0b30"><td><strong>Debugging</strong></td><td>One stack trace</td><td>Check monolith logs + RabbitMQ + notification logs ⚠️</td></tr>
<tr style="background:#f59e0b30"><td><strong>Infrastructure</strong></td><td>Just Node + Postgres</td><td>+ RabbitMQ + Docker + MailHog ⚠️</td></tr>
</table>

> [!info] 🗣️ Interview Answer
> "We extract services using the **Strangler Fig pattern** — start with the least risky, most painful module. Notifications are ideal because they're fire-and-forget: async by nature, no return value needed by the caller, and failures shouldn't cascade. We replace direct function calls with **event publishing to RabbitMQ**. The monolith publishes `order.placed`, the Notification Service consumes it independently. If the service crashes, messages queue in RabbitMQ and are processed when it restarts. We use Docker Compose for local development — one `docker-compose up` runs monolith + notification-service + RabbitMQ + Postgres."

---

## 🧠 Patterns You Just Learned

| Pattern | What It Is |
|---------|-----------|
| **Event-Driven Architecture** | Services communicate through events, not direct calls |
| **Fire and Forget** | Publisher doesn't wait for consumer's response |
| **Competing Consumers** | Run 5 notification instances → RabbitMQ balances load |
| **Dead Letter Queue** | Failed messages go to a special queue for manual retry |
| **Health Check** | `/health` endpoint tells Docker/K8s if the service is alive |
| **Retry with Backoff** | RabbitMQ connection retries on startup (Docker ordering) |

---

## ✅ Self-Test

- [ ] Can I explain why notifications are extracted first?
- [ ] Can I write a RabbitMQ consumer from scratch in Node.js?
- [ ] Can I write a RabbitMQ publisher from scratch?
- [ ] Can I explain message acknowledgment (ack/nack)?
- [ ] Can I set up docker-compose with RabbitMQ + Node.js service?
- [ ] Can I explain what happens when the notification service is down?

---

*← [[02-When-To-Break-When-To-Stay]] | Next: [[04-Docker-Containerization]] →*
