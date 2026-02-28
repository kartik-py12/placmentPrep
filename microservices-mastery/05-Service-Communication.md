# 📡 Chapter 5: Service Communication — How Services Talk

> *"In a monolith, functions call functions. In microservices, services call services — and everything that can go wrong, will."*

---

## 📖 The Scene

Your Order Service needs to:
1. **Check** if the user exists (User Service)
2. **Verify** product stock (Product Service)
3. **Process** payment (Payment Service)
4. **Send** confirmation email (Notification Service)

How do these services TALK to each other? You have 3 main options.

---

## 🗺️ The Communication Landscape

```mermaid
flowchart TD
    A[Service Communication] --> B[Synchronous<br/>Request-Response]
    A --> C[Asynchronous<br/>Event-Driven]
    
    B --> D[REST / HTTP]
    B --> E[gRPC]
    
    C --> F[Message Queue<br/>RabbitMQ]
    C --> G[Event Streaming<br/>Kafka]
    C --> H[Redis Pub/Sub]
    
    style B fill:#3b82f620,stroke:#3b82f6
    style C fill:#22c55e20,stroke:#22c55e
```

<table>
<tr><th>Type</th><th>Pattern</th><th>When To Use</th><th>Example</th></tr>
<tr style="background:#3b82f620"><td><strong>Sync — REST</strong></td><td>Request → wait → Response</td><td>Need immediate answer. Query data.</td><td>Order Service asks User Service: "Does user 123 exist?"</td></tr>
<tr style="background:#8b5cf620"><td><strong>Sync — gRPC</strong></td><td>Request → wait → Response (binary)</td><td>High-performance service-to-service. Internal only.</td><td>Product Service queries Inventory Service at 10K req/sec</td></tr>
<tr style="background:#22c55e20"><td><strong>Async — Message Queue</strong></td><td>Publish → forget → Consumer processes later</td><td>Fire and forget. Tasks. Commands.</td><td>"Send confirmation email" → RabbitMQ → Notification Service</td></tr>
<tr style="background:#f59e0b30"><td><strong>Async — Event Stream</strong></td><td>Publish → multiple consumers replay</td><td>Multiple services need the same event. Analytics. Replay.</td><td>"order.placed" → Kafka → Payment, Notification, Analytics</td></tr>
</table>

---

## 1️⃣ REST / HTTP — The Default

### When Order Service Needs User Data

```javascript
// services/order-service/src/clients/userClient.js
const axios = require('axios');

const USER_SERVICE_URL = process.env.USER_SERVICE_URL || 'http://user-service:3001';

async function getUser(userId) {
  try {
    const response = await axios.get(`${USER_SERVICE_URL}/api/users/${userId}`, {
      timeout: 3000, // ⚠️ ALWAYS set a timeout
      headers: {
        'X-Request-Id': generateRequestId(), // For distributed tracing
        'X-Source-Service': 'order-service'
      }
    });
    return response.data;
  } catch (err) {
    if (err.code === 'ECONNABORTED') {
      throw new Error('User Service timeout — try again');
    }
    if (err.response?.status === 404) {
      throw new Error('User not found');
    }
    throw new Error(`User Service error: ${err.message}`);
  }
}

async function verifyStock(productId, quantity) {
  const response = await axios.get(
    `${process.env.PRODUCT_SERVICE_URL}/api/products/${productId}/stock`,
    { timeout: 3000 }
  );
  return response.data.stock >= quantity;
}

module.exports = { getUser, verifyStock };
```

```javascript
// services/order-service/src/services/orderService.js
const { getUser, verifyStock } = require('../clients/userClient');
const { publishEvent } = require('../messaging/rabbitmq');

async function placeOrder(userId, items, total) {
  // Step 1: Synchronous call — need the answer NOW
  const user = await getUser(userId);
  if (!user) throw new Error('User not found');
  
  // Step 2: Synchronous call — need the answer NOW
  for (const item of items) {
    const inStock = await verifyStock(item.productId, item.quantity);
    if (!inStock) throw new Error(`${item.name} is out of stock`);
  }
  
  // Step 3: Create order in OUR database
  const order = await OrderModel.create({
    userId, items, total, status: 'PENDING',
    userEmail: user.email
  });
  
  // Step 4: Asynchronous — don't care about response
  await publishEvent('order.placed', {
    orderId: order.id,
    userId,
    userEmail: user.email,
    items,
    total
  });
  
  return order;
}
```

