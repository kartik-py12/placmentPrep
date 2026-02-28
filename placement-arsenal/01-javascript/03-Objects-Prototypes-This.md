# 🏗️ Objects, Prototypes & `this`

> [!quote] "Complex object traversal to get some data, multiple checks" — that's exactly what OAs test. Master this.

---

## 1. Object Creation — All the Ways

```javascript
// 1. Object Literal (most common)
const person = {
    name: "Kartik",
    age: 21,
    greet() {           // shorthand method
        return `Hi, I'm ${this.name}`;
    },
    "multi-word": true, // quoted key for special chars
    [1 + 1]: "two",    // computed property name → key is "2"
};

// 2. new Object()
const obj = new Object();
obj.name = "Kartik";

// 3. Object.create() — with prototype
const animal = { speak() { return "..."; } };
const dog = Object.create(animal);
dog.bark = function() { return "Woof!"; };
dog.speak(); // "..." — inherited from animal

// 4. Constructor Function
function Person(name, age) {
    this.name = name;
    this.age = age;
}
Person.prototype.greet = function() {
    return `Hi, I'm ${this.name}`;
};
const p = new Person("Kartik", 21);

// 5. Class (modern syntax, sugar over prototypes)
class User {
    #password;  // private field (ES2022)
    
    constructor(name, password) {
        this.name = name;
        this.#password = password;
    }
    
    greet() {
        return `Hi, I'm ${this.name}`;
    }
    
    static create(name) {
        return new User(name, "default123");
    }
    
    get info() {
        return `${this.name} (password hidden)`;
    }
    
    set rename(newName) {
        this.name = newName;
    }
}
```

---

## 2. Accessing & Manipulating Objects

```javascript
const user = {
    name: "Kartik",
    age: 21,
    address: {
        city: "Jalandhar",
        state: "Punjab",
    },
    hobbies: ["coding", "chess"],
};

// Dot notation
user.name;                  // "Kartik"
user.address.city;          // "Jalandhar"

// Bracket notation (dynamic keys, special chars)
user["name"];               // "Kartik"
const key = "age";
user[key];                  // 21

// Adding / Modifying
user.email = "k@gmail.com";
user["phone"] = "9876543210";

// Deleting
delete user.phone;

// Checking if key exists
"name" in user;                    // true
user.hasOwnProperty("name");      // true (own property only)
user.hasOwnProperty("toString");  // false (inherited)

// Object methods — KNOW ALL OF THESE
Object.keys(user);       // ["name", "age", "address", "hobbies", "email"]
Object.values(user);     // ["Kartik", 21, {...}, [...], "k@gmail.com"]
Object.entries(user);    // [["name","Kartik"], ["age",21], ...]
Object.assign({}, user); // shallow copy
{ ...user };             // shallow copy (spread)
Object.freeze(user);     // can't modify (shallow)
Object.seal(user);       // can modify existing, can't add/delete
Object.isFrozen(user);   // true/false
Object.isSealed(user);   // true/false

// fromEntries — reverse of entries
const entries = [["a", 1], ["b", 2]];
Object.fromEntries(entries); // { a: 1, b: 2 }

// Useful pattern: transform object values
const prices = { apple: 1, banana: 2, cherry: 3 };
const doubled = Object.fromEntries(
    Object.entries(prices).map(([key, val]) => [key, val * 2])
);
// { apple: 2, banana: 4, cherry: 6 }
```

---

## 3. The `this` Keyword — Biggest Confusion in JS

```mermaid
flowchart TD
    THIS["What is 'this'?"] --> Q1{"How was the function called?"}
    
    Q1 -->|"obj.method()"| A1["this = obj"]
    Q1 -->|"function()"| A2["this = window (or undefined in strict)"]
    Q1 -->|"new Constructor()"| A3["this = new object being created"]
    Q1 -->|"fn.call/apply/bind(obj)"| A4["this = obj (explicitly set)"]
    Q1 -->|"arrow function"| A5["this = inherited from enclosing scope"]
    Q1 -->|"event handler"| A6["this = element that triggered event"]
    
    style THIS fill:#e6b800,color:#000
    style A1 fill:#2d6a4f,color:#fff
    style A2 fill:#7b2d26,color:#fff
    style A3 fill:#1e3a5f,color:#fff
    style A4 fill:#4a1a6b,color:#fff
    style A5 fill:#6b5b1a,color:#fff
    style A6 fill:#3b82f6,color:#fff
