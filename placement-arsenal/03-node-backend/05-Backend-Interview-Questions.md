# ❓ Backend Interview Questions — Top 30

---

## 🟢 Node.js

### Q1. What is Node.js and why is it single-threaded?
<details><summary>Answer</summary>

Node.js is a **JavaScript runtime** on V8 engine. It's single-threaded for the **main event loop** but uses **libuv's thread pool** (4 threads default) for I/O operations (file system, DNS, crypto). This non-blocking model handles many concurrent connections efficiently without the overhead of thread-per-request.
</details>

### Q2. Explain the Node.js event loop phases
<details><summary>Answer</summary>

6 phases in order:
1. **Timers** — setTimeout, setInterval callbacks
2. **Pending Callbacks** — deferred I/O callbacks
3. **Idle/Prepare** — internal use
4. **Poll** — retrieve new I/O events
5. **Check** — setImmediate callbacks
6. **Close** — socket.on('close') callbacks

**Microtasks** (process.nextTick, Promise.then) run between every phase transition.
</details>

### Q3. `process.nextTick()` vs `setImmediate()` vs `setTimeout(fn, 0)`
<details><summary>Answer</summary>

- `process.nextTick()` — Runs before ANY I/O, before event loop continues. Highest priority.
- `Promise.then()` — Microtask, runs after nextTick but before timers.
- `setTimeout(fn, 0)` — Scheduled in timers phase.
- `setImmediate()` — Runs in check phase after poll.

Priority: nextTick > Promise > setTimeout ≈ setImmediate (order between these two can vary in main module).
</details>

### Q4. What are Streams? Types?
<details><summary>Answer</summary>

Streams process data piece by piece (chunks) instead of loading entirely into memory. Essential for large files, video, real-time data.

4 types: **Readable** (fs.createReadStream), **Writable** (fs.createWriteStream), **Duplex** (TCP socket — both read/write), **Transform** (zlib compression — modify data passing through).

Connect with `.pipe()`: `readable.pipe(transform).pipe(writable)`.
</details>

### Q5. CommonJS vs ES Modules
<details><summary>Answer</summary>

| CommonJS | ES Modules |
|----------|------------|
| `require()` / `module.exports` | `import` / `export` |
| Synchronous loading | Async/static |
| Default in Node.js | Needs `"type": "module"` |
| Dynamic (can require in if/else) | Static (imports hoisted) |
| Deep cloning exports | Live bindings |
</details>

---

## 🟡 Express & API Design

### Q6. What is middleware in Express?
<details><summary>Answer</summary>

Functions with access to `(req, res, next)` that execute code, modify req/res, end response, or call `next()`. They run **in order of declaration**. Types: Application-level, Router-level, Error-handling (4 params), Built-in (express.json), Third-party (cors, helmet).
</details>

### Q7. How does error handling work in Express?
<details><summary>Answer</summary>

1. Use `try-catch` in async routes or `asyncHandler` wrapper
2. Call `next(error)` to pass to error handler
3. Define error handler with **4 parameters**: `(err, req, res, next)`
4. Place error handler **after all routes**

Express skips all regular middleware and jumps to the error handler when `next(error)` is called.
</details>

### Q8. REST API design principles
<details><summary>Answer</summary>

- **Resources as nouns**: `/api/users` not `/api/getUsers`
- **HTTP methods for actions**: GET (read), POST (create), PUT/PATCH (update), DELETE
- **Proper status codes**: 200, 201, 204, 400, 401, 403, 404, 500
- **Consistent response format**: `{ status, data, message, meta }`
- **Stateless**: Each request contains all info needed
- **Versioning**: `/api/v1/users`
- **Pagination**: `?page=1&limit=10`
- **Filtering/Sorting**: `?status=active&sort=-createdAt`
</details>

### Q9. PUT vs PATCH
<details><summary>Answer</summary>

**PUT**: Replace entire resource. Must send ALL fields. Missing fields get removed/defaulted.
**PATCH**: Partial update. Send only fields to change.

In practice, most devs use PATCH for updates. PUT is for complete replacement.
</details>

### Q10. How to handle file uploads?
<details><summary>Answer</summary>

Use **multer** middleware:
```javascript
const multer = require("multer");
const upload = multer({ dest: "uploads/", limits: { fileSize: 5 * 1024 * 1024 } });
app.post("/upload", upload.single("avatar"), (req, res) => {
    console.log(req.file); // file info
});
```
For production: Upload to cloud (AWS S3, Cloudinary) instead of local disk.
</details>

---

## 🔴 Authentication & Security

### Q11. Explain JWT authentication flow
<details><summary>Answer</summary>

1. User sends credentials → Server verifies → Server creates JWT (Header.Payload.Signature)
2. Client stores token (httpOnly cookie recommended)
3. Client sends token with each request (Authorization: Bearer <token>)
4. Server verifies signature + expiry → grants access

JWT is **stateless** — server doesn't store session. Token contains all needed info.
</details>

### Q12. JWT vs Session-based auth
<details><summary>Answer</summary>

| JWT | Session |
|-----|---------|
| Stateless (no server storage) | Stateful (stored in server/Redis) |
| Scales easily | Needs shared session store |
| Can't revoke easily | Easy to invalidate |
| Larger payload per request | Small session ID cookie |
| Good for APIs/mobile | Good for traditional web |
</details>

### Q13. How to secure a Node.js API?
<details><summary>Answer</summary>

