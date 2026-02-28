	# 🚨 EMERGENCY LAST-MINUTE — Optmyzr OA Actual Format

> **80 min | 3 Sections | CAN'T GO BACK | Time doesn't rollover**

| Section | Type | Questions | Time |
|---------|------|-----------|------|
| 1 | Problem Solving (Basic) | 1 | 20 min |
| 2 | REST API (Intermediate) | 1 | 30 min |
| 3 | JS | 2 | 30 min |

---

# 📌 SECTION 1: Problem Solving (Basic) — 20 min

This is a basic DSA problem. You've solved 422 on LC — you'll crush this. Expect:
- Array manipulation, string, hashmap, sorting, basic math
- Difficulty: LC Easy / Easy-Medium

**Just stay calm, read carefully, handle edge cases. You know this.**

---

# 📌 SECTION 2: REST API (Intermediate) — 30 min

> [!tip] HackerRank Node 18+ supports native `fetch` + `async/await`. **No imports needed!**

## What They Ask
You're given a REST API endpoint. You need to:
1. Fetch data → 2. Paginate ALL pages → 3. Filter/process → 4. Return result

## 🗺️ Query → Response Mental Map

```mermaid
flowchart LR
    A["🔗 Your Query URL"] --> B["🌐 API Server"]
    B --> C["📦 JSON Response"]
    
    style A fill:#1e3a5f,color:#fff
    style B fill:#2d6a4f,color:#fff
    style C fill:#7b2d26,color:#fff
```

```mermaid
flowchart TD
    subgraph REQUEST["🔗 URL You Build"]
        direction LR
        BASE["base URL"] ~~~ QM["?"] ~~~ P1["param1=val"] ~~~ AMP["&"] ~~~ P2["page=1"]
    end
    
    subgraph RESPONSE["📦 What You Get Back"]
        direction TB
        R1["page: 1"]
        R2["per_page: 10"]
        R3["total: 50"]
        R4["total_pages: 5  ← 🔑 USE THIS TO LOOP"]
        R5["data: [ {…}, {…}, … ]  ← 🎯 YOUR DATA"]
    end
    
    REQUEST --> RESPONSE
    
    style REQUEST fill:#1a1a2e,color:#e0e0e0,stroke:#4a4a6a
    style RESPONSE fill:#162447,color:#e0e0e0,stroke:#4a4a6a
    style R4 fill:#e6b800,color:#000
    style R5 fill:#2d6a4f,color:#fff
```

---

## ✅ THE ONE TEMPLATE (Modern `fetch` + `async/await`)

> [!important] Copy this. It works on HackerRank Node.js. No imports needed.

```javascript
// ⭐ STEP 1: Helper — fetch any URL → JSON (2 lines, memorize this)
const fetchJSON = async (url) => (await fetch(url)).json();

// ⭐ STEP 2: Paginate — get ALL data across ALL pages
async function getAllData(url) {
    const first = await fetchJSON(`${url}&page=1`);
    const all = [...first.data];
    
    for (let p = 2; p <= first.total_pages; p++) {
        const resp = await fetchJSON(`${url}&page=${p}`);
        all.push(...resp.data);
    }
    return all;
}

// ⭐ STEP 3: Solve — fetch → filter → return
async function solve() {
    const data = await getAllData('https://jsonmock.hackerrank.com/api/movies/search?Title=batman');
    
    const result = data
        .filter(m => m.Year >= 2000)
        .sort((a, b) => a.Year - b.Year)
        .map(m => m.Title);
    
    return result;
}

solve().then(console.log);
```

> [!warning] **`?` vs `&` trap**
> - If URL has NO query params yet → use `?page=1`
> - If URL ALREADY has params (like `?Title=batman`) → use `&page=1`
> Look at what's given to you and decide!

---

## 🔍 Visual: How Pagination Works Step-by-Step

```mermaid
sequenceDiagram
    participant You as Your Code
    participant API as API Server
    
    You->>API: fetch(url + "&page=1")
    API-->>You: { total_pages: 3, data: [d1, d2, ...d10] }
    Note over You: Got total_pages = 3, need to loop 2 more
    
    You->>API: fetch(url + "&page=2")
    API-->>You: { data: [d11, d12, ...d20] }
    
    You->>API: fetch(url + "&page=3")
    API-->>You: { data: [d21, d22, ...d27] }
    
    Note over You: 🎯 Combine all → filter → sort → return
```

---

## 📋 Pattern 1: Movie/Article Search + Filter

```mermaid
flowchart LR
    Q["🔗 /api/movies/search?Title=batman&page=1"] --> R["📦 data: [{Title, Year, imdbID}, ...]"]
    R --> F["🔍 .filter(m ⇒ m.Year >= 2000)"]
    F --> S["📊 .sort((a,b) ⇒ a.Year - b.Year)"]
    S --> M["✅ .map(m ⇒ m.Title)"]
    
    style Q fill:#1e3a5f,color:#fff
    style R fill:#2d6a4f,color:#fff
    style M fill:#7b2d26,color:#fff
```