```

```javascript
// RULE 1: Method call → this = object before the dot
const obj = {
    name: "Kartik",
    greet() {
        console.log(this.name); // "Kartik"
    }
};
obj.greet();

// RULE 2: Plain function call → this = window (or undefined in strict mode)
function standalone() {
    console.log(this); // window (non-strict) or undefined (strict)
}
standalone();

// RULE 3: new → this = newly created object
function Person(name) {
    this.name = name;  // this = new empty object
}
const p = new Person("Kartik"); // p = { name: "Kartik" }

// RULE 4: call/apply/bind → this = whatever you pass
function greet() {
    console.log(this.name);
}
greet.call({ name: "Kartik" }); // "Kartik"

// RULE 5: Arrow functions → this = lexical (from enclosing scope)
const obj2 = {
    name: "Kartik",
    greet: () => {
        console.log(this.name); // ❌ undefined! Arrow fn doesn't have own this
    },
    delayedGreet() {
        setTimeout(() => {
            console.log(this.name); // ✅ "Kartik" — arrow inherits from delayedGreet
        }, 100);
    }
};

// 🚨 THE TRAP — method reference loses `this`
const obj3 = {
    name: "Kartik",
    greet() { console.log(this.name); }
};
const fn = obj3.greet;
fn(); // ❌ undefined (plain function call, not method call!)
// Fix: const fn = obj3.greet.bind(obj3);
```

### `this` in Classes

```javascript
class Timer {
    constructor() {
        this.seconds = 0;
    }
    
    // ❌ Problem: callback loses `this`
    startBroken() {
        setInterval(function() {
            this.seconds++; // ❌ `this` is window/undefined, not Timer
        }, 1000);
    }
    
    // ✅ Fix 1: Arrow function (inherits `this` from startFixed)
    startFixed() {
        setInterval(() => {
            this.seconds++; // ✅ `this` is Timer instance
        }, 1000);
    }
    
    // ✅ Fix 2: bind
    startBind() {
        setInterval(function() {
            this.seconds++;
        }.bind(this), 1000);
    }
    
    // ✅ Fix 3: save reference
    startSelf() {
        const self = this;
        setInterval(function() {
            self.seconds++;
        }, 1000);
    }
}
```

---

## 4. Prototypes & Inheritance

```mermaid
flowchart TD
    subgraph PROTO_CHAIN["Prototype Chain"]
        A["dog = { bark() }"] -->|"__proto__"| B["Animal.prototype = { eat() }"]
        B -->|"__proto__"| C["Object.prototype = { toString(), ... }"]
        C -->|"__proto__"| D["null"]
    end
    
    E["dog.bark()"] -->|"Found on dog"| A
    F["dog.eat()"] -->|"Not on dog, check prototype"| B
    G["dog.toString()"] -->|"Not on dog or Animal, check next"| C
    H["dog.fly()"] -->|"Not found anywhere"| D
    H --> I["undefined"]
    
    style A fill:#2d6a4f,color:#fff
    style B fill:#1e3a5f,color:#fff
    style C fill:#4a1a6b,color:#fff
    style D fill:#7b2d26,color:#fff
```

```javascript
// Constructor + Prototype pattern
function Animal(name) {
    this.name = name;
}
Animal.prototype.eat = function() {
    return `${this.name} is eating`;
};

function Dog(name, breed) {
    Animal.call(this, name);  // Call parent constructor
    this.breed = breed;
}
// Set up inheritance
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;
Dog.prototype.bark = function() {
    return "Woof!";
};

const dog = new Dog("Rex", "Labrador");
dog.eat();  // "Rex is eating" (inherited from Animal)
dog.bark(); // "Woof!" (own method)

