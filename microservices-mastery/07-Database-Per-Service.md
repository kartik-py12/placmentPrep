# 🗄️ Chapter 7: Database Per Service — The Hardest Part

> *"In a monolith, you have one database and easy JOINs. In microservices, you have 5 databases and existential dread."* This is where microservices get REAL.

---

## 📖 The Scene

Order Service needs user's email. In the monolith: `SELECT u.email FROM orders o JOIN users u ON o.user_id = u.id`. One query. Done.

In microservices: User data is in User Service's Postgres. Order data is in Order Service's Postgres. **They can't JOIN.** They're separate databases.

Welcome to distributed data management.

---

## 📏 The Rule: Database Per Service

> [!abstract] Core Principle
> Each microservice owns its **own database**. No other service can read or write to it directly.

```mermaid
flowchart TD
    subgraph "❌ WRONG — Shared Database"
        US1[User Service] --> DB1[(Shared<br/>PostgreSQL)]
        OS1[Order Service] --> DB1
        PS1[Payment Service] --> DB1
    end
    
    subgraph "✅ RIGHT — Database Per Service"
        US2[User Service] --> DB2[(Users DB<br/>Postgres)]
        OS2[Order Service] --> DB3[(Orders DB<br/>Postgres)]
        PS2[Product Service] --> DB4[(Products DB<br/>MongoDB)]
    end
    
    style DB1 fill:#ef444430,stroke:#ef4444
```

### Why Separate Databases?

<table>
<tr><th>Reason</th><th>Explanation</th></tr>
<tr style="background:#22c55e20"><td><strong>Independent deployment</strong></td><td>User Service can migrate its schema without affecting Orders.</td></tr>
<tr style="background:#22c55e20"><td><strong>Technology freedom</strong></td><td>Products uses MongoDB (flexible schema). Payments uses Postgres (ACID). Each picks the best tool.</td></tr>
<tr style="background:#22c55e20"><td><strong>Independent scaling</strong></td><td>Product catalog reads 100x more than writes → add read replicas for Product DB only.</td></tr>
<tr style="background:#22c55e20"><td><strong>Fault isolation</strong></td><td>If Product DB goes down, User auth still works.</td></tr>
<tr style="background:#ef444430"><td><strong>BUT: No JOINs</strong></td><td>Can't do <code>SELECT * FROM orders JOIN users</code>. Must call User Service API.</td></tr>
<tr style="background:#ef444430"><td><strong>BUT: No ACID across services</strong></td><td>Can't use a single transaction spanning Order + Payment databases.</td></tr>
</table>

---

## 🔥 Problem 1: "I Need Data From Another Service"

### Approach A: API Call (Sync Query)

```javascript
// Order Service needs user's email for the order
async function createOrder(userId, items) {
  // Call User Service to get user data
  const user = await axios.get(`http://user-service:3001/api/users/${userId}`);
  
  const order = await OrderModel.create({
    userId,
    userEmail: user.data.email,  // Store a COPY
    userName: user.data.name,
    items,
    total: calculateTotal(items)
  });
  
  return order;
}
```

> [!warning] Problem
> Every order creation now depends on User Service being available. If User Service is down → can't create orders.

### Approach B: Data Duplication (Denormalization)

```javascript
// Order Service STORES a copy of user data it needs
// Updated via events whenever user data changes

// User Service publishes event when user updates profile:
await publishEvent('user.updated', {
  userId: user.id,
  email: user.email,
  name: user.name
});

// Order Service LISTENS and caches locally:
eventBus.on('user.updated', async (data) => {
  await OrderUserCache.upsert({
    userId: data.userId,
    email: data.email,
    name: data.name
  });
});

// Now creating orders doesn't need User Service:
async function createOrder(userId, items) {
  const userCache = await OrderUserCache.findByUserId(userId);
  // Use cached data — no external call!
  const order = await OrderModel.create({
    userId,
    userEmail: userCache.email,
    items,
    total: calculateTotal(items)
  });
  return order;
}
```

<table>
<tr><th>Approach</th><th>Consistency</th><th>Availability</th><th>Speed</th></tr>
<tr style="background:#3b82f620"><td><strong>API Call</strong></td><td>Always fresh ✅</td><td>Depends on other service ❌</td><td>Network hop ⚠️</td></tr>
<tr style="background:#22c55e20"><td><strong>Data Duplication</strong></td><td>Eventually consistent ⚠️</td><td>Always available ✅</td><td>Local DB read ✅</td></tr>
</table>

> [!tip] Rule of Thumb
> **If data changes rarely** (user name, email) → **duplicate it** (denormalize).
> **If data changes constantly** (stock count, prices) → **API call** (query live).

---

## 🔥 Problem 2: Distributed Transactions — The Saga Pattern

### The Problem

```
In the monolith (one database, one transaction):
  BEGIN TRANSACTION;
    INSERT INTO orders (...) VALUES (...);
    UPDATE products SET stock = stock - 1 WHERE id = $1;
    INSERT INTO payments (...) VALUES (...);
  COMMIT;  -- All or nothing. Easy!

