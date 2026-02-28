# 02 — gRPC Core Concepts

> **Pre-req:** [01-Protocol-Buffers.md](./01-Protocol-Buffers.md) — .proto syntax and service definitions.  
> **Goal:** Master the 4 RPC types, channels, metadata, deadlines, error handling, and interceptors.

---

## 1 — gRPC Architecture Overview

```
┌────────────────────────────────────────────────────┐
│                    gRPC Stack                       │
│                                                     │
│  ┌──────────┐    HTTP/2     ┌──────────────┐       │
│  │  Client   │◄────────────►│  Server       │       │
│  │  Stub     │  (binary)    │  Service Impl │       │
│  │  (auto    │              │               │       │
│  │  generated│              │               │       │
│  └─────┬────┘              └──────┬────────┘       │
│        │                          │                 │
│  ┌─────▼────┐              ┌─────▼────────┐       │
│  │ Protobuf  │              │ Protobuf      │       │
│  │ Serialize │              │ Deserialize   │       │
│  └──────────┘              └──────────────┘       │
└────────────────────────────────────────────────────┘
```

**Key components:**
- **Server** — implements the service methods defined in .proto
- **Client Stub** — auto-generated proxy that looks like a local function call
- **Channel** — HTTP/2 connection between client and server
- **Protobuf** — serializes/deserializes messages on both sides

---

## 2 — The 4 RPC Types

This is THE core concept of gRPC. Every interview asks this.

### 2.1 — Visual Overview

```mermaid
graph LR
    subgraph "Unary"
        A1[Client] -->|1 Request| B1[Server]
        B1 -->|1 Response| A1
    end
    
    subgraph "Server Streaming"
        A2[Client] -->|1 Request| B2[Server]
        B2 -->|Stream of Responses| A2
    end
    
    subgraph "Client Streaming"
        A3[Client] -->|Stream of Requests| B3[Server]
        B3 -->|1 Response| A3
    end
    
    subgraph "Bi-directional"
        A4[Client] <-->|Stream Both Ways| B4[Server]
    end
```

### 2.2 — Type 1: Unary RPC (Most Common)

**One request → One response** (like REST)

```protobuf
// Proto definition
service OrderService {
  rpc GetOrder (GetOrderRequest) returns (GetOrderResponse);
}
```

**Server:**
```js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

// Load proto
const packageDef = protoLoader.loadSync('./order.proto');
const proto = grpc.loadPackageDefinition(packageDef);

// Implement the service
const server = new grpc.Server();

server.addService(proto.shopkart.OrderService.service, {
  // Unary handler
  getOrder: (call, callback) => {
    const orderId = call.request.id;
    
    // Simulate DB lookup
    const order = { id: orderId, status: 'SHIPPED', total: 1999 };
    
    // callback(error, response)
    callback(null, order);
  }
});

server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), () => {
  console.log('gRPC server running on port 50051');
});
```

**Client:**
```js
const client = new proto.shopkart.OrderService(
  'localhost:50051',
  grpc.credentials.createInsecure()
);

// Feels like a local function call!
client.getOrder({ id: 42 }, (err, response) => {
  if (err) {
    console.error('Error:', err.message);
    return;
  }
  console.log('Order:', response);
  // { id: 42, status: 'SHIPPED', total: 1999 }
});
```

### 2.3 — Type 2: Server Streaming RPC

**One request → Stream of responses**

Use case: Live order tracking, stock price feed, log streaming.

```protobuf
service OrderService {
  rpc TrackOrder (TrackOrderRequest) returns (stream OrderUpdate);
}
```

**Server:**
```js
server.addService(proto.shopkart.OrderService.service, {
  trackOrder: (call) => {
    const orderId = call.request.id;
    
    // Send multiple updates over time
    const updates = [
      { status: 'CONFIRMED', message: 'Order confirmed', timestamp: Date.now() },
      { status: 'PACKED', message: 'Items packed', timestamp: Date.now() + 1000 },
      { status: 'SHIPPED', message: 'Out for delivery', timestamp: Date.now() + 2000 },
      { status: 'DELIVERED', message: 'Delivered!', timestamp: Date.now() + 3000 },
    ];

    let i = 0;
    const interval = setInterval(() => {
      if (i < updates.length) {
        call.write(updates[i]);  // Send one update
        i++;
      } else {
        clearInterval(interval);
        call.end();              // Close the stream
      }
    }, 1000);
  }
});
```

