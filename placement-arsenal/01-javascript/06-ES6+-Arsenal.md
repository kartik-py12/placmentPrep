# 🚀 ES6+ Arsenal — Modern JavaScript Features

> [!tip] Most interview coding questions expect ES6+ syntax. This is your everyday toolkit.

---

## 1. Destructuring — Extract Like a Pro

```javascript
// ━━━ ARRAY DESTRUCTURING ━━━
const [a, b, c] = [1, 2, 3];           // a=1, b=2, c=3
const [first, ...rest] = [1, 2, 3, 4]; // first=1, rest=[2,3,4]
const [x, , z] = [1, 2, 3];            // skip middle: x=1, z=3
const [p = 10, q = 20] = [5];          // defaults: p=5, q=20

// Swap without temp
let m = 1, n = 2;
[m, n] = [n, m]; // m=2, n=1

// Nested
const [[a1, a2], [b1, b2]] = [[1, 2], [3, 4]]; // a1=1, a2=2, b1=3, b2=4

// ━━━ OBJECT DESTRUCTURING ━━━
const { name, age } = { name: "Kartik", age: 21 };

// Rename
const { name: userName } = { name: "Kartik" }; // userName = "Kartik"

// Defaults
const { role = "user" } = {};  // role = "user"

// Nested
const { address: { city } } = { address: { city: "Jalandhar" } };

// Rest
const { a: x2, ...remaining } = { a: 1, b: 2, c: 3 }; // remaining = {b:2, c:3}

// Computed property names
const key = "name";
const { [key]: value } = { name: "Kartik" }; // value = "Kartik"

// ━━━ FUNCTION PARAMETER DESTRUCTURING ━━━
function display({ name, age, role = "user" }) {
    console.log(`${name}, ${age}, ${role}`);
}
display({ name: "Kartik", age: 21 });

// With array
function firstTwo([a, b]) {
    return a + b;
}
firstTwo([10, 20]); // 30
```

---

## 2. Spread & Rest — `...` Everywhere

```javascript
// ━━━ SPREAD (expand) ━━━
// Arrays
const merged = [...[1,2], ...[3,4]];       // [1,2,3,4]
const copy = [...original];                 // shallow copy
Math.max(...[1, 5, 3]);                     // 5
console.log(...[1, 2, 3]);                  // 1 2 3

// Objects
const merged = { ...obj1, ...obj2 };        // later wins on conflicts
const copy = { ...original };
const updated = { ...user, age: 22 };       // override age

// ━━━ REST (collect) ━━━
// Functions
function sum(...nums) { return nums.reduce((a, b) => a + b, 0); }

// Destructuring
const { a, ...rest } = { a: 1, b: 2, c: 3 }; // rest = {b:2, c:3}
const [first, ...others] = [1, 2, 3, 4];      // others = [2,3,4]

// Remove a key from object (immutably)
const { password, ...safeUser } = user; // safeUser has no password
```

---

## 3. Template Literals

```javascript
const name = "Kartik";

// Basic interpolation
`Hello ${name}!`;                // "Hello Kartik!"
`Sum: ${1 + 2}`;               // "Sum: 3"
`Status: ${age >= 18 ? "adult" : "minor"}`;

// Multi-line
const html = `
    <div>
        <h1>${name}</h1>
        <p>Age: ${21}</p>
    </div>
`;

// Tagged templates (advanced)
function highlight(strings, ...values) {
    return strings.reduce((result, str, i) => {
        return result + str + (values[i] ? `<b>${values[i]}</b>` : "");
    }, "");
}
highlight`Hello ${name}, you are ${21} years old`;
// "Hello <b>Kartik</b>, you are <b>21</b> years old"
```

---

## 4. Arrow Functions — Quick Reference

```javascript
// No params
const greet = () => "Hello";

// One param (parens optional)
const double = x => x * 2;

// Multiple params
const add = (a, b) => a + b;

// Multi-line (need return)
const process = (data) => {
    const filtered = data.filter(x => x > 0);
    return filtered.map(x => x * 2);
};

// Return object (wrap in parens!)
const makeObj = (name) => ({ name, type: "user" });

// ⚠️ Arrow functions DON'T have:
// - own `this` (inherits from parent scope)
// - `arguments` object
// - `new` (can't be used as constructor)
// - `prototype` property
```

