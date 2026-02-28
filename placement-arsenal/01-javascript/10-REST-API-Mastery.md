# 🌐 REST API Mastery — Never Forget Again

> [!danger] **This file exists because you lost 15 minutes on `fetch` syntax. Memorize every pattern here. TYPE them daily until they're in your bones.**

---

## The OA Pattern — Visual

```mermaid
flowchart TD
    START["🎯 Read the Problem"] --> UNDERSTAND["Identify: What API? What params?"]
    UNDERSTAND --> CHECK{"URL already has<br/>query params?"}
    CHECK -->|"Has ?param=val"| USE_AMP["Use &page=1"]
    CHECK -->|"No params"| USE_QM["Use ?page=1"]
    USE_AMP --> FETCH["Fetch page 1"]
    USE_QM --> FETCH
    FETCH --> READ["Read total_pages from response"]
    READ --> LOOP["Loop page 2 to total_pages"]
    LOOP --> COMBINE["Combine all data arrays"]
    COMBINE --> PROCESS["Filter → Sort → Map"]
    PROCESS --> RETURN["Return result"]
    
    style START fill:#e6b800,color:#000
    style PROCESS fill:#2d6a4f,color:#fff
    style RETURN fill:#22c55e,color:#000
```

---

## 1. The `fetch` Cheat Sheet

### GET Request
```javascript
// 🔥 MINIMUM VIABLE FETCH (memorize this line)
const data = await (await fetch(url)).json();

// Or as helper (recommended)
const fetchJSON = async (url) => (await fetch(url)).json();

// With error handling
async function safeFetch(url) {
    const res = await fetch(url);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return res.json();
}
```

### POST Request
```javascript
const res = await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ name: "Kartik", age: 21 }),
});
const data = await res.json();
```

### All Methods Summary
```javascript
// GET    → fetch(url)
// POST   → fetch(url, { method: "POST", headers: {...}, body: JSON.stringify(data) })
// PUT    → fetch(url, { method: "PUT", headers: {...}, body: JSON.stringify(data) })
// PATCH  → fetch(url, { method: "PATCH", headers: {...}, body: JSON.stringify(data) })
// DELETE → fetch(url, { method: "DELETE" })
```

---

## 2. The `axios` Cheat Sheet

> [!tip] Some OA environments have **axios** pre-imported. Check imports at the top of the file!

```javascript
const axios = require("axios"); // usually pre-imported in OA

// GET
const { data } = await axios.get(url);
const { data } = await axios.get(url, { params: { page: 1, limit: 10 } });

// POST
const { data } = await axios.post(url, { name: "Kartik", age: 21 });
// axios auto-serializes JSON and sets Content-Type!

// PUT / PATCH / DELETE
await axios.put(url, bodyData);
await axios.patch(url, bodyData);
await axios.delete(url);

// Error handling
try {
    const { data } = await axios.get(url);
} catch (err) {
    console.log(err.response?.status);  // 404, 500, etc.
    console.log(err.response?.data);    // error body
}
```

### fetch vs axios — Quick Comparison
| Feature | fetch | axios |
|---------|-------|-------|
| Built-in? | Yes (browsers + Node 18+) | No (needs import) |
| JSON parsing | Manual: `res.json()` | Auto: `{ data }` |
| Error on 404/500 | No! Must check `res.ok` | Yes, throws automatically |
| Content-Type | Must set manually | Auto for JSON |
| Request body | Must `JSON.stringify()` | Auto serialization |

---

## 3. Pagination — The Complete Template

### Template A: Using `fetch`

```javascript
// ⭐ THE TEMPLATE — MEMORIZE THIS
async function getAllData(baseUrl) {
    const fetchJSON = async (url) => (await fetch(url)).json();
    
    // Determine separator: ? or &
    const separator = baseUrl.includes("?") ? "&" : "?";
    
    const first = await fetchJSON(`${baseUrl}${separator}page=1`);
    const allData = [...first.data];
    
    for (let page = 2; page <= first.total_pages; page++) {
        const resp = await fetchJSON(`${baseUrl}${separator}page=${page}`);
        allData.push(...resp.data);
    }
    
    return allData;
}
```

### Template B: Using `axios`

```javascript
async function getAllData(baseUrl) {
    const first = (await axios.get(baseUrl, { params: { page: 1 } })).data;
    const allData = [...first.data];
    
    for (let page = 2; page <= first.total_pages; page++) {
        const resp = (await axios.get(baseUrl, { params: { page } })).data;
        allData.push(...resp.data);
    }
    
    return allData;
}
```

