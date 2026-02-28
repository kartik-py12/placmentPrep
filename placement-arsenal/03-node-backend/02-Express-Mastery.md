# 🛤️ Express.js Mastery — Build APIs Fast

---

## 1. Basic Server Setup

```javascript
const express = require("express");
const app = express();

// Middleware
app.use(express.json());                    // parse JSON bodies
app.use(express.urlencoded({ extended: true })); // parse form data

// Routes
app.get("/", (req, res) => {
    res.json({ message: "Hello World" });
});

// Start
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

---

## 2. Routing

```javascript
// Basic routes
app.get("/api/users", getUsers);
app.get("/api/users/:id", getUserById);
app.post("/api/users", createUser);
app.put("/api/users/:id", updateUser);
app.patch("/api/users/:id", patchUser);
app.delete("/api/users/:id", deleteUser);

// Route parameters
app.get("/api/users/:userId/posts/:postId", (req, res) => {
    const { userId, postId } = req.params;
});

// Query parameters — /api/users?page=1&limit=10&sort=name
app.get("/api/users", (req, res) => {
    const { page = 1, limit = 10, sort = "name" } = req.query;
});

// Router (modular)
const router = express.Router();
router.get("/", getUsers);
router.get("/:id", getUserById);
router.post("/", createUser);
router.put("/:id", updateUser);
router.delete("/:id", deleteUser);

app.use("/api/users", router);
```

---

## 3. Middleware

```mermaid
flowchart LR
    REQ["Request"] --> M1["Logger"] --> M2["Auth"] --> M3["Validation"]
    M3 --> HANDLER["Route Handler"]
    HANDLER --> RES["Response"]
    
    M2 -->|"Unauthorized"| ERR["Error Handler"]
    M3 -->|"Invalid"| ERR
    
    style REQ fill:#3b82f6,color:#fff
    style ERR fill:#dc2626,color:#fff
    style RES fill:#22c55e,color:#000
```

```javascript
// Application-level middleware
app.use((req, res, next) => {
    console.log(`${req.method} ${req.url} - ${new Date().toISOString()}`);
    next(); // MUST call next() to pass control
});

// Route-level middleware
app.get("/api/admin", authMiddleware, adminOnly, (req, res) => {
    res.json({ message: "Admin area" });
});

// Custom auth middleware
function authMiddleware(req, res, next) {
    const token = req.headers.authorization?.split(" ")[1]; // Bearer <token>
    if (!token) return res.status(401).json({ error: "No token provided" });
    
    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        req.user = decoded; // Attach user to request
        next();
    } catch (err) {
        return res.status(401).json({ error: "Invalid token" });
    }
}

// Validation middleware
function validateUser(req, res, next) {
    const { name, email } = req.body;
    if (!name || !email) {
        return res.status(400).json({ error: "Name and email required" });
    }
    if (!email.includes("@")) {
        return res.status(400).json({ error: "Invalid email" });
    }
    next();
}
```

### Common Third-Party Middleware
```javascript
const cors = require("cors");
const helmet = require("helmet");
const morgan = require("morgan");
const rateLimit = require("express-rate-limit");

app.use(cors());                           // Cross-Origin Resource Sharing
app.use(helmet());                         // Security headers
app.use(morgan("dev"));                    // Request logging
app.use(rateLimit({ windowMs: 15 * 60 * 1000, max: 100 })); // Rate limiting
```

---

## 4. Error Handling

```javascript
// Async error wrapper (avoids try-catch in every route)
const asyncHandler = (fn) => (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next);
};

// Usage
app.get("/api/users/:id", asyncHandler(async (req, res) => {
    const user = await User.findById(req.params.id);
    if (!user) {
        throw new AppError("User not found", 404);
    }
    res.json(user);
}));

// Custom error class
class AppError extends Error {
    constructor(message, statusCode) {
        super(message);
        this.statusCode = statusCode;
        this.isOperational = true;
    }
}

// Global error handler (MUST have 4 params)
app.use((err, req, res, next) => {
    const statusCode = err.statusCode || 500;
    const message = err.isOperational ? err.message : "Internal Server Error";
    
    console.error("Error:", err);
    
    res.status(statusCode).json({
        status: "error",
        message,
        ...(process.env.NODE_ENV === "development" && { stack: err.stack }),
    });
});