---

## 5. Enhanced Object Literals

```javascript
const name = "Kartik";
const age = 21;

// Shorthand properties
const user = { name, age }; // same as { name: name, age: age }

// Shorthand methods
const obj = {
    greet() { return "Hello"; },          // instead of greet: function() {}
    async fetchData() { },                 // async method
    *generator() { yield 1; },            // generator method
};

// Computed property names
const key = "name";
const obj2 = { [key]: "Kartik" };         // { name: "Kartik" }
const obj3 = { [`${key}Upper`]: "KARTIK" }; // { nameUpper: "KARTIK" }
```

---

## 6. Modules (import/export)

```javascript
// ━━━ NAMED EXPORTS ━━━
// utils.js
export const PI = 3.14;
export function add(a, b) { return a + b; }
export class Calculator { }

// Import named
import { PI, add, Calculator } from "./utils.js";
import { add as sum } from "./utils.js";  // rename
import * as Utils from "./utils.js";       // import all
Utils.add(1, 2);

// ━━━ DEFAULT EXPORT (one per file) ━━━
// User.js
export default class User {
    constructor(name) { this.name = name; }
}

// Import default
import User from "./User.js";        // any name works
import MyUser from "./User.js";      // same thing

// ━━━ MIXED ━━━
import React, { useState, useEffect } from "react"; // default + named

// ━━━ CommonJS (Node.js) ━━━
// exports
module.exports = { add, subtract };
// or: module.exports = Calculator;

// imports
const { add, subtract } = require("./math");
// or: const Calculator = require("./Calculator");
```

---

## 7. Classes — Full Reference

```javascript
class Animal {
    // Public field
    type = "animal";
    
    // Private field (ES2022)
    #sound;
    
    // Static field
    static count = 0;
    
    constructor(name, sound) {
        this.name = name;
        this.#sound = sound;
        Animal.count++;
    }
    
    // Instance method
    speak() {
        return `${this.name} says ${this.#sound}`;
    }
    
    // Getter
    get info() {
        return `${this.name} (${this.type})`;
    }
    
    // Setter
    set rename(newName) {
        if (typeof newName !== "string") throw new Error("Name must be string");
        this.name = newName;
    }
    
    // Static method
    static getCount() {
        return Animal.count;
    }
    
    // Private method
    #validate() {
        return this.name.length > 0;
    }
}

// Inheritance
class Dog extends Animal {
    constructor(name) {
        super(name, "Woof");  // MUST call super before `this`
        this.tricks = [];
    }
    
    // Override parent method
    speak() {
        return `${super.speak()}! 🐕`;  // call parent's speak
    }
    
    learn(trick) {
        this.tricks.push(trick);
    }
}

const dog = new Dog("Rex");
dog.speak();        // "Rex says Woof! 🐕"
dog.info;           // "Rex (animal)"
dog.rename = "Max";
Dog.getCount();     // 1
```

---

## 8. Symbols, Iterators, Generators

```javascript
// ━━━ SYMBOLS ━━━
const id = Symbol("id");
const obj = { [id]: 123, name: "Kartik" };
obj[id];          // 123
Object.keys(obj); // ["name"] — symbols are NOT enumerable

// Well-known symbols
Symbol.iterator;  // make objects iterable
Symbol.toPrimitive; // custom type conversion

// ━━━ ITERATORS ━━━
const iterable = {
    [Symbol.iterator]() {
        let i = 0;
        return {
            next() {
                return i < 3 ? { value: i++, done: false } : { done: true };
            }
        };
    }
};
for (const val of iterable) console.log(val); // 0, 1, 2
[...iterable]; // [0, 1, 2]

// ━━━ GENERATORS ━━━
function* range(start, end) {
    for (let i = start; i <= end; i++) {
        yield i;
    }
}
[...range(1, 5)]; // [1, 2, 3, 4, 5]