### Template C: Parallel Pagination (Faster)

```javascript
async function getAllDataParallel(baseUrl) {
    const fetchJSON = async (url) => (await fetch(url)).json();
    const sep = baseUrl.includes("?") ? "&" : "?";
    
    const first = await fetchJSON(`${baseUrl}${sep}page=1`);
    
    // Fetch all remaining pages in parallel!
    const promises = [];
    for (let p = 2; p <= first.total_pages; p++) {
        promises.push(fetchJSON(`${baseUrl}${sep}page=${p}`));
    }
    const pages = await Promise.all(promises);
    
    return [...first.data, ...pages.flatMap(p => p.data)];
}
```

---

## 4. Common OA Patterns — Solved

### Pattern 1: Movie Search + Filter + Sort

```mermaid
flowchart LR
    A["search?Title=batman"] --> B["Get all pages"]
    B --> C[".filter(year >= 2000)"]
    C --> D[".sort(by title)"]
    D --> E[".map(m => m.Title)"]
    
    style A fill:#1e3a5f,color:#fff
    style E fill:#2d6a4f,color:#fff
```

```javascript
async function getMovieTitles(substr) {
    const data = await getAllData(
        `https://jsonmock.hackerrank.com/api/movies/search?Title=${substr}`
    );
    
    return data
        .filter(m => parseInt(m.Year) >= 2000)
        .sort((a, b) => a.Title.localeCompare(b.Title))
        .map(m => m.Title);
}
```

### Pattern 2: Football — Count Goals/Wins

```javascript
async function getTotalGoals(team, year) {
    // Home games (team1)
    const home = await getAllData(
        `https://jsonmock.hackerrank.com/api/football_matches?year=${year}&team1=${team}`
    );
    const homeGoals = home.reduce((sum, m) => sum + parseInt(m.team1goals), 0);
    
    // Away games (team2)
    const away = await getAllData(
        `https://jsonmock.hackerrank.com/api/football_matches?year=${year}&team2=${team}`
    );
    const awayGoals = away.reduce((sum, m) => sum + parseInt(m.team2goals), 0);
    
    return homeGoals + awayGoals;
}
```

### Pattern 3: Transaction / E-commerce Totals

```javascript
async function getTotalAmount(username, status) {
    const data = await getAllData(
        `https://jsonmock.hackerrank.com/api/transactions?username=${username}`
    );
    
    return data
        .filter(t => t.status === status)
        .reduce((sum, t) => sum + parseFloat(t.amount.replace(/[,$]/g, "")), 0);
}
```

### Pattern 4: Country/City Population

```javascript
async function getCityData(country) {
    const data = await getAllData(
        `https://jsonmock.hackerrank.com/api/countries/search?name=${country}`
    );
    
    return data
        .filter(c => c.population > 1000000)
        .sort((a, b) => b.population - a.population)
        .map(c => `${c.name}: ${c.population}`);
}
```

### Pattern 5: Article/Comment Search

```javascript
async function getArticles(author) {
    const data = await getAllData(
        `https://jsonmock.hackerrank.com/api/articles?author=${author}`
    );
    
    return data
        .filter(a => a.title && a.title.length > 0)  // remove null/empty titles
        .sort((a, b) => (b.num_comments || 0) - (a.num_comments || 0))
        .map(a => a.title);
}
```

---

## 5. Common Gotchas

> [!warning] **Things that WILL trip you up in OAs:**

```javascript
// 1. String numbers — API returns "42" not 42
parseInt("42");           // 42
parseFloat("3.14");       // 3.14
Number("42");             // 42

// 2. ? vs & in URL
// If URL = "https://api.com/search"          → use ?page=1
// If URL = "https://api.com/search?q=test"   → use &page=1

// 3. data.total_pages might be called differently!
// Check: total_pages, totalPages, total, last_page, pages
// Read the first response to see the actual field name

// 4. Empty data array on last pages
// Always handle: resp.data might be []

// 5. Amount strings with $ and commas
"$1,234.56".replace(/[,$]/g, ""); // "1234.56"
parseFloat("$1,234.56".replace(/[,$]/g, "")); // 1234.56

// 6. Null/undefined fields
data.filter(item => item.title != null && item.title !== "");
// or: item.title?.length > 0

