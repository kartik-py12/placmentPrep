# Chapter 10: The Day Payment Service Took Everyone Down — Resilience Patterns 🛡️

> *"3:47 AM. Payment gateway is down. Order Service calls Payment Service. Payment hangs. Order Service threads fill up waiting. API Gateway times out. The entire ShopKart is frozen. One service failure cascaded into total platform death."*

---

## 🎬 Previously on ShopKart...

We have Kafka, RabbitMQ, API Gateway, separate databases. Our architecture looks beautiful on paper. But here's what nobody told the intern:

> **Distributed systems don't fail gracefully. They fail catastrophically — unless you design for failure.**

Today we learn to make ShopKart **antifragile**.

---

## 💀 The Cascade of Death

```mermaid
sequenceDiagram
    participant User
    participant Gateway as API Gateway
    participant Order as Order Service
    participant Payment as Payment Service 💀
    participant Inventory as Inventory Service
    
    User->>Gateway: POST /order
    Gateway->>Order: Create order
    Order->>Payment: Charge $1499
    Note over Payment: Gateway is DOWN<br/>Connection hangs...
    Note over Order: Thread blocked<br/>waiting for Payment...<br/>30 seconds...
    User->>Gateway: POST /order (another user)
    Gateway->>Order: Create order
    Order->>Payment: Charge $999
    Note over Order: Another thread blocked...<br/>Thread pool filling up...
    User->>Gateway: GET /products
    Gateway->>Inventory: Get products
    Note over Inventory: ✅ Works fine!
    Gateway->>Order: But order routes FROZEN
    Note over Gateway: All routes to Order<br/>timing out...
    Note over User: "ShopKart is down!" 💀
```

**The problem:** One slow dependency (Payment) made Order Service unresponsive, which made the Gateway unresponsive, which killed the entire user experience.

---

## 🔌 Pattern 1: Circuit Breaker — "Stop calling what's broken"

### The Electrical Analogy

Your house has a circuit breaker. When there's a short circuit, the breaker **trips** to protect the entire house from burning down. Same concept:

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : Failure threshold reached
    Open --> HalfOpen : After timeout period
    HalfOpen --> Closed : Test request succeeds
    HalfOpen --> Open : Test request fails
    
    note right of Closed : Normal operation<br/>All requests pass through
    note right of Open : Protection mode<br/>Requests fail FAST
    note right of HalfOpen : Testing recovery<br/>One request allowed through
```

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(59,130,246,0.2);">
<th style="padding: 12px;">State</th>
<th style="padding: 12px;">What Happens</th>
<th style="padding: 12px;">Analogy</th>
</tr>
<tr style="background: rgba(34,197,94,0.15);">
<td style="padding: 10px;"><b>🟢 CLOSED</b></td>
<td style="padding: 10px;">Normal — all requests pass through</td>
<td style="padding: 10px;">Electricity flows, lights are on</td>
</tr>
<tr style="background: rgba(239,68,68,0.15);">
<td style="padding: 10px;"><b>🔴 OPEN</b></td>
<td style="padding: 10px;">Requests fail IMMEDIATELY (no waiting)</td>
<td style="padding: 10px;">Breaker tripped, no electricity</td>
</tr>
<tr style="background: rgba(245,158,11,0.15);">
<td style="padding: 10px;"><b>🟡 HALF-OPEN</b></td>
<td style="padding: 10px;">One test request allowed through</td>
<td style="padding: 10px;">Electrician testing if it's safe</td>
</tr>
</table>

### Implementation with Opossum

```bash
npm install opossum
```

```javascript
// lib/circuitBreaker.js
const CircuitBreaker = require('opossum');

