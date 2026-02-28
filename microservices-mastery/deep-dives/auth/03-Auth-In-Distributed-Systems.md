# Deep Dive: Authentication & Authorization in Microservices 🔐

> *"In a monolith, auth is one middleware. In microservices, every service needs to verify the user. Do we call the auth service 50 times? Do we pass tokens everywhere? Let's solve this properly."*

---

## 🧠 The Auth Problem in Microservices

```mermaid
graph LR
    U[User] -->|JWT| GW[API Gateway]
    GW -->|"Verify JWT once"| AS[Auth Service]
    GW -->|"Forward user context"| OS[Order Service]
    GW -->|"Forward user context"| PS[Product Service]
    GW -->|"Forward user context"| IS[Inventory Service]
    
    OS -->|"Service-to-service<br/>API Key / mTLS"| PS
    OS -->|"Service-to-service"| IS
    
    style GW fill:#f59e0b,stroke:#333,color:#000
    style AS fill:#ef4444,stroke:#333,color:#fff
```

**The Pattern:** Verify at the gateway, propagate inside.

---

## 🔑 JWT-Based Authentication

### Auth Service — Token Issuing

```javascript
// auth-service/services/authService.js
const jwt = require('jsonwebtoken');
const bcrypt = require('bcryptjs');

const JWT_SECRET = process.env.JWT_SECRET;
const ACCESS_TOKEN_EXPIRY = '15m';
const REFRESH_TOKEN_EXPIRY = '7d';

async function login(email, password) {
  const user = await User.findByEmail(email);
  if (!user) throw new Error('Invalid credentials');

  const valid = await bcrypt.compare(password, user.passwordHash);
  if (!valid) throw new Error('Invalid credentials');

  const accessToken = jwt.sign(
    {
      userId: user.id,
      email: user.email,
      role: user.role,           // 'customer', 'admin', 'seller'
      permissions: user.permissions,  // ['read:orders', 'write:orders']
    },
    JWT_SECRET,
    { expiresIn: ACCESS_TOKEN_EXPIRY, issuer: 'shopkart-auth' }
  );

  const refreshToken = jwt.sign(
    { userId: user.id, tokenType: 'refresh' },
    JWT_SECRET,
    { expiresIn: REFRESH_TOKEN_EXPIRY, issuer: 'shopkart-auth' }
  );

  // Store refresh token in Redis (for revocation)
  await redis.set(`refresh:${user.id}`, refreshToken, 'EX', 7 * 24 * 60 * 60);

  return { accessToken, refreshToken, user: { id: user.id, email: user.email, role: user.role } };
}

async function verifyToken(token) {
  try {
    const payload = jwt.verify(token, JWT_SECRET, { issuer: 'shopkart-auth' });

    // Check if token is blacklisted
    const blacklisted = await redis.get(`blacklist:${payload.jti || token}`);
    if (blacklisted) throw new Error('Token revoked');

    return payload;
  } catch (err) {
    throw new Error(`Invalid token: ${err.message}`);
  }
}

async function refreshAccessToken(refreshToken) {
  const payload = jwt.verify(refreshToken, JWT_SECRET);
  if (payload.tokenType !== 'refresh') throw new Error('Not a refresh token');

  // Check if refresh token is still valid in Redis
  const stored = await redis.get(`refresh:${payload.userId}`);
  if (stored !== refreshToken) throw new Error('Refresh token revoked');

  const user = await User.findById(payload.userId);
  const newAccessToken = jwt.sign(
    { userId: user.id, email: user.email, role: user.role, permissions: user.permissions },
    JWT_SECRET,
    { expiresIn: ACCESS_TOKEN_EXPIRY, issuer: 'shopkart-auth' }
  );

  return { accessToken: newAccessToken };
}

module.exports = { login, verifyToken, refreshAccessToken };
```

---

## 🚪 API Gateway — Verify Once, Forward Everywhere

