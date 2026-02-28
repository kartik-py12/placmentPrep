# 01 — JWT Complete Guide

> **Pre-req:** [00-Authentication-Fundamentals.md](./00-Authentication-Fundamentals.md) — sessions, cookies, hashing.  
> **Goal:** Master JWT structure, signing, verification, access/refresh token pattern, and secure storage.

---

## 1 — What is JWT?

**JWT** (JSON Web Token, pronounced "jot") is a compact, URL-safe token that carries claims (data) and a cryptographic signature.

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjQyLCJyb2xlIjoiYWRtaW4iLCJpYXQiOjE3MDAwMDAwMDAsImV4cCI6MTcwMDAwMzYwMH0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

This is **one string** with three parts separated by dots:

```
HEADER.PAYLOAD.SIGNATURE
  ↑        ↑        ↑
 How     What     Proof
 it's   the data  it hasn't
 signed   is     been tampered
```

---

## 2 — JWT Structure (Decode It!)

### 2.1 — Header

```json
{
  "alg": "HS256",    // Algorithm: HMAC SHA-256
  "typ": "JWT"       // Token type
}
```

Base64URL-encoded → `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9`

### 2.2 — Payload (Claims)

```json
{
  "userId": 42,           // Custom claim
  "role": "admin",        // Custom claim
  "email": "amit@shop.com", // Custom claim
  "iat": 1700000000,      // Issued At (standard)
  "exp": 1700003600,      // Expires At (standard) — 1 hour later
  "iss": "shopkart-auth", // Issuer (standard)
  "sub": "42",            // Subject = user ID (standard)
  "aud": "shopkart-api"   // Audience (standard)
}
```

Base64URL-encoded → `eyJ1c2VySWQiOjQyLCJyb2xlIjoiYWRtaW4i...`

### 2.3 — Standard Claims

| Claim | Name | Purpose |
|-------|------|---------|
| `iss` | Issuer | Who created the token ("shopkart-auth") |
| `sub` | Subject | Who the token is about (user ID) |
| `aud` | Audience | Who the token is for ("shopkart-api") |
| `exp` | Expiration | When the token expires (Unix timestamp) |
| `iat` | Issued At | When the token was created |
| `nbf` | Not Before | Token not valid before this time |
| `jti` | JWT ID | Unique token identifier (for revocation) |

### 2.4 — Signature

```
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret_key
)
```

The signature proves:
1. **Integrity** — payload wasn't modified
2. **Authenticity** — only someone with the secret could create it

