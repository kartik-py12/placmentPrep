# 02 — OAuth 2.0 & Single Sign-On (SSO)

> **Pre-req:** [01-JWT-Complete-Guide.md](./01-JWT-Complete-Guide.md) — JWT structure, signing, tokens.  
> **Goal:** Understand OAuth 2.0 flows, implement "Login with Google/GitHub", and learn SSO with OpenID Connect.

---

## 1 — The Problem OAuth Solves

### 1.1 — The Bad Old Days

```
ShopKart wants to access your Google Contacts for "invite friends":

❌ Before OAuth:
  ShopKart: "Give me your Google email and password"
  User: "OK... amit@gmail.com / mypassword123"
  ShopKart now has FULL access to your Google account 😱

✅ With OAuth:
  ShopKart: "Click here to grant us ONLY contact access"
  Google: "ShopKart wants to read your contacts. Allow?"
  User: "Allow"
  Google gives ShopKart a LIMITED token (contacts only, no email/drive)
```

### 1.2 — The Key Insight

> **OAuth 2.0 is about AUTHORIZATION, not authentication.**  
> It lets a third-party app access your resources WITHOUT sharing your password.  
> OpenID Connect (OIDC) adds authentication on top of OAuth.

---

## 2 — OAuth 2.0 Terminology

| Term | Real-World Analogy | ShopKart Example |
|------|-------------------|-----------------|
| **Resource Owner** | You (the user) | Amit (the customer) |
| **Client** | The app requesting access | ShopKart (our app) |
| **Authorization Server** | Issues tokens | Google's OAuth server |
| **Resource Server** | Has the protected data | Google's Contacts API |
| **Access Token** | Temporary key card | Token to read contacts |
| **Scope** | What rooms the key opens | `contacts.readonly` |
| **Redirect URI** | Where to send user back | `https://shopkart.com/callback` |
| **Authorization Code** | One-time exchange ticket | Temp code → swapped for token |

```
┌──────────┐          ┌───────────────────┐         ┌────────────┐
│ Resource  │          │  Authorization    │         │  Resource   │
│ Owner     │          │  Server (Google)  │         │  Server     │
│ (Amit)    │          │                   │         │ (Google API)│
└─────┬────┘          └────────┬──────────┘         └──────┬─────┘
      │                        │                           │
      │  Uses                  │ Issues tokens             │ Has data
      ▼                        ▼                           ▼
┌──────────┐    auth code    ┌───────────┐   access    ┌──────────┐
│  Client   │ ──────────────→│   Token   │──────────→  │ Contacts │
│ (ShopKart)│ ←──────────────│  Endpoint │             │   API    │
└──────────┘   access token  └───────────┘             └──────────┘
```

---

## 3 — OAuth 2.0 Grant Types (Flows)

### 3.1 — Overview

| Grant Type | Use Case | Security |
|-----------|---------|:---:|
| **Authorization Code** | Server-side web apps | ✅ Most secure |
| **Auth Code + PKCE** | SPAs, mobile apps | ✅ Secure for public clients |
| **Client Credentials** | Service-to-service | ✅ No user involved |
| ~~Implicit~~ | ~~SPAs (DEPRECATED)~~ | ❌ Insecure |
| ~~Password Grant~~ | ~~Trusted apps (DEPRECATED)~~ | ❌ Insecure |

---

## 4 — Authorization Code Flow (Standard — Server-Side Apps)

The most common and secure flow. Used by ShopKart's backend.

### 4.1 — The Flow

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant S as ShopKart (Backend)
    participant G as Google (Auth Server)

    U->>S: Click "Login with Google"
    S-->>U: Redirect to Google

    U->>G: https://accounts.google.com/o/oauth2/auth?<br/>client_id=X&redirect_uri=Y&scope=openid+email&<br/>response_type=code&state=random123
    G-->>U: Show "Allow ShopKart?" consent screen
    U->>G: "Allow"
    G-->>U: Redirect to https://shopkart.com/callback?code=AUTH_CODE&state=random123

    U->>S: GET /callback?code=AUTH_CODE&state=random123
    S->>G: POST /token {code=AUTH_CODE, client_id, client_secret}
    G-->>S: {access_token, id_token, refresh_token}
    S->>S: Verify id_token → get user info
    S-->>U: Set session cookie → redirect to dashboard