**Client:**
```js
const stream = client.trackOrder({ id: 42 });

stream.on('data', (update) => {
  console.log('Update:', update.status, '-', update.message);
});

stream.on('end', () => {
  console.log('Tracking complete');
});

stream.on('error', (err) => {
  console.error('Stream error:', err.message);
});
```

### 2.4 — Type 3: Client Streaming RPC

**Stream of requests → One response**

Use case: File upload, batch data ingestion, sensor data.

```protobuf
service UploadService {
  rpc UploadFile (stream FileChunk) returns (UploadResult);
}
```

**Server:**
```js
server.addService(proto.shopkart.UploadService.service, {
  uploadFile: (call, callback) => {
    const chunks = [];
    let totalSize = 0;

    call.on('data', (chunk) => {
      chunks.push(chunk.data);
      totalSize += chunk.data.length;
      console.log(`Received chunk: ${chunk.data.length} bytes`);
    });

    call.on('end', () => {
      // All chunks received — process the file
      const fullFile = Buffer.concat(chunks);
      console.log(`Upload complete: ${totalSize} bytes`);
      
      callback(null, {
        success: true,
        message: `Received ${totalSize} bytes`,
        file_id: 'file_' + Date.now()
      });
    });

    call.on('error', (err) => {
      console.error('Upload error:', err.message);
    });
  }
});
```

**Client:**
```js
const call = client.uploadFile((err, response) => {
  if (err) {
    console.error('Upload failed:', err.message);
    return;
  }
  console.log('Upload result:', response);
});

// Send file in chunks
const fs = require('fs');
const readStream = fs.createReadStream('./large-file.zip', { highWaterMark: 64 * 1024 });

readStream.on('data', (chunk) => {
  call.write({ data: chunk, filename: 'large-file.zip' });
});

readStream.on('end', () => {
  call.end();  // Signal we're done sending
});
```

### 2.5 — Type 4: Bi-directional Streaming RPC

**Stream of requests ↔ Stream of responses (simultaneously)**

Use case: Chat, real-time collaboration, gaming.

```protobuf
service ChatService {
  rpc Chat (stream ChatMessage) returns (stream ChatMessage);
}
```

**Server:**
```js
server.addService(proto.shopkart.ChatService.service, {
  chat: (call) => {
    call.on('data', (message) => {
      console.log(`${message.user}: ${message.text}`);
      
      // Echo back or broadcast to others
      call.write({
        user: 'ShopKart Bot',
        text: `Got your message: "${message.text}"`,
        timestamp: Date.now()
      });
    });

    call.on('end', () => {
      call.end();
    });

    call.on('error', (err) => {
      console.error('Chat error:', err.message);
    });
  }
});
```

**Client:**
```js
const call = client.chat();

call.on('data', (message) => {
  console.log(`${message.user}: ${message.text}`);
});

call.on('end', () => {
  console.log('Chat ended');
});

// Send messages
call.write({ user: 'Amit', text: 'Hello!', timestamp: Date.now() });
call.write({ user: 'Amit', text: 'How are you?', timestamp: Date.now() });

// End when done
setTimeout(() => call.end(), 5000);
```

### 2.6 — When to Use Each Type

| Type | Pattern | ShopKart Example |
|------|---------|-----------------|
| **Unary** | Single request/response | Get order details, create user, process payment |
| **Server Streaming** | Subscribe to updates | Track order delivery, live inventory count |
| **Client Streaming** | Upload/batch data | Upload product images, bulk order import |
| **Bi-directional** | Real-time two-way | Customer support chat, live auction bidding |

---

## 3 — Channels

A **channel** represents a connection to a gRPC server. Think of it as a persistent HTTP/2 connection.

### 3.1 — Channel States

```mermaid
graph LR
    IDLE -->|connect| CONNECTING
    CONNECTING -->|success| READY
    CONNECTING -->|fail| TRANSIENT_FAILURE
    TRANSIENT_FAILURE -->|retry| CONNECTING
    READY -->|disconnect| IDLE
    READY -->|error| TRANSIENT_FAILURE
    TRANSIENT_FAILURE -->|give up| SHUTDOWN
```

