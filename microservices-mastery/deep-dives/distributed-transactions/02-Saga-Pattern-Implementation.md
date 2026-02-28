# Deep Dive: Saga Pattern Implementation 🎭

> *"User places order. Inventory reserved. Payment charged. Then payment fails. Now what? The inventory is already reserved. The order already exists. Welcome to distributed transactions."*

---

## 🧠 Why Not Just Use Database Transactions?

In a monolith:
```javascript
await db.transaction(async (trx) => {
  await trx('orders').insert(order);
  await trx('inventory').decrement('stock', quantity);
  await trx('payments').insert(payment);
  // If ANY fails → ALL rollback automatically ✅
});
```

In microservices: **each service has its OWN database.** There's no shared transaction.

---

## 🎭 Saga = A sequence of local transactions with compensating actions

```mermaid
sequenceDiagram
    participant OS as Order Service
    participant IS as Inventory Service
    participant PS as Payment Service
    participant NS as Notification Service
    
    Note over OS,NS: HAPPY PATH →
    OS->>OS: 1. Create Order (PENDING)
    OS->>IS: 2. Reserve Inventory
    IS->>IS: Stock -= quantity
    IS->>PS: 3. Process Payment
    PS->>PS: Charge card
    PS->>NS: 4. Send Confirmation
    NS->>OS: 5. Mark COMPLETED
    
    Note over OS,NS: FAILURE + COMPENSATION ←
    OS->>OS: 1. Create Order (PENDING)
    OS->>IS: 2. Reserve Inventory ✅
    IS->>PS: 3. Process Payment ❌ FAILED
    PS->>IS: 4. COMPENSATE: Release Inventory
    IS->>OS: 5. COMPENSATE: Cancel Order
```

---

## 🅰️ Approach 1: Choreography Saga (Event-Driven)

Each service listens for events and reacts. No central coordinator.

```mermaid
graph LR
    OS[Order Service] -->|ORDER_CREATED| MQ((RabbitMQ))
    MQ -->|ORDER_CREATED| IS[Inventory Service]
    IS -->|INVENTORY_RESERVED| MQ
    MQ -->|INVENTORY_RESERVED| PS[Payment Service]
    PS -->|PAYMENT_SUCCESS| MQ
    MQ -->|PAYMENT_SUCCESS| OS
    
    PS -->|PAYMENT_FAILED| MQ
    MQ -->|PAYMENT_FAILED| IS
    IS -->|INVENTORY_RELEASED| MQ
    MQ -->|INVENTORY_RELEASED| OS
    
    style MQ fill:#f59e0b,stroke:#333,color:#000
```

### Implementation

```javascript
// order-service/sagas/orderSagaEvents.js
const rabbit = require('../lib/rabbitmq');

// Step 1: Create order and publish event
async function startOrderSaga(orderData) {
  const order = await Order.create({
    ...orderData,
    status: 'PENDING',
    sagaStatus: 'STARTED',
  });

  await rabbit.publish('shopkart.events', 'order.created', {
    sagaId: order.id,
    orderId: order.id,
    userId: order.userId,
    items: order.items,
    total: order.total,
  });

  console.log(`🎭 Saga STARTED: ${order.id}`);
  return order;
}

// Step 5: Handle saga completion
async function handlePaymentSuccess(event) {
  await Order.update(event.sagaId, {
    status: 'CONFIRMED',
    sagaStatus: 'COMPLETED',
    paymentId: event.paymentId,
  });
  console.log(`🎭 Saga COMPLETED: ${event.sagaId}`);
}

// Compensation: Handle payment failure
async function handlePaymentFailed(event) {
  await Order.update(event.sagaId, {
    status: 'CANCELLED',
    sagaStatus: 'COMPENSATED',
    failureReason: event.reason,
  });
  console.log(`🎭 Saga COMPENSATED: ${event.sagaId} — ${event.reason}`);
}
```