// Infinite generator
function* fibonacci() {
    let [a, b] = [0, 1];
    while (true) {
        yield a;
        [a, b] = [b, a + b];
    }
}
const fib = fibonacci();
fib.next().value; // 0
fib.next().value; // 1
fib.next().value; // 1
fib.next().value; // 2
```

---

## 9. Other ES6+ Features

```javascript
// ━━━ Optional Chaining (?.) ━━━
user?.address?.city;
user?.getAge?.();
users?.[0]?.name;

// ━━━ Nullish Coalescing (??) ━━━
value ?? "default";  // only for null/undefined

// ━━━ Logical Assignment (ES2021) ━━━
x ||= "default";    // x = x || "default"
x ??= "default";    // x = x ?? "default"
x &&= transform(x); // x = x && transform(x)

// ━━━ Numeric Separators ━━━
const billion = 1_000_000_000;
const hex = 0xFF_FF_FF;

// ━━━ Promise.any + AggregateError (ES2021) ━━━
// ━━━ String.replaceAll (ES2021) ━━━
// ━━━ WeakRef + FinalizationRegistry (ES2021) ━━━
// ━━━ structuredClone (ES2022) ━━━
const deep = structuredClone(original);

// ━━━ Array.at() (ES2022) ━━━
[1,2,3].at(-1); // 3

// ━━━ Object.hasOwn() (ES2022) ━━━
Object.hasOwn(obj, "key"); // better than obj.hasOwnProperty("key")

// ━━━ Array.findLast / findLastIndex (ES2023) ━━━
[1,2,3,4].findLast(x => x % 2 === 0);      // 4
[1,2,3,4].findLastIndex(x => x % 2 === 0);  // 3

// ━━━ Object.groupBy (ES2024) ━━━
Object.groupBy([{age:20},{age:30},{age:20}], item => item.age);
// { 20: [{age:20},{age:20}], 30: [{age:30}] }
```

---

## 🔨 TYPE-IT Challenges

### Challenge 1: Destructure Everything
```
Given this API response, extract name, first hobby, and city using ONE destructuring statement:

const response = {
    data: {
        user: {
            name: "Kartik",
            hobbies: ["coding", "chess", "reading"],
            address: { city: "Jalandhar", state: "Punjab" }
        }
    }
};
```

<details>
<summary>Answer</summary>

```javascript
const {
    data: {
        user: {
            name,
            hobbies: [firstHobby],
            address: { city }
        }
    }
} = response;
// name = "Kartik", firstHobby = "coding", city = "Jalandhar"
```
</details>

### Challenge 2: Object Manipulation with Spread/Rest
```
Without mutating `original`, create a new object that:
1. Removes the `password` field
2. Adds `role: "admin"`
3. Updates `age` to 22

const original = { name: "Kartik", age: 21, password: "secret", email: "k@g.com" };
```

<details>
<summary>Answer</summary>

```javascript
const { password, ...rest } = original;
const updated = { ...rest, age: 22, role: "admin" };
// { name: "Kartik", age: 22, email: "k@g.com", role: "admin" }
```
</details>

### Challenge 3: Write a Generator
```
Write a generator function `range(start, end, step)` that yields numbers:
[...range(0, 10, 2)] → [0, 2, 4, 6, 8, 10]
[...range(5, 1, -1)] → [5, 4, 3, 2, 1]
```

<details>
<summary>Answer</summary>

```javascript
function* range(start, end, step = 1) {
    if (step > 0) {
        for (let i = start; i <= end; i += step) yield i;
    } else {
        for (let i = start; i >= end; i += step) yield i;
    }
}
```
</details>

---

## 🧪 Self-Test

- [ ] Nested destructuring with defaults from memory
- [ ] Remove key from object immutably using rest
- [ ] Named vs default exports syntax (both styles)
- [ ] Class with private field, static method, getter/setter
- [ ] `??` vs `||` — when each is appropriate
- [ ] Logical assignment operators: `??=`, `||=`, `&&=`
- [ ] Generator basics: `function*`, `yield`, `next()`

---

#javascript #es6 #modern-js #placement-arsenal
