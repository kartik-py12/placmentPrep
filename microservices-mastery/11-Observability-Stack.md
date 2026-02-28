# Chapter 11: "Something Is Slow But I Don't Know What" — The Observability Stack 🔭

> *"A user complains: 'Checkout took 12 seconds.' You have 12 microservices. Which one was slow? Was it the database? The network? A cold container? You have no idea. Welcome to the observability problem."*

---

## 🎬 Previously on ShopKart...

We're resilient — circuit breakers, retries, fallbacks. But here's the embarrassing truth: when something goes wrong, our debugging process is:

1. SSH into each service
2. `grep` through logs
3. Compare timestamps manually
4. Pray

That's not engineering. That's archaeology. Time to fix it.

---

## 🧠 The Three Pillars of Observability

```mermaid
graph LR
    subgraph "Observability"
        L[📝 Logs<br/>What happened?]
        M[📊 Metrics<br/>How is it performing?]
        T[🔗 Traces<br/>Where is the bottleneck?]
    end
    
    L --- M
    M --- T
    T --- L
    
    style L fill:#22c55e,stroke:#333,color:#000
    style M fill:#3b82f6,stroke:#333,color:#fff
    style T fill:#f59e0b,stroke:#333,color:#000
```

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(139,92,246,0.2);">
<th style="padding: 12px;">Pillar</th>
<th style="padding: 12px;">Question It Answers</th>
<th style="padding: 12px;">Tool</th>
<th style="padding: 12px;">Analogy</th>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Logs</b></td>
<td style="padding: 10px;">What happened at this moment?</td>
<td style="padding: 10px;">ELK / Loki</td>
<td style="padding: 10px;">A diary — records every event</td>
</tr>
<tr style="background: rgba(59,130,246,0.1);">
<td style="padding: 10px;"><b>Metrics</b></td>
<td style="padding: 10px;">How is the system performing over time?</td>
<td style="padding: 10px;">Prometheus + Grafana</td>
<td style="padding: 10px;">A speedometer — shows speed, fuel, temperature</td>
</tr>
<tr style="background: rgba(245,158,11,0.1);">
<td style="padding: 10px;"><b>Traces</b></td>
<td style="padding: 10px;">Where did this request spend its time?</td>
<td style="padding: 10px;">Jaeger / Zipkin</td>
<td style="padding: 10px;">GPS tracking — shows the entire journey</td>
</tr>
</table>

> [!info] 🗣️ Interview Answer
> "Observability is the ability to understand the internal state of a system by examining its external outputs. The three pillars are logs (discrete events), metrics (aggregated measurements over time), and traces (request flow across services). Logs tell you WHAT happened, metrics tell you HOW MUCH is happening, and traces tell you WHERE the bottleneck is. You need all three for a complete picture."

---

## 📝 Pillar 1: Structured Logging

### The Problem with `console.log`

```javascript
// ❌ BAD: Unstructured logs
console.log('Order created');
console.log('Payment failed for order 123');
console.log('User logged in');

// Good luck searching for "all failed payments for user U-42 in the last hour"
```

```javascript
// ✅ GOOD: Structured JSON logs
{
  "level": "error",
  "message": "Payment failed",
  "service": "payment-service",
  "orderId": "ORD-123",
  "userId": "U-42",
  "amount": 1499,
  "error": "Gateway timeout",
  "traceId": "abc-def-123",
  "spanId": "span-456",
  "timestamp": "2024-01-15T03:47:22.000Z"
}
```

### Production Logger with Winston

```bash
npm install winston
```

