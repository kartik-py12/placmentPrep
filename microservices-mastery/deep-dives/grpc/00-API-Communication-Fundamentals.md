# 00 — API Communication Fundamentals

> **Pre-req:** Basic HTTP knowledge (GET/POST/status codes).  
> **Goal:** Understand REST deeply, learn HTTP/2, and see WHY gRPC exists.

---

## 1 — What is an API?

**API = Application Programming Interface** — a contract between two pieces of software.

```
┌──────────┐     Request      ┌──────────┐
│  Client   │ ──────────────→ │  Server   │
│ (Browser, │                  │ (Your     │
│  Mobile,  │ ←────────────── │  Backend) │
│  Service) │     Response     │           │
└──────────┘                  └──────────┘
```

In microservices, **every service talks to other services via APIs**. Choosing the right API style is critical.

---

## 2 — REST — The Standard

### 2.1 — What REST Actually Means

REST = **RE**presentational **S**tate **T**ransfer (Roy Fielding, 2000)

It's an **architectural style**, not a protocol. Key constraints:

| Constraint | Meaning |
|-----------|---------|
| **Client-Server** | Client and server are separate, evolve independently |
| **Stateless** | Each request contains ALL info needed (no server-side session) |
| **Cacheable** | Responses can be cached (via headers) |
| **Uniform Interface** | Resources identified by URLs, manipulated via representations |
| **Layered System** | Client doesn't know if talking to server or load balancer |

### 2.2 — REST in Practice

```
Resource: /api/users/42

GET    /api/users       → List all users
GET    /api/users/42    → Get specific user
POST   /api/users       → Create new user
PUT    /api/users/42    → Replace entire user
PATCH  /api/users/42    → Update partial fields
DELETE /api/users/42    → Delete user
```

### 2.3 — A Real Express REST API

```js
const express = require('express');
const app = express();
app.use(express.json());

const users = new Map();

// CREATE
app.post('/api/users', (req, res) => {
  const id = Date.now().toString();
  const user = { id, ...req.body };
  users.set(id, user);
  res.status(201).json(user);       // 201 Created
});

// READ
app.get('/api/users/:id', (req, res) => {
  const user = users.get(req.params.id);
  if (!user) return res.status(404).json({ error: 'Not found' });
  res.json(user);                    // 200 OK (default)
});

// UPDATE
app.put('/api/users/:id', (req, res) => {
  if (!users.has(req.params.id)) {
    return res.status(404).json({ error: 'Not found' });
  }
  const user = { id: req.params.id, ...req.body };
  users.set(req.params.id, user);
  res.json(user);                    // 200 OK
});

// DELETE
app.delete('/api/users/:id', (req, res) => {
  users.delete(req.params.id);
  res.status(204).end();             // 204 No Content
});

app.listen(3000);
```

### 2.4 — HTTP Status Codes You Must Know

| Range | Meaning | Common Codes |
|-------|---------|-------------|
| **2xx** | Success | 200 OK, 201 Created, 204 No Content |
| **3xx** | Redirect | 301 Moved, 304 Not Modified |
| **4xx** | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable, 429 Too Many |
| **5xx** | Server error | 500 Internal, 502 Bad Gateway, 503 Unavailable, 504 Timeout |

---

## 3 — JSON — The Default Data Format

### 3.1 — How JSON Looks on the Wire

```json
{
  "id": 42,
  "name": "Amit Kumar",
  "email": "amit@shopkart.com",
  "roles": ["admin", "seller"],
  "address": {
    "city": "Bangalore",
    "pin": "560001"
  }
}
```

### 3.2 — The Cost of JSON

```
JSON is TEXT-based:
"price": 999.99

Bytes on wire: 14 characters = 14 bytes (at minimum)
As binary (float64): 8 bytes
As protobuf varint: 2-4 bytes

For 1 million messages/second, this adds up FAST.
```

| Property | JSON | Binary (Protobuf) |
|----------|:---:|:---:|
| Human-readable | ✅ Yes | ❌ No |
| Self-describing | ✅ Field names included | ❌ Needs schema |
| Size | Large (text + keys) | Small (no field names) |
| Parse speed | Slow (string parsing) | Fast (direct memory read) |
| Browser support | ✅ Native | ❌ Needs library |
| Schema validation | ❌ Runtime only | ✅ Compile-time |

---

## 4 — HTTP/1.1 vs HTTP/2

This is THE key difference that makes gRPC possible.

### 4.1 — HTTP/1.1 (What REST typically uses)

```
Client                          Server
  │                               │
  │── GET /api/users ────────────→│
  │←──── 200 OK + JSON ──────────│  ← Must wait for response
  │                               │
  │── GET /api/orders ───────────→│  ← Can't send until above completes
  │←──── 200 OK + JSON ──────────│
  │                               │
  │── GET /api/products ─────────→│  ← Sequential! (Head-of-line blocking)
  │←──── 200 OK + JSON ──────────│
```