```

### 4.2 — Step-by-Step Implementation

**Step 1: Register Your App**

```
Go to console.cloud.google.com:
  - Create OAuth 2.0 credentials
  - Get: CLIENT_ID and CLIENT_SECRET
  - Set redirect URI: https://shopkart.com/auth/google/callback
```

**Step 2: Redirect to Google**

```js
const crypto = require('crypto');

// Generate and store state for CSRF protection
app.get('/auth/google', (req, res) => {
  const state = crypto.randomBytes(16).toString('hex');
  req.session.oauthState = state;  // Store for verification

  const params = new URLSearchParams({
    client_id: process.env.GOOGLE_CLIENT_ID,
    redirect_uri: 'https://shopkart.com/auth/google/callback',
    response_type: 'code',
    scope: 'openid email profile',
    state: state,                     // CSRF protection
    access_type: 'offline',           // Get refresh token
    prompt: 'consent'                 // Always show consent screen
  });

  res.redirect(`https://accounts.google.com/o/oauth2/v2/auth?${params}`);
});
```

**Step 3: Handle the Callback**

```js
app.get('/auth/google/callback', async (req, res) => {
  const { code, state, error } = req.query;

  // Check for errors
  if (error) {
    return res.redirect('/login?error=oauth_denied');
  }

  // Verify state (CSRF protection)
  if (state !== req.session.oauthState) {
    return res.status(403).json({ error: 'State mismatch — possible CSRF' });
  }

  try {
    // Step 3a: Exchange code for tokens
    const tokenResponse = await fetch('https://oauth2.googleapis.com/token', {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams({
        code,
        client_id: process.env.GOOGLE_CLIENT_ID,
        client_secret: process.env.GOOGLE_CLIENT_SECRET,
        redirect_uri: 'https://shopkart.com/auth/google/callback',
        grant_type: 'authorization_code'
      })
    });

    const tokens = await tokenResponse.json();
    // tokens = { access_token, id_token, refresh_token, expires_in }

    // Step 3b: Verify ID token and get user info
    const jwt = require('jsonwebtoken');
    const userInfo = jwt.decode(tokens.id_token);
    // { sub: "google-user-id", email: "amit@gmail.com", name: "Amit", picture: "..." }

    // Step 3c: Find or create user in our DB
    let user = await db.findUserByGoogleId(userInfo.sub);
    if (!user) {
      user = await db.createUser({
        google_id: userInfo.sub,
        email: userInfo.email,
        name: userInfo.name,
        avatar: userInfo.picture
      });
    }

    // Step 3d: Create our own session/JWT
    const ourToken = generateToken(user);
    
    // Set cookie and redirect to dashboard
    res.cookie('access_token', ourToken, { httpOnly: true, secure: true });
    res.redirect('/dashboard');
    
  } catch (err) {
    console.error('OAuth error:', err);
    res.redirect('/login?error=oauth_failed');
  }
});
```

---

## 5 — PKCE (Proof Key for Code Exchange)

For **public clients** (SPAs, mobile apps) that can't keep a `client_secret`.

### 5.1 — Why PKCE?

```
Problem: SPAs can't hide client_secret (it's in browser JS)
Problem: If someone intercepts the authorization code → they can exchange it

PKCE adds a challenge/verifier:
1. Client generates a random "code_verifier"
2. Sends hash of it as "code_challenge" with auth request
3. When exchanging code, sends original "code_verifier"
4. Auth server verifies hash matches → proves it's the same client
```

### 5.2 — PKCE Flow

```js
const crypto = require('crypto');

// Generate PKCE pair
function generatePKCE() {
  // Random 43-128 character string
  const codeVerifier = crypto.randomBytes(32)
    .toString('base64url');
  
  // SHA256 hash of verifier
  const codeChallenge = crypto
    .createHash('sha256')
    .update(codeVerifier)
    .digest('base64url');

  return { codeVerifier, codeChallenge };
}