```javascript
// api-gateway/middleware/auth.js
const jwt = require('jsonwebtoken');
const JWT_SECRET = process.env.JWT_SECRET;

// Verify JWT at the gateway
function authMiddleware(options = {}) {
  return async (req, res, next) => {
    // Skip auth for public routes
    if (options.publicPaths?.some(p => req.path.startsWith(p))) {
      return next();
    }

    const authHeader = req.headers.authorization;
    if (!authHeader?.startsWith('Bearer ')) {
      return res.status(401).json({ error: 'No token provided' });
    }

    const token = authHeader.split(' ')[1];

    try {
      const payload = jwt.verify(token, JWT_SECRET, { issuer: 'shopkart-auth' });

      // Attach user info to headers for downstream services
      req.headers['x-user-id'] = payload.userId;
      req.headers['x-user-email'] = payload.email;
      req.headers['x-user-role'] = payload.role;
      req.headers['x-user-permissions'] = JSON.stringify(payload.permissions || []);

      // Remove the original Authorization header (downstream services trust gateway headers)
      // Or keep it if downstream services also want to verify
      
      req.user = payload;
      next();
    } catch (err) {
      if (err.name === 'TokenExpiredError') {
        return res.status(401).json({ error: 'Token expired', code: 'TOKEN_EXPIRED' });
      }
      return res.status(401).json({ error: 'Invalid token' });
    }
  };
}

// Role-based access control
function requireRole(...roles) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({ error: 'Not authenticated' });
    }
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({
        error: 'Forbidden',
        message: `Required role: ${roles.join(' or ')}. Your role: ${req.user.role}`,
      });
    }
    next();
  };
}

// Permission-based access control
function requirePermission(...permissions) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({ error: 'Not authenticated' });
    }
    const userPerms = req.user.permissions || [];
    const hasPermission = permissions.every(p => userPerms.includes(p));
    if (!hasPermission) {
      return res.status(403).json({
        error: 'Forbidden',
        message: `Required permissions: ${permissions.join(', ')}`,
      });
    }
    next();
  };
}

module.exports = { authMiddleware, requireRole, requirePermission };
```

### Gateway Routes with Auth

```javascript
// api-gateway/app.js
const { authMiddleware, requireRole } = require('./middleware/auth');

// Apply auth globally (skip public paths)
app.use(authMiddleware({
  publicPaths: ['/api/auth', '/api/products', '/health'],
}));

// Public
app.use('/api/auth', proxy('http://auth-service:3006'));
app.use('/api/products', proxy('http://product-service:3003'));  // Read is public

// Authenticated
app.use('/api/orders', proxy('http://order-service:3001'));
app.use('/api/cart', proxy('http://cart-service:3007'));

// Admin only
app.use('/api/admin', requireRole('admin'), proxy('http://admin-service:3008'));
```

---

## 🏠 Downstream Services — Trust the Gateway

```javascript
// order-service/middleware/serviceAuth.js

// Downstream services trust x-user-* headers from the gateway
function extractUser(req, res, next) {
  req.user = {
    userId: req.headers['x-user-id'],
    email: req.headers['x-user-email'],
    role: req.headers['x-user-role'],
    permissions: JSON.parse(req.headers['x-user-permissions'] || '[]'),
  };

  if (!req.user.userId) {
    return res.status(401).json({ error: 'No user context' });
  }

  next();
}

// Ensure only the owning user can access their resources
function requireOwnership(paramName = 'userId') {
  return (req, res, next) => {
    const resourceOwnerId = req.params[paramName] || req.body[paramName];
    if (req.user.role !== 'admin' && req.user.userId !== resourceOwnerId) {
      return res.status(403).json({ error: 'You can only access your own resources' });
    }
    next();
  };
}

module.exports = { extractUser, requireOwnership };
```

```javascript
// order-service/routes/orders.js
const { extractUser, requireOwnership } = require('../middleware/serviceAuth');

router.use(extractUser);

router.get('/:userId', requireOwnership('userId'), async (req, res) => {
  const orders = await Order.findByUserId(req.params.userId);
  res.json(orders);
});

router.post('/', async (req, res) => {
  const order = await Order.create({
    ...req.body,
    userId: req.user.userId,  // Always use authenticated user ID
  });
  res.status(201).json(order);
});
```

---

## 🔗 Service-to-Service Auth — API Keys