```javascript
// inventory-service/sagas/inventoryHandler.js

// Step 2: Reserve inventory
async function handleOrderCreated(event) {
  const { sagaId, items } = event;

  try {
    // Reserve stock for each item
    const reservations = [];
    for (const item of items) {
      const product = await Product.findById(item.productId);
      
      if (product.stock < item.quantity) {
        throw new Error(`Insufficient stock for ${item.productId}: ${product.stock} < ${item.quantity}`);
      }

      await Product.update(item.productId, {
        stock: product.stock - item.quantity,
        reserved: (product.reserved || 0) + item.quantity,
      });

      reservations.push({
        productId: item.productId,
        quantity: item.quantity,
        previousStock: product.stock,
      });
    }

    // Publish success event
    await rabbit.publish('shopkart.events', 'inventory.reserved', {
      sagaId,
      reservations,
      ...event,
    });

    console.log(`📦 Inventory RESERVED for saga ${sagaId}`);
  } catch (err) {
    // Publish failure event (order service will compensate)
    await rabbit.publish('shopkart.events', 'inventory.failed', {
      sagaId,
      reason: err.message,
      ...event,
    });
    console.error(`📦 Inventory FAILED for saga ${sagaId}: ${err.message}`);
  }
}

// Compensation: Release inventory when payment fails
async function handlePaymentFailed(event) {
  const { sagaId, reservations } = event;

  for (const res of reservations || []) {
    await Product.update(res.productId, {
      stock: res.previousStock,  // Restore original stock
      reserved: Math.max(0, (await Product.findById(res.productId)).reserved - res.quantity),
    });
  }

  await rabbit.publish('shopkart.events', 'inventory.released', {
    sagaId,
    ...event,
  });

  console.log(`📦 Inventory RELEASED (compensated) for saga ${sagaId}`);
}
```

```javascript
// payment-service/sagas/paymentHandler.js

// Step 3: Process payment
async function handleInventoryReserved(event) {
  const { sagaId, total, userId } = event;

  try {
    const payment = await stripe.charges.create({
      amount: total * 100,
      currency: 'inr',
      customer: userId,
    });

    await rabbit.publish('shopkart.events', 'payment.success', {
      sagaId,
      paymentId: payment.id,
      ...event,
    });

    console.log(`💳 Payment SUCCESS for saga ${sagaId}: ${payment.id}`);
  } catch (err) {
    // Payment failed — need to compensate inventory
    await rabbit.publish('shopkart.events', 'payment.failed', {
      sagaId,
      reason: err.message,
      ...event,  // Pass reservations so inventory can compensate
    });

    console.error(`💳 Payment FAILED for saga ${sagaId}: ${err.message}`);
  }
}
```

---

## 🅱️ Approach 2: Orchestration Saga (Central Coordinator)

One **Saga Orchestrator** tells each service what to do and handles failures.

```mermaid
sequenceDiagram
    participant Client
    participant Orc as Saga Orchestrator
    participant OS as Order Service
    participant IS as Inventory Service
    participant PS as Payment Service
    
    Client->>Orc: Create Order
    Orc->>OS: 1. createOrder()
    OS-->>Orc: order created
    Orc->>IS: 2. reserveInventory()
    IS-->>Orc: reserved
    Orc->>PS: 3. processPayment()
    PS-->>Orc: ❌ FAILED
    Note over Orc: COMPENSATING...
    Orc->>IS: 4. releaseInventory()
    IS-->>Orc: released
    Orc->>OS: 5. cancelOrder()
    OS-->>Orc: cancelled
    Orc-->>Client: Order failed
```

### Implementation

