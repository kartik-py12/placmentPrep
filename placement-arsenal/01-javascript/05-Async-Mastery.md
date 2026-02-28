# ⏳ Async JavaScript — Mastery Guide

> [!quote] "You wasted 15 min on `fetch` syntax. After this file, you'll write it with your eyes closed."

---

## 1. The Event Loop — How JS Actually Works

```mermaid
flowchart TD
    subgraph CALLSTACK["📚 Call Stack (LIFO)"]
        CS1["main()"]
        CS2["fn1()"]
        CS3["fn2()"]
    end
    
    subgraph WEBAPIS["🌐 Web APIs / Node APIs"]
        W1["setTimeout"]
        W2["fetch"]
        W3["DOM events"]
    end
    
    subgraph MICRO["⚡ Microtask Queue (Priority!)"]
        M1["Promise.then/catch/finally"]
        M2["queueMicrotask()"]
        M3["MutationObserver"]
    end
    
    subgraph MACRO["📦 Macrotask Queue"]
        MA1["setTimeout / setInterval"]
        MA2["I/O callbacks"]
        MA3["setImmediate (Node)"]
    end
    
    CALLSTACK -->|"Async op"| WEBAPIS
    WEBAPIS -->|"Promise resolves"| MICRO
    WEBAPIS -->|"Timer fires"| MACRO
    
    MICRO -->|"Processed FIRST<br/>(all microtasks drain)"| CALLSTACK
    MACRO -->|"Processed AFTER<br/>all microtasks"| CALLSTACK
    
    style MICRO fill:#2d6a4f,color:#fff
    style MACRO fill:#7b2d26,color:#fff
    style CALLSTACK fill:#1e3a5f,color:#fff
```

> [!important] **Execution Order**: Call Stack → **ALL Microtasks** → ONE Macrotask → **ALL Microtasks** → ONE Macrotask → ...

```javascript
console.log("1");                          // Sync → Call Stack
setTimeout(() => console.log("2"), 0);     // Macrotask
Promise.resolve().then(() => console.log("3")); // Microtask
console.log("4");                          // Sync → Call Stack

// Output: 1, 4, 3, 2
// Why: sync(1,4) → microtask(3) → macrotask(2)
```

---

## 2. Callbacks — The Old Way

```javascript
// Callback pattern
function fetchData(url, callback) {
    setTimeout(() => {
        callback(null, { data: "response" });
    }, 1000);
}

// Usage
fetchData("/api/users", (err, data) => {
    if (err) return console.error(err);
    console.log(data);
});

// CALLBACK HELL (why we moved to Promises)
getUser(1, (err, user) => {
    getOrders(user.id, (err, orders) => {
        getOrderDetails(orders[0].id, (err, details) => {
            getShipping(details.shippingId, (err, shipping) => {
                console.log(shipping); // 😱 Pyramid of doom
            });
        });
    });
});
```

---

## 3. Promises — The Modern Way

```mermaid
stateDiagram-v2
    [*] --> Pending: new Promise()
    Pending --> Fulfilled: resolve(value)
    Pending --> Rejected: reject(error)
    Fulfilled --> [*]: .then(value => ...)
    Rejected --> [*]: .catch(error => ...)
    
    note right of Pending: Waiting for result
    note right of Fulfilled: Got value ✅
    note right of Rejected: Got error ❌
```

```javascript
// Creating a Promise
const myPromise = new Promise((resolve, reject) => {
    const success = true;
    setTimeout(() => {
        if (success) {
            resolve("Data received!");
        } else {
            reject(new Error("Something failed!"));
        }
    }, 1000);
});

// Consuming a Promise
myPromise
    .then(data => {
        console.log(data);      // "Data received!"
        return "processed";     // Return value goes to next .then
    })
    .then(result => {
        console.log(result);    // "processed"
    })
    .catch(err => {
        console.error(err);     // Only runs if rejected
    })
    .finally(() => {
        console.log("Done");   // ALWAYS runs
    });

// Promise.resolve / reject (shortcuts)
Promise.resolve(42);                 // Immediately fulfilled promise
Promise.reject(new Error("fail"));   // Immediately rejected promise

// Chaining (the POWER of promises)
function getUser(id) {
    return fetch(`/api/users/${id}`).then(res => res.json());
}
function getOrders(userId) {
    return fetch(`/api/orders?userId=${userId}`).then(res => res.json());
}

getUser(1)
    .then(user => getOrders(user.id))
    .then(orders => console.log(orders))
    .catch(err => console.error(err));
```