| State | Meaning |
|-------|---------|
| **IDLE** | No active connection, will connect on demand |
| **CONNECTING** | Establishing connection |
| **READY** | Connected and healthy |
| **TRANSIENT_FAILURE** | Connection lost, retrying with backoff |
| **SHUTDOWN** | Channel closed permanently |

### 3.2 — Channel Configuration

```js
const client = new proto.shopkart.OrderService(
  'localhost:50051',
  grpc.credentials.createInsecure(),
  {
    // Connection keepalive
    'grpc.keepalive_time_ms': 10000,          // Ping every 10s
    'grpc.keepalive_timeout_ms': 5000,        // 5s to respond
    'grpc.keepalive_permit_without_calls': 1, // Ping even when idle
    
    // Message size limits
    'grpc.max_send_message_length': 50 * 1024 * 1024,    // 50MB
    'grpc.max_receive_message_length': 50 * 1024 * 1024,  // 50MB
    
    // Connection pool
    'grpc.dns_min_time_between_resolutions_ms': 10000,
  }
);
```

> [!tip] Best Practice
> Create **one channel per target service** and reuse it. Channels handle multiplexing — you don't need connection pools like with REST.

---

## 4 — Metadata (Like HTTP Headers)

Metadata = key-value pairs sent alongside requests/responses. Used for auth, tracing, routing.

### 4.1 — Sending Metadata (Client)

```js
const metadata = new grpc.Metadata();
metadata.add('authorization', 'Bearer eyJhbGciOiJIUz...');
metadata.add('x-request-id', 'req-12345');
metadata.add('x-client-version', '2.1.0');

// Pass metadata with the call
client.getOrder({ id: 42 }, metadata, (err, response) => {
  console.log('Response:', response);
});
```

### 4.2 — Reading Metadata (Server)

```js
getOrder: (call, callback) => {
  // Access client metadata
  const authToken = call.metadata.get('authorization')[0];
  const requestId = call.metadata.get('x-request-id')[0];
  
  console.log('Auth:', authToken);
  console.log('Request ID:', requestId);

  // Send response metadata back
  const responseMetadata = new grpc.Metadata();
  responseMetadata.add('x-response-time', '45ms');
  call.sendMetadata(responseMetadata);

  callback(null, { id: 42, status: 'SHIPPED' });
}
```

### 4.3 — Trailing Metadata

```js
// Server can send metadata at the END of a response (trailing)
getOrder: (call, callback) => {
  const trailer = new grpc.Metadata();
  trailer.add('x-total-records', '1');
  trailer.add('x-cache-hit', 'true');
  
  // Third argument to callback = trailing metadata
  callback(null, { id: 42, status: 'SHIPPED' }, trailer);
}
```

---

## 5 — Deadlines & Timeouts

> [!danger] Without deadlines, failed requests can hang FOREVER. Always set deadlines!

### 5.1 — Setting a Deadline (Client)

```js
// Option 1: Deadline (absolute time)
const deadline = new Date();
deadline.setSeconds(deadline.getSeconds() + 5);  // 5 seconds from now

client.getOrder({ id: 42 }, { deadline }, (err, response) => {
  if (err && err.code === grpc.status.DEADLINE_EXCEEDED) {
    console.error('Request timed out!');
  }
});

// Option 2: Timeout (relative)
// Using grpc.Metadata with deadline
const metadata = new grpc.Metadata();
client.getOrder({ id: 42 }, metadata, { deadline }, (err, response) => {
  // ...
});
```

### 5.2 — Checking Deadline on Server

```js
getOrder: (call, callback) => {
  // Check if client's deadline has already passed
  const deadline = call.getDeadline();
  
  if (deadline && deadline < new Date()) {
    callback({
      code: grpc.status.DEADLINE_EXCEEDED,
      message: 'Deadline already exceeded'
    });
    return;
  }

  // Do work...
  callback(null, { id: 42, status: 'SHIPPED' });
}
```

### 5.3 — Deadline Propagation in Microservices