```javascript
// saga-orchestrator/orderSaga.js

class OrderSaga {
  constructor() {
    this.steps = [];
    this.completedSteps = [];
  }

  // Define saga steps: [execute, compensate]
  addStep(name, execute, compensate) {
    this.steps.push({ name, execute, compensate });
    return this;
  }

  async run(context) {
    console.log(`\n🎭 ═══ SAGA STARTED ═══`);
    console.log(`📋 Steps: ${this.steps.map(s => s.name).join(' → ')}\n`);

    for (const step of this.steps) {
      try {
        console.log(`▶️  Executing: ${step.name}`);
        const result = await step.execute(context);
        context = { ...context, ...result };
        this.completedSteps.push(step);
        console.log(`✅ Completed: ${step.name}`);
      } catch (err) {
        console.error(`❌ Failed at: ${step.name} — ${err.message}`);
        console.log(`\n🔄 ═══ COMPENSATING ═══\n`);

        // Compensate in reverse order
        for (const completed of [...this.completedSteps].reverse()) {
          try {
            console.log(`↩️  Compensating: ${completed.name}`);
            await completed.compensate(context);
            console.log(`✅ Compensated: ${completed.name}`);
          } catch (compErr) {
            // Compensation failed — this needs manual intervention!
            console.error(`💀 COMPENSATION FAILED: ${completed.name} — ${compErr.message}`);
            // Alert ops team, write to compensation failure log
            await this.logCompensationFailure(completed.name, compErr, context);
          }
        }

        console.log(`\n🎭 ═══ SAGA FAILED & COMPENSATED ═══\n`);
        throw new Error(`Saga failed at ${step.name}: ${err.message}`);
      }
    }

    console.log(`\n🎭 ═══ SAGA COMPLETED SUCCESSFULLY ═══\n`);
    return context;
  }

  async logCompensationFailure(stepName, error, context) {
    // In production: write to a dedicated table / send alert
    console.error('🚨 MANUAL INTERVENTION REQUIRED:', {
      step: stepName,
      error: error.message,
      sagaId: context.orderId,
      timestamp: new Date().toISOString(),
    });
  }
}

// Build the order saga
function createOrderSaga(services) {
  return new OrderSaga()
    .addStep(
      'Create Order',
      async (ctx) => {
        const order = await services.orderService.create({
          userId: ctx.userId,
          items: ctx.items,
          total: ctx.total,
          status: 'PENDING',
        });
        return { orderId: order.id };
      },
      async (ctx) => {
        await services.orderService.cancel(ctx.orderId);
      }
    )
    .addStep(
      'Reserve Inventory',
      async (ctx) => {
        const reservations = await services.inventoryService.reserve(ctx.items);
        return { reservations };
      },
      async (ctx) => {
        await services.inventoryService.release(ctx.reservations);
      }
    )
    .addStep(
      'Process Payment',
      async (ctx) => {
        const payment = await services.paymentService.charge({
          orderId: ctx.orderId,
          amount: ctx.total,
          userId: ctx.userId,
        });
        return { paymentId: payment.id };
      },
      async (ctx) => {
        if (ctx.paymentId) {
          await services.paymentService.refund(ctx.paymentId);
        }
      }
    )
    .addStep(
      'Confirm Order',
      async (ctx) => {
        await services.orderService.confirm(ctx.orderId, ctx.paymentId);
        return {};
      },
      async (ctx) => {
        // Can't really un-confirm, but cancel handles it
        await services.orderService.cancel(ctx.orderId);
      }
    );
}

module.exports = { createOrderSaga };
```

### Using the Orchestrator

```javascript
// routes/orders.js
const { createOrderSaga } = require('../saga-orchestrator/orderSaga');

router.post('/', async (req, res) => {
  const saga = createOrderSaga({
    orderService,
    inventoryService,
    paymentService,
  });

  try {
    const result = await saga.run({
      userId: req.body.userId,
      items: req.body.items,
      total: req.body.total,
    });

    res.status(201).json({
      orderId: result.orderId,
      paymentId: result.paymentId,
      status: 'CONFIRMED',
    });
  } catch (err) {
    res.status(400).json({
      error: 'Order failed',
      reason: err.message,
    });
  }
});
```

---

## ⚖️ Choreography vs Orchestration

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(139,92,246,0.2);">
<th style="padding: 12px;">Aspect</th>
<th style="padding: 12px;">Choreography</th>
<th style="padding: 12px;">Orchestration</th>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Coordinator</b></td>
<td style="padding: 10px;">None — services react to events</td>
<td style="padding: 10px;">Central Saga Orchestrator</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Coupling</b></td>
<td style="padding: 10px;">Low — services don't know each other</td>
<td style="padding: 10px;">Medium — orchestrator knows all steps</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Complexity</b></td>
<td style="padding: 10px;">Scattered logic (hard to follow)</td>
<td style="padding: 10px;">Centralized (easy to read and debug)</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Debugging</b></td>
<td style="padding: 10px;">🔴 Hard — events fly everywhere</td>
<td style="padding: 10px;">🟢 Easy — one file shows the flow</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Single Point of Failure</b></td>
<td style="padding: 10px;">🟢 None</td>
<td style="padding: 10px;">🔴 Orchestrator</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Best For</b></td>
<td style="padding: 10px;">2-3 step sagas, simple flows</td>
<td style="padding: 10px;">Complex multi-step business processes</td>
</tr>
</table>

> [!info] 🗣️ Interview Answer
> "I'd use choreography for simple 2-3 step flows where services just react to events. For complex business processes with 5+ steps and conditional logic, I'd use orchestration because having a central coordinator makes the flow explicit, testable, and debuggable. At ShopKart, our order creation saga uses orchestration because it involves 4 services and the compensation logic is complex."

---

| [← RabbitMQ Hands-On](03-RabbitMQ-Hands-On-NodeJS.md) | [Dashboard](../00-Dashboard.md) | [gRPC with Node.js →](05-gRPC-With-NodeJS.md) |
|:--|:--:|--:|