---

## 4. Promise Combinators — Know ALL Four

```mermaid
flowchart TD
    subgraph ALL["Promise.all"]
        A1["Wait for ALL to resolve"]
        A2["Fails fast: one reject = all reject"]
        A3["Returns: [result1, result2, ...]"]
    end
    
    subgraph ALLSETTLED["Promise.allSettled"]
        B1["Wait for ALL to settle"]
        B2["Never rejects"]
        B3["Returns: [{status, value/reason}, ...]"]
    end
    
    subgraph RACE["Promise.race"]
        C1["First to settle wins"]
        C2["Could be fulfilled OR rejected"]
    end
    
    subgraph ANY["Promise.any"]
        D1["First to FULFILL wins"]
        D2["Ignores rejections"]
        D3["Only rejects if ALL reject"]
    end
    
    style ALL fill:#2d6a4f,color:#fff
    style ALLSETTLED fill:#1e3a5f,color:#fff
    style RACE fill:#7b2d26,color:#fff
    style ANY fill:#4a1a6b,color:#fff
```

```javascript
const p1 = Promise.resolve(1);
const p2 = Promise.resolve(2);
const p3 = Promise.reject("Error!");
const p4 = new Promise(resolve => setTimeout(() => resolve(4), 1000));

// Promise.all — wait for ALL, fail if ANY fails
Promise.all([p1, p2])
    .then(([r1, r2]) => console.log(r1, r2));  // 1, 2

Promise.all([p1, p2, p3])
    .catch(err => console.log(err));  // "Error!" (p3 rejected)

// Promise.allSettled — wait for ALL, never fails
Promise.allSettled([p1, p2, p3]).then(results => {
    console.log(results);
    // [
    //   { status: "fulfilled", value: 1 },
    //   { status: "fulfilled", value: 2 },
    //   { status: "rejected", reason: "Error!" }
    // ]
});

// Promise.race — first to settle (resolve OR reject)
Promise.race([p4, p1]).then(val => console.log(val)); // 1 (p1 resolves instantly)

// Promise.any — first to FULFILL (ignores rejections)
Promise.any([p3, p4]).then(val => console.log(val)); // 4 (p3 rejected, p4 fulfills)
Promise.any([p3]).catch(err => console.log(err));     // AggregateError (all rejected)
```

### When to Use Which?

| Combinator | Use Case |
|-----------|----------|
| `Promise.all` | Fetch data from 3 APIs, need ALL results. Fail if any fails. |
| `Promise.allSettled` | Fetch from 3 APIs, want results even if some fail. |
| `Promise.race` | Timeout pattern: race fetch vs timer. |
| `Promise.any` | Try multiple servers, use first successful response. |

```javascript
// REAL-WORLD: Timeout pattern with Promise.race
function fetchWithTimeout(url, ms) {
    const timeout = new Promise((_, reject) =>
        setTimeout(() => reject(new Error("Timeout")), ms)
    );
    return Promise.race([fetch(url), timeout]);
}

// REAL-WORLD: Parallel API calls
async function getDashboardData() {
    const [users, orders, products] = await Promise.all([
        fetch("/api/users").then(r => r.json()),
        fetch("/api/orders").then(r => r.json()),
        fetch("/api/products").then(r => r.json()),
    ]);
    return { users, orders, products };
}
```

---

## 5. Async/Await — The Clean Way