function createBreaker(asyncFn, options = {}) {
  const breaker = new CircuitBreaker(asyncFn, {
    timeout: options.timeout || 5000,               // If function takes > 5s → failure
    errorThresholdPercentage: options.errorThreshold || 50,  // 50% failure → open
    resetTimeout: options.resetTimeout || 30000,     // Try again after 30s
    rollingCountTimeout: options.window || 10000,    // Window for counting failures
    rollingCountBuckets: 10,                         // Buckets in the window
    volumeThreshold: options.volumeThreshold || 5,   // Min requests before tripping
    fallback: options.fallback,                      // What to return when open
  });

  // Logging events
  breaker.on('open', () => {
    console.error(`🔴 CIRCUIT OPEN: ${options.name || 'unknown'} — requests will fail fast`);
  });
  breaker.on('halfOpen', () => {
    console.warn(`🟡 CIRCUIT HALF-OPEN: ${options.name || 'unknown'} — testing recovery`);
  });
  breaker.on('close', () => {
    console.log(`🟢 CIRCUIT CLOSED: ${options.name || 'unknown'} — back to normal`);
  });
  breaker.on('fallback', () => {
    console.warn(`⚡ FALLBACK: ${options.name || 'unknown'} — using fallback response`);
  });
  breaker.on('reject', () => {
    console.warn(`🚫 REJECTED: ${options.name || 'unknown'} — circuit is open`);
  });

  return breaker;
}

module.exports = { createBreaker };
```

### Using Circuit Breaker in Order Service

```javascript
// order-service/clients/paymentClient.js
const axios = require('axios');
const { createBreaker } = require('../lib/circuitBreaker');

// The actual function that calls Payment Service
async function chargePayment(orderId, amount, userId) {
  const response = await axios.post(
    `${process.env.PAYMENT_SERVICE_URL}/api/charge`,
    { orderId, amount, userId },
    { timeout: 5000 }
  );
  return response.data;
}

// Wrap it with circuit breaker
const paymentBreaker = createBreaker(chargePayment, {
  name: 'payment-service',
  timeout: 5000,
  errorThreshold: 50,      // 50% failures → open circuit
  resetTimeout: 30000,      // Try again after 30s
  volumeThreshold: 5,       // Need at least 5 requests to evaluate
  fallback: (orderId, amount, userId) => {
    // Instead of failing, queue the payment for later
    console.warn(`⚡ Payment circuit open — queueing order ${orderId} for retry`);
    return {
      status: 'QUEUED',
      message: 'Payment will be processed shortly',
      orderId,
      queuedAt: new Date().toISOString(),
    };
  },
});

// In order controller
async function createOrder(req, res) {
  const { items, userId } = req.body;
  const total = calculateTotal(items);

  // Create order in DB first
  const order = await Order.create({ userId, items, total, status: 'PENDING' });

  // Try to charge payment (circuit breaker protects us)
  try {
    const payment = await paymentBreaker.fire(order.id, total, userId);

    if (payment.status === 'QUEUED') {
      // Payment service is down — order created but payment pending
      await Order.update(order.id, { status: 'PAYMENT_PENDING' });
      return res.status(202).json({
        orderId: order.id,
        status: 'PAYMENT_PENDING',
        message: 'Order received! Payment will be processed shortly.',
      });
    }

    // Payment succeeded immediately
    await Order.update(order.id, { status: 'PAID', paymentId: payment.id });
    return res.status(201).json({
      orderId: order.id,
      status: 'PAID',
      paymentId: payment.id,
    });
  } catch (err) {
    // Even circuit breaker + fallback failed
    console.error('❌ Order creation failed:', err.message);
    await Order.update(order.id, { status: 'FAILED' });
    return res.status(500).json({ error: 'Unable to process order' });
  }
}

// Expose circuit breaker stats for monitoring
function getCircuitStats() {
  return {
    state: paymentBreaker.status.name,
    stats: paymentBreaker.stats,
  };
}

module.exports = { createOrder, getCircuitStats };
```

> [!info] 🗣️ Interview Answer
> "A circuit breaker prevents cascading failures by monitoring the error rate of downstream calls. When failures exceed a threshold, it 'trips' to OPEN state and immediately returns a fallback response without making the actual call. After a cooldown period, it enters HALF-OPEN state and makes a test call. If it succeeds, the circuit closes. At ShopKart, our Order Service uses circuit breakers on the Payment Service call — if payments are down, orders are still accepted and queued for later processing."

---

## ⏱️ Pattern 2: Timeout — "Don't wait forever"

**Without timeout:** Request hangs for 120 seconds (default TCP timeout). User left. Thread wasted.
**With timeout:** Request fails in 5 seconds. User gets error. Thread freed.

```javascript
// lib/httpClient.js — Axios with smart timeouts
const axios = require('axios');

