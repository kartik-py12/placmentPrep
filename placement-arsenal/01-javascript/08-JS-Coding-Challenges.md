# 💪 JS Coding Challenges — 50+ Problems

> [!danger] **RULE: Don't read solutions first. Open VS Code. Type. Struggle. THEN check.**
> Every problem you solve by typing builds muscle memory. Every problem you just read = forgotten in 2 days.

---

## How to Use This File

```mermaid
flowchart LR
    A["Read Problem"] --> B["Think 2 min"]
    B --> C["Code in VS Code"]
    C --> D{"Works?"}
    D -->|Yes| E["✅ Move on"]
    D -->|No| F["Debug 5 min"]
    F --> G{"Still stuck?"}
    G -->|Yes| H["Check solution"]
    G -->|No| E
    H --> I["TYPE the solution<br/>(don't copy-paste)"]
    I --> J["Retry from memory tomorrow"]
    
    style E fill:#2d6a4f,color:#fff
    style H fill:#7b2d26,color:#fff
    style I fill:#e6b800,color:#000
```

---

## 🟢 Section 1: Basic (Warm-up)

### P1: Reverse a String
```
Input: "hello" → Output: "olleh"
Input: "JavaScript" → Output: "tpircSavaJ"
```
<details><summary>Solution</summary>

```javascript
const reverse = str => [...str].reverse().join("");
// or: str.split("").reverse().join("")
```
</details>

### P2: Check Palindrome
```
Input: "racecar" → true
Input: "A man, a plan, a canal: Panama" → true (ignore non-alphanumeric)
```
<details><summary>Solution</summary>

```javascript
function isPalindrome(str) {
    const clean = str.toLowerCase().replace(/[^a-z0-9]/g, "");
    return clean === [...clean].reverse().join("");
}
```
</details>

### P3: FizzBuzz
```
Print 1 to n. Multiples of 3 → "Fizz", 5 → "Buzz", both → "FizzBuzz"
```
<details><summary>Solution</summary>

```javascript
function fizzBuzz(n) {
    return Array.from({ length: n }, (_, i) => {
        const num = i + 1;
        if (num % 15 === 0) return "FizzBuzz";
        if (num % 3 === 0) return "Fizz";
        if (num % 5 === 0) return "Buzz";
        return num;
    });
}
```
</details>

### P4: Count Vowels
```
Input: "Hello World" → 3
```
<details><summary>Solution</summary>

```javascript
const countVowels = str => (str.match(/[aeiou]/gi) || []).length;
// or: [...str.toLowerCase()].filter(c => "aeiou".includes(c)).length
```
</details>

### P5: Capitalize First Letter of Each Word
```
Input: "hello world from javascript" → "Hello World From Javascript"
```
<details><summary>Solution</summary>

```javascript
const capitalize = str => str.split(" ")
    .map(w => w.charAt(0).toUpperCase() + w.slice(1))
    .join(" ");
```
</details>

### P6: Remove Duplicates from Array
```
Input: [1, 2, 2, 3, 4, 4, 5] → [1, 2, 3, 4, 5]
```
<details><summary>Solution</summary>

```javascript
const unique = arr => [...new Set(arr)];
// or: arr.filter((val, idx) => arr.indexOf(val) === idx)
```
</details>

### P7: Find Maximum in Array (Without Math.max)
```
Input: [3, 7, 2, 9, 1] → 9
```
<details><summary>Solution</summary>

```javascript
const max = arr => arr.reduce((a, b) => a > b ? a : b);
```
</details>

### P8: Flatten Array (One Level)
```
Input: [[1, 2], [3, 4], [5]] → [1, 2, 3, 4, 5]
```
<details><summary>Solution</summary>

```javascript
const flatten = arr => arr.flat();
// or: arr.reduce((acc, val) => acc.concat(val), [])
// or: [].concat(...arr)
```
</details>

---