```javascript
async function getMovieTitles(substr) {
    const data = await getAllData(
        `https://jsonmock.hackerrank.com/api/movies/search?Title=${substr}`
    );
    return data
        .sort((a, b) => a.Title.localeCompare(b.Title))
        .map(m => m.Title);
}
```

---

## 📋 Pattern 2: Football Matches — Count Wins

```mermaid
flowchart TD
    subgraph HOME["🏠 Home Matches"]
        HQ["🔗 ?team1=Chelsea&year=2014"] --> HD["📦 data: [{team1goals, team2goals}, ...]"]
        HD --> HF["🔍 team1goals > team2goals = WIN"]
    end
    
    subgraph AWAY["✈️ Away Matches"]
        AQ["🔗 ?team2=Chelsea&year=2014"] --> AD["📦 data: [{team1goals, team2goals}, ...]"]
        AD --> AF["🔍 team2goals > team1goals = WIN"]
    end
    
    HF --> TOTAL["✅ homeWins + awayWins = Total Wins"]
    AF --> TOTAL
    
    style HOME fill:#1a1a2e,color:#e0e0e0,stroke:#4a4a6a
    style AWAY fill:#162447,color:#e0e0e0,stroke:#4a4a6a
    style TOTAL fill:#2d6a4f,color:#fff
```

```javascript
async function getTotalGoals(team, year) {
    let totalGoals = 0;
    
    // Home matches (team1 = our team)
    const home = await getAllData(
        `https://jsonmock.hackerrank.com/api/football_matches?year=${year}&team1=${team}`
    );
    totalGoals += home.reduce((sum, m) => sum + parseInt(m.team1goals), 0);
    
    // Away matches (team2 = our team)  
    const away = await getAllData(
        `https://jsonmock.hackerrank.com/api/football_matches?year=${year}&team2=${team}`
    );
    totalGoals += away.reduce((sum, m) => sum + parseInt(m.team2goals), 0);
    
    return totalGoals;
}
```

> [!example] **Dry Run: `getTotalGoals("Chelsea", 2014)`**
> | Step | URL | Data | Goals |
> |------|-----|------|-------|
> | 1 | `?year=2014&team1=Chelsea&page=1` | `[{team1goals:"2"}, {team1goals:"1"}]` | 2+1 = 3 |
> | 2 | `?year=2014&team2=Chelsea&page=1` | `[{team2goals:"0"}, {team2goals:"3"}]` | 0+3 = 3 |
> | **Total** | | | **6** |

---

## 📋 Pattern 3: E-commerce / Transactions

```mermaid
flowchart LR
    Q["🔗 ?username=john&page=1"] --> D["📦 [{amount, status, city}, ...]"]
    D --> F1["🔍 .filter(t ⇒ status === 'completed')"]
    F1 --> R["📊 .reduce(sum amounts)"]
    R --> OUT["✅ Total: $1234"]
    
    style Q fill:#1e3a5f,color:#fff
    style OUT fill:#2d6a4f,color:#fff
```

```javascript
async function getTotalAmount(username, status) {
    const data = await getAllData(
        `https://jsonmock.hackerrank.com/api/transactions?username=${username}`
    );
    return data
        .filter(t => t.status === status)
        .reduce((sum, t) => sum + parseFloat(t.amount.replace(/[,$]/g, '')), 0);
}
```

---

> [!danger] **3 Things That WILL Trip You Up**
> 1. **Always paginate** — never assume 1 page
> 2. **`parseInt()` string numbers** — API returns `"2"` not `2`
> 3. **`?` vs `&`** — check if URL already has query params

---

# 📌 SECTION 3: JS — 2 Questions, 30 min

## Most Likely JS Question Types on HackerRank

### Type 1: Closure / Scope Questions

```javascript
// Classic: What does this output?
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 1000);
}
// Output: 3, 3, 3 (var is function-scoped, loop finishes before timeout)

// Fix with let:
for (let i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 1000);
}
// Output: 0, 1, 2 (let is block-scoped)
```

### Type 2: Array Methods — KNOW THESE COLD

```javascript
const arr = [3, 1, 4, 1, 5, 9];

// map — transform each element
arr.map(x => x * 2);          // [6, 2, 8, 2, 10, 18]

// filter — keep elements passing test
arr.filter(x => x > 3);       // [4, 5, 9]

// reduce — accumulate to single value
arr.reduce((acc, x) => acc + x, 0);  // 23

// find — first element passing test
arr.find(x => x > 3);         // 4

// some — at least one passes
arr.some(x => x > 8);         // true

// every — all pass
arr.every(x => x > 0);        // true

// sort (CAREFUL: sorts as strings by default!)
arr.sort((a, b) => a - b);    // [1, 1, 3, 4, 5, 9] ascending
arr.sort((a, b) => b - a);    // descending

// flat — flatten nested arrays
[[1,2],[3,[4,5]]].flat(Infinity);  // [1,2,3,4,5]