**Problems:**
- **Head-of-line blocking:** One slow response blocks everything
- **One request at a time** per connection (practically)
- **Headers repeated** with every request (cookies, auth, etc.)
- **Text-based protocol** — parsing overhead

### 4.2 — HTTP/2 (What gRPC uses)

```
Client                          Server
  │                               │
  │══ Stream 1: GET /users ══════→│
  │══ Stream 2: GET /orders ═════→│  ← All sent simultaneously!
  │══ Stream 3: GET /products ═══→│
  │                               │
  │←══ Stream 2: 200 + data ═════│  ← Responses arrive in ANY order
  │←══ Stream 1: 200 + data ═════│
  │←══ Stream 3: 200 + data ═════│
```

### 4.3 — HTTP/2 Key Features

| Feature | HTTP/1.1 | HTTP/2 |
|---------|:---:|:---:|
| **Multiplexing** | ❌ One request/response at a time | ✅ Multiple streams on one connection |
| **Header compression** | ❌ Full headers every time | ✅ HPACK compression (only send changes) |
| **Binary protocol** | ❌ Text-based | ✅ Binary framing |
| **Server push** | ❌ Client must request | ✅ Server can push data |
| **Stream priority** | ❌ None | ✅ Can prioritize streams |
| **Single connection** | Need 6+ connections | ✅ One connection handles everything |

### 4.4 — Binary Framing (What Makes HTTP/2 Fast)

```
HTTP/1.1 (text):
GET /api/users HTTP/1.1\r\n
Host: shopkart.com\r\n
Accept: application/json\r\n
Authorization: Bearer eyJ...\r\n
\r\n

HTTP/2 (binary frames):
┌──────────────────────────────────┐
│ Frame: HEADERS (Stream 1)        │
│ Length: 45 | Type: 0x1 | Flags  │
│ Compressed header block          │
└──────────────────────────────────┘
┌──────────────────────────────────┐
│ Frame: DATA (Stream 1)           │
│ Length: 128 | Type: 0x0 | Flags │
│ Binary payload                   │
└──────────────────────────────────┘
```

---

## 5 — API Styles Comparison

### 5.1 — The Big Four

```mermaid
graph LR
    A[API Styles] --> B[REST]
    A --> C[gRPC]
    A --> D[GraphQL]
    A --> E[WebSocket]
    
    B --- B1[Resource-based<br/>HTTP/1.1 or 2<br/>JSON]
    C --- C1[RPC-based<br/>HTTP/2 only<br/>Protobuf]
    D --- D1[Query-based<br/>HTTP/1.1 or 2<br/>JSON]
    E --- E1[Bidirectional<br/>TCP<br/>Any format]
```

### 5.2 — Detailed Comparison

| Feature | REST | gRPC | GraphQL | WebSocket |
|---------|------|------|---------|-----------|
| **Protocol** | HTTP/1.1+ | HTTP/2 | HTTP/1.1+ | TCP |
| **Data format** | JSON (text) | Protobuf (binary) | JSON (text) | Any |
| **Contract** | OpenAPI/Swagger | .proto files | Schema/SDL | None standard |
| **Browser support** | ✅ Native | ⚠️ grpc-web needed | ✅ Native | ✅ Native |
| **Streaming** | ❌ (SSE partial) | ✅ Bi-directional | ❌ (Subscriptions) | ✅ Bi-directional |
| **Code generation** | Optional | ✅ Built-in | Optional | None |
| **Performance** | Good | Excellent | Good | Excellent |
| **Learning curve** | Low | Medium | Medium | Low |

### 5.3 — When to Use What

<table>
<tr><td style="background:#22c55e20; padding:12px;">
<strong>✅ REST</strong><br/>
• Public APIs (everyone knows REST)<br/>
• CRUD operations on resources<br/>
• Browser-facing APIs<br/>
• When human-readability matters
</td></tr>
<tr><td style="background:#3b82f620; padding:12px;">
<strong>✅ gRPC</strong><br/>
• Service-to-service communication (internal)<br/>
• High-performance / low-latency required<br/>
• Streaming data (live feeds, real-time)<br/>
• Polyglot systems (auto-generated clients)<br/>
• <strong>This is what ShopKart services use internally</strong>
</td></tr>
<tr><td style="background:#8b5cf620; padding:12px;">
<strong>✅ GraphQL</strong><br/>
• Mobile apps (minimize data transfer)<br/>
• Complex related data (avoid N+1 REST calls)<br/>
• Frontend-driven development<br/>
• When clients need flexible queries
</td></tr>
<tr><td style="background:#f59e0b30; padding:12px;">
<strong>✅ WebSocket</strong><br/>
• Real-time features (chat, notifications, gaming)<br/>
• Live dashboards / stock tickers<br/>
• When server needs to push data continuously
</td></tr>
</table>