## 🟡 Section 2: Intermediate

### P9: Chunk Array
```
chunk([1,2,3,4,5,6,7], 3) → [[1,2,3], [4,5,6], [7]]
```
<details><summary>Solution</summary>

```javascript
function chunk(arr, size) {
    const result = [];
    for (let i = 0; i < arr.length; i += size) {
        result.push(arr.slice(i, i + size));
    }
    return result;
}
```
</details>

### P10: Frequency Counter
```
Input: "aabbbcccc" → { a: 2, b: 3, c: 4 }
Input: [1,1,2,3,3,3] → { 1: 2, 2: 1, 3: 3 }
```
<details><summary>Solution</summary>

```javascript
const freq = arr => arr.reduce((acc, val) => {
    acc[val] = (acc[val] || 0) + 1;
    return acc;
}, {});
// Works for both strings (use [...str]) and arrays
```
</details>

### P11: Anagram Check
```
isAnagram("listen", "silent") → true
isAnagram("hello", "world") → false
```
<details><summary>Solution</summary>

```javascript
const isAnagram = (a, b) => {
    const sort = s => [...s.toLowerCase()].sort().join("");
    return sort(a) === sort(b);
};
```
</details>

### P12: Two Sum (Return Indices)
```
twoSum([2, 7, 11, 15], 9) → [0, 1]
```
<details><summary>Solution</summary>

```javascript
function twoSum(nums, target) {
    const map = new Map();
    for (let i = 0; i < nums.length; i++) {
        const complement = target - nums[i];
        if (map.has(complement)) return [map.get(complement), i];
        map.set(nums[i], i);
    }
    return [];
}
```
</details>

### P13: Group By Key
```
const data = [
    { name: "A", dept: "eng" },
    { name: "B", dept: "hr" },
    { name: "C", dept: "eng" },
];
groupBy(data, "dept") → { eng: [{A}, {C}], hr: [{B}] }
```
<details><summary>Solution</summary>

```javascript
function groupBy(arr, key) {
    return arr.reduce((acc, item) => {
        const group = typeof key === "function" ? key(item) : item[key];
        (acc[group] = acc[group] || []).push(item);
        return acc;
    }, {});
}
```
</details>

### P14: Debounce
```
Implement debounce(fn, delay) — delays execution until after `delay` ms of inactivity.
```
<details><summary>Solution</summary>

```javascript
function debounce(fn, delay) {
    let timer;
    return function(...args) {
        clearTimeout(timer);
        timer = setTimeout(() => fn.apply(this, args), delay);
    };
}
```
</details>

### P15: Throttle
```
Implement throttle(fn, limit) — ensures fn is called at most once per `limit` ms.
```
<details><summary>Solution</summary>

```javascript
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
```
</details>

### P16: Deep Flatten Array
```
Input: [1, [2, [3, [4, [5]]]]] → [1, 2, 3, 4, 5]
```
<details><summary>Solution</summary>

```javascript
// Method 1: Built-in
const flat = arr => arr.flat(Infinity);

// Method 2: Recursive
function deepFlatten(arr) {
    return arr.reduce((acc, val) =>
        Array.isArray(val) ? acc.concat(deepFlatten(val)) : acc.concat(val)
    , []);
}

// Method 3: Iterative with stack
function flattenIter(arr) {
    const stack = [...arr];
    const result = [];
    while (stack.length) {
        const val = stack.pop();
        Array.isArray(val) ? stack.push(...val) : result.unshift(val);
    }
    return result;
}
```
</details>

### P17: Intersection of Two Arrays
```
intersection([1,2,3,4], [3,4,5,6]) → [3, 4]
```
<details><summary>Solution</summary>

```javascript
const intersection = (a, b) => {
    const setB = new Set(b);
    return [...new Set(a)].filter(x => setB.has(x));
};
```
</details>