In microservices (3 databases):
  Order DB: INSERT order    ← What if this succeeds...
  Product DB: UPDATE stock  ← ...this succeeds...
  Payment DB: INSERT payment ← ...but THIS fails?
  
  Now you have an order + reduced stock + no payment. INCONSISTENT.
```

### Enter the Saga Pattern

> [!abstract] What is a Saga?
> A **Saga** is a sequence of local transactions across multiple services. Each step has a **compensating action** (undo) in case a later step fails.

```mermaid
flowchart LR
    A[Create Order<br/>status: PENDING] -->|success| B[Reserve Stock<br/>stock -= quantity]
    B -->|success| C[Process Payment<br/>charge customer]
    C -->|success| D[Confirm Order<br/>status: CONFIRMED]
    
    C -->|FAILS| E[Undo: Release Stock<br/>stock += quantity]
    E --> F[Undo: Cancel Order<br/>status: CANCELLED]
    
    style D fill:#22c55e20,stroke:#22c55e
    style E fill:#ef444430,stroke:#ef4444
    style F fill:#ef444430,stroke:#ef4444
```

### Choreography Saga (Event-Driven)

> Each service reacts to events and publishes new events. No central coordinator.

```javascript
// === ORDER SERVICE ===
// Step 1: Create order, emit event
async function placeOrder(userId, items, total) {
  const order = await OrderModel.create({
    userId, items, total, status: 'PENDING'
  });
  
  await publishEvent('order.created', {
    orderId: order.id, userId, items, total
  });
  
  return order;
}

// Step 5: Listen for payment result
eventBus.on('payment.completed', async (data) => {
  await OrderModel.update(
    { status: 'CONFIRMED' },
    { where: { id: data.orderId } }
  );
});

eventBus.on('payment.failed', async (data) => {
  await OrderModel.update(
    { status: 'CANCELLED', cancelReason: data.error },
    { where: { id: data.orderId } }
  );
});

// Compensation: if stock reservation failed
eventBus.on('stock.reservation.failed', async (data) => {
  await OrderModel.update(
    { status: 'CANCELLED', cancelReason: 'Out of stock' },
    { where: { id: data.orderId } }
  );
});
```

```javascript
// === PRODUCT SERVICE ===
// Step 2: Reserve stock when order created
eventBus.on('order.created', async (data) => {
  try {
    for (const item of data.items) {
      const result = await ProductModel.update(
        { stock: sequelize.literal(`stock - ${item.quantity}`) },
        { where: { id: item.productId, stock: { [Op.gte]: item.quantity } } }
      );
      
      if (result[0] === 0) {
        // Not enough stock — publish failure
        await publishEvent('stock.reservation.failed', {
          orderId: data.orderId,
          productId: item.productId,
          reason: 'Insufficient stock'
        });
        return;
      }
    }
    
    // All stock reserved — proceed to payment
    await publishEvent('stock.reserved', {
      orderId: data.orderId,
      userId: data.userId,
      total: data.total
    });
    
  } catch (err) {
    await publishEvent('stock.reservation.failed', {
      orderId: data.orderId, error: err.message
    });
  }
});

// Compensation: if payment fails, release stock
eventBus.on('payment.failed', async (data) => {
  for (const item of data.items) {
    await ProductModel.update(
      { stock: sequelize.literal(`stock + ${item.quantity}`) },
      { where: { id: item.productId } }
    );
  }
  console.log(`📦 Stock released for order ${data.orderId}`);
});
```

```javascript
// === PAYMENT SERVICE ===
// Step 3: Process payment when stock is reserved
eventBus.on('stock.reserved', async (data) => {
  try {
    const payment = await razorpay.orders.create({
      amount: data.total,
      currency: 'INR',
      receipt: data.orderId
    });
    
    // Simulate payment processing
    await publishEvent('payment.completed', {
      orderId: data.orderId,
      paymentId: payment.id,
      amount: data.total
    });
    
  } catch (err) {
    await publishEvent('payment.failed', {
      orderId: data.orderId,
      items: data.items,  // Pass items so Product Service can release stock
      error: err.message
    });
  }
});
```

### The Event Flow

```mermaid
sequenceDiagram
    participant O as Order Service
    participant MQ as RabbitMQ/Kafka
    participant P as Product Service
    participant PAY as Payment Service
    
    O->>MQ: order.created
    MQ->>P: order.created
    
    alt Stock Available
        P->>MQ: stock.reserved
        MQ->>PAY: stock.reserved
        
        alt Payment Success
            PAY->>MQ: payment.completed
            MQ->>O: payment.completed
            Note over O: Order → CONFIRMED ✅
        else Payment Failed
            PAY->>MQ: payment.failed
            MQ->>P: payment.failed (release stock)
            MQ->>O: payment.failed (cancel order)
            Note over O: Order → CANCELLED ❌
        end
    else Out of Stock
        P->>MQ: stock.reservation.failed
        MQ->>O: stock.reservation.failed
        Note over O: Order → CANCELLED ❌
    end