```
Client (5s deadline)
  → Order Service (deadline: 5s remaining)
    → Inventory Service (deadline: 3s remaining — time passed)
      → DB query (deadline: 1s remaining)
        → DEADLINE_EXCEEDED if too slow
```

> gRPC automatically propagates deadlines through the call chain. If the client gives 5 seconds, and Order Service takes 2s before calling Inventory, Inventory only has 3s left.

---

## 6 — Error Handling

### 6.1 — gRPC Status Codes

| Code | Name | When to Use |
|:---:|------|------------|
| 0 | `OK` | Success |
| 1 | `CANCELLED` | Client cancelled the request |
| 2 | `UNKNOWN` | Unknown error |
| 3 | `INVALID_ARGUMENT` | Bad input (like HTTP 400) |
| 4 | `DEADLINE_EXCEEDED` | Timeout |
| 5 | `NOT_FOUND` | Resource doesn't exist (like HTTP 404) |
| 6 | `ALREADY_EXISTS` | Duplicate (like HTTP 409) |
| 7 | `PERMISSION_DENIED` | Not allowed (like HTTP 403) |
| 8 | `RESOURCE_EXHAUSTED` | Rate limit / quota (like HTTP 429) |
| 9 | `FAILED_PRECONDITION` | State doesn't allow operation |
| 10 | `ABORTED` | Concurrency conflict |
| 11 | `OUT_OF_RANGE` | Beyond valid range |
| 12 | `UNIMPLEMENTED` | Method not implemented (like HTTP 501) |
| 13 | `INTERNAL` | Server bug (like HTTP 500) |
| 14 | `UNAVAILABLE` | Service temporarily down (like HTTP 503) — RETRY |
| 16 | `UNAUTHENTICATED` | No/invalid auth (like HTTP 401) |

### 6.2 — Returning Errors (Server)

```js
getOrder: (call, callback) => {
  const orderId = call.request.id;

  // Validation error
  if (!orderId || orderId <= 0) {
    callback({
      code: grpc.status.INVALID_ARGUMENT,
      message: 'Order ID must be a positive integer'
    });
    return;
  }

  // Not found
  const order = db.findOrder(orderId);
  if (!order) {
    callback({
      code: grpc.status.NOT_FOUND,
      message: `Order ${orderId} not found`
    });
    return;
  }

  // Permission check
  if (order.userId !== call.metadata.get('x-user-id')[0]) {
    callback({
      code: grpc.status.PERMISSION_DENIED,
      message: 'You can only view your own orders'
    });
    return;
  }

  callback(null, order);
}
```

### 6.3 — Handling Errors (Client)

```js
client.getOrder({ id: -1 }, (err, response) => {
  if (err) {
    switch (err.code) {
      case grpc.status.NOT_FOUND:
        console.log('Order not found — show 404 page');
        break;
      case grpc.status.DEADLINE_EXCEEDED:
        console.log('Timeout — retry or show error');
        break;
      case grpc.status.UNAVAILABLE:
        console.log('Service down — retry with backoff');
        break;
      case grpc.status.UNAUTHENTICATED:
        console.log('Token expired — refresh and retry');
        break;
      default:
        console.error('Unexpected error:', err.code, err.message);
    }
    return;
  }
  console.log('Order:', response);
});
```

---

## 7 — Interceptors (Middleware for gRPC)

Like Express middleware but for gRPC calls.

### 7.1 — Client Interceptor (Logging + Auth)

```js
function loggingInterceptor(options, nextCall) {
  return new grpc.InterceptingCall(nextCall(options), {
    start: (metadata, listener, next) => {
      console.log(`→ Calling ${options.method_definition.path}`);
      const startTime = Date.now();

      // Add auth token to every request
      metadata.add('authorization', `Bearer ${getToken()}`);

      next(metadata, {
        onReceiveMessage: (message, next) => {
          next(message);
        },
        onReceiveStatus: (status, next) => {
          const duration = Date.now() - startTime;
          console.log(`← ${options.method_definition.path} [${status.code}] ${duration}ms`);
          next(status);
        }
      });
    }
  });
}

// Use interceptor
const client = new proto.shopkart.OrderService(
  'localhost:50051',
  grpc.credentials.createInsecure(),
  { interceptors: [loggingInterceptor] }
);
```