### REST — The Good and Bad

<table>
<tr><th>✅ Pros</th><th>❌ Cons</th></tr>
<tr style="background:#22c55e20"><td>Simple — everyone knows HTTP</td><td style="background:#ef444430">Coupling — caller depends on callee being UP</td></tr>
<tr style="background:#22c55e20"><td>Debuggable — curl, Postman, browser</td><td style="background:#ef444430">Latency — HTTP overhead per call</td></tr>
<tr style="background:#22c55e20"><td>Cacheable — HTTP caching headers</td><td style="background:#ef444430">Cascading failure — if User Service is slow, Order Service is slow</td></tr>
<tr style="background:#22c55e20"><td>Standardized — status codes, methods</td><td style="background:#ef444430">N+1 problem — order with 10 items = 10 stock checks</td></tr>
</table>

---

## 2️⃣ gRPC — When REST is Too Slow

### What is gRPC?

> REST sends JSON over HTTP/1.1.
> gRPC sends **Protocol Buffers (binary)** over **HTTP/2**.
> 
> Binary = smaller. HTTP/2 = multiplexed. Result: **2-10x faster** than REST.

```mermaid
flowchart LR
    subgraph REST["REST"]
        A["JSON (text)<br/>HTTP/1.1<br/>37 bytes per call"] 
    end
    
    subgraph gRPC["gRPC"]
        B["Protobuf (binary)<br/>HTTP/2 (multiplexed)<br/>12 bytes per call"]
    end
    
    style REST fill:#f59e0b30,stroke:#f59e0b
    style gRPC fill:#22c55e20,stroke:#22c55e
```

### Define the Service Contract

```protobuf
// proto/product.proto
syntax = "proto3";

package shopkart;

// The service definition
service ProductService {
  // Unary RPC — one request, one response
  rpc GetProduct (ProductRequest) returns (ProductResponse);
  
  // Server streaming — one request, stream of responses
  rpc GetProducts (ProductListRequest) returns (stream ProductResponse);
  
  // Check stock for multiple products at once
  rpc CheckStock (StockRequest) returns (StockResponse);
}

// Message types (like TypeScript interfaces)
message ProductRequest {
  string product_id = 1;
}

message ProductResponse {
  string id = 1;
  string name = 2;
  int32 price_cents = 3;
  int32 stock = 4;
  string category = 5;
}

message ProductListRequest {
  repeated string product_ids = 1;
}

message StockRequest {
  repeated StockItem items = 1;
}

message StockItem {
  string product_id = 1;
  int32 quantity = 2;
}

message StockResponse {
  bool all_available = 1;
  repeated StockItem unavailable = 2;
}
```

### gRPC Server (Product Service)

```javascript
// services/product-service/src/grpcServer.js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');
const path = require('path');

const PROTO_PATH = path.join(__dirname, '../proto/product.proto');
const packageDef = protoLoader.loadSync(PROTO_PATH);
const proto = grpc.loadPackageDefinition(packageDef).shopkart;

// Implement the service methods
const productService = {
  async GetProduct(call, callback) {
    try {
      const product = await ProductModel.findById(call.request.product_id);
      if (!product) {
        return callback({ code: grpc.status.NOT_FOUND, message: 'Product not found' });
      }
      callback(null, product);
    } catch (err) {
      callback({ code: grpc.status.INTERNAL, message: err.message });
    }
  },
  
  async CheckStock(call, callback) {
    const unavailable = [];
    
    for (const item of call.request.items) {
      const product = await ProductModel.findById(item.product_id);
      if (!product || product.stock < item.quantity) {
        unavailable.push(item);
      }
    }
    
    callback(null, {
      all_available: unavailable.length === 0,
      unavailable
    });
  }
};

function startGrpcServer() {
  const server = new grpc.Server();
  server.addService(proto.ProductService.service, productService);
  
  server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), () => {
    console.log('🚀 gRPC Product Service on port 50051');
  });
}

module.exports = { startGrpcServer };
```

### gRPC Client (Order Service)

```javascript
// services/order-service/src/clients/productGrpcClient.js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');
const path = require('path');

const PROTO_PATH = path.join(__dirname, '../../proto/product.proto');
const packageDef = protoLoader.loadSync(PROTO_PATH);
const proto = grpc.loadPackageDefinition(packageDef).shopkart;

// Create client
const client = new proto.ProductService(
  process.env.PRODUCT_GRPC_URL || 'product-service:50051',
  grpc.credentials.createInsecure()
);

// Promisify for async/await
function checkStock(items) {
  return new Promise((resolve, reject) => {
    client.CheckStock({ items }, (err, response) => {
      if (err) return reject(err);
      resolve(response);
    });
  });
}

module.exports = { checkStock };
```