```javascript
// async function always returns a Promise
async function fetchUser(id) {
    const response = await fetch(`/api/users/${id}`);
    const user = await response.json();
    return user; // Wrapped in Promise automatically
}

// Same thing with .then():
function fetchUserPromise(id) {
    return fetch(`/api/users/${id}`)
        .then(response => response.json());
}

// Error handling with try/catch
async function getData() {
    try {
        const res = await fetch("/api/data");
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();
        return data;
    } catch (err) {
        console.error("Failed:", err.message);
        throw err; // re-throw if caller needs to handle
    }
}

// Sequential vs Parallel execution
// ❌ SLOW — sequential (one after another)
async function slow() {
    const users = await fetch("/api/users").then(r => r.json());      // waits...
    const orders = await fetch("/api/orders").then(r => r.json());    // then this
    return { users, orders };
}

// ✅ FAST — parallel (both at once)
async function fast() {
    const [users, orders] = await Promise.all([
        fetch("/api/users").then(r => r.json()),
        fetch("/api/orders").then(r => r.json()),
    ]);
    return { users, orders };
}

// Async in forEach vs for...of
// ❌ forEach doesn't await properly
[1, 2, 3].forEach(async (id) => {
    const user = await fetchUser(id);  // These fire simultaneously, not sequentially
    console.log(user);
});

// ✅ for...of properly awaits each iteration
async function processSequentially(ids) {
    for (const id of ids) {
        const user = await fetchUser(id);
        console.log(user);
    }
}

// ✅ Process all in parallel, then log
async function processParallel(ids) {
    const users = await Promise.all(ids.map(id => fetchUser(id)));
    users.forEach(user => console.log(user));
}
```

---

## 6. `fetch` API — THE ONE THAT KILLED YOUR OA

> [!danger] **MEMORIZE THIS SECTION. Print it. Tattoo it. Never forget again.**

```javascript
// ============================================
// 🔥 BASIC GET REQUEST (MEMORIZE THIS PATTERN)
// ============================================
const response = await fetch("https://api.example.com/data");
const data = await response.json();

// One-liner helper
const fetchJSON = async (url) => (await fetch(url)).json();

// ============================================
// 🔥 GET WITH QUERY PARAMS
// ============================================
const params = new URLSearchParams({ page: 1, limit: 10, search: "test" });
const res = await fetch(`https://api.example.com/users?${params}`);
const data = await res.json();

// Or manually:
const res2 = await fetch("https://api.example.com/users?page=1&limit=10");

// ============================================
// 🔥 POST REQUEST
// ============================================
const response = await fetch("https://api.example.com/users", {
    method: "POST",
    headers: {
        "Content-Type": "application/json",
    },
    body: JSON.stringify({ name: "Kartik", age: 21 }),
});
const newUser = await response.json();

// ============================================
// 🔥 PUT / PATCH / DELETE
// ============================================
// PUT (full update)
await fetch("/api/users/1", {
    method: "PUT",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ name: "Updated", age: 22 }),
});

// PATCH (partial update)
await fetch("/api/users/1", {
    method: "PATCH",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ age: 22 }),
});

// DELETE
await fetch("/api/users/1", { method: "DELETE" });

// ============================================
// 🔥 ERROR HANDLING (fetch doesn't throw on 404/500!)
// ============================================
async function safeFetch(url) {
    const res = await fetch(url);
    if (!res.ok) {
        throw new Error(`HTTP ${res.status}: ${res.statusText}`);
    }
    return res.json();
}

// ============================================
// 🔥 HEADERS
// ============================================
const res = await fetch("/api/protected", {
    headers: {
        "Authorization": "Bearer your-jwt-token",
        "Content-Type": "application/json",
        "Accept": "application/json",
    },
});
```

### Pagination Pattern — The OA Pattern

```javascript
// 🎯 THE PAGINATION TEMPLATE (memorize this)
async function getAllPages(baseUrl) {
    const fetchJSON = async (url) => (await fetch(url)).json();
    
    // Get first page to know total_pages
    const first = await fetchJSON(`${baseUrl}&page=1`);
    const allData = [...first.data];
    
    // Fetch remaining pages
    for (let page = 2; page <= first.total_pages; page++) {
        const resp = await fetchJSON(`${baseUrl}&page=${page}`);
        allData.push(...resp.data);
    }
    
    return allData;
}