// Array.from — create array from iterable
Array.from({length: 5}, (_, i) => i);  // [0,1,2,3,4]
```

### Type 3: Promise / Async-Await

```javascript
// Creating a promise
const myPromise = new Promise((resolve, reject) => {
    setTimeout(() => resolve("done"), 1000);
});

// Using promise
myPromise.then(val => console.log(val));

// Async/await (cleaner)
async function run() {
    const val = await myPromise;
    console.log(val);
}

// Promise.all — wait for ALL promises
const results = await Promise.all([fetch(url1), fetch(url2)]);

// Promise.race — first one to resolve/reject
const fastest = await Promise.race([promise1, promise2]);

// Error handling
try {
    const data = await fetch(url);
    const json = await data.json();
} catch (err) {
    console.error("Failed:", err);
}
```

### Type 4: Object/String Manipulation

```javascript
// Object destructuring
const { name, age } = { name: "Kartik", age: 21, city: "Jalandhar" };

// Spread operator
const merged = { ...obj1, ...obj2 };
const combined = [...arr1, ...arr2];

// Object.keys / values / entries
Object.keys({a:1, b:2});     // ["a", "b"]
Object.values({a:1, b:2});   // [1, 2]
Object.entries({a:1, b:2});  // [["a",1], ["b",2]]

// String methods
"hello world".split(" ");     // ["hello", "world"]
"hello".includes("ell");      // true
"hello".startsWith("he");     // true
"  hello  ".trim();           // "hello"
"hello".repeat(3);            // "hellohellohello"
"hello".padStart(10, "*");    // "*****hello"
```

### Type 5: DOM Manipulation (if it's frontend)

```javascript
// Select elements
document.getElementById('myId');
document.querySelector('.myClass');
document.querySelectorAll('div');

// Modify
element.textContent = 'New text';
element.innerHTML = '<b>Bold</b>';
element.style.color = 'red';
element.classList.add('active');
element.classList.remove('active');
element.classList.toggle('active');

// Create & append
const div = document.createElement('div');
div.textContent = 'Hello';
document.body.appendChild(div);

// Events
element.addEventListener('click', (e) => {
    console.log('Clicked!', e.target);
});
```

### Type 6: Implement a Function (Common HackerRank JS)

```javascript
// Debounce
function debounce(fn, delay) {
    let timer;
    return function(...args) {
        clearTimeout(timer);
        timer = setTimeout(() => fn.apply(this, args), delay);
    };
}

// Throttle
function throttle(fn, limit) {
    let inThrottle = false;
    return function(...args) {
        if (!inThrottle) {
            fn.apply(this, args);
            inThrottle = true;
            setTimeout(() => inThrottle = false, limit);
        }
    };
}

// Deep clone
const deepClone = obj => JSON.parse(JSON.stringify(obj));

// Flatten object
function flattenObject(obj, prefix = '') {
    return Object.keys(obj).reduce((acc, key) => {
        const pre = prefix ? `${prefix}.${key}` : key;
        if (typeof obj[key] === 'object' && obj[key] !== null && !Array.isArray(obj[key])) {
            Object.assign(acc, flattenObject(obj[key], pre));
        } else {
            acc[pre] = obj[key];
        }
        return acc;
    }, {});
}

// Curry
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) return fn.apply(this, args);
        return (...args2) => curried(...args, ...args2);
    };
}

// Memoize
function memoize(fn) {
    const cache = {};
    return function(...args) {
        const key = JSON.stringify(args);
        if (key in cache) return cache[key];
        return cache[key] = fn.apply(this, args);
    };
}

// Pipe / Compose
const pipe = (...fns) => x => fns.reduce((v, f) => f(v), x);
const compose = (...fns) => x => fns.reduceRight((v, f) => f(v), x);
```

### Type 7: Event Loop / Output Questions

```javascript
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('4');
// Output: 1, 4, 3, 2
// Why: sync first (1,4), then microtask/promise (3), then macro/setTimeout (2)
```

**Event Loop Priority:** Call Stack → Microtasks (Promises) → Macrotasks (setTimeout)

---

# 🎯 EXECUTION STRATEGY (80 min total)

```
Section 1 — Problem Solving (20 min):
  Read carefully. Basic DSA. You're strong here. Solve cleanly.
  Use C++ or whatever you're fastest in.

Section 2 — REST API (30 min):
  Use JavaScript (Node.js). Copy the pagination template above.
  Read the API docs carefully. Always paginate ALL pages.
  
Section 3 — JS (30 min, 2 questions):
  15 min per question. Could be:
  - Implement a utility function (debounce, curry, flatten)
  - Array/Object manipulation
  - Async/Promise question
  - DOM manipulation (unlikely on HackerRank)
  
  Read the boilerplate code. Don't change function signatures.
```

> **YOU GOT THIS. 422 LC solved. MERN stack daily. JS is your territory. Go crush it! 🗡️**
