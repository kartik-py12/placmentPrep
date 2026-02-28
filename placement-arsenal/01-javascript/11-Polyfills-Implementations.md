# 🛠️ Polyfills & Implementations — Build JS from Scratch

> [!danger] **If you can BUILD it, you UNDERSTAND it. Interviewers love asking polyfills. These are the top 20 most-asked.**

---

## The Hit List

```mermaid
flowchart LR
    subgraph "🔥 MOST ASKED"
        A["map"] --> B["filter"] --> C["reduce"]
        D["bind"] --> E["call"] --> F["apply"]
    end
    subgraph "⚡ FREQUENTLY ASKED"
        G["Promise"] --> H["Promise.all"]
        I["debounce"] --> J["throttle"]
        K["flat/deepFlatten"]
    end
    subgraph "💎 IMPRESSIVE"
        L["Promise.allSettled"]
        M["Promise.race"]
        N["JSON.stringify"]
        O["Object.assign"]
        P["instanceof"]
        Q["new keyword"]
    end
    
    style A fill:#dc2626,color:#fff
    style D fill:#dc2626,color:#fff
    style G fill:#ea580c,color:#fff
    style L fill:#7c3aed,color:#fff
```

---

## 1. Array Polyfills

### `Array.prototype.map`

```javascript
Array.prototype.myMap = function(callback, thisArg) {
    const result = [];
    for (let i = 0; i < this.length; i++) {
        if (i in this) { // handle sparse arrays
            result.push(callback.call(thisArg, this[i], i, this));
        } else {
            result.length++;
        }
    }
    return result;
};

// Test
console.log([1, 2, 3].myMap(x => x * 2)); // [2, 4, 6]
console.log([1, 2, 3].myMap((x, i) => x + i)); // [1, 3, 5]
```

### `Array.prototype.filter`

```javascript
Array.prototype.myFilter = function(callback, thisArg) {
    const result = [];
    for (let i = 0; i < this.length; i++) {
        if (i in this && callback.call(thisArg, this[i], i, this)) {
            result.push(this[i]);
        }
    }
    return result;
};

// Test
console.log([1, 2, 3, 4, 5].myFilter(x => x > 3)); // [4, 5]
```

### `Array.prototype.reduce`

```javascript
Array.prototype.myReduce = function(callback, initialValue) {
    let acc;
    let startIndex;
    
    if (initialValue !== undefined) {
        acc = initialValue;
        startIndex = 0;
    } else {
        if (this.length === 0) throw new TypeError("Reduce of empty array with no initial value");
        acc = this[0];
        startIndex = 1;
    }
    
    for (let i = startIndex; i < this.length; i++) {
        if (i in this) {
            acc = callback(acc, this[i], i, this);
        }
    }
    return acc;
};

// Test
console.log([1, 2, 3, 4].myReduce((acc, x) => acc + x, 0)); // 10
console.log([1, 2, 3, 4].myReduce((acc, x) => acc + x));     // 10 (no init)
```

### `Array.prototype.forEach`

```javascript
Array.prototype.myForEach = function(callback, thisArg) {
    for (let i = 0; i < this.length; i++) {
        if (i in this) {
            callback.call(thisArg, this[i], i, this);
        }
    }
};
```

### `Array.prototype.find`

```javascript
Array.prototype.myFind = function(callback, thisArg) {
    for (let i = 0; i < this.length; i++) {
        if (i in this && callback.call(thisArg, this[i], i, this)) {
            return this[i];
        }
    }
    return undefined;
};
```

### `Array.prototype.every` / `some`

```javascript
Array.prototype.myEvery = function(callback, thisArg) {
    for (let i = 0; i < this.length; i++) {
        if (i in this && !callback.call(thisArg, this[i], i, this)) {
            return false;
        }
    }
    return true;
};

Array.prototype.mySome = function(callback, thisArg) {
    for (let i = 0; i < this.length; i++) {
        if (i in this && callback.call(thisArg, this[i], i, this)) {
            return true;
        }
    }
    return false;
};
```

