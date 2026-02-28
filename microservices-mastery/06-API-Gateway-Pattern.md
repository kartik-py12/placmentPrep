# 🚪 Chapter 6: API Gateway — The Single Front Door

> *"Your frontend is calling 6 different URLs on 6 different ports. The mobile app has hardcoded 6 service addresses. One service changes its port and the app breaks."* Enter the API Gateway.

---

## 📖 The Scene

Without an API Gateway, your React frontend does this:

```javascript
// frontend/src/api.js — THE NIGHTMARE
const API = {
  users: 'http://localhost:3001',      // What if we move to port 4001?
  products: 'http://localhost:3002',   // What if we split into 2 services?
  orders: 'http://localhost:3003',
  payments: 'http://localhost:3004',
  notifications: 'http://localhost:3005',
};

// Every page makes calls to different services
async function getOrderPage(orderId) {
  const order = await fetch(`${API.orders}/api/orders/${orderId}`);
  const user = await fetch(`${API.users}/api/users/${order.userId}`);
  const products = await Promise.all(
    order.items.map(i => fetch(`${API.products}/api/products/${i.productId}`))
  );
  // 5+ HTTP calls from the browser. CORS headaches. Auth on each service.
}
```

> [!danger] Problems
> 1. **Client knows about every service** — one service changes port → client breaks
> 2. **CORS hell** — each service needs to allow the frontend origin
> 3. **Auth repeated** — every service verifies JWT independently
> 4. **No rate limiting** — each service has to implement its own
> 5. **N+1 calls** — one page needs data from 4 services = 4 HTTP calls from browser

---

## 🏗️ API Gateway — The Solution

```mermaid
flowchart TD
    C[Client / Browser<br/>Only knows: api.shopkart.com] --> GW[API Gateway<br/>Port 8080]
    
    GW -->|/api/users/*| US[User Service :3001]
    GW -->|/api/products/*| PS[Product Service :3002]
    GW -->|/api/orders/*| OS[Order Service :3003]
    GW -->|/api/payments/*| PAY[Payment Service :3004]
    
    subgraph GW_Inner["Gateway Responsibilities"]
        R[Routing]
        A[Authentication]
        RL[Rate Limiting]
        LG[Logging]
        CO[CORS]
    end
    
    style GW fill:#f59e0b30,stroke:#f59e0b
```

### What the Gateway Does

