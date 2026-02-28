# 🔐 Authentication & Security

> [!danger] **Auth is asked in EVERY backend interview. Know the JWT flow cold.**

---

## 1. JWT Authentication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant DB as Database
    
    C->>S: POST /api/auth/register {name, email, password}
    S->>S: Hash password (bcrypt)
    S->>DB: Save user
    S->>S: Generate JWT
    S->>C: 201 {token, user}
    
    Note over C: Store token (localStorage / httpOnly cookie)
    
    C->>S: GET /api/users (Authorization: Bearer <token>)
    S->>S: Verify JWT
    S->>DB: Fetch data
    S->>C: 200 {data}
    
    C->>S: GET /api/users (expired/invalid token)
    S->>C: 401 Unauthorized
```

---

## 2. Complete Auth Implementation

### Register
```javascript
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");

const register = async (req, res) => {
    const { name, email, password } = req.body;
    
    // Check if user exists
    const existing = await User.findOne({ email });
    if (existing) return res.status(409).json({ error: "Email already registered" });
    
    // Create user (password hashed in pre-save hook)
    const user = await User.create({ name, email, password });
    
    // Generate token
    const token = jwt.sign(
        { id: user._id, role: user.role },
        process.env.JWT_SECRET,
        { expiresIn: "7d" }
    );
    
    res.status(201).json({
        status: "success",
        data: { token, user: { id: user._id, name, email, role: user.role } },
    });
};
```

### Login
```javascript
const login = async (req, res) => {
    const { email, password } = req.body;
    
    // Find user with password field
    const user = await User.findOne({ email }).select("+password");
    if (!user || !(await user.comparePassword(password))) {
        return res.status(401).json({ error: "Invalid email or password" });
    }
    
    const token = jwt.sign(
        { id: user._id, role: user.role },
        process.env.JWT_SECRET,
        { expiresIn: "7d" }
    );
    
    res.json({ status: "success", data: { token } });
};
```

### Auth Middleware
```javascript
const protect = async (req, res, next) => {
    // 1. Get token
    const authHeader = req.headers.authorization;
    if (!authHeader || !authHeader.startsWith("Bearer ")) {
        return res.status(401).json({ error: "No token provided" });
    }
    const token = authHeader.split(" ")[1];
    
    // 2. Verify
    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        
        // 3. Check if user still exists
        const user = await User.findById(decoded.id);
        if (!user) return res.status(401).json({ error: "User no longer exists" });
        
        req.user = user;
        next();
    } catch (err) {
        return res.status(401).json({ error: "Invalid or expired token" });
    }
};

// Role-based authorization
const authorize = (...roles) => (req, res, next) => {
    if (!roles.includes(req.user.role)) {
        return res.status(403).json({ error: "Not authorized for this action" });
    }
    next();
};

// Usage
app.get("/api/admin", protect, authorize("admin"), adminController);
```

---

## 3. Password Hashing (bcrypt)

```javascript
const bcrypt = require("bcrypt");

// Hash
const salt = await bcrypt.genSalt(12);
const hashed = await bcrypt.hash("mypassword", salt);
// or shorthand:
const hashed = await bcrypt.hash("mypassword", 12);

// Compare
const isMatch = await bcrypt.compare("mypassword", hashed); // true/false
```

> [!tip] **Salt rounds**: 10 = ~65ms, 12 = ~260ms, 14 = ~1s. Use 12 for good security/speed balance.

---

## 4. JWT Explained

```javascript
// A JWT has 3 parts: HEADER.PAYLOAD.SIGNATURE
// eyJhbGciOiJIUzI1NiJ9.eyJpZCI6IjEyMyIsInJvbGUiOiJhZG1pbiJ9.abc123

// Header: { "alg": "HS256", "typ": "JWT" }
// Payload: { "id": "123", "role": "admin", "exp": 1234567890 }
// Signature: HMACSHA256(header + payload, secret)

jwt.sign(payload, secret, options);     // Create
jwt.verify(token, secret);              // Verify + decode
jwt.decode(token);                      // Decode WITHOUT verifying (unsafe)
```

### Access Token vs Refresh Token
| | Access Token | Refresh Token |
|---|---|---|
| Purpose | Authenticate API requests | Get new access token |
| Lifespan | Short (15min - 1h) | Long (7d - 30d) |
| Storage | Memory / httpOnly cookie | httpOnly cookie |
| Sent with | Every API request | Only to /refresh endpoint |

---

## 5. Security Best Practices

```javascript
const helmet = require("helmet");
const cors = require("cors");
const rateLimit = require("express-rate-limit");
const mongoSanitize = require("express-mongo-sanitize");
const xss = require("xss-clean");

// Security headers
app.use(helmet());

// CORS
app.use(cors({
    origin: process.env.CLIENT_URL,
    credentials: true,
}));

// Rate limiting
app.use("/api/auth", rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 10,                    // 10 requests per window
    message: "Too many attempts, try again later",
}));

// Prevent NoSQL injection
app.use(mongoSanitize());

// Prevent XSS
app.use(xss());

// Limit body size
app.use(express.json({ limit: "10kb" }));
```

### Environment Variables
```bash
# .env
NODE_ENV=development
PORT=3000
MONGO_URI=mongodb://localhost:27017/myapp
JWT_SECRET=super-secret-key-change-in-production
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
```

```javascript
require("dotenv").config();
// Access: process.env.JWT_SECRET
```

---

## 6. CORS Explained

```mermaid
flowchart TD
    A["Browser: fetch from<br/>localhost:5173 → localhost:3000"] --> B{"Same origin?"}
    B -->|"No (different port)"| C["Browser sends<br/>Origin header"]
    C --> D{"Server has CORS<br/>for this origin?"}
    D -->|"Yes"| E["Response includes<br/>Access-Control-Allow-Origin"]
    D -->|"No"| F["Browser BLOCKS<br/>response"]
    
    style F fill:#dc2626,color:#fff
    style E fill:#22c55e,color:#000
```

---

## 🔨 TYPE-IT Drill

### Drill: Write complete register + login + protect middleware from memory
<details><summary>Answer</summary>

```javascript
const jwt = require("jsonwebtoken");

const generateToken = (id) => jwt.sign({ id }, process.env.JWT_SECRET, { expiresIn: "7d" });

const register = async (req, res) => {
    const { name, email, password } = req.body;
    const exists = await User.findOne({ email });
    if (exists) return res.status(409).json({ error: "Email exists" });
    const user = await User.create({ name, email, password });
    const token = generateToken(user._id);
    res.status(201).json({ token, user: { id: user._id, name, email } });
};

const login = async (req, res) => {
    const { email, password } = req.body;
    const user = await User.findOne({ email }).select("+password");
    if (!user || !(await user.comparePassword(password))) {
        return res.status(401).json({ error: "Invalid credentials" });
    }
    const token = generateToken(user._id);
    res.json({ token });
};

const protect = async (req, res, next) => {
    const auth = req.headers.authorization;
    if (!auth?.startsWith("Bearer ")) return res.status(401).json({ error: "No token" });
    try {
        const decoded = jwt.verify(auth.split(" ")[1], process.env.JWT_SECRET);
        req.user = await User.findById(decoded.id);
        if (!req.user) return res.status(401).json({ error: "User gone" });
        next();
    } catch { return res.status(401).json({ error: "Invalid token" }); }
};
```
</details>

---

#node #auth #jwt #security #placement-arsenal