### `Array.prototype.flat`

```javascript
// Simple version (depth = 1)
Array.prototype.myFlat = function(depth = 1) {
    const result = [];
    
    const flatten = (arr, d) => {
        for (const item of arr) {
            if (Array.isArray(item) && d > 0) {
                flatten(item, d - 1);
            } else {
                result.push(item);
            }
        }
    };
    
    flatten(this, depth);
    return result;
};

// Test
console.log([1, [2, [3, [4]]]].myFlat());    // [1, 2, [3, [4]]]
console.log([1, [2, [3, [4]]]].myFlat(2));    // [1, 2, 3, [4]]
console.log([1, [2, [3, [4]]]].myFlat(Infinity)); // [1, 2, 3, 4]
```

---

## 2. Function Polyfills (call / apply / bind)

### `Function.prototype.call`

```javascript
Function.prototype.myCall = function(context, ...args) {
    context = context ?? globalThis; // null/undefined → global
    context = Object(context);        // primitives → wrapper objects
    
    const key = Symbol("temp");       // unique key to avoid collision
    context[key] = this;              // this = the function being called
    const result = context[key](...args);
    delete context[key];
    return result;
};

// Test
function greet(greeting) {
    return `${greeting}, ${this.name}!`;
}
console.log(greet.myCall({ name: "Kartik" }, "Hello")); // "Hello, Kartik!"
```

### `Function.prototype.apply`

```javascript
Function.prototype.myApply = function(context, args = []) {
    context = context ?? globalThis;
    context = Object(context);
    
    const key = Symbol("temp");
    context[key] = this;
    const result = context[key](...args);
    delete context[key];
    return result;
};

// Test
console.log(Math.max.myApply(null, [1, 5, 3])); // 5
```

### `Function.prototype.bind`

```javascript
Function.prototype.myBind = function(context, ...outerArgs) {
    const fn = this;
    
    return function bound(...innerArgs) {
        // Handle new keyword
        if (new.target) {
            return new fn(...outerArgs, ...innerArgs);
        }
        return fn.apply(context, [...outerArgs, ...innerArgs]);
    };
};

// Test
const obj = { name: "Kartik" };
function greet(greeting, punct) {
    return `${greeting}, ${this.name}${punct}`;
}
const bound = greet.myBind(obj, "Hello");
console.log(bound("!")); // "Hello, Kartik!"
```

> [!tip] **Interview pattern: call = C for Comma (args separated by commas), apply = A for Array (args as array)**

---

## 3. Promise Polyfills

### `Promise` (Full Implementation)

```javascript
class MyPromise {
    #state = "pending";    // pending | fulfilled | rejected
    #value = undefined;
    #callbacks = [];

    constructor(executor) {
        const resolve = (value) => {
            if (this.#state !== "pending") return;
            if (value instanceof MyPromise) {
                value.then(resolve, reject);
                return;
            }
            this.#state = "fulfilled";
            this.#value = value;
            this.#callbacks.forEach(cb => cb.onFulfilled(value));
        };

        const reject = (reason) => {
            if (this.#state !== "pending") return;
            this.#state = "rejected";
            this.#value = reason;
            this.#callbacks.forEach(cb => cb.onRejected(reason));
        };

        try {
            executor(resolve, reject);
        } catch (err) {
            reject(err);
        }
    }

    then(onFulfilled, onRejected) {
        return new MyPromise((resolve, reject) => {
            const handle = () => {
                try {
                    if (this.#state === "fulfilled") {
                        const result = typeof onFulfilled === "function"
                            ? onFulfilled(this.#value)
                            : this.#value;
                        resolve(result);
                    } else if (this.#state === "rejected") {
                        if (typeof onRejected === "function") {
                            resolve(onRejected(this.#value));
                        } else {
                            reject(this.#value);
                        }
                    }
                } catch (err) {
                    reject(err);
                }
            };

            if (this.#state === "pending") {
                this.#callbacks.push({
                    onFulfilled: () => queueMicrotask(handle),
                    onRejected: () => queueMicrotask(handle),
                });
            } else {
                queueMicrotask(handle);
            }
        });
    }

    catch(onRejected) {
        return this.then(null, onRejected);
    }

    finally(callback) {
        return this.then(
            value => MyPromise.resolve(callback()).then(() => value),
            reason => MyPromise.resolve(callback()).then(() => { throw reason; })
        );
    }

    static resolve(value) {
        if (value instanceof MyPromise) return value;
        return new MyPromise(resolve => resolve(value));
    }

    static reject(reason) {
        return new MyPromise((_, reject) => reject(reason));
    }
}
```