### P18: String Compression
```
Input: "aaabbbcccc" → "a3b3c4"
Input: "abc" → "abc" (no compression if count is 1)
```
<details><summary>Solution</summary>

```javascript
function compress(str) {
    let result = "";
    let count = 1;
    for (let i = 0; i < str.length; i++) {
        if (str[i] === str[i + 1]) {
            count++;
        } else {
            result += str[i] + (count > 1 ? count : "");
            count = 1;
        }
    }
    return result;
}
```
</details>

---

## 🔴 Section 3: Hard

### P19: Curry Function
```
function add(a, b, c) { return a + b + c; }
const curriedAdd = curry(add);
curriedAdd(1)(2)(3)    // 6
curriedAdd(1, 2)(3)    // 6
curriedAdd(1)(2, 3)    // 6
curriedAdd(1, 2, 3)    // 6
```
<details><summary>Solution</summary>

```javascript
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn.apply(this, args);
        }
        return (...args2) => curried(...args, ...args2);
    };
}
```
</details>

### P20: Memoize Function
```
Implement memoize(fn) with cache:
const memoAdd = memoize((a, b) => { console.log("computing"); return a + b; });
memoAdd(1, 2); // "computing" → 3
memoAdd(1, 2); // 3 (no "computing" — cached!)
```
<details><summary>Solution</summary>

```javascript
function memoize(fn) {
    const cache = new Map();
    return function(...args) {
        const key = JSON.stringify(args);
        if (cache.has(key)) return cache.get(key);
        const result = fn.apply(this, args);
        cache.set(key, result);
        return result;
    };
}
```
</details>

### P21: Deep Clone Object
```
Handles nested objects, arrays, and primitives.
const original = { a: [1, { b: 2 }], c: { d: 3 } };
const clone = deepClone(original);
clone.a[1].b = 99;
original.a[1].b; // still 2
```
<details><summary>Solution</summary>

```javascript
function deepClone(obj) {
    if (obj === null || typeof obj !== "object") return obj;
    if (Array.isArray(obj)) return obj.map(deepClone);
    return Object.fromEntries(
        Object.entries(obj).map(([k, v]) => [k, deepClone(v)])
    );
}
```
</details>

### P22: Flatten Object
```
flattenObj({ a: { b: 1, c: { d: 2 } }, e: 3 })
→ { "a.b": 1, "a.c.d": 2, "e": 3 }
```
<details><summary>Solution</summary>

```javascript
function flattenObj(obj, prefix = "") {
    return Object.entries(obj).reduce((acc, [key, val]) => {
        const newKey = prefix ? `${prefix}.${key}` : key;
        if (typeof val === "object" && val !== null && !Array.isArray(val)) {
            Object.assign(acc, flattenObj(val, newKey));
        } else {
            acc[newKey] = val;
        }
        return acc;
    }, {});
}
```
</details>

### P23: Implement Promise.all
```
promiseAll([Promise.resolve(1), Promise.resolve(2), Promise.resolve(3)])
    .then(console.log); // [1, 2, 3]
```
<details><summary>Solution</summary>

```javascript
function promiseAll(promises) {
    return new Promise((resolve, reject) => {
        if (promises.length === 0) return resolve([]);
        const results = [];
        let completed = 0;
        promises.forEach((p, i) => {
            Promise.resolve(p).then(val => {
                results[i] = val;
                if (++completed === promises.length) resolve(results);
            }).catch(reject);
        });
    });
}
```
</details>

### P24: Event Emitter
```
Implement EventEmitter with on(), off(), emit(), once():
const emitter = new EventEmitter();
emitter.on("data", (val) => console.log(val));
emitter.emit("data", 42); // logs 42
```
<details><summary>Solution</summary>