// Usage in OA:
async function solve() {
    const allMovies = await getAllPages(
        "https://jsonmock.hackerrank.com/api/movies/search?Title=batman"
    );
    
    return allMovies
        .filter(m => m.Year >= 2000)
        .sort((a, b) => a.Title.localeCompare(b.Title))
        .map(m => m.Title);
}
```

---

## 7. `axios` — The Alternative (Some OAs Import It)

```javascript
// axios is imported, not native
const axios = require("axios"); // or import axios from "axios";

// GET
const { data } = await axios.get("https://api.example.com/users");

// GET with params
const { data } = await axios.get("https://api.example.com/users", {
    params: { page: 1, limit: 10 },
});

// POST
const { data } = await axios.post("https://api.example.com/users", {
    name: "Kartik",
    age: 21,
});
// Note: axios auto-serializes to JSON and sets Content-Type!

// PUT / PATCH / DELETE
await axios.put("/api/users/1", { name: "Updated" });
await axios.patch("/api/users/1", { age: 22 });
await axios.delete("/api/users/1");

// Error handling
try {
    const { data } = await axios.get("/api/users");
} catch (err) {
    if (err.response) {
        // Server responded with error (4xx, 5xx)
        console.log(err.response.status);
        console.log(err.response.data);
    } else {
        // Network error
        console.log(err.message);
    }
}

// Key differences: fetch vs axios
// fetch: doesn't throw on 404/500, need res.ok check, need .json() manually
// axios: throws on 404/500 automatically, auto-parses JSON, auto-sets headers
```

---

## 8. Timers — setTimeout, setInterval

```javascript
// setTimeout — run once after delay
const timerId = setTimeout(() => {
    console.log("Runs after 2 seconds");
}, 2000);
clearTimeout(timerId); // cancel it

// setInterval — run repeatedly
const intervalId = setInterval(() => {
    console.log("Every 1 second");
}, 1000);
clearInterval(intervalId); // stop it

// Promisified delay (useful!)
const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms));

async function example() {
    console.log("Start");
    await delay(2000);
    console.log("After 2 seconds");
}

// setTimeout with 0 — still async!
console.log("A");
setTimeout(() => console.log("B"), 0);
console.log("C");
// Output: A, C, B (setTimeout 0 still goes to macrotask queue)
```

---

## 🔨 TYPE-IT Challenges

### Challenge 1: Event Loop Order
```
Predict the output ORDER:

console.log("1");

setTimeout(() => console.log("2"), 0);

Promise.resolve()
    .then(() => console.log("3"))
    .then(() => console.log("4"));

setTimeout(() => console.log("5"), 0);

Promise.resolve().then(() => {
    console.log("6");
    setTimeout(() => console.log("7"), 0);
});

console.log("8");
```

<details>
<summary>Answer</summary>

```
1, 8, 3, 6, 4, 2, 5, 7
```

1. Sync: "1", "8"
2. Microtasks (all drain): "3" → then "6" (which queues setTimeout "7") → "4"
3. Macrotask queue: "2", "5", "7" (in order they were queued)
</details>

### Challenge 2: Write `fetch` + Pagination from Memory
```
WITHOUT looking at any reference, write a function that:
1. Takes a base URL like "https://api.com/movies?Title=batman"
2. Fetches ALL pages (API returns { page, total_pages, data: [...] })
3. Returns combined data array