// Class syntax (same thing, cleaner)
class Animal2 {
    constructor(name) {
        this.name = name;
    }
    eat() {
        return `${this.name} is eating`;
    }
}

class Dog2 extends Animal2 {
    constructor(name, breed) {
        super(name);  // MUST call super before using `this`
        this.breed = breed;
    }
    bark() {
        return "Woof!";
    }
}
```

---

## 5. Deep Object Operations — THE OA STUFF

### Deep Clone

```javascript
// Shallow copy (nested objects still share references!)
const shallow = { ...original };
const shallow2 = Object.assign({}, original);

// Deep clone (multiple ways)

// Way 1: JSON (simple but loses functions, undefined, Date, etc.)
const deep = JSON.parse(JSON.stringify(original));

// Way 2: structuredClone (modern, handles more types)
const deep2 = structuredClone(original);

// Way 3: Recursive (full control)
function deepClone(obj) {
    if (obj === null || typeof obj !== "object") return obj;
    if (Array.isArray(obj)) return obj.map(item => deepClone(item));
    
    const clone = {};
    for (const key of Object.keys(obj)) {
        clone[key] = deepClone(obj[key]);
    }
    return clone;
}
```

### Deep Access / Traversal

```javascript
// Safely access nested properties
const data = {
    users: [
        { name: "Kartik", address: { city: "Jalandhar" } },
        { name: "Raj", address: null },
    ]
};

// Optional chaining — safe access
data?.users?.[0]?.address?.city;     // "Jalandhar"
data?.users?.[1]?.address?.city;     // undefined (no error)
data?.users?.[99]?.address?.city;    // undefined (no error)

// Get value at path (utility function)
function getNestedValue(obj, path) {
    return path.split(".").reduce((acc, key) => acc?.[key], obj);
}
getNestedValue(data, "users.0.address.city"); // "Jalandhar"

// Set value at path
function setNestedValue(obj, path, value) {
    const keys = path.split(".");
    const last = keys.pop();
    const target = keys.reduce((acc, key) => {
        if (!(key in acc)) acc[key] = {};
        return acc[key];
    }, obj);
    target[last] = value;
}
```

### Flatten Object

```javascript
// { a: { b: { c: 1 } }, d: 2 } → { "a.b.c": 1, "d": 2 }
function flattenObject(obj, prefix = "") {
    const result = {};
    for (const [key, value] of Object.entries(obj)) {
        const newKey = prefix ? `${prefix}.${key}` : key;
        if (typeof value === "object" && value !== null && !Array.isArray(value)) {
            Object.assign(result, flattenObject(value, newKey));
        } else {
            result[newKey] = value;
        }
    }
    return result;
}

// Unflatten: { "a.b.c": 1, "d": 2 } → { a: { b: { c: 1 } }, d: 2 }
function unflattenObject(obj) {
    const result = {};
    for (const [flatKey, value] of Object.entries(obj)) {
        const keys = flatKey.split(".");
        let current = result;
        for (let i = 0; i < keys.length - 1; i++) {
            if (!(keys[i] in current)) current[keys[i]] = {};
            current = current[keys[i]];
        }
        current[keys[keys.length - 1]] = value;
    }
    return result;
}
```

### Deep Compare

```javascript
function deepEqual(a, b) {
    if (a === b) return true;
    if (a == null || b == null) return false;
    if (typeof a !== typeof b) return false;
    
    if (typeof a === "object") {
        const keysA = Object.keys(a);
        const keysB = Object.keys(b);
        if (keysA.length !== keysB.length) return false;
        return keysA.every(key => deepEqual(a[key], b[key]));
    }
    
    return false;
}
```

### Complex Object Traversal Patterns

```javascript
// Find all values matching a condition in a deeply nested object
function findDeep(obj, predicate, path = "") {
    const results = [];
    for (const [key, value] of Object.entries(obj)) {
        const currentPath = path ? `${path}.${key}` : key;
        if (predicate(value, key)) {
            results.push({ path: currentPath, value });
        }
        if (typeof value === "object" && value !== null) {
            results.push(...findDeep(value, predicate, currentPath));
        }
    }
    return results;
}