```javascript
class EventEmitter {
    constructor() {
        this.events = {};
    }
    
    on(event, fn) {
        (this.events[event] = this.events[event] || []).push(fn);
        return this;
    }
    
    off(event, fn) {
        this.events[event] = (this.events[event] || []).filter(f => f !== fn);
        return this;
    }
    
    emit(event, ...args) {
        (this.events[event] || []).forEach(fn => fn(...args));
        return this;
    }
    
    once(event, fn) {
        const wrapper = (...args) => {
            fn(...args);
            this.off(event, wrapper);
        };
        this.on(event, wrapper);
        return this;
    }
}
```
</details>

### P25: Pipe & Compose
```
const add1 = x => x + 1;
const double = x => x * 2;

pipe(add1, double)(5)    // (5+1)*2 = 12
compose(double, add1)(5) // (5+1)*2 = 12
```
<details><summary>Solution</summary>

```javascript
const pipe = (...fns) => x => fns.reduce((v, f) => f(v), x);
const compose = (...fns) => x => fns.reduceRight((v, f) => f(v), x);
```
</details>

### P26: LRU Cache
```
const cache = new LRUCache(2);
cache.put(1, "a");
cache.put(2, "b");
cache.get(1);      // "a"
cache.put(3, "c"); // evicts key 2
cache.get(2);      // -1
```
<details><summary>Solution</summary>

```javascript
class LRUCache {
    constructor(capacity) {
        this.capacity = capacity;
        this.cache = new Map();
    }
    
    get(key) {
        if (!this.cache.has(key)) return -1;
        const val = this.cache.get(key);
        this.cache.delete(key);
        this.cache.set(key, val); // move to end (most recent)
        return val;
    }
    
    put(key, value) {
        if (this.cache.has(key)) this.cache.delete(key);
        this.cache.set(key, value);
        if (this.cache.size > this.capacity) {
            // delete first (oldest) entry
            this.cache.delete(this.cache.keys().next().value);
        }
    }
}
```
</details>

### P27: Implement `once(fn)`
```
const onceAdd = once((a, b) => a + b);
onceAdd(2, 3); // 5
onceAdd(4, 5); // 5 (cached)
```
<details><summary>Solution</summary>

```javascript
function once(fn) {
    let called = false, result;
    return function(...args) {
        if (!called) { called = true; result = fn.apply(this, args); }
        return result;
    };
}
```
</details>

### P28: Convert Object to Query String & Back
```
toQueryString({ name: "Kartik", age: 21, city: "Jalandhar" })
→ "name=Kartik&age=21&city=Jalandhar"

fromQueryString("name=Kartik&age=21&city=Jalandhar")
→ { name: "Kartik", age: "21", city: "Jalandhar" }
```
<details><summary>Solution</summary>

```javascript
const toQueryString = obj =>
    Object.entries(obj).map(([k, v]) => `${encodeURIComponent(k)}=${encodeURIComponent(v)}`).join("&");

const fromQueryString = str =>
    Object.fromEntries(str.split("&").map(pair => pair.split("=").map(decodeURIComponent)));
```
</details>

---

## 🟣 Section 4: Insane (Razorpay/Juspay Level)

### P29: Implement `JSON.stringify` (simplified)
```
Handle: strings, numbers, booleans, null, arrays, objects
myStringify({ a: 1, b: [2, "hello", null, true] })
→ '{"a":1,"b":[2,"hello",null,true]}'
```
<details><summary>Solution</summary>

```javascript
function myStringify(value) {
    if (value === null) return "null";
    if (typeof value === "string") return `"${value}"`;
    if (typeof value === "number" || typeof value === "boolean") return String(value);
    if (Array.isArray(value)) return `[${value.map(myStringify).join(",")}]`;
    if (typeof value === "object") {
        const pairs = Object.entries(value)
            .filter(([_, v]) => v !== undefined)
            .map(([k, v]) => `"${k}":${myStringify(v)}`);
        return `{${pairs.join(",")}}`;
    }
    return undefined;
}
```
</details>

### P30: Implement `Array.prototype.reduce`
```
[1,2,3,4].myReduce((acc, val) => acc + val, 0) // 10
```
<details><summary>Solution</summary>