// Step 1: Authorization request (includes challenge)
app.get('/auth/google', (req, res) => {
  const { codeVerifier, codeChallenge } = generatePKCE();
  req.session.codeVerifier = codeVerifier;  // Store for later

  const params = new URLSearchParams({
    client_id: process.env.GOOGLE_CLIENT_ID,
    redirect_uri: 'https://shopkart.com/auth/google/callback',
    response_type: 'code',
    scope: 'openid email profile',
    code_challenge: codeChallenge,           // 🔑 PKCE
    code_challenge_method: 'S256',           // SHA-256
    state: crypto.randomBytes(16).toString('hex')
  });

  res.redirect(`https://accounts.google.com/o/oauth2/v2/auth?${params}`);
});

// Step 2: Token exchange (includes verifier)
app.get('/auth/google/callback', async (req, res) => {
  const tokenResponse = await fetch('https://oauth2.googleapis.com/token', {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({
      code: req.query.code,
      client_id: process.env.GOOGLE_CLIENT_ID,
      redirect_uri: 'https://shopkart.com/auth/google/callback',
      grant_type: 'authorization_code',
      code_verifier: req.session.codeVerifier  // 🔑 Original verifier
    })
  });
  // Google hashes code_verifier and compares with code_challenge
  // If they match → legitimate client
});
```

---

## 6 — Client Credentials Flow (Service-to-Service)

No user involved. Service authenticates itself.

```mermaid
sequenceDiagram
    participant S as Order Service
    participant A as Auth Server
    participant I as Inventory Service

    S->>A: POST /token {client_id, client_secret, grant_type=client_credentials}
    A-->>S: {access_token, expires_in}
    S->>I: GET /api/stock?product=42<br/>Authorization: Bearer access_token
    I->>I: Verify token
    I-->>S: {stock: 150}
```

```js
// Service authenticates itself (no user)
async function getServiceToken() {
  const response = await fetch('https://auth.shopkart.com/token', {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({
      grant_type: 'client_credentials',
      client_id: process.env.SERVICE_CLIENT_ID,
      client_secret: process.env.SERVICE_CLIENT_SECRET,
      scope: 'inventory.read'
    })
  });
  
  return response.json();
  // { access_token: "...", expires_in: 3600 }
}
```

---

## 7 — OpenID Connect (OIDC)

### 7.1 — OAuth 2.0 vs OIDC

```
OAuth 2.0 = AUTHORIZATION ("what can this app do?")
  → Gives access_token to access APIs

OpenID Connect = AUTHENTICATION ("who is this user?") 
  → Adds id_token (JWT with user identity)
  → Built ON TOP of OAuth 2.0
```

| Feature | OAuth 2.0 | OpenID Connect |
|---------|:---:|:---:|
| Purpose | Authorization | Authentication + Authorization |
| Gives you | access_token | access_token + **id_token** |
| User identity | Must call `/userinfo` API | **In the id_token itself** |
| Scope | Custom (e.g., `contacts.read`) | `openid`, `profile`, `email` |
| Standard claims | None | sub, name, email, picture, etc. |

### 7.2 — ID Token

```json
// Decoded id_token (JWT)
{
  "iss": "https://accounts.google.com",     // Issuer
  "sub": "10223456789",                      // Unique user ID at Google
  "aud": "your-client-id.apps.google.com",   // Your app
  "email": "amit@gmail.com",
  "email_verified": true,
  "name": "Amit Kumar",
  "picture": "https://lh3.google.com/...",
  "iat": 1700000000,
  "exp": 1700003600
}
```

The `scope: 'openid email profile'` in your auth request triggers OIDC.

---

## 8 — Single Sign-On (SSO)

### 8.1 — What is SSO?

```
Without SSO:
  Login to Gmail     → enter password
  Login to YouTube   → enter password AGAIN
  Login to Google Drive → enter password AGAIN

With SSO:
  Login to Gmail → enter password ONCE
  Go to YouTube  → already logged in! ✅
  Go to Drive    → already logged in! ✅
```

### 8.2 — How SSO Works

```mermaid
sequenceDiagram
    participant U as User
    participant A as App 1 (ShopKart)
    participant B as App 2 (ShopKart Admin)
    participant IDP as Identity Provider

    U->>A: Visit ShopKart
    A->>IDP: Redirect to login
    U->>IDP: Login (email + password)
    IDP-->>IDP: Create SSO session (cookie on IDP domain)
    IDP-->>A: Auth code → tokens
    A-->>U: Logged in to ShopKart ✅

    Note over U,IDP: Later...

    U->>B: Visit ShopKart Admin
    B->>IDP: Redirect to login
    IDP-->>IDP: SSO session exists! No login needed
    IDP-->>B: Auth code → tokens (automatically)
    B-->>U: Logged in to Admin ✅ (no password entered!)