### When to Use REST vs gRPC

<table>
<tr><th>Use REST When</th><th>Use gRPC When</th></tr>
<tr style="background:#3b82f620"><td>Client-facing APIs (browser, mobile)</td><td style="background:#22c55e20">Internal service-to-service communication</td></tr>
<tr style="background:#3b82f620"><td>Simple CRUD operations</td><td style="background:#22c55e20">High-throughput (10K+ req/sec between services)</td></tr>
<tr style="background:#3b82f620"><td>External/third-party integrations</td><td style="background:#22c55e20">Need streaming (real-time data feeds)</td></tr>
<tr style="background:#3b82f620"><td>Team is new to microservices</td><td style="background:#22c55e20">Strict contract needed (proto as source of truth)</td></tr>
</table>

---

## 3️⃣ Message Queues — Fire and Forget

### The Problem With Sync Calls

```
User clicks "Place Order":
  Order Service → (waits 200ms) → User Service ✅
  Order Service → (waits 300ms) → Product Service ✅
  Order Service → (waits 500ms) → Payment Service ✅
  Order Service → (waits 400ms) → Notification Service ✅
  
  Total: 1400ms ← User is waiting this entire time
  
  If Notification Service is DOWN:
  Total: 3000ms timeout → ORDER FAILS
  Even though the email has NOTHING to do with order creation.
```

### The Async Solution

```mermaid
flowchart LR
    OS[Order Service] -->|sync| US[User Service<br/>validates user]
    OS -->|sync| PS[Product Service<br/>checks stock]
    OS -->|async event| RMQ[RabbitMQ]
    RMQ --> PAY[Payment Service<br/>processes async]
    RMQ --> NS[Notification Service<br/>sends email async]
    
    style RMQ fill:#8b5cf620,stroke:#8b5cf6
```

```
IMPROVED flow:
  Order Service → (200ms) → User Service ✅ (sync — need the answer)
  Order Service → (300ms) → Product Service ✅ (sync — need the stock)
  Order Service → (5ms) → Publish to RabbitMQ ✅ (async — fire & forget)
  
  RESPONSE TO USER: 505ms ← much faster!
  
  Meanwhile (in background):
  RabbitMQ → Payment Service processes payment
  RabbitMQ → Notification Service sends email
  
  If Notification Service is DOWN:
  Messages queue up in RabbitMQ ← processed when service restarts ✅
```

### When to Use Sync vs Async

```
Ask yourself: "Does the caller NEED the response to continue?"

  "Does user 123 exist?" → YES, I need to know → SYNC (REST/gRPC)
  "Is product in stock?" → YES, I need to know → SYNC (REST/gRPC)
  "Process this payment" → DEPENDS on your flow*
  "Send confirmation email" → NO, fire and forget → ASYNC (RabbitMQ)
  "Log this event for analytics" → NO → ASYNC (Kafka)
  "Update search index" → NO → ASYNC (Kafka)
```

> [!tip] *Payment can go either way:
> - **Sync** if user waits on the payment page for real-time confirmation.
> - **Async** if you create order with status PENDING, process payment in background, notify via WebSocket/push when done.

---

## 4️⃣ Event-Driven Architecture — The Pub/Sub Pattern

### Message Queue vs Event Stream

<table>
<tr><th>Feature</th><th>Message Queue (RabbitMQ)</th><th>Event Stream (Kafka)</th></tr>
<tr style="background:#3b82f620"><td><strong>Model</strong></td><td>Message is consumed by ONE consumer (or competing consumers)</td><td>Event is consumed by ALL interested consumer groups</td></tr>
<tr style="background:#22c55e20"><td><strong>After consumption</strong></td><td>Message is DELETED from queue</td><td>Event is RETAINED (configurable: days/weeks)</td></tr>
<tr style="background:#f59e0b30"><td><strong>Replay</strong></td><td>❌ Can't replay consumed messages</td><td>✅ Can replay from any offset</td></tr>
<tr style="background:#8b5cf620"><td><strong>Ordering</strong></td><td>Per-queue ordering</td><td>Per-partition ordering</td></tr>
<tr style="background:#ef444430"><td><strong>Best for</strong></td><td>Task queues, work distribution, commands</td><td>Event log, analytics, multi-consumer, replay needed</td></tr>
</table>