```javascript
// lib/logger.js — Production-grade structured logger
const winston = require('winston');

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: {
    service: process.env.SERVICE_NAME || 'unknown-service',
    environment: process.env.NODE_ENV || 'development',
    version: process.env.APP_VERSION || '1.0.0',
  },
  transports: [
    // Console output (for Docker logs / CloudWatch)
    new winston.transports.Console({
      format: process.env.NODE_ENV === 'development'
        ? winston.format.combine(
            winston.format.colorize(),
            winston.format.simple()
          )
        : winston.format.json(),
    }),
  ],
});

// Child logger with request context
function createRequestLogger(req) {
  return logger.child({
    traceId: req.headers['x-trace-id'] || 'no-trace',
    spanId: req.headers['x-span-id'] || 'no-span',
    userId: req.user?.id || 'anonymous',
    requestId: req.headers['x-request-id'],
    path: req.path,
    method: req.method,
  });
}

module.exports = { logger, createRequestLogger };
```

### Request Logging Middleware

```javascript
// middleware/requestLogger.js
const { createRequestLogger } = require('../lib/logger');
const { v4: uuid } = require('uuid');

function requestLoggerMiddleware(req, res, next) {
  // Assign request ID if not present
  req.id = req.headers['x-request-id'] || uuid();
  req.startTime = Date.now();

  // Create child logger with request context
  req.log = createRequestLogger(req);

  // Log request start
  req.log.info('Request started', {
    query: req.query,
    body: req.method !== 'GET' ? req.body : undefined,
    ip: req.ip,
    userAgent: req.headers['user-agent'],
  });

  // Log response
  const originalEnd = res.end;
  res.end = function (...args) {
    const duration = Date.now() - req.startTime;
    const level = res.statusCode >= 500 ? 'error'
      : res.statusCode >= 400 ? 'warn'
      : 'info';

    req.log[level]('Request completed', {
      statusCode: res.statusCode,
      duration: `${duration}ms`,
      contentLength: res.getHeader('content-length'),
    });

    originalEnd.apply(res, args);
  };

  next();
}

module.exports = requestLoggerMiddleware;
```

### Correlation IDs — Tracing Across Services

```javascript
// middleware/correlationId.js
const { v4: uuid } = require('uuid');

function correlationMiddleware(req, res, next) {
  // If upstream sent a trace ID, use it. Otherwise generate one.
  req.traceId = req.headers['x-trace-id'] || uuid();
  req.spanId = uuid(); // Always new for this service

  // Set on response headers for debugging
  res.set('X-Trace-Id', req.traceId);
  res.set('X-Span-Id', req.spanId);

  next();
}

module.exports = correlationMiddleware;
```

```javascript
// Propagate trace ID when calling other services
const axios = require('axios');

function createTracedClient(req) {
  return axios.create({
    headers: {
      'X-Trace-Id': req.traceId,
      'X-Parent-Span-Id': req.spanId,
      'X-Request-Id': req.id,
    },
  });
}

// Usage in a route handler
app.post('/api/orders', async (req, res) => {
  const client = createTracedClient(req);

  // This call carries the same trace ID
  const payment = await client.post('http://payment:3002/charge', {
    orderId: '123', amount: 1499,
  });

  // When payment-service logs, it has the same traceId
  // In your log aggregator, search by traceId to see the ENTIRE flow
});
```

**Now searching `traceId: "abc-def-123"` shows:**
```
[03:47:22.001] order-service   | Request started POST /api/orders
[03:47:22.050] order-service   | Creating order ORD-123
[03:47:22.100] payment-service | Request started POST /charge
[03:47:22.150] payment-service | Calling Stripe gateway
[03:47:24.200] payment-service | Stripe responded in 2050ms  ← HERE'S THE BOTTLENECK
[03:47:24.220] payment-service | Request completed 200 (2120ms)
[03:47:24.250] order-service   | Payment confirmed
[03:47:24.300] order-service   | Publishing ORDER_CREATED event
[03:47:24.320] order-service   | Request completed 201 (2319ms)
```

---

## 📊 Pillar 2: Metrics with Prometheus

### Docker Compose — Prometheus + Grafana