// Example: Find all numbers > 100 in a nested object
const data = {
    a: 50,
    b: { c: 200, d: { e: 150, f: 10 } },
    g: [300, 5, 400],
};
findDeep(data, v => typeof v === "number" && v > 100);
// [{path:"b.c", value:200}, {path:"b.d.e", value:150}, ...]

// Transform all leaf values in nested object
function transformLeaves(obj, fn) {
    if (typeof obj !== "object" || obj === null) return fn(obj);
    if (Array.isArray(obj)) return obj.map(item => transformLeaves(item, fn));
    
    const result = {};
    for (const [key, value] of Object.entries(obj)) {
        result[key] = transformLeaves(value, fn);
    }
    return result;
}

// Double all numbers in nested object
transformLeaves(data, v => typeof v === "number" ? v * 2 : v);

// Group array of objects by key
function groupBy(arr, key) {
    return arr.reduce((acc, item) => {
        const group = typeof key === "function" ? key(item) : item[key];
        (acc[group] = acc[group] || []).push(item);
        return acc;
    }, {});
}

const people = [
    { name: "Kartik", city: "Jalandhar" },
    { name: "Raj", city: "Delhi" },
    { name: "Amit", city: "Jalandhar" },
];
groupBy(people, "city");
// { Jalandhar: [{...}, {...}], Delhi: [{...}] }
```

---

## 6. Destructuring with Objects

```javascript
// Basic
const { name, age } = { name: "Kartik", age: 21, city: "Jalandhar" };

// Rename
const { name: userName, age: userAge } = user;

// Default values
const { name, role = "user" } = { name: "Kartik" };

// Nested destructuring
const { address: { city, state } } = {
    address: { city: "Jalandhar", state: "Punjab" }
};

// Rest
const { name, ...rest } = { name: "Kartik", age: 21, city: "Jalandhar" };
// rest = { age: 21, city: "Jalandhar" }

// In function parameters
function display({ name, age, role = "user" }) {
    console.log(`${name}, ${age}, ${role}`);
}
display({ name: "Kartik", age: 21 });

// Swap variables
let a = 1, b = 2;
[a, b] = [b, a]; // a=2, b=1
```

---

## 🔨 TYPE-IT Challenges

### Challenge 1: Deep Get/Set
```
Implement get(obj, path, defaultValue) and set(obj, path, value):

const obj = { a: { b: { c: 42 } } };
get(obj, "a.b.c");           // 42
get(obj, "a.b.d", "N/A");   // "N/A"
set(obj, "a.b.d", 100);
get(obj, "a.b.d");           // 100
```

<details>
<summary>Answer</summary>

```javascript
function get(obj, path, defaultValue) {
    const result = path.split(".").reduce((acc, key) => acc?.[key], obj);
    return result === undefined ? defaultValue : result;
}

function set(obj, path, value) {
    const keys = path.split(".");
    const last = keys.pop();
    const target = keys.reduce((acc, key) => {
        if (typeof acc[key] !== "object" || acc[key] === null) acc[key] = {};
        return acc[key];
    }, obj);
    target[last] = value;
}
```
</details>

### Challenge 2: Flatten Object
```
Write flattenObject:

flattenObject({ a: { b: 1, c: { d: 2 } }, e: 3 })
// { "a.b": 1, "a.c.d": 2, "e": 3 }
```

<details>
<summary>Answer</summary>

```javascript
function flattenObject(obj, prefix = "") {
    const result = {};
    for (const [key, value] of Object.entries(obj)) {
        const newKey = prefix ? `${prefix}.${key}` : key;
        if (typeof value === "object" && value !== null && !Array.isArray(value)) {
            Object.assign(result, flattenObject(value, newKey));
        } else {
            result[newKey] = value;
        }
    }
    return result;
}
```
</details>

### Challenge 3: `this` Prediction
```
Predict ALL outputs WITHOUT running:

const obj = {
    name: "Kartik",
    regular: function() { console.log(this.name); },
    arrow: () => { console.log(this.name); },
    nested: {
        name: "Nested",
        greet() { console.log(this.name); }
    }
};