### `Promise.all`

```javascript
function promiseAll(promises) {
    return new Promise((resolve, reject) => {
        const results = [];
        let completed = 0;
        const arr = Array.from(promises);
        
        if (arr.length === 0) return resolve([]);
        
        arr.forEach((p, i) => {
            Promise.resolve(p).then(value => {
                results[i] = value; // maintain order!
                completed++;
                if (completed === arr.length) resolve(results);
            }).catch(reject); // first rejection rejects all
        });
    });
}

// Test
promiseAll([
    Promise.resolve(1),
    Promise.resolve(2),
    Promise.resolve(3),
]).then(console.log); // [1, 2, 3]
```

### `Promise.allSettled`

```javascript
function promiseAllSettled(promises) {
    return new Promise((resolve) => {
        const results = [];
        let completed = 0;
        const arr = Array.from(promises);
        
        if (arr.length === 0) return resolve([]);
        
        arr.forEach((p, i) => {
            Promise.resolve(p)
                .then(value => {
                    results[i] = { status: "fulfilled", value };
                })
                .catch(reason => {
                    results[i] = { status: "rejected", reason };
                })
                .finally(() => {
                    completed++;
                    if (completed === arr.length) resolve(results);
                });
        });
    });
}
```

### `Promise.race`

```javascript
function promiseRace(promises) {
    return new Promise((resolve, reject) => {
        Array.from(promises).forEach(p => {
            Promise.resolve(p).then(resolve).catch(reject);
        });
    });
}
```

### `Promise.any`

```javascript
function promiseAny(promises) {
    return new Promise((resolve, reject) => {
        const errors = [];
        let rejected = 0;
        const arr = Array.from(promises);
        
        if (arr.length === 0) {
            return reject(new AggregateError([], "All promises were rejected"));
        }
        
        arr.forEach((p, i) => {
            Promise.resolve(p).then(resolve).catch(err => {
                errors[i] = err;
                rejected++;
                if (rejected === arr.length) {
                    reject(new AggregateError(errors, "All promises were rejected"));
                }
            });
        });
    });
}
```

---

## 4. Utility Polyfills

### `debounce`

```javascript
function debounce(fn, delay) {
    let timer;
    return function(...args) {
        clearTimeout(timer);
        timer = setTimeout(() => fn.apply(this, args), delay);
    };
}
// Leading edge debounce
function debounceLeading(fn, delay) {
    let timer;
    return function(...args) {
        if (!timer) fn.apply(this, args);
        clearTimeout(timer);
        timer = setTimeout(() => { timer = null; }, delay);
    };
}
```

### `throttle`

```javascript
function throttle(fn, delay) {
    let lastRun = 0;
    let timer;
    return function(...args) {
        const now = Date.now();
        const remaining = delay - (now - lastRun);
        clearTimeout(timer);
        if (remaining <= 0) {
            fn.apply(this, args);
            lastRun = now;
        } else {
            timer = setTimeout(() => {
                fn.apply(this, args);
                lastRun = Date.now();
            }, remaining);
        }
    };
}
```