<table><tr><td style="background:#ef444430; padding:12px;">
<strong>🔴 JWT is NOT encrypted!</strong><br/>
Anyone can decode and read the payload (it's just Base64). The signature only proves it wasn't <strong>tampered</strong> with. <strong>Never put sensitive data</strong> (passwords, credit cards) in the payload.
</td></tr></table>

---

## 3 — Signing Algorithms

### 3.1 — Symmetric (HMAC) — Same Key to Sign and Verify

```
Auth Server: sign(payload, SECRET) → token
API Server:  verify(token, SECRET) → payload

Both servers need the SAME secret key.
```

| Algorithm | Key Size | Speed | Use Case |
|-----------|:---:|:---:|---------|
| HS256 | 256-bit | Fast | Single service or services you fully control |
| HS384 | 384-bit | Fast | Same |
| HS512 | 512-bit | Fast | Same, more secure |

### 3.2 — Asymmetric (RSA/ECDSA) — Different Keys to Sign and Verify

```
Auth Server: sign(payload, PRIVATE_KEY) → token     ← Only auth server has this
API Server:  verify(token, PUBLIC_KEY)  → payload    ← Anyone can have this

Private key = kept secret (signs)
Public key = shared freely (verifies)
```

| Algorithm | Key Size | Speed | Use Case |
|-----------|:---:|:---:|---------|
| RS256 | 2048-bit RSA | Slower | **Microservices** — services only need public key |
| RS384 | 2048-bit RSA | Slower | Same |
| RS512 | 4096-bit RSA | Slowest | Maximum security |
| ES256 | 256-bit ECDSA | Fast | Modern alternative to RSA |

### 3.3 — Which to Choose?

<table>
<tr><td style="background:#22c55e20; padding:12px;">
<strong>✅ Monolith / Single Service:</strong> HS256<br/>
Simple, fast, one server signs and verifies.
</td></tr>
<tr><td style="background:#3b82f620; padding:12px;">
<strong>✅ Microservices:</strong> RS256 or ES256<br/>
Auth service signs with private key. All other services verify with public key. No secret sharing needed.
</td></tr>
</table>

---

## 4 — Implementation (Node.js)

### 4.1 — Basic JWT with jsonwebtoken

```js
const jwt = require('jsonwebtoken');

const SECRET = 'your-very-long-secret-key-at-least-32-chars';

// CREATE TOKEN
function generateToken(user) {
  const payload = {
    userId: user.id,
    email: user.email,
    role: user.role
  };

  return jwt.sign(payload, SECRET, {
    expiresIn: '1h',        // Expires in 1 hour
    issuer: 'shopkart-auth',
    subject: user.id.toString(),
    audience: 'shopkart-api'
  });
}

// VERIFY TOKEN
function verifyToken(token) {
  try {
    const decoded = jwt.verify(token, SECRET, {
      issuer: 'shopkart-auth',      // Must match
      audience: 'shopkart-api',     // Must match
    });
    return decoded;
    // { userId: 42, email: "amit@shop.com", role: "admin", iat: ..., exp: ... }
  } catch (err) {
    if (err.name === 'TokenExpiredError') {
      throw new Error('Token has expired');
    }
    if (err.name === 'JsonWebTokenError') {
      throw new Error('Invalid token');
    }
    throw err;
  }
}
```

### 4.2 — Auth Middleware (Express)

```js
function authMiddleware(req, res, next) {
  const authHeader = req.headers.authorization;
  
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Missing or invalid Authorization header' });
  }

  const token = authHeader.split(' ')[1];  // "Bearer <token>" → "<token>"

  try {
    const decoded = verifyToken(token);
    req.user = decoded;  // Attach user info to request
    next();
  } catch (err) {
    return res.status(401).json({ error: err.message });
  }
}

// Role-based authorization middleware
function requireRole(...roles) {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Insufficient permissions' });
    }
    next();
  };
}

// Usage
app.get('/api/profile', authMiddleware, (req, res) => {
  // req.user is available here
  res.json({ user: req.user });
});

app.delete('/api/users/:id', authMiddleware, requireRole('admin'), (req, res) => {
  // Only admins can reach here
});
```

### 4.3 — Complete Login Flow

```js
const express = require('express');
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');

const app = express();
app.use(express.json());

const SECRET = process.env.JWT_SECRET;
const REFRESH_SECRET = process.env.JWT_REFRESH_SECRET;

// LOGIN
app.post('/auth/login', async (req, res) => {
  const { email, password } = req.body;
  
  // 1. Find user
  const user = await db.findUserByEmail(email);
  if (!user) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  // 2. Verify password
  const valid = await bcrypt.compare(password, user.password_hash);
  if (!valid) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  // 3. Generate tokens
  const accessToken = jwt.sign(
    { userId: user.id, role: user.role },
    SECRET,
    { expiresIn: '15m' }  // Short-lived!
  );

  const refreshToken = jwt.sign(
    { userId: user.id, tokenVersion: user.token_version },
    REFRESH_SECRET,
    { expiresIn: '7d' }   // Long-lived
  );

  // 4. Store refresh token (for revocation)
  await db.saveRefreshToken(user.id, refreshToken);

  // 5. Send tokens
  res.json({
    accessToken,
    refreshToken,
    expiresIn: 900  // 15 minutes in seconds
  });
});
```

---

## 5 — Access Token + Refresh Token Pattern

### 5.1 — Why Two Tokens?

```
Problem: Short-lived tokens → user logs in every 15 minutes (terrible UX)
Problem: Long-lived tokens → if stolen, attacker has access for days

Solution: Use BOTH!
  Access Token:  short-lived (15 min), used for API calls
  Refresh Token: long-lived (7 days), used ONLY to get new access tokens
```

### 5.2 — The Complete Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Auth Service
    participant API as API Service

    C->>A: POST /login {email, password}
    A-->>C: {accessToken (15m), refreshToken (7d)}

    Note over C,API: Normal API calls (0-15 min)
    C->>API: GET /orders (Bearer accessToken)
    API->>API: Verify token locally
    API-->>C: 200 OK + data

    Note over C,API: Access token expires (after 15 min)
    C->>API: GET /orders (Bearer expired_accessToken)
    API-->>C: 401 Token Expired

    Note over C,A: Client silently refreshes
    C->>A: POST /auth/refresh {refreshToken}
    A->>A: Verify refresh token
    A-->>C: {NEW accessToken (15m), NEW refreshToken (7d)}

    C->>API: GET /orders (Bearer new_accessToken)
    API-->>C: 200 OK + data
```

### 5.3 — Refresh Token Endpoint

```js
app.post('/auth/refresh', async (req, res) => {
  const { refreshToken } = req.body;
  
  if (!refreshToken) {
    return res.status(401).json({ error: 'Refresh token required' });
  }

  try {
    // 1. Verify refresh token
    const decoded = jwt.verify(refreshToken, REFRESH_SECRET);
    
    // 2. Check if token is still valid in DB (not revoked)
    const storedToken = await db.findRefreshToken(decoded.userId, refreshToken);
    if (!storedToken) {
      return res.status(401).json({ error: 'Refresh token revoked' });
    }

    // 3. Check token version (for "logout everywhere")
    const user = await db.findUserById(decoded.userId);
    if (decoded.tokenVersion !== user.token_version) {
      return res.status(401).json({ error: 'Token version mismatch' });
    }

    // 4. Generate new token pair (Token Rotation)
    const newAccessToken = jwt.sign(
      { userId: user.id, role: user.role },
      SECRET,
      { expiresIn: '15m' }
    );

    const newRefreshToken = jwt.sign(
      { userId: user.id, tokenVersion: user.token_version },
      REFRESH_SECRET,
      { expiresIn: '7d' }
    );

    // 5. Replace old refresh token with new one
    await db.deleteRefreshToken(refreshToken);
    await db.saveRefreshToken(user.id, newRefreshToken);

    res.json({
      accessToken: newAccessToken,
      refreshToken: newRefreshToken,
      expiresIn: 900
    });
  } catch (err) {
    return res.status(401).json({ error: 'Invalid refresh token' });
  }
});
```

### 5.4 — Token Rotation (Security Feature)

```
Without rotation:
  Refresh token is the same for 7 days
  If stolen → attacker can refresh forever

With rotation:
  Each refresh generates a NEW refresh token
  Old one is deleted
  If attacker uses stolen token → it's already been rotated
  → Fails → triggers security alert
```

---

## 6 — Logout and Token Revocation

### 6.1 — The JWT Revocation Problem

> JWTs are **stateless** — once issued, they're valid until expiry. You can't "delete" a JWT like you delete a session.

### 6.2 — Solution 1: Token Blacklist (Redis)

```js
const Redis = require('ioredis');
const redis = new Redis();

// LOGOUT — blacklist the token
app.post('/auth/logout', authMiddleware, async (req, res) => {
  const token = req.headers.authorization.split(' ')[1];
  const decoded = jwt.decode(token);
  
  // Calculate remaining TTL
  const ttl = decoded.exp - Math.floor(Date.now() / 1000);
  
  // Add to blacklist (expires when token would naturally expire)
  await redis.set(`blacklist:${token}`, 'true', 'EX', ttl);
  
  // Also delete refresh token
  await db.deleteRefreshTokensForUser(req.user.userId);

  res.json({ message: 'Logged out' });
});

// Modified auth middleware — check blacklist
function authMiddleware(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: 'No token' });

  // Check blacklist
  const isBlacklisted = await redis.get(`blacklist:${token}`);
  if (isBlacklisted) {
    return res.status(401).json({ error: 'Token has been revoked' });
  }

  try {
    req.user = jwt.verify(token, SECRET);
    next();
  } catch (err) {
    return res.status(401).json({ error: 'Invalid token' });
  }
}
```

### 6.3 — Solution 2: Token Version (Logout Everywhere)

```js
// User table has a token_version column (default: 0)