### 7.2 — Server Interceptor (Auth Check)

```js
// Server-side: check auth before every handler
function authInterceptor(methodDescriptor, call) {
  const token = call.metadata.get('authorization')[0];

  if (!token) {
    const error = {
      code: grpc.status.UNAUTHENTICATED,
      message: 'Missing authorization token'
    };
    
    // For unary calls
    if (call.handler.type === 'unary') {
      call.sendMetadata(new grpc.Metadata());
      call.emit('error', error);
      return null;
    }
  }

  // Verify token
  try {
    const user = verifyJWT(token.replace('Bearer ', ''));
    call.metadata.add('x-user-id', user.id.toString());
  } catch (err) {
    // Invalid token
  }
}
```

---

## 8 — Health Checking

Standard pattern for service discovery and load balancers.

```js
const grpcHealth = require('grpc-health-check');

// Health check implementation
const healthCheckStatusMap = {
  'shopkart.OrderService': grpcHealth.servingStatus.SERVING,
  '': grpcHealth.servingStatus.SERVING  // Overall server status
};

const healthImpl = new grpcHealth.Implementation(healthCheckStatusMap);

// Add to server
server.addService(grpcHealth.service, healthImpl);

// Update status dynamically
healthImpl.setStatus('shopkart.OrderService', grpcHealth.servingStatus.NOT_SERVING);
```

---

## 9 — Putting It All Together — Complete ShopKart Example

### 9.1 — Proto File

```protobuf
// order_service.proto
syntax = "proto3";
package shopkart;

import "google/protobuf/timestamp.proto";

service OrderService {
  rpc CreateOrder (CreateOrderRequest) returns (CreateOrderResponse);
  rpc GetOrder (GetOrderRequest) returns (Order);
  rpc TrackOrder (TrackOrderRequest) returns (stream OrderUpdate);
}

message CreateOrderRequest {
  int64 user_id = 1;
  repeated OrderItem items = 2;
  string shipping_address = 3;
}

message OrderItem {
  int64 product_id = 1;
  int32 quantity = 2;
}

message CreateOrderResponse {
  Order order = 1;
}

message GetOrderRequest {
  int64 id = 1;
}

message TrackOrderRequest {
  int64 order_id = 1;
}

message Order {
  int64 id = 1;
  int64 user_id = 2;
  string status = 3;
  int64 total_cents = 4;
  repeated OrderItem items = 5;
  google.protobuf.Timestamp created_at = 6;
}

message OrderUpdate {
  string status = 1;
  string message = 2;
  google.protobuf.Timestamp timestamp = 3;
}
```

### 9.2 — Server (Complete)

```js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const packageDef = protoLoader.loadSync('./order_service.proto', {
  keepCase: true, longs: String, enums: String, defaults: true, oneofs: true
});
const proto = grpc.loadPackageDefinition(packageDef).shopkart;

// In-memory store (use DB in real app)
const orders = new Map();
let nextId = 1;

const server = new grpc.Server();

server.addService(proto.OrderService.service, {
  
  // Unary: Create order
  createOrder: (call, callback) => {
    const req = call.request;
    
    if (!req.items || req.items.length === 0) {
      return callback({
        code: grpc.status.INVALID_ARGUMENT,
        message: 'Order must have at least one item'
      });
    }

    const order = {
      id: nextId++,
      user_id: req.user_id,
      status: 'PENDING',
      total_cents: req.items.reduce((sum, item) => sum + item.quantity * 999, 0),
      items: req.items,
      created_at: { seconds: Math.floor(Date.now() / 1000) }
    };

    orders.set(order.id, order);
    console.log(`Order ${order.id} created`);
    callback(null, { order });
  },

  // Unary: Get order
  getOrder: (call, callback) => {
    const order = orders.get(call.request.id);
    if (!order) {
      return callback({ code: grpc.status.NOT_FOUND, message: 'Order not found' });
    }
    callback(null, order);
  },

  // Server streaming: Track order
  trackOrder: (call) => {
    const order = orders.get(call.request.order_id);
    if (!order) {
      call.emit('error', { code: grpc.status.NOT_FOUND, message: 'Order not found' });
      return;
    }

    const updates = [
      { status: 'CONFIRMED', message: 'Payment verified' },
      { status: 'PACKED', message: 'Items packed at warehouse' },
      { status: 'SHIPPED', message: 'Handed to delivery partner' },
      { status: 'OUT_FOR_DELIVERY', message: 'Near your location' },
      { status: 'DELIVERED', message: 'Delivered successfully!' },
    ];

    let i = 0;
    const interval = setInterval(() => {
      if (i < updates.length) {
        call.write({
          ...updates[i],
          timestamp: { seconds: Math.floor(Date.now() / 1000) }
        });
        i++;
      } else {
        clearInterval(interval);
        call.end();
      }
    }, 2000);

    // Handle client cancellation
    call.on('cancelled', () => {
      clearInterval(interval);
      console.log('Client cancelled tracking');
    });
  }
});

server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), (err) => {
  if (err) { console.error(err); return; }
  console.log('ShopKart Order Service running on :50051');
});
```