// Create a configured client per service
function createHttpClient(serviceName, baseURL, options = {}) {
  const client = axios.create({
    baseURL,
    timeout: options.timeout || 5000,  // 5 second default
    headers: {
      'Content-Type': 'application/json',
      'X-Service-Name': serviceName,
    },
  });

  // Request interceptor — add trace ID
  client.interceptors.request.use((config) => {
    config.metadata = { startTime: Date.now() };
    config.headers['X-Request-Start'] = Date.now().toString();
    return config;
  });

  // Response interceptor — log timing
  client.interceptors.response.use(
    (response) => {
      const duration = Date.now() - response.config.metadata.startTime;
      console.log(`📡 ${serviceName} responded in ${duration}ms`);

      // Warn on slow responses (even if successful)
      if (duration > (options.slowThreshold || 3000)) {
        console.warn(`🐌 SLOW: ${serviceName} took ${duration}ms (threshold: ${options.slowThreshold || 3000}ms)`);
      }
      return response;
    },
    (error) => {
      const duration = Date.now() - (error.config?.metadata?.startTime || Date.now());
      if (error.code === 'ECONNABORTED') {
        console.error(`⏱️ TIMEOUT: ${serviceName} timed out after ${duration}ms`);
      }
      throw error;
    }
  );

  return client;
}

// Usage
const paymentClient = createHttpClient('payment-service', 'http://payment:3002', {
  timeout: 5000,
  slowThreshold: 2000,
});

const inventoryClient = createHttpClient('inventory-service', 'http://inventory:3003', {
  timeout: 3000,
  slowThreshold: 1500,
});

module.exports = { paymentClient, inventoryClient };
```

> [!tip] 💡 Timeout Strategy
> Set timeouts based on the SLA of each service:
> - **Payment service:** 5s (external gateway involved)
> - **Inventory service:** 3s (just DB lookup)
> - **Email service:** Don't wait at all — use async messaging

---

## 🔄 Pattern 3: Retry with Exponential Backoff — "Try again, but smarter"

```javascript
// lib/retry.js — Smart retry with jitter
async function retryWithBackoff(fn, options = {}) {
  const {
    maxRetries = 3,
    initialDelay = 1000,
    maxDelay = 30000,
    factor = 2,
    jitter = true,            // Add randomness to prevent thundering herd
    retryableErrors = null,   // Array of error codes to retry on
    onRetry = null,           // Callback on each retry
  } = options;

  let lastError;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn(attempt);
    } catch (err) {
      lastError = err;

      // Check if error is retryable
      if (retryableErrors && !retryableErrors.includes(err.code || err.status)) {
        throw err;  // Don't retry non-retryable errors (e.g., 400 Bad Request)
      }

      if (attempt === maxRetries) {
        throw err;  // Max retries exhausted
      }

      // Calculate delay with exponential backoff + jitter
      let delay = Math.min(initialDelay * Math.pow(factor, attempt), maxDelay);
      if (jitter) {
        delay = delay * (0.5 + Math.random());  // 50%-150% of calculated delay
      }

      console.warn(
        `🔄 Retry ${attempt + 1}/${maxRetries} in ${Math.round(delay)}ms: ${err.message}`
      );

      if (onRetry) {
        onRetry(attempt + 1, delay, err);
      }

      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }

  throw lastError;
}

module.exports = { retryWithBackoff };
```

```javascript
// Usage in Payment Client
const { retryWithBackoff } = require('../lib/retry');