---

## 6 — Why REST Isn't Enough for Microservices

### 6.1 — The ShopKart Problem

```
User places order → Order Service needs to:
  1. Check inventory     → Inventory Service
  2. Process payment     → Payment Service  
  3. Reserve shipping    → Shipping Service
  4. Send confirmation   → Notification Service

With REST:
  4 sequential HTTP calls × ~50ms each = 200ms minimum
  Each call sends full JSON + full HTTP headers
  No streaming — must poll for status updates
  No type safety — runtime errors when API changes

With gRPC:
  4 parallel calls over multiplexed connections = ~60ms
  Binary protobuf = 10x smaller payloads
  Bi-directional streaming for real-time updates
  Compile-time type checking — errors caught before deployment
```

### 6.2 — REST Limitations Summary

| Problem | Impact | gRPC Solution |
|---------|--------|--------------|
| **Text-based JSON** | Large payloads, slow parsing | Binary Protobuf |
| **HTTP/1.1 default** | Head-of-line blocking | HTTP/2 multiplexing |
| **No contract enforcement** | Runtime API mismatches | .proto schema = contract |
| **No code generation** | Manual client SDK creation | Auto-generated stubs |
| **Request-response only** | Can't stream data | 4 streaming modes |
| **No built-in deadlines** | Requests hang forever | Cancel propagation |

---

## 7 — Serialization Deep Dive

### 7.1 — What is Serialization?

```
JavaScript Object (in memory)
     { name: "Amit", age: 25, role: "SDE" }
              │
              ▼ serialize
     Bytes on the wire (network)
              │
              ▼ deserialize
JavaScript Object (at receiving service)
     { name: "Amit", age: 25, role: "SDE" }
```

### 7.2 — JSON vs Protobuf — Real Size Comparison

**Same data, different formats:**

```
JSON (78 bytes):
{"userId":42,"name":"Amit Kumar","email":"amit@shop.com","isActive":true}

Protobuf (29 bytes):
08 2A 12 0A 41 6D 69 74 20 4B 75 6D 61 72 1A 0E
61 6D 69 74 40 73 68 6F 70 2E 63 6F 6D 20 01
```

| Metric | JSON | Protobuf | Improvement |
|--------|:---:|:---:|:---:|
| Size | 78 bytes | 29 bytes | **2.7x smaller** |
| Serialize time | ~400ns | ~80ns | **5x faster** |
| Deserialize time | ~500ns | ~100ns | **5x faster** |

> [!info] At Scale
> ShopKart at 100K requests/sec: JSON = 7.8 MB/s vs Protobuf = 2.9 MB/s.  
> Over a month, that's **13 TB saved** in network transfer.

---

## 8 — Interview Quick-Fire

<table><tr><td style="background:#f59e0b30; padding:12px;">

**Q: What's the difference between REST and RPC?**  
REST = resource-oriented (nouns: `/users/42`), RPC = action-oriented (verbs: `GetUser(42)`). REST is about the data/resource, RPC is about calling functions.

**Q: Why is HTTP/2 better than HTTP/1.1?**  
Multiplexing (multiple streams on one connection), binary framing (faster parsing), header compression (HPACK), server push. Eliminates head-of-line blocking.

**Q: When would you NOT use gRPC?**  
Public-facing APIs (browser support limited), when human-readability matters (debugging), when team is small and REST is simpler, when you need caching (REST + CDN is easier).

**Q: What is serialization?**  
Converting in-memory objects to bytes for storage/transmission, and back. JSON (text, human-readable, slow) vs Protobuf (binary, compact, fast).

**Q: REST vs GraphQL?**  
REST = fixed endpoints, may over/under-fetch. GraphQL = single endpoint, client specifies exact data needed. REST is simpler, GraphQL is more flexible for complex UIs.

</td></tr></table>

---

## Self-Check

- [ ] I can explain all 5 REST constraints
- [ ] I know the common HTTP status codes and when to use each
- [ ] I understand HTTP/1.1 vs HTTP/2 differences
- [ ] I can explain multiplexing and why it matters
- [ ] I know why JSON is slower/larger than binary formats
- [ ] I can compare REST, gRPC, GraphQL, and WebSocket
- [ ] I know when to use each API style
- [ ] I can explain why gRPC is preferred for service-to-service

---

**Next →** [01-Protocol-Buffers.md](./01-Protocol-Buffers.md) — The schema language that makes gRPC fast and type-safe