```yaml
# docker-compose.monitoring.yml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:v2.48.0
    container_name: shopkart-prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'
    networks:
      - shopkart-network

  grafana:
    image: grafana/grafana:10.2.2
    container_name: shopkart-grafana
    ports:
      - "3030:3000"
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: shopkart
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus
    networks:
      - shopkart-network

volumes:
  prometheus_data:
  grafana_data:

networks:
  shopkart-network:
    external: true
```

```yaml
# monitoring/prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'order-service'
    static_configs:
      - targets: ['order-service:3001']
    metrics_path: '/metrics'

  - job_name: 'payment-service'
    static_configs:
      - targets: ['payment-service:3002']

  - job_name: 'inventory-service'
    static_configs:
      - targets: ['inventory-service:3003']

  - job_name: 'email-service'
    static_configs:
      - targets: ['email-service:3004']

  - job_name: 'api-gateway'
    static_configs:
      - targets: ['api-gateway:3000']
```

### Exposing Metrics from Node.js

```bash
npm install prom-client
```

```javascript
// lib/metrics.js — Prometheus metrics for Node.js
const promClient = require('prom-client');

// Collect default Node.js metrics (CPU, memory, event loop lag)
promClient.collectDefaultMetrics({
  prefix: 'shopkart_',
  labels: { service: process.env.SERVICE_NAME },
});

// Custom business metrics
const httpRequestDuration = new promClient.Histogram({
  name: 'shopkart_http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code', 'service'],
  buckets: [0.01, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10],
});

const httpRequestTotal = new promClient.Counter({
  name: 'shopkart_http_requests_total',
  help: 'Total number of HTTP requests',
  labelNames: ['method', 'route', 'status_code', 'service'],
});

const activeConnections = new promClient.Gauge({
  name: 'shopkart_active_connections',
  help: 'Number of active connections',
  labelNames: ['service'],
});

const ordersCreated = new promClient.Counter({
  name: 'shopkart_orders_created_total',
  help: 'Total number of orders created',
  labelNames: ['status', 'payment_method'],
});

const orderAmount = new promClient.Histogram({
  name: 'shopkart_order_amount_inr',
  help: 'Order amounts in INR',
  buckets: [100, 500, 1000, 2500, 5000, 10000, 25000, 50000],
});

const circuitBreakerState = new promClient.Gauge({
  name: 'shopkart_circuit_breaker_state',
  help: 'Circuit breaker state (0=closed, 1=open, 2=half-open)',
  labelNames: ['target_service'],
});

module.exports = {
  register: promClient.register,
  httpRequestDuration,
  httpRequestTotal,
  activeConnections,
  ordersCreated,
  orderAmount,
  circuitBreakerState,
};
```

### Metrics Middleware

```javascript
// middleware/metricsMiddleware.js
const metrics = require('../lib/metrics');

function metricsMiddleware(req, res, next) {
  const start = process.hrtime.bigint();

  // Track active connections
  metrics.activeConnections.inc({ service: process.env.SERVICE_NAME });

  res.on('finish', () => {
    const durationMs = Number(process.hrtime.bigint() - start) / 1e6;
    const durationSec = durationMs / 1000;

    // Normalize route (avoid high cardinality)
    const route = req.route?.path || req.path.replace(/\/[0-9a-f-]+/g, '/:id');

    metrics.httpRequestDuration.observe(
      {
        method: req.method,
        route,
        status_code: res.statusCode,
        service: process.env.SERVICE_NAME,
      },
      durationSec
    );

    metrics.httpRequestTotal.inc({
      method: req.method,
      route,
      status_code: res.statusCode,
      service: process.env.SERVICE_NAME,
    });

    metrics.activeConnections.dec({ service: process.env.SERVICE_NAME });
  });

  next();
}

module.exports = metricsMiddleware;
```

### Expose the `/metrics` Endpoint