```

---

## 📊 Choreography vs Orchestration

<table>
<tr><th>Aspect</th><th>Choreography</th><th>Orchestration</th></tr>
<tr style="background:#22c55e20"><td><strong>Coordinator</strong></td><td>None — services react to events</td><td>Central Saga Orchestrator service</td></tr>
<tr style="background:#3b82f620"><td><strong>Coupling</strong></td><td>Loose — services don't know about each other</td><td>Tighter — orchestrator knows all steps</td></tr>
<tr style="background:#f59e0b30"><td><strong>Complexity</strong></td><td>Hard to follow flow across 5+ services</td><td>All logic in one place — easy to understand</td></tr>
<tr style="background:#8b5cf620"><td><strong>Single point of failure</strong></td><td>None</td><td>Orchestrator is the SPOF</td></tr>
<tr style="background:#ef444430"><td><strong>Best for</strong></td><td>Simple sagas (3-4 steps)</td><td>Complex sagas (5+ steps, complex branching)</td></tr>
</table>

### Orchestration Saga (Central Coordinator)

```javascript
// services/saga-orchestrator/src/sagas/orderSaga.js

class OrderSaga {
  constructor(orderId, userId, items, total) {
    this.orderId = orderId;
    this.state = 'STARTED';
    this.steps = [
      { name: 'createOrder', compensate: 'cancelOrder' },
      { name: 'reserveStock', compensate: 'releaseStock' },
      { name: 'processPayment', compensate: 'refundPayment' },
      { name: 'confirmOrder', compensate: null },
    ];
    this.completedSteps = [];
  }
  
  async execute() {
    for (const step of this.steps) {
      try {
        await this[step.name]();
        this.completedSteps.push(step);
        console.log(`✅ Step ${step.name} completed`);
      } catch (err) {
        console.error(`❌ Step ${step.name} failed: ${err.message}`);
        await this.compensate();
        throw err;
      }
    }
    this.state = 'COMPLETED';
  }
  
  async compensate() {
    // Undo completed steps in reverse order
    console.log('🔄 Running compensation...');
    for (const step of this.completedSteps.reverse()) {
      if (step.compensate) {
        try {
          await this[step.compensate]();
          console.log(`↩️ Compensated: ${step.compensate}`);
        } catch (err) {
          console.error(`⚠️ Compensation failed: ${step.compensate}`, err);
          // Log for manual intervention
          await alertOpsTeam(this.orderId, step.compensate, err);
        }
      }
    }
    this.state = 'COMPENSATED';
  }
  
  // --- Step implementations ---
  async createOrder() {
    await axios.post('http://order-service:3003/internal/orders', {
      orderId: this.orderId, status: 'PENDING'
    });
  }
  
  async cancelOrder() {
    await axios.patch(`http://order-service:3003/internal/orders/${this.orderId}`, {
      status: 'CANCELLED'
    });
  }
  
  async reserveStock() {
    await axios.post('http://product-service:3002/internal/stock/reserve', {
      orderId: this.orderId, items: this.items
    });
  }
  
  async releaseStock() {
    await axios.post('http://product-service:3002/internal/stock/release', {
      orderId: this.orderId, items: this.items
    });
  }
  
  async processPayment() {
    await axios.post('http://payment-service:3004/internal/payments', {
      orderId: this.orderId, amount: this.total
    });
  }
  
  async refundPayment() {
    await axios.post(`http://payment-service:3004/internal/payments/${this.orderId}/refund`);
  }
  
  async confirmOrder() {
    await axios.patch(`http://order-service:3003/internal/orders/${this.orderId}`, {
      status: 'CONFIRMED'
    });
  }
}
```

---

## 🔧 ShopKart's Database Strategy

```
Service              Database          Why This DB?
─────────────────────────────────────────────────────
User Service         PostgreSQL        Relational data, ACID, foreign keys
Product Service      MongoDB           Flexible schema (categories, attributes vary)
Order Service        PostgreSQL        Transactional, complex queries, reporting
Payment Service      PostgreSQL        ACID is non-negotiable for money
Notification Service None (stateless)  No state — reads from RabbitMQ, calls SMTP
Search Service       Elasticsearch     Full-text search, fuzzy matching
Session Store        Redis             Fast, TTL-based key-value
```

> [!info] 🗣️ Interview Answer
> "In microservices, each service owns its database — **no shared databases**. This enables independent deployment, technology freedom (MongoDB for products, Postgres for payments), and fault isolation. The trade-off: no cross-service JOINs and no distributed ACID transactions. We solve JOINs with **data duplication** (cache user email in Order Service via events) or **API calls**. For distributed transactions, we use the **Saga pattern** — a sequence of local transactions with compensating actions for rollback. For 3-4 step sagas, choreography (event-driven) works. For complex 5+ step sagas, an orchestrator is cleaner."

---

## ✅ Self-Test

- [ ] Can I explain why each service needs its own database?
- [ ] Can I name 2 ways to get data from another service (API call vs data duplication)?
- [ ] Can I explain the Saga pattern and draw the flow?
- [ ] Can I implement a choreography saga with events?
- [ ] Can I explain compensating transactions?
- [ ] Can I compare choreography vs orchestration sagas?

---

*← [[06-API-Gateway-Pattern]] | Next: [[08-Message-Queues-RabbitMQ]] →*