// 404 handler (after all routes)
app.use("*", (req, res) => {
    res.status(404).json({ error: `Route ${req.originalUrl} not found` });
});
```

---

## 5. REST API Design

### Status Codes
```
200 OK              — GET success, PUT/PATCH success
201 Created         — POST success
204 No Content      — DELETE success
400 Bad Request     — Validation error
401 Unauthorized    — No/invalid auth token
403 Forbidden       — Valid token but no permission
404 Not Found       — Resource doesn't exist
409 Conflict        — Duplicate resource
422 Unprocessable   — Semantic validation error
429 Too Many Reqs   — Rate limited
500 Internal Error  — Server error
```

### Response Format (Consistent)
```javascript
// Success
res.status(200).json({
    status: "success",
    data: { users: [...] },
    meta: { page: 1, total: 50, limit: 10 }
});

// Error
res.status(400).json({
    status: "error",
    message: "Validation failed",
    errors: [
        { field: "email", message: "Invalid email format" }
    ]
});
```

### Complete CRUD Example
```javascript
const express = require("express");
const router = express.Router();

// GET /api/users
router.get("/", asyncHandler(async (req, res) => {
    const { page = 1, limit = 10, sort = "-createdAt", search } = req.query;
    
    const query = search
        ? { name: { $regex: search, $options: "i" } }
        : {};
    
    const users = await User.find(query)
        .sort(sort)
        .skip((page - 1) * limit)
        .limit(Number(limit))
        .select("-password");
    
    const total = await User.countDocuments(query);
    
    res.json({
        status: "success",
        data: { users },
        meta: { page: Number(page), limit: Number(limit), total }
    });
}));

// GET /api/users/:id
router.get("/:id", asyncHandler(async (req, res) => {
    const user = await User.findById(req.params.id).select("-password");
    if (!user) throw new AppError("User not found", 404);
    res.json({ status: "success", data: { user } });
}));

// POST /api/users
router.post("/", validateUser, asyncHandler(async (req, res) => {
    const user = await User.create(req.body);
    res.status(201).json({ status: "success", data: { user } });
}));

// PUT /api/users/:id
router.put("/:id", asyncHandler(async (req, res) => {
    const user = await User.findByIdAndUpdate(req.params.id, req.body, {
        new: true,           // return updated document
        runValidators: true, // validate against schema
    });
    if (!user) throw new AppError("User not found", 404);
    res.json({ status: "success", data: { user } });
}));

// DELETE /api/users/:id
router.delete("/:id", asyncHandler(async (req, res) => {
    const user = await User.findByIdAndDelete(req.params.id);
    if (!user) throw new AppError("User not found", 404);
    res.status(204).send();
}));

module.exports = router;
```

---

## 6. Project Structure (MVC)

```
project/
├── server.js              # Entry point
├── app.js                 # Express app setup
├── config/
│   └── db.js              # Database connection
├── controllers/
│   ├── authController.js
│   └── userController.js
├── middleware/
│   ├── auth.js
│   ├── errorHandler.js
│   └── validate.js
├── models/
│   └── User.js
├── routes/
│   ├── authRoutes.js
│   └── userRoutes.js
├── utils/
│   ├── AppError.js
│   └── asyncHandler.js
├── .env
└── package.json
```

---

## 🔨 TYPE-IT Drill

### Drill: Build a complete Express CRUD server from scratch (no peeking)
<details><summary>Answer</summary>

```javascript
const express = require("express");
const app = express();

app.use(express.json());

let users = [];
let nextId = 1;

app.get("/api/users", (req, res) => {
    res.json({ status: "success", data: { users } });
});

app.get("/api/users/:id", (req, res) => {
    const user = users.find(u => u.id === Number(req.params.id));
    if (!user) return res.status(404).json({ error: "Not found" });
    res.json({ status: "success", data: { user } });
});

app.post("/api/users", (req, res) => {
    const { name, email } = req.body;
    if (!name || !email) return res.status(400).json({ error: "Name and email required" });
    const user = { id: nextId++, name, email };
    users.push(user);
    res.status(201).json({ status: "success", data: { user } });
});

app.put("/api/users/:id", (req, res) => {
    const idx = users.findIndex(u => u.id === Number(req.params.id));
    if (idx === -1) return res.status(404).json({ error: "Not found" });
    users[idx] = { ...users[idx], ...req.body };
    res.json({ status: "success", data: { user: users[idx] } });
});

app.delete("/api/users/:id", (req, res) => {
    const idx = users.findIndex(u => u.id === Number(req.params.id));
    if (idx === -1) return res.status(404).json({ error: "Not found" });
    users.splice(idx, 1);
    res.status(204).send();
});

app.listen(3000, () => console.log("Server on :3000"));
```
</details>

---

#node #express #api #placement-arsenal