```javascript
// app.js — adding metrics endpoint
const express = require('express');
const { register } = require('./lib/metrics');
const metricsMiddleware = require('./middleware/metricsMiddleware');
const requestLoggerMiddleware = require('./middleware/requestLogger');
const correlationMiddleware = require('./middleware/correlationId');

const app = express();

// Middleware stack
app.use(express.json());
app.use(correlationMiddleware);
app.use(requestLoggerMiddleware);
app.use(metricsMiddleware);

// Prometheus scrape endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});

// Health check
app.get('/health', (req, res) => res.json({ status: 'ok' }));

// Business routes
app.use('/api/orders', require('./routes/orders'));

app.listen(3001, () => console.log('Order Service on port 3001'));
```

### Recording Business Metrics

```javascript
// routes/orders.js — track business metrics
const { ordersCreated, orderAmount } = require('../lib/metrics');

router.post('/', async (req, res) => {
  const order = await Order.create(req.body);

  // Record business metrics
  ordersCreated.inc({
    status: order.status,
    payment_method: order.paymentMethod,
  });

  orderAmount.observe(order.total);

  req.log.info('Order created', {
    orderId: order.id,
    total: order.total,
    itemCount: order.items.length,
  });

  res.status(201).json(order);
});
```

---

## 🔗 Pillar 3: Distributed Tracing with Jaeger

### Docker Compose for Jaeger

```yaml
# Add to docker-compose.monitoring.yml
  jaeger:
    image: jaegertracing/all-in-one:1.52
    container_name: shopkart-jaeger
    ports:
      - "16686:16686"   # Jaeger UI
      - "4318:4318"     # OTLP HTTP
      - "6831:6831/udp" # Jaeger agent
    environment:
      COLLECTOR_OTLP_ENABLED: "true"
    networks:
      - shopkart-network
```

### OpenTelemetry Instrumentation

```bash
npm install @opentelemetry/sdk-node \
  @opentelemetry/auto-instrumentations-node \
  @opentelemetry/exporter-trace-otlp-http \
  @opentelemetry/exporter-metrics-otlp-http \
  @opentelemetry/resources \
  @opentelemetry/semantic-conventions
```

```javascript
// tracing.js — MUST be loaded BEFORE anything else
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-http');
const { Resource } = require('@opentelemetry/resources');
const { SEMRESATTRS_SERVICE_NAME } = require('@opentelemetry/semantic-conventions');

const sdk = new NodeSDK({
  resource: new Resource({
    [SEMRESATTRS_SERVICE_NAME]: process.env.SERVICE_NAME || 'order-service',
  }),
  traceExporter: new OTLPTraceExporter({
    url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT || 'http://jaeger:4318/v1/traces',
  }),
  instrumentations: [
    getNodeAutoInstrumentations({
      // Auto-instrument Express, HTTP, pg, Redis, etc.
      '@opentelemetry/instrumentation-express': { enabled: true },
      '@opentelemetry/instrumentation-http': { enabled: true },
      '@opentelemetry/instrumentation-pg': { enabled: true },
      '@opentelemetry/instrumentation-redis': { enabled: true },
    }),
  ],
});

sdk.start();
console.log('🔭 OpenTelemetry tracing initialized');

// Graceful shutdown
process.on('SIGTERM', () => sdk.shutdown());
```

```javascript
// Start the service — tracing.js MUST be first
// entry point: index.js
require('./tracing');  // FIRST LINE — before any other imports
const app = require('./app');

app.listen(3001, () => {
  console.log('Order Service started on port 3001');
});
```

### Custom Spans for Business Logic