Then filter for Year >= 2015, sort by Title, return titles array.
```

<details>
<summary>Answer</summary>

```javascript
async function solve(baseUrl) {
    const fetchJSON = async (url) => (await fetch(url)).json();
    
    const first = await fetchJSON(`${baseUrl}&page=1`);
    const all = [...first.data];
    
    for (let p = 2; p <= first.total_pages; p++) {
        const resp = await fetchJSON(`${baseUrl}&page=${p}`);
        all.push(...resp.data);
    }
    
    return all
        .filter(m => m.Year >= 2015)
        .sort((a, b) => a.Title.localeCompare(b.Title))
        .map(m => m.Title);
}
```
</details>

### Challenge 3: Implement `promiseAll`
```
Implement your own Promise.all:
- Takes array of promises
- Resolves with array of results (in order!)
- Rejects immediately if any promise rejects
```

<details>
<summary>Answer</summary>

```javascript
function promiseAll(promises) {
    return new Promise((resolve, reject) => {
        const results = [];
        let completed = 0;
        
        if (promises.length === 0) return resolve([]);
        
        promises.forEach((promise, index) => {
            Promise.resolve(promise)
                .then(value => {
                    results[index] = value; // maintain order!
                    completed++;
                    if (completed === promises.length) resolve(results);
                })
                .catch(reject);
        });
    });
}
```
</details>

### Challenge 4: Retry with Backoff
```
Write a function retryWithBackoff(fn, maxRetries, initialDelay) that:
- Calls fn (async function)
- If it fails, waits initialDelay ms, then retries
- Each retry doubles the delay
- After maxRetries, throws the last error
```

<details>
<summary>Answer</summary>

```javascript
async function retryWithBackoff(fn, maxRetries = 3, initialDelay = 1000) {
    let delay = initialDelay;
    
    for (let i = 0; i <= maxRetries; i++) {
        try {
            return await fn();
        } catch (err) {
            if (i === maxRetries) throw err;
            await new Promise(resolve => setTimeout(resolve, delay));
            delay *= 2;
        }
    }
}
```
</details>

### Challenge 5: Sequential Promise Execution
```
Given an array of functions that return promises, execute them one by one
(not in parallel). Return array of results.

const tasks = [
    () => fetch("/api/1").then(r => r.json()),
    () => fetch("/api/2").then(r => r.json()),
    () => fetch("/api/3").then(r => r.json()),
];
sequential(tasks).then(results => console.log(results));
```

<details>
<summary>Answer</summary>

```javascript
async function sequential(tasks) {
    const results = [];
    for (const task of tasks) {
        results.push(await task());
    }
    return results;
}

// Or with reduce:
function sequentialReduce(tasks) {
    return tasks.reduce(
        (chain, task) => chain.then(results => task().then(r => [...results, r])),
        Promise.resolve([])
    );
}
```
</details>

---

## 🏢 Company-Asked Questions

| # | Question | Difficulty | Type |
|---|----------|------------|------|
| 1 | Explain the event loop | Medium | Theory |
| 2 | Promise.all vs Promise.allSettled | Basic | Theory |
| 3 | Output order of console.log + setTimeout + Promise | Medium | Output |
| 4 | Implement Promise.all | Medium | Coding |
| 5 | Implement Promise.race | Medium | Coding |
| 6 | fetch + paginate API data | Medium | OA Coding |
| 7 | async forEach vs for...of | Medium | Theory |
| 8 | Implement retry with exponential backoff | Hard | Coding |
| 9 | Why does `fetch` not throw on 404? | Basic | Theory |
| 10 | Sequential vs parallel execution | Medium | Theory + Coding |

---

## 🧪 Self-Test

- [ ] Event loop: predict output of sync + setTimeout + Promise mix
- [ ] Write `fetch` GET, POST, PUT, DELETE from memory
- [ ] Write pagination template from memory (no peeking!)
- [ ] Implement `Promise.all` from scratch
- [ ] Write `delay(ms)` utility from memory
- [ ] Write `retryWithBackoff` from memory
- [ ] Explain why `forEach` with async doesn't work as expected

---

#javascript #async #promises #fetch #event-loop #placement-arsenal