```javascript
Array.prototype.myReduce = function(callback, initialValue) {
    let acc = initialValue;
    let startIdx = 0;
    if (acc === undefined) {
        acc = this[0];
        startIdx = 1;
    }
    for (let i = startIdx; i < this.length; i++) {
        acc = callback(acc, this[i], i, this);
    }
    return acc;
};
```
</details>

### P31: Deep Comparison
```
deepEqual({ a: [1, { b: 2 }] }, { a: [1, { b: 2 }] }) → true
deepEqual({ a: 1 }, { a: "1" }) → false
```
<details><summary>Solution</summary>

```javascript
function deepEqual(a, b) {
    if (a === b) return true;
    if (a == null || b == null) return false;
    if (typeof a !== typeof b) return false;
    if (typeof a !== "object") return false;
    
    if (Array.isArray(a) !== Array.isArray(b)) return false;
    
    const keysA = Object.keys(a);
    const keysB = Object.keys(b);
    if (keysA.length !== keysB.length) return false;
    
    return keysA.every(key => deepEqual(a[key], b[key]));
}
```
</details>

### P32: Implement `setInterval` using `setTimeout`
<details><summary>Solution</summary>

```javascript
function mySetInterval(fn, delay) {
    let cancelled = false;
    function tick() {
        if (!cancelled) {
            fn();
            setTimeout(tick, delay);
        }
    }
    setTimeout(tick, delay);
    return { clear: () => { cancelled = true; } };
}
```
</details>

### P33: Async Task Queue (Max Concurrency)
```
Run async tasks with max N running at a time:
const queue = new TaskQueue(3);
queue.add(() => fetch("/api/1"));
queue.add(() => fetch("/api/2"));
// ... max 3 running simultaneously
```
<details><summary>Solution</summary>

```javascript
class TaskQueue {
    constructor(concurrency) {
        this.concurrency = concurrency;
        this.running = 0;
        this.queue = [];
    }
    
    add(task) {
        return new Promise((resolve, reject) => {
            this.queue.push({ task, resolve, reject });
            this.run();
        });
    }
    
    run() {
        while (this.running < this.concurrency && this.queue.length) {
            const { task, resolve, reject } = this.queue.shift();
            this.running++;
            task().then(resolve).catch(reject).finally(() => {
                this.running--;
                this.run();
            });
        }
    }
}
```
</details>

### P34: Implement `bind` Polyfill
<details><summary>Solution</summary>

```javascript
Function.prototype.myBind = function(context, ...args) {
    const fn = this;
    return function(...newArgs) {
        return fn.apply(context, [...args, ...newArgs]);
    };
};
```
</details>

### P35: camelCase ↔ snake_case Converter
```
toCamelCase("hello_world_foo") → "helloWorldFoo"
toSnakeCase("helloWorldFoo") → "hello_world_foo"
```
<details><summary>Solution</summary>

```javascript
const toCamelCase = str => str.replace(/_([a-z])/g, (_, c) => c.toUpperCase());
const toSnakeCase = str => str.replace(/[A-Z]/g, c => `_${c.toLowerCase()}`);
```
</details>

---

## 📊 Progress Tracker

| # | Problem | Difficulty | Solved Without Help? | Retry Needed? |
|---|---------|-----------|---------------------|--------------|
| 1-8 | Basic Section | 🟢 | ⬜ | ⬜ |
| 9-18 | Intermediate | 🟡 | ⬜ | ⬜ |
| 19-28 | Hard | 🔴 | ⬜ | ⬜ |
| 29-35 | Insane | 🟣 | ⬜ | ⬜ |

> [!tip] **Target**: Solve all 🟢🟡 without help. Solve 70%+ of 🔴 without help. Be able to explain 🟣 approach.

---

#javascript #coding-challenges #practice #placement-arsenal