```
RabbitMQ: "Hey, process this payment" → ONE payment service handles it → message gone.
Kafka:    "An order was placed" → Payment, Notification, Analytics ALL get it → event stays forever.
```

### When to Use What

```mermaid
flowchart TD
    A{Do multiple services<br/>need this event?} -->|Yes| B[Kafka]
    A -->|No, just one consumer| C{Need to replay<br/>later?}
    C -->|Yes| B
    C -->|No| D{Is it a command<br/>or a task?}
    D -->|Command/Task| E[RabbitMQ]
    D -->|Event/Fact| B
    
    style B fill:#f59e0b30,stroke:#f59e0b
    style E fill:#8b5cf620,stroke:#8b5cf6
```

### ShopKart's Strategy

```
We use BOTH. Here's why:

RabbitMQ (commands/tasks):
  → "send.email" — one notification service processes it
  → "process.refund" — one payment service handles it
  → "generate.invoice" — one billing service creates PDF

Kafka (events/facts):
  → "order.placed" — consumed by: Payment, Notification, Analytics, Inventory
  → "payment.completed" — consumed by: Orders (update status), Notification
  → "user.registered" — consumed by: Email welcome, Analytics, Recommendations
```

---

## 🔐 Service-to-Service Authentication

> Services inside Docker Compose can call each other freely. But what about:
> - A rogue container calling payment service directly?
> - Someone port-forwarding to a service and making unauthorized calls?

### Option 1: API Keys (Simple)

```javascript
// middleware/serviceAuth.js — Used by each service
const SERVICE_API_KEYS = {
  'order-service': process.env.ORDER_SERVICE_KEY,
  'payment-service': process.env.PAYMENT_SERVICE_KEY,
  'user-service': process.env.USER_SERVICE_KEY,
};

function serviceAuth(req, res, next) {
  const apiKey = req.headers['x-service-api-key'];
  const serviceName = req.headers['x-source-service'];
  
  if (!apiKey || SERVICE_API_KEYS[serviceName] !== apiKey) {
    return res.status(401).json({ error: 'Unauthorized service call' });
  }
  
  req.callingService = serviceName;
  next();
}
```

### Option 2: JWT for Services (Better)

```javascript
// shared/serviceJwt.js
const jwt = require('jsonwebtoken');

const SERVICE_SECRET = process.env.SERVICE_JWT_SECRET;

function createServiceToken(serviceName) {
  return jwt.sign(
    { service: serviceName, type: 'service-to-service' },
    SERVICE_SECRET,
    { expiresIn: '1h' }
  );
}

function verifyServiceToken(token) {
  return jwt.verify(token, SERVICE_SECRET);
}

module.exports = { createServiceToken, verifyServiceToken };
```

---

## 🧠 Communication Decision Cheat Sheet

```
Customer facing API call → REST (JSON, cacheable, standard)
Internal high-throughput → gRPC (binary, fast, typed)
Fire and forget task → RabbitMQ (task queue, one consumer)
Broadcast event → Kafka (multi-consumer, replay, log)
Real-time to client → WebSocket / SSE (live updates)
```

> [!info] 🗣️ Interview Answer
> "In microservices, services communicate two ways: **synchronous** (REST/gRPC — when you need an immediate answer) and **asynchronous** (RabbitMQ/Kafka — for fire-and-forget or event broadcasting). We use REST for client-facing APIs, gRPC for high-throughput internal calls (binary protobuf over HTTP/2 is 2-10x faster than JSON). For async, RabbitMQ handles task distribution (one consumer per message), while Kafka handles event streaming (multiple consumers, replay). The key decision: 'Does the caller need the response to continue?' If yes → sync. If no → async."

---

## ✅ Self-Test

- [ ] Can I explain sync vs async communication?
- [ ] Can I implement a REST client with timeout + error handling in Node.js?
- [ ] Can I explain when to use REST vs gRPC?
- [ ] Can I write a gRPC service definition (.proto)?
- [ ] Can I explain when to use RabbitMQ vs Kafka?
- [ ] Can I design the communication pattern for a given order flow?

---

*← [[04-Docker-Containerization]] | Next: [[06-API-Gateway-Pattern]] →*