```javascript
// Adding custom spans to trace specific operations
const { trace } = require('@opentelemetry/api');

const tracer = trace.getTracer('order-service');

async function createOrder(orderData) {
  // Create a custom span
  return tracer.startActiveSpan('createOrder', async (span) => {
    try {
      span.setAttribute('order.userId', orderData.userId);
      span.setAttribute('order.itemCount', orderData.items.length);

      // Sub-span: validate order
      const validatedOrder = await tracer.startActiveSpan('validateOrder', async (validateSpan) => {
        const result = await validateOrderData(orderData);
        validateSpan.setAttribute('validation.passed', true);
        validateSpan.end();
        return result;
      });

      // Sub-span: save to database
      const savedOrder = await tracer.startActiveSpan('saveToDatabase', async (dbSpan) => {
        const result = await Order.create(validatedOrder);
        dbSpan.setAttribute('db.orderId', result.id);
        dbSpan.end();
        return result;
      });

      // Sub-span: call payment service
      const payment = await tracer.startActiveSpan('callPaymentService', async (paySpan) => {
        paySpan.setAttribute('payment.amount', orderData.total);
        const result = await paymentClient.charge(savedOrder);
        paySpan.setAttribute('payment.status', result.status);
        paySpan.end();
        return result;
      });

      span.setAttribute('order.id', savedOrder.id);
      span.setAttribute('order.status', 'CREATED');
      span.setStatus({ code: 1, message: 'OK' }); // SpanStatusCode.OK
      return savedOrder;

    } catch (err) {
      span.setStatus({ code: 2, message: err.message }); // SpanStatusCode.ERROR
      span.recordException(err);
      throw err;
    } finally {
      span.end();
    }
  });
}
```

### What You See in Jaeger UI

Access at `http://localhost:16686`

```
Trace: abc-def-123 (Total: 2.4s)
│
├── api-gateway: POST /api/orders (2.4s)
│   ├── auth-middleware: verifyJWT (12ms)
│   └── proxy-to-order-service (2.35s)
│
├── order-service: POST /api/orders (2.3s)
│   ├── validateOrder (8ms)
│   ├── saveToDatabase (45ms)  ← Postgres query
│   ├── callPaymentService (2.1s)  ← 🐌 BOTTLENECK FOUND!
│   │   └── payment-service: POST /charge (2.05s)
│   │       ├── validatePayment (5ms)
│   │       ├── callStripeGateway (1.9s)  ← External API is slow
│   │       └── savePaymentRecord (35ms)
│   └── publishOrderEvent (12ms)  ← Kafka publish
│
└── email-service: consumed ORDER_CREATED (150ms)
    └── sendEmail (120ms)  ← SMTP send
```

**Now you KNOW:** It's not your code. It's Stripe's API taking 1.9 seconds.

---

## 🏗️ The Complete Observability Stack

```mermaid
graph TD
    subgraph "Services"
        OS[Order Service]
        PS[Payment Service]
        IS[Inventory Service]
    end
    
    subgraph "Collection"
        OS -->|logs| LOKI[Loki/ELK]
        OS -->|metrics| PROM[Prometheus]
        OS -->|traces| JAEGER[Jaeger]
        
        PS -->|logs| LOKI
        PS -->|metrics| PROM
        PS -->|traces| JAEGER
        
        IS -->|logs| LOKI
        IS -->|metrics| PROM
        IS -->|traces| JAEGER
    end
    
    subgraph "Visualization & Alerting"
        LOKI --> GRAF[Grafana Dashboard]
        PROM --> GRAF
        JAEGER --> GRAF
        PROM --> AM[AlertManager]
        AM --> SLACK[Slack/PagerDuty]
    end
    
    style GRAF fill:#f59e0b,stroke:#333,color:#000
    style AM fill:#ef4444,stroke:#333,color:#fff
    style PROM fill:#3b82f6,stroke:#333,color:#fff
    style JAEGER fill:#22c55e,stroke:#333,color:#000
```

---

## 🚨 Alerting — Don't Stare at Dashboards