1. **helmet** — Security headers
2. **cors** — Restrict allowed origins
3. **rate limiting** — Prevent brute force
4. **Input validation** — joi/express-validator
5. **mongo-sanitize** — Prevent NoSQL injection
6. **bcrypt** — Hash passwords (12+ rounds)
7. **HTTPS** — Encrypt traffic
8. **Environment variables** — Never hardcode secrets
9. **Parameterized queries** — Prevent injection
10. **Least privilege** — Role-based access control
</details>

### Q14. What is CORS?
<details><summary>Answer</summary>

**Cross-Origin Resource Sharing** — Browser security that blocks requests to different origins (protocol + domain + port). The server must send `Access-Control-Allow-Origin` header. 

Preflight: For non-simple requests (PUT, DELETE, custom headers), browser sends OPTIONS request first to check if the actual request is allowed.
</details>

### Q15. How does bcrypt work?
<details><summary>Answer</summary>

1. Generates random **salt** (prevents rainbow table attacks)
2. Hashes password + salt multiple times (cost factor / rounds)
3. Stores salt + hash together in one string
4. To verify: extracts salt from stored hash, re-hashes input, compares

More rounds = slower = more secure. 12 rounds ≈ 260ms (good balance).
</details>

---

## 🟣 Database & Architecture

### Q16. SQL vs NoSQL — when to use each?
<details><summary>Answer</summary>

| SQL (PostgreSQL, MySQL) | NoSQL (MongoDB) |
|---|---|
| Fixed schema | Flexible schema |
| Relations (JOINs) | Embedded documents / references |
| ACID transactions | Eventually consistent (mostly) |
| Complex queries | Simple queries, aggregation |
| Best for: banking, e-commerce | Best for: social media, CMS, real-time |
</details>

### Q17. Explain MongoDB indexing
<details><summary>Answer</summary>

Indexes speed up queries by avoiding full collection scans. Without index: O(n). With index: O(log n) using B-tree.

Types: Single field, Compound (multi-field), Text (full-text search), Unique, TTL (auto-expire documents).

Tradeoff: Faster reads but slower writes (index must be updated). Don't over-index.
</details>

### Q18. Explain the MVC pattern
<details><summary>Answer</summary>

- **Model** — Data layer (Mongoose schemas, DB operations)
- **View** — Presentation (React frontend or server-rendered templates)
- **Controller** — Business logic (req → process → res)

In API context, the "View" is the JSON response. Controllers handle request processing, models handle data, routes handle URL mapping.
</details>

### Q19. What is an aggregation pipeline?
<details><summary>Answer</summary>

A sequence of stages that process documents. Each stage transforms the data and passes it to the next. Common stages: `$match` (filter), `$group` (aggregate), `$sort`, `$project` (select fields), `$lookup` (join), `$unwind` (flatten arrays).

Like Unix pipes: `collection | match | group | sort | project`.
</details>

### Q20. How to handle pagination?
<details><summary>Answer</summary>

**Offset-based** (simple, most common):
```javascript
const users = await User.find().skip((page - 1) * limit).limit(limit);
```
Problem: Inconsistent results if data changes between pages.

**Cursor-based** (better for large datasets):
```javascript
const users = await User.find({ _id: { $gt: lastId } }).limit(limit);
```
Consistent, but can't jump to arbitrary page.
</details>

---

## 💎 Scenario Questions

### Q21. How would you design a URL shortener API?
<details><summary>Answer</summary>

1. POST `/shorten` with `{ url }` → Generate unique short code (nanoid/base62)
2. Store mapping: `{ shortCode, originalUrl, clicks, createdAt, expiresAt }`
3. GET `/:code` → Lookup code, increment clicks, redirect (301 for SEO, 302 for analytics)
4. GET `/stats/:code` → Return click analytics

Considerations: Collision handling, expiry (TTL index), rate limiting, caching popular URLs (Redis).
</details>

### Q22. How would you handle concurrent requests to the same resource?
<details><summary>Answer</summary>

1. **Optimistic locking** — Version field. Read v1, update if still v1, retry if v2.
2. **Pessimistic locking** — Lock document during operation (findOneAndUpdate is atomic).
3. **Queuing** — Process requests sequentially (Bull/BullMQ).
4. MongoDB's atomic operations ($inc, $set in findOneAndUpdate) prevent race conditions.
</details>

### Q23. How do you deploy a Node.js app?
<details><summary>Answer</summary>

1. **Environment**: Set NODE_ENV=production, use .env
2. **Process manager**: PM2 (auto-restart, clustering, load balancing)
3. **Reverse proxy**: Nginx (SSL termination, static files, load balancing)
4. **Containerize**: Docker + docker-compose
5. **CI/CD**: GitHub Actions → Build → Test → Deploy
6. **Hosting**: AWS EC2, Railway, Render, DigitalOcean, Vercel (serverless)
7. **Database**: MongoDB Atlas, AWS RDS
8. **Monitoring**: PM2 metrics, Sentry for errors
</details>

---

## Quick-Fire

| Question | Answer |
|----------|--------|
| What is `express.json()`? | Built-in middleware to parse JSON request bodies |
| What's `req.params` vs `req.query` vs `req.body`? | params = URL path (/:id), query = ?key=val, body = POST/PUT data |
| What is `.lean()` in Mongoose? | Returns plain JS objects instead of Mongoose documents (faster) |
| What are pre/post hooks? | Middleware that runs before/after Mongoose operations (pre save, post find) |
| `.populate()` does what? | Replaces ObjectId references with actual documents (like SQL JOIN) |
| What is `process.env`? | Object containing environment variables |
| `npm` vs `npx`? | npm installs packages, npx runs packages without installing |

---

#node #backend #interview-questions #placement-arsenal