### 9.3 — Client (Complete)

```js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const packageDef = protoLoader.loadSync('./order_service.proto', {
  keepCase: true, longs: String, enums: String, defaults: true, oneofs: true
});
const proto = grpc.loadPackageDefinition(packageDef).shopkart;

const client = new proto.OrderService(
  'localhost:50051',
  grpc.credentials.createInsecure()
);

async function demo() {
  // 1. Create an order
  const createResponse = await new Promise((resolve, reject) => {
    client.createOrder({
      user_id: 1,
      items: [
        { product_id: 101, quantity: 2 },
        { product_id: 205, quantity: 1 }
      ],
      shipping_address: 'Bangalore, India'
    }, (err, res) => err ? reject(err) : resolve(res));
  });

  console.log('Created:', createResponse.order);
  const orderId = createResponse.order.id;

  // 2. Get the order
  const order = await new Promise((resolve, reject) => {
    client.getOrder({ id: orderId }, (err, res) => err ? reject(err) : resolve(res));
  });
  console.log('Fetched:', order);

  // 3. Track the order (streaming)
  console.log('\nTracking order...');
  const trackStream = client.trackOrder({ order_id: orderId });

  trackStream.on('data', (update) => {
    console.log(`  📦 ${update.status}: ${update.message}`);
  });

  trackStream.on('end', () => {
    console.log('Tracking complete!');
  });
}

demo().catch(console.error);
```

---

## 10 — gRPC vs REST — Final Decision Guide

<table>
<tr><td style="background:#22c55e20; padding:12px;">
<strong>✅ Choose gRPC when:</strong><br/>
• Internal service-to-service communication<br/>
• Low latency / high throughput required<br/>
• Need streaming (real-time data)<br/>
• Polyglot services (auto-generated clients)<br/>
• Strong typing / schema enforcement needed
</td></tr>
<tr><td style="background:#3b82f620; padding:12px;">
<strong>✅ Choose REST when:</strong><br/>
• Public-facing API (browser/mobile clients)<br/>
• Simple CRUD operations<br/>
• Team is more familiar with REST<br/>
• Need easy debugging (curl, Postman)<br/>
• CDN caching is important
</td></tr>
<tr><td style="background:#8b5cf620; padding:12px;">
<strong>✅ Common Pattern (Best of Both):</strong><br/>
• REST API Gateway → external clients<br/>
• gRPC → internal service mesh<br/>
• Gateway translates REST ↔ gRPC<br/>
• <strong>ShopKart uses this pattern!</strong>
</td></tr>
</table>

---

## Self-Check

- [ ] I can explain all 4 RPC types with use cases
- [ ] I can write a unary gRPC server and client in Node.js
- [ ] I can implement server streaming for real-time updates
- [ ] I understand channels and their state machine
- [ ] I know how to send/receive metadata (like auth headers)
- [ ] I can set deadlines and handle timeout errors
- [ ] I know all important gRPC status codes
- [ ] I understand interceptors as gRPC middleware
- [ ] I can articulate when to use gRPC vs REST

---

**Next →** [03-Building-gRPC-Services.md](./03-Building-gRPC-Services.md) — Full ShopKart gRPC services with load balancing, TLS, and production patterns