```javascript
// lib/serviceAuth.js — For internal service-to-service calls

// Each service has a unique API key (stored in env vars)
const SERVICE_KEYS = {
  'order-service': process.env.ORDER_SERVICE_KEY,
  'payment-service': process.env.PAYMENT_SERVICE_KEY,
  'inventory-service': process.env.INVENTORY_SERVICE_KEY,
};

// Middleware: verify internal service calls
function verifyServiceKey(req, res, next) {
  const serviceKey = req.headers['x-service-key'];
  const serviceName = req.headers['x-service-name'];

  if (!serviceKey || !serviceName) {
    return res.status(401).json({ error: 'Missing service credentials' });
  }

  if (SERVICE_KEYS[serviceName] !== serviceKey) {
    return res.status(403).json({ error: 'Invalid service key' });
  }

  req.callingService = serviceName;
  next();
}

// Client: add service key to outgoing requests
function createServiceClient(targetUrl) {
  const axios = require('axios');
  return axios.create({
    baseURL: targetUrl,
    headers: {
      'X-Service-Key': process.env.MY_SERVICE_KEY,
      'X-Service-Name': process.env.SERVICE_NAME,
    },
    timeout: 5000,
  });
}

module.exports = { verifyServiceKey, createServiceClient };
```

---

## 🏗️ The Complete Auth Flow

```mermaid
sequenceDiagram
    participant User
    participant GW as API Gateway
    participant Auth as Auth Service
    participant Order as Order Service
    participant Payment as Payment Service

    Note over User,Payment: LOGIN FLOW
    User->>GW: POST /api/auth/login {email, password}
    GW->>Auth: Forward (public route)
    Auth->>Auth: Verify credentials, generate JWT
    Auth-->>GW: {accessToken, refreshToken}
    GW-->>User: {accessToken, refreshToken}

    Note over User,Payment: AUTHENTICATED REQUEST
    User->>GW: POST /api/orders (Bearer token)
    GW->>GW: Verify JWT (local, no network call)
    GW->>Order: Forward + x-user-id, x-user-role
    Order->>Order: Trust gateway headers
    Order->>Payment: Charge (x-service-key)
    Payment->>Payment: Verify service key
    Payment-->>Order: Payment result
    Order-->>GW: Order created
    GW-->>User: 201 Created

    Note over User,Payment: TOKEN REFRESH
    User->>GW: POST /api/auth/refresh {refreshToken}
    GW->>Auth: Forward (public route)
    Auth->>Auth: Verify refresh token
    Auth-->>User: {newAccessToken}
```

---

## 📊 Auth Strategy Summary

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(139,92,246,0.2);">
<th style="padding: 12px;">Communication</th>
<th style="padding: 12px;">Auth Method</th>
<th style="padding: 12px;">Where Verified</th>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>User → Gateway</b></td>
<td style="padding: 10px;">JWT Bearer Token</td>
<td style="padding: 10px;">API Gateway (local verification)</td>
</tr>
<tr style="background: rgba(245,158,11,0.1);">
<td style="padding: 10px;"><b>Gateway → Services</b></td>
<td style="padding: 10px;">X-User-* headers (trusted)</td>
<td style="padding: 10px;">Downstream services trust gateway</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Service → Service</b></td>
<td style="padding: 10px;">API Keys / mTLS</td>
<td style="padding: 10px;">Each service verifies caller</td>
</tr>
<tr style="background: rgba(245,158,11,0.1);">
<td style="padding: 10px;"><b>Service → External API</b></td>
<td style="padding: 10px;">API Keys (env vars)</td>
<td style="padding: 10px;">External provider</td>
</tr>
</table>

> [!info] 🗣️ Interview Answer
> "In our microservices architecture, authentication happens at the API Gateway using JWT. The gateway verifies the token locally (no network call), extracts user claims, and forwards them as trusted headers to downstream services. This means each service doesn't need to independently verify JWTs — reducing latency and coupling. For service-to-service communication, we use API keys passed in custom headers. In production, we'd use mTLS for stronger mutual authentication between services."

> [!tip] 💡 Production Tips
> - **Short-lived access tokens** (15 min) + refresh tokens (7 days)
> - **Token blacklisting** via Redis for logout/revocation
> - **RBAC** at gateway level, resource ownership checks at service level
> - **mTLS** for service mesh (Istio/Linkerd handles this transparently)
> - **Never store JWTs** in localStorage (use httpOnly cookies)

---

| [← gRPC with Node.js](05-gRPC-With-NodeJS.md) | [Dashboard](../00-Dashboard.md) |
|:--|--:|