// "Logout everywhere" — increment version
app.post('/auth/logout-all', authMiddleware, async (req, res) => {
  await db.query(
    'UPDATE users SET token_version = token_version + 1 WHERE id = $1',
    [req.user.userId]
  );
  res.json({ message: 'Logged out from all devices' });
});

// In auth middleware: check token_version matches
// Tokens signed with old version will fail
```

---

## 7 — Where to Store Tokens (Client-Side)

| Storage | XSS Safe? | CSRF Safe? | Survives Refresh? | Recommendation |
|---------|:---:|:---:|:---:|:---:|
| `localStorage` | ❌ JS can read | ✅ Not auto-sent | ✅ Yes | ❌ Avoid |
| `sessionStorage` | ❌ JS can read | ✅ Not auto-sent | ❌ No | ❌ Avoid |
| **HttpOnly Cookie** | **✅ JS can't read** | ❌ Auto-sent | **✅ Yes** | **✅ Best for web** |
| **Memory (variable)** | **✅ No persistence** | **✅ Not auto-sent** | ❌ No | **✅ Good + refresh** |

### 7.1 — Best Practice: HttpOnly Cookie for Web

```js
// Server: Send token as HttpOnly cookie
app.post('/auth/login', async (req, res) => {
  const accessToken = generateAccessToken(user);
  const refreshToken = generateRefreshToken(user);

  // Access token in HttpOnly cookie
  res.cookie('access_token', accessToken, {
    httpOnly: true,     // Can't be read by JavaScript
    secure: true,       // HTTPS only
    sameSite: 'strict', // CSRF protection
    maxAge: 15 * 60 * 1000  // 15 minutes
  });

  // Refresh token in HttpOnly cookie
  res.cookie('refresh_token', refreshToken, {
    httpOnly: true,
    secure: true,
    sameSite: 'strict',
    path: '/auth/refresh',  // Only sent to refresh endpoint!
    maxAge: 7 * 24 * 60 * 60 * 1000  // 7 days
  });

  res.json({ message: 'Logged in', expiresIn: 900 });
});
```

### 7.2 — For Mobile/API Clients

```
Mobile apps don't have cookies → store in secure storage:
  iOS:     Keychain
  Android: EncryptedSharedPreferences / Keystore
  