async function chargeWithRetry(orderId, amount) {
  return retryWithBackoff(
    async (attempt) => {
      console.log(`💳 Charging $${amount} for order ${orderId} (attempt ${attempt + 1})`);
      const response = await paymentClient.post('/charge', { orderId, amount });
      return response.data;
    },
    {
      maxRetries: 3,
      initialDelay: 1000,   // 1s, ~2s, ~4s
      retryableErrors: [500, 502, 503, 'ECONNRESET', 'ETIMEDOUT'],
      onRetry: (attempt, delay, err) => {
        // Emit metric for monitoring
        console.warn(`💳 Payment retry ${attempt}: ${err.message}`);
      },
    }
  );
}
```

> [!warning] ⚠️ Thundering Herd Problem
> Without jitter: 1000 requests fail at the same time → all retry in exactly 1 second → 1000 requests hit the recovering service simultaneously → it dies again.
> With jitter: retries spread across 500ms-1500ms → service handles them gradually.

---

## 🧱 Pattern 4: Bulkhead — "Isolate the damage"

Named after **ship bulkheads** — compartments that keep water from flooding the entire ship.

```mermaid
graph LR
    subgraph "Without Bulkhead"
        T1[Thread Pool: 100 threads]
        T1 -->|90 threads| PS[Payment Service 💀<br/>All hung]
        T1 -->|10 threads| IS[Inventory Service ✅]
        T1 -.->|0 threads left| US[User Service ❌<br/>No threads available!]
    end
```

```mermaid
graph LR
    subgraph "With Bulkhead"
        TP1[Payment Pool<br/>30 threads max]
        TP2[Inventory Pool<br/>30 threads max]
        TP3[User Pool<br/>30 threads max]
        TP4[Shared Pool<br/>10 threads]
        
        TP1 -->|30 hung| PS[Payment 💀]
        TP2 -->|5 used| IS[Inventory ✅]
        TP3 -->|3 used| US[User ✅]
    end
```

**Payment hangs → only Payment's pool is exhausted. Inventory and User keep working.**

```javascript
// lib/bulkhead.js — Semaphore-based bulkhead
class Bulkhead {
  constructor(name, maxConcurrent) {
    this.name = name;
    this.maxConcurrent = maxConcurrent;
    this.running = 0;
    this.queue = [];
  }

  async execute(fn) {
    if (this.running >= this.maxConcurrent) {
      // Wait in queue
      await new Promise((resolve, reject) => {
        const timeout = setTimeout(() => {
          reject(new Error(
            `Bulkhead ${this.name} queue timeout — ` +
            `${this.running}/${this.maxConcurrent} slots full`
          ));
        }, 10000); // 10s queue timeout

        this.queue.push(() => {
          clearTimeout(timeout);
          resolve();
        });
      });
    }

    this.running++;
    try {
      return await fn();
    } finally {
      this.running--;
      if (this.queue.length > 0) {
        const next = this.queue.shift();
        next();
      }
    }
  }

  getStats() {
    return {
      name: this.name,
      running: this.running,
      maxConcurrent: this.maxConcurrent,
      queued: this.queue.length,
      available: this.maxConcurrent - this.running,
    };
  }
}

// Create bulkheads per downstream service
const bulkheads = {
  payment: new Bulkhead('payment-service', 20),
  inventory: new Bulkhead('inventory-service', 30),
  user: new Bulkhead('user-service', 25),
  email: new Bulkhead('email-service', 15),
};

module.exports = bulkheads;
```

```javascript
// Using bulkhead in the order controller
const bulkheads = require('../lib/bulkhead');
const { paymentBreaker } = require('../clients/paymentClient');

async function createOrder(req, res) {
  const order = await Order.create(req.body);

  // Bulkhead ensures max 20 concurrent calls to Payment
  // Circuit breaker handles individual call failures
  try {
    const payment = await bulkheads.payment.execute(() =>
      paymentBreaker.fire(order.id, order.total, order.userId)
    );
    
    return res.json({ orderId: order.id, payment });
  } catch (err) {
    if (err.message.includes('Bulkhead')) {
      return res.status(503).json({
        error: 'Service temporarily at capacity',
        retryAfter: 5,
      });
    }
    throw err;
  }
}
```

---

## 🔙 Pattern 5: Fallback — "Degrade, don't die"

```javascript
// lib/fallback.js — Graceful degradation strategies
class FallbackChain {
  constructor(name) {
    this.name = name;
    this.strategies = [];
  }