<table>
<tr><th>Responsibility</th><th>What It Means</th></tr>
<tr style="background:#22c55e20"><td><strong>Routing</strong></td><td>/api/users/* → User Service, /api/orders/* → Order Service</td></tr>
<tr style="background:#3b82f620"><td><strong>Authentication</strong></td><td>Verify JWT ONCE at the gateway. Pass user info to services in headers.</td></tr>
<tr style="background:#f59e0b30"><td><strong>Rate Limiting</strong></td><td>100 requests/min per user. Protect all services centrally.</td></tr>
<tr style="background:#8b5cf620"><td><strong>Load Balancing</strong></td><td>Round-robin across 3 instances of Product Service.</td></tr>
<tr style="background:#ef444430"><td><strong>CORS</strong></td><td>Handle CORS once at gateway, not in every service.</td></tr>
<tr style="background:#22c55e20"><td><strong>Request Aggregation</strong></td><td>One gateway endpoint calls 3 services, combines results for client.</td></tr>
<tr style="background:#3b82f620"><td><strong>Logging / Tracing</strong></td><td>Log every request centrally. Add trace IDs.</td></tr>
</table>

---

## 🔧 Build It: Express API Gateway

```javascript
// api-gateway/src/index.js
const express = require('express');
const { createProxyMiddleware } = require('http-proxy-middleware');
const rateLimit = require('express-rate-limit');
const cors = require('cors');
const { verifyToken } = require('./middleware/auth');
const { addTraceId } = require('./middleware/tracing');

const app = express();

// ===================================
// GLOBAL MIDDLEWARE
// ===================================

// CORS — handle it ONCE here
app.use(cors({
  origin: ['http://localhost:3000', 'https://shopkart.com'],
  credentials: true
}));

// Rate limiting — protect ALL services
const limiter = rateLimit({
  windowMs: 1 * 60 * 1000,   // 1 minute
  max: 100,                    // 100 requests per minute
  standardHeaders: true,
  message: { error: 'Too many requests, slow down!' }
});
app.use(limiter);

// Add trace ID to every request
app.use(addTraceId);

// Request logging
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    console.log(`[${req.traceId}] ${req.method} ${req.path} → ${res.statusCode} (${Date.now() - start}ms)`);
  });
  next();
});

// Health check (not authenticated)
app.get('/health', (req, res) => {
  res.json({ status: 'ok', service: 'api-gateway' });
});

// ===================================
// PUBLIC ROUTES (no auth needed)
// ===================================

app.use('/api/auth', createProxyMiddleware({
  target: 'http://user-service:3001',
  changeOrigin: true,
  pathRewrite: { '^/api/auth': '/api/auth' },
}));

app.use('/api/products', createProxyMiddleware({
  target: 'http://product-service:3002',
  changeOrigin: true,
}));

// ===================================
// PROTECTED ROUTES (auth required)
// ===================================

// Everything below this line requires a valid JWT
app.use(verifyToken);

app.use('/api/users', createProxyMiddleware({
  target: 'http://user-service:3001',
  changeOrigin: true,
  onProxyReq: (proxyReq, req) => {
    // Pass authenticated user info to downstream service
    proxyReq.setHeader('X-User-Id', req.user.id);
    proxyReq.setHeader('X-User-Email', req.user.email);
    proxyReq.setHeader('X-User-Role', req.user.role);
    proxyReq.setHeader('X-Trace-Id', req.traceId);
  },
}));

app.use('/api/orders', createProxyMiddleware({
  target: 'http://order-service:3003',
  changeOrigin: true,
  onProxyReq: (proxyReq, req) => {
    proxyReq.setHeader('X-User-Id', req.user.id);
    proxyReq.setHeader('X-Trace-Id', req.traceId);
  },
}));

app.use('/api/payments', createProxyMiddleware({
  target: 'http://payment-service:3004',
  changeOrigin: true,
  onProxyReq: (proxyReq, req) => {
    proxyReq.setHeader('X-User-Id', req.user.id);
    proxyReq.setHeader('X-Trace-Id', req.traceId);
  },
}));

// ===================================
// AGGREGATION ENDPOINTS
// ===================================

// Instead of client making 3 calls, gateway does it
app.get('/api/order-details/:orderId', async (req, res) => {
  try {
    const axios = require('axios');
    const orderId = req.params.orderId;
    
    // Parallel calls to multiple services
    const [orderRes, userRes] = await Promise.all([
      axios.get(`http://order-service:3003/api/orders/${orderId}`,
        { headers: { 'X-User-Id': req.user.id } }),
      axios.get(`http://user-service:3001/api/users/${req.user.id}`)
    ]);
    
    const order = orderRes.data;
    const user = userRes.data;
    
    // Combine and return
    res.json({
      order,
      user: { name: user.name, email: user.email },
      items: order.items
    });
  } catch (err) {
    res.status(500).json({ error: 'Failed to fetch order details' });
  }
});

app.listen(8080, () => {
  console.log('🚪 API Gateway running on port 8080');
});
```

### Auth Middleware

```javascript
// api-gateway/src/middleware/auth.js
const jwt = require('jsonwebtoken');

function verifyToken(req, res, next) {
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  const token = authHeader.split(' ')[1];
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded; // { id, email, role }
    next();
  } catch (err) {
    return res.status(401).json({ error: 'Invalid or expired token' });
  }
}

module.exports = { verifyToken };
```

### Tracing Middleware

```javascript
// api-gateway/src/middleware/tracing.js
const { v4: uuidv4 } = require('uuid');

function addTraceId(req, res, next) {
  // Use existing trace ID (if forwarded) or create new
  req.traceId = req.headers['x-trace-id'] || uuidv4();
  res.setHeader('X-Trace-Id', req.traceId);
  next();
}

module.exports = { addTraceId };
```

---

## 🌐 Now the Frontend is Simple

```javascript
// frontend/src/api.js — AFTER API Gateway
const API_BASE = 'http://localhost:8080'; // ONE URL. That's it.

async function getOrderDetails(orderId) {
  // ONE call to gateway — it handles the rest
  const res = await fetch(`${API_BASE}/api/order-details/${orderId}`, {
    headers: { Authorization: `Bearer ${token}` }
  });
  return res.json(); // Aggregated data from 3 services
}

async function placeOrder(items) {
  return fetch(`${API_BASE}/api/orders`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${token}`
    },
    body: JSON.stringify({ items })
  });
}
```

---

## 🏭 Production API Gateways

For production, use a battle-tested gateway instead of building your own:

<table>
<tr><th>Gateway</th><th>Type</th><th>Best For</th></tr>
<tr style="background:#22c55e20"><td><strong>Kong</strong></td><td>Open source / Enterprise</td><td>Full-featured, plugins for everything, Lua-based</td></tr>
<tr style="background:#3b82f620"><td><strong>NGINX</strong></td><td>Open source</td><td>Simple reverse proxy + load balancing, proven at scale</td></tr>
<tr style="background:#f59e0b30"><td><strong>Traefik</strong></td><td>Open source</td><td>Auto-discovery with Docker/K8s (zero config for new services)</td></tr>
<tr style="background:#8b5cf620"><td><strong>AWS API Gateway</strong></td><td>Cloud managed</td><td>Serverless, no infra to manage, pay-per-request</td></tr>
<tr style="background:#ef444430"><td><strong>Express Gateway</strong></td><td>Open source (Node.js)</td><td>If your team is Node-native and needs customization</td></tr>
</table>

> [!info] 🗣️ Interview Answer
> "The API Gateway is the **single entry point** for all client requests. It handles: routing (directing /api/orders to the Order Service), authentication (verifying JWT once instead of in every service), rate limiting, CORS, request aggregation (combining data from multiple services into one response), and adding trace IDs for distributed tracing. The client only knows one URL. This decouples the frontend from the internal service topology — we can split, merge, or relocate services without client changes. For production, we'd use **Kong or Traefik** instead of a custom Express gateway."

---

## ✅ Self-Test

- [ ] Can I explain the 5 problems an API Gateway solves?
- [ ] Can I build a basic API Gateway with Express + http-proxy-middleware?
- [ ] Can I implement request aggregation (one gateway call → multiple service calls)?
- [ ] Can I explain how auth flows through the gateway to services?
- [ ] Can I compare Kong vs Traefik vs NGINX?

---

*← [[05-Service-Communication]] | Next: [[07-Database-Per-Service]] →*