### `curry`

```javascript
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn.apply(this, args);
        }
        return function(...nextArgs) {
            return curried.apply(this, [...args, ...nextArgs]);
        };
    };
}

// Test
const add = curry((a, b, c) => a + b + c);
console.log(add(1)(2)(3));    // 6
console.log(add(1, 2)(3));    // 6
console.log(add(1)(2, 3));    // 6
```

### `memoize`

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

// Test
const factorial = memoize(n => n <= 1 ? 1 : n * factorial(n - 1));
console.log(factorial(5)); // 120
```

### `deepClone`

```javascript
function deepClone(obj) {
    if (obj === null || typeof obj !== "object") return obj;
    if (obj instanceof Date) return new Date(obj);
    if (obj instanceof RegExp) return new RegExp(obj);
    if (obj instanceof Set) return new Set([...obj].map(deepClone));
    if (obj instanceof Map) {
        return new Map([...obj].map(([k, v]) => [deepClone(k), deepClone(v)]));
    }
    
    const clone = Array.isArray(obj) ? [] : {};
    for (const key in obj) {
        if (obj.hasOwnProperty(key)) {
            clone[key] = deepClone(obj[key]);
        }
    }
    return clone;
}
```

### `Object.assign` Polyfill

```javascript
function myObjectAssign(target, ...sources) {
    if (target == null) throw new TypeError("Cannot convert undefined or null to object");
    target = Object(target);
    
    for (const source of sources) {
        if (source == null) continue;
        for (const key of [...Object.keys(source), ...Object.getOwnPropertySymbols(source)]) {
            if (Object.prototype.hasOwnProperty.call(source, key)) {
                target[key] = source[key];
            }
        }
    }
    return target;
}
```

### `instanceof` Polyfill

```javascript
function myInstanceof(obj, Constructor) {
    if (obj === null || (typeof obj !== "object" && typeof obj !== "function")) {
        return false;
    }
    let proto = Object.getPrototypeOf(obj);
    while (proto !== null) {
        if (proto === Constructor.prototype) return true;
        proto = Object.getPrototypeOf(proto);
    }
    return false;
}

// Test
console.log(myInstanceof([], Array));   // true
console.log(myInstanceof([], Object));  // true
console.log(myInstanceof({}, Array));   // false
```

### `new` Keyword Polyfill

```javascript
function myNew(Constructor, ...args) {
    const obj = Object.create(Constructor.prototype);
    const result = Constructor.apply(obj, args);
    return result instanceof Object ? result : obj;
}

// Test
function Person(name) { this.name = name; }
const p = myNew(Person, "Kartik");
console.log(p.name);                  // "Kartik"
console.log(p instanceof Person);     // true
```

### `EventEmitter`

```javascript
class EventEmitter {
    #events = {};
    