Send as: Authorization: Bearer <token>
```

---

## 8 — JWT Security Checklist

<table><tr><td style="background:#22c55e20; padding:16px;">
<strong>✅ Production JWT Checklist</strong>

<strong>Token Creation:</strong>
- [ ] Use strong secret (32+ characters, randomly generated)
- [ ] Short access token expiry (15-30 minutes)
- [ ] Include only necessary claims (minimize payload)
- [ ] Set <code>iss</code>, <code>aud</code>, <code>sub</code> standard claims
- [ ] Use RS256/ES256 for microservices

<strong>Token Verification:</strong>
- [ ] Always verify <code>exp</code> (expiration)
- [ ] Verify <code>iss</code> and <code>aud</code> claims
- [ ] Check algorithm matches expected (<code>alg</code> header attack prevention)
- [ ] Validate token structure before processing

<strong>Storage & Transport:</strong>
- [ ] HTTPS only (never send tokens over HTTP)
- [ ] HttpOnly cookies for web (not localStorage)
- [ ] Secure storage for mobile (Keychain/Keystore)
- [ ] Never log tokens

<strong>Revocation:</strong>
- [ ] Implement refresh token rotation
- [ ] Token blacklist (Redis) for forced logout
- [ ] Token version for "logout everywhere"
- [ ] Delete refresh tokens on logout
</td></tr></table>

---

## 9 — Common JWT Attacks and Defenses

### 9.1 — Algorithm None Attack

```
Attacker modifies header to: {"alg": "none"}
Then sends token without signature → server accepts!

Defense: ALWAYS specify allowed algorithms:
jwt.verify(token, SECRET, { algorithms: ['HS256'] });
// Rejects any token not using HS256
```

### 9.2 — Algorithm Confusion Attack

```
Server uses RS256 (asymmetric: private to sign, public to verify)
Attacker:
  1. Gets the PUBLIC key (it's public!)
  2. Signs a new token using PUBLIC key with HS256 (symmetric)
  3. Server verifies with PUBLIC key using HS256 → PASSES!

Defense: Always specify allowed algorithms explicitly
jwt.verify(token, PUBLIC_KEY, { algorithms: ['RS256'] });
```

### 9.3 — Weak Secrets

```
❌ SECRET = "secret"            → crackable in seconds
❌ SECRET = "shopkart123"       → dictionary attack
✅ SECRET = crypto.randomBytes(64).toString('hex')  → uncrackable
```

---

## 10 — Interview Quick-Fire

<table><tr><td style="background:#f59e0b30; padding:12px;">

**Q: What are the 3 parts of a JWT?**  
Header (algorithm + type), Payload (claims/data), Signature (HMAC/RSA proof of integrity). Separated by dots: `header.payload.signature`.

**Q: Is JWT encrypted?**  
No! JWT is signed, not encrypted. Anyone can decode the payload. Signature only proves it hasn't been tampered with. For encryption, use JWE (JSON Web Encryption).

**Q: Why use refresh tokens?**  
Access tokens are short-lived (15 min) for security. Refresh tokens (7 days) avoid forcing re-login. If access token is stolen, damage is limited to 15 minutes.

**Q: How do you revoke a JWT?**  
1) Token blacklist in Redis. 2) Short expiry + refresh tokens. 3) Token version in DB (increment to invalidate all). JWTs are inherently irrevocable — these are workarounds.

**Q: HS256 vs RS256?**  
HS256 = symmetric (same key signs and verifies), simple, for single service. RS256 = asymmetric (private key signs, public key verifies), for microservices where only auth service should sign.

**Q: Where to store JWT on the client?**  
Web: HttpOnly Secure cookie (not localStorage — XSS vulnerable). Mobile: platform secure storage (iOS Keychain, Android Keystore). Never in plain storage.

</td></tr></table>

---

## Self-Check

- [ ] I can decode a JWT and explain each part
- [ ] I know the standard claims (iss, sub, aud, exp, iat, jti)
- [ ] I understand symmetric (HS256) vs asymmetric (RS256) signing
- [ ] I can implement JWT login/verify in Express
- [ ] I can build the access + refresh token pattern
- [ ] I understand token rotation and why it matters
- [ ] I know how to handle logout/revocation (blacklist, token version)
- [ ] I can explain where to store tokens on web vs mobile
- [ ] I know the common JWT attacks and defenses

---

**Next →** [02-OAuth2-And-SSO.md](./02-OAuth2-And-SSO.md) — "Login with Google/GitHub", OAuth2 flows, and Single Sign-On