```yaml
# monitoring/alert-rules.yml — Prometheus alerting rules
groups:
  - name: shopkart-alerts
    rules:
      # High error rate
      - alert: HighErrorRate
        expr: |
          rate(shopkart_http_requests_total{status_code=~"5.."}[5m]) 
          / rate(shopkart_http_requests_total[5m]) > 0.05
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "High error rate on {{ $labels.service }}"
          description: "{{ $labels.service }} has >5% error rate for 2 minutes"

      # Slow responses
      - alert: HighLatency
        expr: |
          histogram_quantile(0.95, 
            rate(shopkart_http_request_duration_seconds_bucket[5m])
          ) > 2
        for: 3m
        labels:
          severity: warning
        annotations:
          summary: "P95 latency >2s on {{ $labels.service }}"

      # Circuit breaker open
      - alert: CircuitBreakerOpen
        expr: shopkart_circuit_breaker_state == 1
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Circuit breaker OPEN for {{ $labels.target_service }}"
          description: "{{ $labels.target_service }} circuit breaker has been open for >1 minute"

      # Memory usage
      - alert: HighMemoryUsage
        expr: |
          process_resident_memory_bytes{service=~"shopkart.*"} 
          / 1024 / 1024 > 512
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.service }} using >512MB memory"
```

---

## 📊 Key Metrics to Watch — The ShopKart Dashboard

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(139,92,246,0.2);">
<th style="padding: 12px;">Metric</th>
<th style="padding: 12px;">What It Tells You</th>
<th style="padding: 12px;">Alert Threshold</th>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Error Rate (5xx)</b></td>
<td style="padding: 10px;">Something is breaking</td>
<td style="padding: 10px;">> 5% for 2 min</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>P95 Latency</b></td>
<td style="padding: 10px;">How slow is it for 95% of users?</td>
<td style="padding: 10px;">> 2s for 3 min</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Request Rate (RPS)</b></td>
<td style="padding: 10px;">How much traffic?</td>
<td style="padding: 10px;">Sudden 3x spike</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Queue Depth</b></td>
<td style="padding: 10px;">Are consumers keeping up?</td>
<td style="padding: 10px;">> 10k messages</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Circuit Breaker State</b></td>
<td style="padding: 10px;">Is a downstream service broken?</td>
<td style="padding: 10px;">OPEN for > 1 min</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Memory/CPU</b></td>
<td style="padding: 10px;">Resource exhaustion incoming?</td>
<td style="padding: 10px;">> 80% for 5 min</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Orders/min</b></td>
<td style="padding: 10px;">Business health</td>
<td style="padding: 10px;">Drops > 50% from baseline</td>
</tr>
</table>

> [!info] 🗣️ Interview Answer
> "For monitoring microservices, I focus on the RED method — Rate (requests per second), Errors (error rate), Duration (latency). For infrastructure, I use the USE method — Utilization, Saturation, Errors. We expose Prometheus metrics from each Node.js service, collect them centrally, visualize in Grafana, and alert via AlertManager to Slack. For debugging request flows, we use distributed tracing with OpenTelemetry and Jaeger — every request gets a trace ID that propagates across all service calls."

---

## 🧪 Self-Test Checklist

> [!check] ✅ Can You Answer These?
> - [ ] What are the 3 pillars of observability and how do they complement each other?
> - [ ] Why are structured logs (JSON) better than plain text logs?
> - [ ] What is a correlation/trace ID and how does it propagate across services?
> - [ ] Explain the RED method for monitoring (Rate, Errors, Duration)
> - [ ] What's the difference between Prometheus pull model and push model?
> - [ ] How does distributed tracing help you find the bottleneck in a 12-service chain?
> - [ ] Why must `tracing.js` be the first import in your Node.js entry point?
> - [ ] What alerting rules would you set for a payment service?
> - [ ] How would you debug "checkout is slow" using all 3 pillars together?

---

| [← Ch 10: Resilience Patterns](10-Resilience-Patterns.md) | [Dashboard](00-Dashboard.md) | [Deep Dives →](deep-dives/01-Docker-Compose-Multi-Service.md) |
|:--|:--:|--:|