obj.regular();
obj.arrow();
obj.nested.greet();

const fn = obj.regular;
fn();

const fn2 = obj.nested.greet;
fn2();
```

<details>
<summary>Answer</summary>

```
"Kartik"    — obj.regular(): this = obj
undefined   — obj.arrow(): arrow fn, this = window/module (no own this)
"Nested"    — obj.nested.greet(): this = nested (object before dot)
undefined   — fn(): plain call, this = window/undefined
undefined   — fn2(): plain call, lost the obj.nested context
```
</details>

### Challenge 4: groupBy
```
Implement groupBy(arr, keyFn):

const data = [
    { name: "A", dept: "eng" },
    { name: "B", dept: "hr" },
    { name: "C", dept: "eng" },
    { name: "D", dept: "hr" },
    { name: "E", dept: "sales" },
];

groupBy(data, item => item.dept);
// { eng: [{A}, {C}], hr: [{B}, {D}], sales: [{E}] }
```

<details>
<summary>Answer</summary>

```javascript
function groupBy(arr, keyFn) {
    return arr.reduce((acc, item) => {
        const key = typeof keyFn === "function" ? keyFn(item) : item[keyFn];
        (acc[key] = acc[key] || []).push(item);
        return acc;
    }, {});
}
```
</details>

### Challenge 5: Deep Clone (Recursive)
```
Implement deepClone that handles objects, arrays, and primitives:

const original = { a: [1, { b: 2 }], c: { d: 3 } };
const clone = deepClone(original);
clone.a[1].b = 99;
console.log(original.a[1].b); // still 2 (not affected)
```

<details>
<summary>Answer</summary>

```javascript
function deepClone(obj) {
    if (obj === null || typeof obj !== "object") return obj;
    if (Array.isArray(obj)) return obj.map(item => deepClone(item));
    
    const clone = {};
    for (const key of Object.keys(obj)) {
        clone[key] = deepClone(obj[key]);
    }
    return clone;
}
```
</details>

### Challenge 6: Merge Objects Deep
```
Implement deepMerge(target, source) — like Object.assign but recursive:

const a = { x: 1, nested: { a: 1, b: 2 } };
const b = { y: 2, nested: { b: 3, c: 4 } };
deepMerge(a, b);
// { x: 1, y: 2, nested: { a: 1, b: 3, c: 4 } }
```

<details>
<summary>Answer</summary>

```javascript
function deepMerge(target, source) {
    const result = { ...target };
    for (const [key, value] of Object.entries(source)) {
        if (typeof value === "object" && value !== null && !Array.isArray(value)
            && typeof result[key] === "object" && result[key] !== null) {
            result[key] = deepMerge(result[key], value);
        } else {
            result[key] = value;
        }
    }
    return result;
}
```
</details>

---

## 🏢 Company-Asked Questions

| # | Question | Difficulty | Type |
|---|----------|------------|------|
| 1 | Flatten a deeply nested object | Medium | Coding |
| 2 | Implement deep clone | Medium | Coding |
| 3 | Explain `this` in 5 different contexts | Basic | Theory |
| 4 | What's the prototype chain? | Medium | Theory |
| 5 | Implement `groupBy` | Medium | Coding |
| 6 | Deep merge two objects | Medium-Hard | Coding |
| 7 | Implement `get(obj, path)` like Lodash | Medium | Coding |
| 8 | Explain `class` vs constructor function | Basic | Theory |
| 9 | What are getters/setters? | Basic | Theory |
| 10 | Traverse nested object, find all values matching condition | Hard | Coding |

---

## 🧪 Self-Test

- [ ] Flatten a nested object from memory
- [ ] Deep clone (recursive) from memory
- [ ] Predict `this` in 5 different scenarios
- [ ] `groupBy` implementation from memory
- [ ] `get(obj, path, default)` from memory
- [ ] Deep merge from memory
- [ ] All `Object.keys/values/entries/fromEntries` usage

---

#javascript #objects #prototypes #this #placement-arsenal