```

### 8.3 — SSO in Enterprise (SAML vs OIDC)

| Feature | SAML 2.0 | OpenID Connect |
|---------|:---:|:---:|
| **Format** | XML | JSON/JWT |
| **Year** | 2005 | 2014 |
| **Complexity** | High (XML signing) | Low (JWT) |
| **Used by** | Enterprise (Okta, ADFS) | Modern apps (Google, GitHub) |
| **Mobile-friendly** | ❌ XML is heavy | ✅ JSON is lightweight |
| **Recommendation** | Legacy enterprise | **New projects** |

---

## 9 — GitHub OAuth Implementation (Complete)

### 9.1 — Setup

```
1. Go to github.com/settings/applications/new
2. Set callback URL: http://localhost:3000/auth/github/callback
3. Get: CLIENT_ID and CLIENT_SECRET
```

### 9.2 — Full Implementation

```js
const express = require('express');
const crypto = require('crypto');
const jwt = require('jsonwebtoken');

const app = express();

const GITHUB_CLIENT_ID = process.env.GITHUB_CLIENT_ID;
const GITHUB_CLIENT_SECRET = process.env.GITHUB_CLIENT_SECRET;

// Step 1: Redirect to GitHub
app.get('/auth/github', (req, res) => {
  const state = crypto.randomBytes(16).toString('hex');
  // Store state in session or Redis for CSRF verification
  
  const params = new URLSearchParams({
    client_id: GITHUB_CLIENT_ID,
    redirect_uri: 'http://localhost:3000/auth/github/callback',
    scope: 'read:user user:email',
    state
  });

  res.redirect(`https://github.com/login/oauth/authorize?${params}`);
});

// Step 2: Handle callback
app.get('/auth/github/callback', async (req, res) => {
  const { code, state } = req.query;
  // Verify state matches stored value

  try {
    // Exchange code for access token
    const tokenRes = await fetch('https://github.com/login/oauth/access_token', {
      method: 'POST',
      headers: { 
        'Content-Type': 'application/json',
        'Accept': 'application/json'
      },
      body: JSON.stringify({
        client_id: GITHUB_CLIENT_ID,
        client_secret: GITHUB_CLIENT_SECRET,
        code
      })
    });
    const { access_token } = await tokenRes.json();

    // Fetch user profile
    const userRes = await fetch('https://api.github.com/user', {
      headers: { Authorization: `Bearer ${access_token}` }
    });
    const githubUser = await userRes.json();
    // { id: 12345, login: "amitk", name: "Amit Kumar", avatar_url: "..." }

    // Fetch email (might be private)
    const emailRes = await fetch('https://api.github.com/user/emails', {
      headers: { Authorization: `Bearer ${access_token}` }
    });
    const emails = await emailRes.json();
    const primaryEmail = emails.find(e => e.primary)?.email;

    // Find or create user in our DB
    let user = await db.findByGithubId(githubUser.id);
    if (!user) {
      user = await db.createUser({
        github_id: githubUser.id,
        username: githubUser.login,
        email: primaryEmail,
        avatar: githubUser.avatar_url
      });
    }

    // Issue our own JWT
    const token = jwt.sign(
      { userId: user.id, role: user.role },
      process.env.JWT_SECRET,
      { expiresIn: '15m' }
    );

    res.cookie('access_token', token, { httpOnly: true, secure: true });
    res.redirect('/dashboard');

  } catch (err) {
    console.error('GitHub OAuth error:', err);
    res.redirect('/login?error=github_failed');
  }
});

app.listen(3000);
```

---

## 10 — Passport.js (Simplified OAuth)

If manual OAuth feels verbose, **Passport.js** handles the plumbing.

```js
const passport = require('passport');
const GoogleStrategy = require('passport-google-oauth20').Strategy;