  addStrategy(name, fn) {
    this.strategies.push({ name, fn });
    return this;  // Chainable
  }

  async execute(...args) {
    for (const strategy of this.strategies) {
      try {
        const result = await strategy.fn(...args);
        if (strategy !== this.strategies[0]) {
          console.warn(`⚡ ${this.name}: using fallback "${strategy.name}"`);
        }
        return result;
      } catch (err) {
        console.warn(`⚡ ${this.name}: "${strategy.name}" failed — ${err.message}`);
        continue;
      }
    }

    throw new Error(`${this.name}: all strategies exhausted`);
  }
}

// Recommendation Service fallback
const recommendationFallback = new FallbackChain('recommendations')
  .addStrategy('live-ml-model', async (userId) => {
    // Strategy 1: Real-time ML recommendation (ideal)
    const res = await axios.get(`http://ml-service:8000/recommend/${userId}`, {
      timeout: 2000,
    });
    return res.data;
  })
  .addStrategy('cached-recommendations', async (userId) => {
    // Strategy 2: Cached recommendations from Redis
    const cached = await redis.get(`recommendations:${userId}`);
    if (!cached) throw new Error('No cache');
    return JSON.parse(cached);
  })
  .addStrategy('popular-items', async () => {
    // Strategy 3: Just show popular items
    const popular = await redis.get('popular:global');
    if (!popular) throw new Error('No popular cache');
    return JSON.parse(popular);
  })
  .addStrategy('static-fallback', async () => {
    // Strategy 4: Hardcoded curated items
    return {
      items: [
        { id: 'BEST-1', name: 'Bestseller Phone Case' },
        { id: 'BEST-2', name: 'Wireless Earbuds' },
        { id: 'BEST-3', name: 'Laptop Stand' },
      ],
      source: 'static-fallback',
    };
  });

// Usage
app.get('/api/recommendations/:userId', async (req, res) => {
  const result = await recommendationFallback.execute(req.params.userId);
  res.json(result);
  // User ALWAYS gets recommendations — even if ML is down,
  // cache is cold, AND popular items are missing
});
```

---

## 🔥 Pattern 6: Rate Limiting — "Protect yourself from too much traffic"

```javascript
// middleware/rateLimiter.js
const Redis = require('ioredis');
const redis = new Redis(process.env.REDIS_URL);

// Sliding window rate limiter using Redis
async function rateLimit(key, limit, windowMs) {
  const now = Date.now();
  const windowStart = now - windowMs;

  const pipeline = redis.pipeline();
  
  // Remove old entries
  pipeline.zremrangebyscore(key, 0, windowStart);
  // Add current request
  pipeline.zadd(key, now, `${now}-${Math.random()}`);
  // Count requests in window
  pipeline.zcard(key);
  // Set expiry on the key
  pipeline.expire(key, Math.ceil(windowMs / 1000));

  const results = await pipeline.exec();
  const requestCount = results[2][1];

  return {
    allowed: requestCount <= limit,
    current: requestCount,
    limit,
    remaining: Math.max(0, limit - requestCount),
    resetAt: new Date(now + windowMs).toISOString(),
  };
}

// Middleware
function rateLimiterMiddleware(options = {}) {
  const {
    limit = 100,
    windowMs = 60000,      // 1 minute
    keyFn = (req) => req.ip,
    message = 'Too many requests',
  } = options;

  return async (req, res, next) => {
    const key = `ratelimit:${keyFn(req)}`;
    const result = await rateLimit(key, limit, windowMs);

    // Set rate limit headers
    res.set({
      'X-RateLimit-Limit': result.limit,
      'X-RateLimit-Remaining': result.remaining,
      'X-RateLimit-Reset': result.resetAt,
    });

    if (!result.allowed) {
      return res.status(429).json({
        error: message,
        retryAfter: Math.ceil(windowMs / 1000),
      });
    }

    next();
  };
}