// 7. Sorting strings: use localeCompare
strings.sort((a, b) => a.localeCompare(b));

// 8. Sorting numbers: DON'T rely on default sort
numbers.sort((a, b) => a - b); // ascending
```

---

## 6. Complete OA Skeleton

> [!tip] **Copy this to OA editor on Day 0. Fill in the blanks.**

```javascript
"use strict";

// STEP 1: Helper
const fetchJSON = async (url) => (await fetch(url)).json();

// STEP 2: Pagination
async function getAllData(baseUrl) {
    const sep = baseUrl.includes("?") ? "&" : "?";
    const first = await fetchJSON(`${baseUrl}${sep}page=1`);
    const all = [...first.data];
    
    for (let p = 2; p <= first.total_pages; p++) {
        const resp = await fetchJSON(`${baseUrl}${sep}page=${p}`);
        all.push(...resp.data);
    }
    return all;
}

// STEP 3: Solve
async function solve(/* params from problem */) {
    const data = await getAllData(`ENDPOINT_URL?param=${value}`);
    
    return data
        .filter(item => /* condition */)
        .sort((a, b) => /* comparison */)
        .map(item => /* extract what's needed */);
}

// STEP 4: Run
solve(/* args */).then(result => {
    console.log(result);
    // or: process.stdout.write(JSON.stringify(result));
});
```

---

## 🔨 TYPE-IT Drills

> [!danger] **Do these from MEMORY. No peeking. Daily until automatic.**

### Drill 1: Write `fetchJSON` helper
```
Write the one-liner fetchJSON helper.
```
<details><summary>Answer</summary>

```javascript
const fetchJSON = async (url) => (await fetch(url)).json();
```
</details>

### Drill 2: Write pagination function
```
From memory: fetch all pages from a paginated API.
```
<details><summary>Answer</summary>

```javascript
async function getAllData(baseUrl) {
    const fetchJSON = async (url) => (await fetch(url)).json();
    const sep = baseUrl.includes("?") ? "&" : "?";
    const first = await fetchJSON(`${baseUrl}${sep}page=1`);
    const all = [...first.data];
    for (let p = 2; p <= first.total_pages; p++) {
        const resp = await fetchJSON(`${baseUrl}${sep}page=${p}`);
        all.push(...resp.data);
    }
    return all;
}
```
</details>

### Drill 3: Write a POST request
```
POST to /api/users with body { name: "Kartik", age: 21 } using fetch.
```
<details><summary>Answer</summary>

```javascript
const res = await fetch("/api/users", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ name: "Kartik", age: 21 }),
});
const data = await res.json();
```
</details>

### Drill 4: Full OA Problem
```
Given API: https://jsonmock.hackerrank.com/api/movies/search?Title={substr}
Response: { page, per_page, total, total_pages, data: [{Title, Year, imdbID}] }

Write a function that takes a substring, gets ALL movies matching it,
filters for Year >= 2010, sorts alphabetically by Title,
and returns array of titles.
```
<details><summary>Answer</summary>

```javascript
async function getRecentMovies(substr) {
    const fetchJSON = async (url) => (await fetch(url)).json();
    const base = `https://jsonmock.hackerrank.com/api/movies/search?Title=${substr}`;
    
    const first = await fetchJSON(`${base}&page=1`);
    const all = [...first.data];
    
    for (let p = 2; p <= first.total_pages; p++) {
        const resp = await fetchJSON(`${base}&page=${p}`);
        all.push(...resp.data);
    }
    
    return all
        .filter(m => parseInt(m.Year) >= 2010)
        .sort((a, b) => a.Title.localeCompare(b.Title))
        .map(m => m.Title);
}
```
</details>

---

## 🧪 Self-Test — The Final Check

> [!important] Before any OA, you should be able to:

- [ ] Write `fetchJSON` one-liner from memory in < 5 seconds
- [ ] Write full pagination function in < 30 seconds
- [ ] Write POST request with headers and body in < 15 seconds
- [ ] Handle `?` vs `&` URL params correctly
- [ ] Parse string numbers with `parseInt`/`parseFloat`
- [ ] Clean amount strings like "$1,234.56"
- [ ] Chain `.filter()` → `.sort()` → `.map()` fluently
- [ ] Write the same in axios (in case fetch isn't available)

---

#javascript #rest-api #fetch #axios #oa-prep #placement-arsenal