    on(event, listener) {
        (this.#events[event] ??= []).push(listener);
        return this;
    }
    
    off(event, listener) {
        this.#events[event] = (this.#events[event] || [])
            .filter(l => l !== listener && l._original !== listener);
        return this;
    }
    
    once(event, listener) {
        const wrapper = (...args) => {
            listener.apply(this, args);
            this.off(event, wrapper);
        };
        wrapper._original = listener;
        return this.on(event, wrapper);
    }
    
    emit(event, ...args) {
        (this.#events[event] || []).forEach(l => l.apply(this, args));
        return this;
    }
}

// Test
const emitter = new EventEmitter();
emitter.on("greet", name => console.log(`Hello, ${name}!`));
emitter.emit("greet", "Kartik"); // Hello, Kartik!
```

---

## 5. Quick Reference — What to Build for Each Company

| Company Type | Expected Polyfills |
|---|---|
| **Startups (12-25L)** | map, filter, reduce, bind, debounce, throttle, Promise.all |
| **Product (Razorpay/Juspay)** | All above + curry, memoize, EventEmitter, deepClone |
| **FAANG/Big Tech** | All above + full Promise, new, instanceof, pipe/compose |

---

## 🔨 TYPE-IT Drills

### Drill 1: Write `Array.prototype.myMap` from scratch
<details><summary>Answer</summary>

```javascript
Array.prototype.myMap = function(cb, thisArg) {
    const result = [];
    for (let i = 0; i < this.length; i++) {
        if (i in this) result.push(cb.call(thisArg, this[i], i, this));
        else result.length++;
    }
    return result;
};
```
</details>

### Drill 2: Write `Array.prototype.myReduce` from scratch
<details><summary>Answer</summary>

```javascript
Array.prototype.myReduce = function(cb, init) {
    let acc = init !== undefined ? init : this[0];
    let start = init !== undefined ? 0 : 1;
    if (this.length === 0 && init === undefined) throw new TypeError("Reduce of empty array");
    for (let i = start; i < this.length; i++) {
        if (i in this) acc = cb(acc, this[i], i, this);
    }
    return acc;
};
```
</details>

### Drill 3: Write `Function.prototype.myBind` from scratch
<details><summary>Answer</summary>

```javascript
Function.prototype.myBind = function(ctx, ...outer) {
    const fn = this;
    return function bound(...inner) {
        if (new.target) return new fn(...outer, ...inner);
        return fn.apply(ctx, [...outer, ...inner]);
    };
};
```
</details>

### Drill 4: Write `Promise.all` from scratch
<details><summary>Answer</summary>

```javascript
function promiseAll(promises) {
    return new Promise((resolve, reject) => {
        const results = [];
        let done = 0;
        const arr = Array.from(promises);
        if (!arr.length) return resolve([]);
        arr.forEach((p, i) => {
            Promise.resolve(p).then(val => {
                results[i] = val;
                if (++done === arr.length) resolve(results);
            }).catch(reject);
        });
    });
}
```
</details>

### Drill 5: Write `debounce` and `throttle`
<details><summary>Answer</summary>

```javascript
function debounce(fn, delay) {
    let timer;
    return function(...args) {
        clearTimeout(timer);
        timer = setTimeout(() => fn.apply(this, args), delay);
    };
}

function throttle(fn, delay) {
    let last = 0, timer;
    return function(...args) {
        const now = Date.now();
        clearTimeout(timer);
        if (now - last >= delay) {
            fn.apply(this, args);
            last = now;
        } else {
            timer = setTimeout(() => {
                fn.apply(this, args);
                last = Date.now();
            }, delay - (now - last));
        }
    };
}
```
</details>

### Drill 6: Write `curry` from scratch
<details><summary>Answer</summary>

```javascript
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) return fn.apply(this, args);
        return (...next) => curried.apply(this, [...args, ...next]);
    };
}
```
</details>

---

## 🧪 Self-Test — Polyfill Readiness

> [!important] Grade yourself honestly:

| Polyfill | Can Type It? | < 2 min? | Handles Edge Cases? |
|---|---|---|---|
| myMap | ⬜ | ⬜ | ⬜ |
| myFilter | ⬜ | ⬜ | ⬜ |
| myReduce | ⬜ | ⬜ | ⬜ |
| myBind | ⬜ | ⬜ | ⬜ |
| myCall | ⬜ | ⬜ | ⬜ |
| myApply | ⬜ | ⬜ | ⬜ |
| Promise.all | ⬜ | ⬜ | ⬜ |
| debounce | ⬜ | ⬜ | ⬜ |
| throttle | ⬜ | ⬜ | ⬜ |
| curry | ⬜ | ⬜ | ⬜ |
| deepClone | ⬜ | ⬜ | ⬜ |
| EventEmitter | ⬜ | ⬜ | ⬜ |

**Target: All ✅ within 1 week of starting practice.**

---

#javascript #polyfills #interview #placement-arsenal