module.exports = { rateLimiterMiddleware };
```

```javascript
// Usage in API Gateway
const { rateLimiterMiddleware } = require('./middleware/rateLimiter');

// Global: 100 requests per minute per IP
app.use(rateLimiterMiddleware({
  limit: 100,
  windowMs: 60000,
}));

// Stricter for auth: 10 login attempts per 15 minutes
app.use('/api/auth/login', rateLimiterMiddleware({
  limit: 10,
  windowMs: 900000,
  keyFn: (req) => req.body.email || req.ip,
  message: 'Too many login attempts. Please try again in 15 minutes.',
}));

// Generous for reads
app.use('/api/products', rateLimiterMiddleware({
  limit: 500,
  windowMs: 60000,
}));
```

---

## 🎯 The Complete Resilience Stack

```mermaid
graph TD
    REQ[Incoming Request] --> RL[Rate Limiter<br/>Protect from overload]
    RL --> BH[Bulkhead<br/>Isolate resources]
    BH --> CB[Circuit Breaker<br/>Fail fast if broken]
    CB --> TO[Timeout<br/>Don't wait forever]
    TO --> RY[Retry with Backoff<br/>Try again smartly]
    RY --> SVC[Downstream Service]
    CB -->|Open| FB[Fallback<br/>Degrade gracefully]
    TO -->|Timeout| RY
    RY -->|Max retries| FB
    
    style RL fill:#8b5cf6,stroke:#333,color:#fff
    style BH fill:#3b82f6,stroke:#333,color:#fff
    style CB fill:#ef4444,stroke:#333,color:#fff
    style TO fill:#f59e0b,stroke:#333,color:#000
    style RY fill:#22c55e,stroke:#333,color:#000
    style FB fill:#6366f1,stroke:#333,color:#fff
```

```javascript
// Composing all patterns together
const { createBreaker } = require('../lib/circuitBreaker');
const { retryWithBackoff } = require('../lib/retry');
const bulkheads = require('../lib/bulkhead');

async function resilientPaymentCall(orderId, amount, userId) {
  // Layer 1: Bulkhead — max 20 concurrent payment calls
  return bulkheads.payment.execute(async () => {
    
    // Layer 2: Circuit Breaker — fail fast if payment is down
    return paymentBreaker.fire(async () => {
      
      // Layer 3: Retry — try 3 times with exponential backoff
      return retryWithBackoff(async () => {
        
        // Layer 4: Timeout — max 5 seconds per attempt
        const response = await paymentClient.post('/charge', {
          orderId, amount, userId,
        });
        return response.data;
        
      }, { maxRetries: 3, initialDelay: 1000 });
    });
  });
}
```

---

## 🏥 Health Checks — "Are you alive?"

```javascript
// health/healthCheck.js
const axios = require('axios');
const Redis = require('ioredis');
const { Pool } = require('pg');

class HealthChecker {
  constructor() {
    this.checks = [];
  }

  addCheck(name, fn) {
    this.checks.push({ name, fn });
    return this;
  }

  async check() {
    const results = {};
    let overall = 'healthy';

    for (const { name, fn } of this.checks) {
      const start = Date.now();
      try {
        await fn();
        results[name] = {
          status: 'healthy',
          responseTime: `${Date.now() - start}ms`,
        };
      } catch (err) {
        results[name] = {
          status: 'unhealthy',
          error: err.message,
          responseTime: `${Date.now() - start}ms`,
        };
        overall = 'degraded';
      }
    }

    return { status: overall, checks: results, timestamp: new Date().toISOString() };
  }
}

// Setup for Order Service
const health = new HealthChecker()
  .addCheck('postgres', async () => {
    const pool = new Pool({ connectionString: process.env.DATABASE_URL });
    await pool.query('SELECT 1');
    await pool.end();
  })
  .addCheck('redis', async () => {
    const redis = new Redis(process.env.REDIS_URL);
    await redis.ping();
    redis.disconnect();
  })
  .addCheck('payment-service', async () => {
    await axios.get('http://payment:3002/health', { timeout: 2000 });
  })
  .addCheck('rabbitmq', async () => {
    await axios.get('http://rabbitmq:15672/api/healthchecks/node', {
      auth: { username: 'shopkart', password: 'secret' },
      timeout: 2000,
    });
  });

// Routes
app.get('/health', async (req, res) => {
  const result = await health.check();
  const statusCode = result.status === 'healthy' ? 200 : 503;
  res.status(statusCode).json(result);
});

// Kubernetes liveness — just "am I alive?"
app.get('/health/live', (req, res) => res.json({ status: 'alive' }));

// Kubernetes readiness — "can I handle traffic?"
app.get('/health/ready', async (req, res) => {
  const result = await health.check();
  res.status(result.status === 'healthy' ? 200 : 503).json(result);
});
```

**Response example:**
```json
{
  "status": "degraded",
  "checks": {
    "postgres": { "status": "healthy", "responseTime": "12ms" },
    "redis": { "status": "healthy", "responseTime": "3ms" },
    "payment-service": { "status": "unhealthy", "error": "timeout", "responseTime": "2001ms" },
    "rabbitmq": { "status": "healthy", "responseTime": "45ms" }
  },
  "timestamp": "2024-01-15T03:47:22.000Z"
}
```

---

## 📊 Resilience Patterns Summary

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(139,92,246,0.2);">
<th style="padding: 12px;">Pattern</th>
<th style="padding: 12px;">Problem It Solves</th>
<th style="padding: 12px;">How It Works</th>
<th style="padding: 12px;">Tool</th>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Circuit Breaker</b></td>
<td style="padding: 10px;">Cascading failures</td>
<td style="padding: 10px;">Stop calling broken services</td>
<td style="padding: 10px;">opossum</td>
</tr>
<tr style="background: rgba(245,158,11,0.1);">
<td style="padding: 10px;"><b>Timeout</b></td>
<td style="padding: 10px;">Thread starvation</td>
<td style="padding: 10px;">Cap wait time per call</td>
<td style="padding: 10px;">axios timeout</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Retry + Backoff</b></td>
<td style="padding: 10px;">Transient failures</td>
<td style="padding: 10px;">Try again with increasing delay</td>
<td style="padding: 10px;">Custom + jitter</td>
</tr>
<tr style="background: rgba(245,158,11,0.1);">
<td style="padding: 10px;"><b>Bulkhead</b></td>
<td style="padding: 10px;">Resource exhaustion</td>
<td style="padding: 10px;">Isolate pools per service</td>
<td style="padding: 10px;">Semaphore</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Fallback</b></td>
<td style="padding: 10px;">Complete service failure</td>
<td style="padding: 10px;">Degrade to cache/static/default</td>
<td style="padding: 10px;">FallbackChain</td>
</tr>
<tr style="background: rgba(245,158,11,0.1);">
<td style="padding: 10px;"><b>Rate Limiting</b></td>
<td style="padding: 10px;">Overload / abuse</td>
<td style="padding: 10px;">Cap requests per time window</td>
<td style="padding: 10px;">Redis sliding window</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Health Check</b></td>
<td style="padding: 10px;">Routing to dead services</td>
<td style="padding: 10px;">Probe dependency health</td>
<td style="padding: 10px;">Custom checker</td>
</tr>
</table>

---

## 🧪 Self-Test Checklist

> [!check] ✅ Can You Answer These?
> - [ ] What are the 3 states of a circuit breaker? How does it transition between them?
> - [ ] Why is jitter important in retry strategies?
> - [ ] How does the bulkhead pattern prevent cascading failures?
> - [ ] What's the difference between liveness and readiness probes?
> - [ ] Design a fallback chain for a recommendation service (4 levels)
> - [ ] Why should you use sliding window for rate limiting instead of fixed window?
> - [ ] In what order should you layer: timeout, retry, circuit breaker, bulkhead?
> - [ ] What happens if you retry on a non-idempotent endpoint?

---

| [← Ch 9: Kafka Deep Dive](09-Event-Streaming-Kafka.md) | [Dashboard](00-Dashboard.md) | [Ch 11: Observability Stack →](11-Observability-Stack.md) |
|:--|:--:|--:|