passport.use(new GoogleStrategy({
  clientID: process.env.GOOGLE_CLIENT_ID,
  clientSecret: process.env.GOOGLE_CLIENT_SECRET,
  callbackURL: '/auth/google/callback'
}, async (accessToken, refreshToken, profile, done) => {
  // profile = { id, displayName, emails, photos }
  let user = await db.findByGoogleId(profile.id);
  if (!user) {
    user = await db.createUser({
      google_id: profile.id,
      name: profile.displayName,
      email: profile.emails[0].value,
      avatar: profile.photos[0].value
    });
  }
  done(null, user);
}));

// Routes
app.get('/auth/google', passport.authenticate('google', {
  scope: ['openid', 'email', 'profile']
}));

app.get('/auth/google/callback',
  passport.authenticate('google', { failureRedirect: '/login' }),
  (req, res) => {
    // req.user is available (set by done(null, user))
    const token = generateToken(req.user);
    res.cookie('access_token', token, { httpOnly: true });
    res.redirect('/dashboard');
  }
);
```

---

## 11 — OAuth in ShopKart Architecture

```
┌─────────────┐     ┌──────────────┐     ┌──────────────────┐
│   Browser    │     │  API Gateway  │     │  Auth Service     │
│              │────→│              │────→│                   │
│ Login with   │     │ /auth/google │     │ - OAuth flows     │
│ Google       │     │ /auth/github │     │ - Token issuance  │
│              │     │              │     │ - User management │
└─────────────┘     └──────┬───────┘     └──────────────────┘
                           │
                    JWT in cookie
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │  Order   │ │ Inventory│ │ Payment  │
        │ Service  │ │ Service  │ │ Service  │
        │          │ │          │ │          │
        │ Verify   │ │ Verify   │ │ Verify   │
        │ JWT with │ │ JWT with │ │ JWT with │
        │ PUBLIC   │ │ PUBLIC   │ │ PUBLIC   │
        │ KEY only │ │ KEY only │ │ KEY only │
        └──────────┘ └──────────┘ └──────────┘
```

**Key design decisions:**
- Auth Service signs JWT with **private key** (RS256)
- All other services verify with **public key** (no secret sharing)
- OAuth is only in Auth Service — other services don't know/care about Google/GitHub
- API Gateway passes JWT in cookie/header to internal services

---

## 12 — Interview Quick-Fire

<table><tr><td style="background:#f59e0b30; padding:12px;">

**Q: What is OAuth 2.0?**  
A delegation protocol that lets apps access user resources without passwords. Uses authorization codes exchanged for access tokens with limited scopes.

**Q: OAuth vs OpenID Connect?**  
OAuth = authorization (what can the app do). OIDC = authentication + authorization (who is the user). OIDC adds an id_token (JWT with user identity) on top of OAuth.

**Q: What is PKCE and why?**  
Proof Key for Code Exchange. Prevents authorization code interception for public clients (SPAs, mobile) that can't store a client_secret. Client sends a challenge, proves knowledge of verifier when exchanging code.

**Q: Authorization Code vs Implicit flow?**  
Auth Code exchanges a code for tokens server-side (secure). Implicit sends tokens directly in URL (insecure, DEPRECATED). Always use Auth Code + PKCE.

**Q: How does SSO work?**  
User logs in once at Identity Provider (IDP). IDP creates a session. When user visits another app, app redirects to IDP, IDP sees existing session → auto-returns tokens without login.

**Q: Client Credentials flow — when?**  
Service-to-service communication without a user. Service authenticates with its own client_id/secret to get a token for calling other services.

</td></tr></table>

---

## Self-Check

- [ ] I can explain why OAuth 2.0 exists and what problem it solves
- [ ] I know the OAuth terminology (resource owner, client, auth server, etc.)
- [ ] I can implement the Authorization Code flow step by step
- [ ] I understand PKCE and when it's needed
- [ ] I know the Client Credentials flow for service-to-service
- [ ] I can explain OAuth 2.0 vs OpenID Connect
- [ ] I understand SSO and how it works with an Identity Provider
- [ ] I can implement Google/GitHub OAuth in Node.js
- [ ] I know how OAuth fits in a microservices architecture (RS256, public keys)

---

**Next →** [03-Auth-In-Distributed-Systems.md](./03-Auth-In-Distributed-Systems.md) — Token propagation, API gateway auth, service mesh security, and production patterns
