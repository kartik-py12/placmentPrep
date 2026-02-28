# 🎯 Functions, Scope & Closures

> [!quote] "Closures are asked in EVERY JS interview. Not knowing them = instant reject."

---

## 1. Function Types — All the Ways to Write Them

```mermaid
flowchart TD
    FN["Functions in JS"] --> DEC["Declaration"]
    FN --> EXP["Expression"]
    FN --> ARR["Arrow"]
    FN --> IIFE["IIFE"]
    FN --> GEN["Generator"]
    
    DEC --> D1["Hoisted ✅"]
    EXP --> E1["NOT hoisted ❌"]
    ARR --> A1["No own 'this' ❌"]
    IIFE --> I1["Runs immediately"]
    GEN --> G1["Yields values"]
    
    style DEC fill:#2d6a4f,color:#fff
    style EXP fill:#1e3a5f,color:#fff
    style ARR fill:#7b2d26,color:#fff
    style IIFE fill:#4a1a6b,color:#fff
    style GEN fill:#6b5b1a,color:#fff
```

```javascript
// 1. Function Declaration — HOISTED (can call before definition)
greet(); // ✅ Works!
function greet() {
    console.log("Hello");
}

// 2. Function Expression — NOT hoisted
// greetExpr(); // ❌ TypeError: greetExpr is not a function
const greetExpr = function() {
    console.log("Hello");
};

// 3. Named Function Expression (useful for recursion + stack traces)
const factorial = function fact(n) {
    return n <= 1 ? 1 : n * fact(n - 1);
};

// 4. Arrow Function — NO own `this`, NO `arguments`, NO hoisting
const add = (a, b) => a + b;           // implicit return
const square = x => x * x;              // single param: no parens needed
const getObj = () => ({ key: "value" }); // return object: wrap in ()
const doStuff = (a, b) => {             // multi-line: explicit return
    const sum = a + b;
    return sum;
};

// 5. IIFE (Immediately Invoked Function Expression)
(function() {
    console.log("Runs immediately!");
})();

// Arrow IIFE
(() => {
    console.log("Arrow IIFE!");
})();

// IIFE with params
(function(name) {
    console.log(`Hello ${name}`);
})("Kartik");

// 6. Generator Function
function* counter() {
    yield 1;
    yield 2;
    yield 3;
}
const gen = counter();
gen.next(); // { value: 1, done: false }
gen.next(); // { value: 2, done: false }
gen.next(); // { value: 3, done: false }
gen.next(); // { value: undefined, done: true }
```

---

## 2. Parameters — Default, Rest, Arguments

```javascript
// Default parameters
function greet(name = "World") {
    return `Hello, ${name}!`;
}
greet();         // "Hello, World!"
greet("Kartik"); // "Hello, Kartik!"

// Rest parameters (...rest) — collects remaining args into array
function sum(...numbers) {
    return numbers.reduce((acc, n) => acc + n, 0);
}
sum(1, 2, 3);    // 6
sum(1, 2, 3, 4); // 10

// Rest must be LAST parameter
function log(first, ...rest) {
    console.log(first); // 1
    console.log(rest);  // [2, 3, 4]
}
log(1, 2, 3, 4);

// arguments object (old way — NOT available in arrow functions)
function oldWay() {
    console.log(arguments);       // [1, 2, 3] (array-LIKE, not actual array)
    console.log([...arguments]);  // [1, 2, 3] (convert to real array)
}
oldWay(1, 2, 3);

// Arrow functions DON'T have arguments
const arrowFn = () => {
    // console.log(arguments); // ❌ ReferenceError
};
```

---

## 3. Scope — The Visibility Rules

```mermaid
flowchart TD
    GLOBAL["🌍 Global Scope<br/>var x = 1"] --> FUNC["🏠 Function Scope<br/>var y = 2"]
    FUNC --> BLOCK1["📦 Block Scope (if)<br/>let z = 3"]
    FUNC --> BLOCK2["📦 Block Scope (for)<br/>let i = 0"]
    
    BLOCK1 -.->|"Can access"| FUNC
    FUNC -.->|"Can access"| GLOBAL
    BLOCK1 -.->|"Can access"| GLOBAL
    
    GLOBAL -.-x|"❌ Cannot access"| FUNC
    FUNC -.-x|"❌ Cannot access"| BLOCK1
    
    style GLOBAL fill:#2d6a4f,color:#fff
    style FUNC fill:#1e3a5f,color:#fff
    style BLOCK1 fill:#7b2d26,color:#fff
    style BLOCK2 fill:#7b2d26,color:#fff
```

```javascript
// Global scope
var globalVar = "I'm global";
let globalLet = "I'm also global";

function outer() {
    // Function scope
    var funcVar = "I'm function-scoped";
    let funcLet = "I'm also function-scoped";
    
    if (true) {
        // Block scope
        var blockVar = "I leak out! (var ignores blocks)";
        let blockLet = "I stay here (let respects blocks)";
        const blockConst = "I stay here too";
    }
    
    console.log(blockVar);   // ✅ "I leak out!" — var ignores block scope
    // console.log(blockLet); // ❌ ReferenceError — let is block-scoped
}

outer();
// console.log(funcVar); // ❌ ReferenceError — function scope
```

> [!danger] **Key insight**: `var` only cares about **function** boundaries. `let`/`const` care about **block** boundaries (any `{}`).

---

## 4. Hoisting — What Moves to the Top

```mermaid
flowchart TD
    subgraph BEFORE["What You Write"]
        W1["console.log(a)"]
        W2["greet()"]
        W3["console.log(b)"]
        W4["var a = 5"]
        W5["function greet() { }"]
        W6["let b = 10"]
    end
    
    subgraph AFTER["What JS Engine Sees"]
        A1["function greet() { }  ← fully hoisted"]
        A2["var a;  ← declaration hoisted, value NOT"]
        A3["// let b — exists but in TDZ"]
        A4["console.log(a)  → undefined"]
        A5["greet()  → works!"]
        A6["console.log(b)  → ReferenceError"]
        A7["a = 5"]
        A8["b = 10"]
    end
    
    BEFORE --> AFTER
    
    style BEFORE fill:#1a1a2e,color:#e0e0e0
    style AFTER fill:#162447,color:#e0e0e0
```

```javascript
// What's hoisted and how:
console.log(a);     // undefined (var declaration hoisted, not value)
console.log(b);     // ❌ ReferenceError (TDZ)
console.log(c);     // ❌ ReferenceError (TDZ)
greet();            // ✅ "Hello!" (function declarations fully hoisted)
// greetExpr();     // ❌ TypeError (variable hoisted as undefined, not function)

var a = 5;
let b = 10;
const c = 15;
function greet() { console.log("Hello!"); }
var greetExpr = function() { console.log("Hi!"); };

// 🧠 Hoisting priority: function declarations > var > let/const (TDZ)
```

---

## 5. Closures — THE MOST IMPORTANT CONCEPT

```mermaid
flowchart TD
    subgraph OUTER["outer() — creates scope"]
        A["let count = 0"]
        subgraph INNER["inner() — the closure"]
            B["count++"]
            C["return count"]
        end
    end
    
    D["outer() returns inner"] --> E["inner still remembers count!"]
    E --> F["inner() → 1"]
    F --> G["inner() → 2"]
    G --> H["inner() → 3"]
    
    style OUTER fill:#1e3a5f,color:#fff
    style INNER fill:#2d6a4f,color:#fff
    style E fill:#e6b800,color:#000
```

> [!important] **Closure = A function that remembers variables from its outer scope, even after the outer function has returned.**

```javascript
// BASIC CLOSURE
function createCounter() {
    let count = 0;  // This variable is "enclosed"
    
    return function() {
        count++;
        return count;
    };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3
// count is NOT accessible from outside, but the inner function remembers it

// CLOSURE WITH MULTIPLE FUNCTIONS
function createPerson(name) {
    let age = 0;
    
    return {
        getName: () => name,
        getAge: () => age,
        birthday: () => ++age,
    };
}

const person = createPerson("Kartik");
person.birthday();
person.birthday();
console.log(person.getName()); // "Kartik"
console.log(person.getAge());  // 2
// name and age are private! Can't access directly
```

### The Classic Loop Problem (Asked in 90% of interviews)

```javascript
// ❌ THE BUG — var + setTimeout
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 1000);
}
// Output: 3, 3, 3
// Why? var is function-scoped. By the time setTimeout runs,
// the loop is done and i = 3. All three closures share the SAME i.

// ✅ FIX 1: Use let (creates new scope each iteration)
for (let i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 1000);
}
// Output: 0, 1, 2

// ✅ FIX 2: Use IIFE (creates new scope manually)
for (var i = 0; i < 3; i++) {
    (function(j) {
        setTimeout(() => console.log(j), 1000);
    })(i);
}
// Output: 0, 1, 2

// ✅ FIX 3: Use setTimeout's third parameter
for (var i = 0; i < 3; i++) {
    setTimeout((j) => console.log(j), 1000, i);
}
// Output: 0, 1, 2
```

### Practical Closure Patterns

```javascript
// 1. Function Factory
function multiplier(factor) {
    return (number) => number * factor;
}
const double = multiplier(2);
const triple = multiplier(3);
double(5);  // 10
triple(5);  // 15

// 2. Memoization using closure
function memoize(fn) {
    const cache = {};
    return function(...args) {
        const key = JSON.stringify(args);
        if (key in cache) return cache[key];
        return cache[key] = fn.apply(this, args);
    };
}
const memoFib = memoize(function fib(n) {
    return n <= 1 ? n : memoFib(n - 1) + memoFib(n - 2);
});

// 3. Private variables (Module Pattern)
const bankAccount = (function() {
    let balance = 0;  // private
    
    return {
        deposit: (amount) => balance += amount,
        withdraw: (amount) => {
            if (amount > balance) return "Insufficient funds";
            return balance -= amount;
        },
        getBalance: () => balance,
    };
})();

bankAccount.deposit(100);
bankAccount.withdraw(30);
bankAccount.getBalance(); // 70
// bankAccount.balance;   // undefined — it's private!

// 4. Event handlers with data
function createButton(label) {
    return function onClick() {
        console.log(`Button "${label}" clicked`);
    };
}
// Each button remembers its own label
const btn1Handler = createButton("Submit");
const btn2Handler = createButton("Cancel");
```

---

## 6. Scope Chain & Lexical Scoping

```javascript
// Lexical scope = where the function is WRITTEN, not where it's CALLED
const x = "global";

function outer() {
    const x = "outer";
    
    function inner() {
        const x = "inner";
        console.log(x); // "inner" — found in own scope
    }
    
    function inner2() {
        console.log(x); // "outer" — not in own scope, goes up to outer
    }
    
    inner();
    inner2();
}

outer();

// TRICKY: Function defined in one place, called from another
function outer() {
    const secret = "I'm from outer";
    return function inner() {
        console.log(secret);
    };
}

function unrelated() {
    const secret = "I'm from unrelated";
    const fn = outer();
    fn(); // "I'm from outer" — lexical scope, not call-site scope!
}
unrelated();
```

---

## 7. `call`, `bind`, `apply` (Function Methods)

```mermaid
flowchart LR
    subgraph METHODS["Function Methods"]
        CALL["call(thisArg, arg1, arg2)"]
        APPLY["apply(thisArg, [arg1, arg2])"]
        BIND["bind(thisArg, arg1) → new fn"]
    end
    
    CALL --> R1["Invokes immediately"]
    APPLY --> R2["Invokes immediately"]
    BIND --> R3["Returns new function"]
    
    style CALL fill:#2d6a4f,color:#fff
    style APPLY fill:#1e3a5f,color:#fff
    style BIND fill:#7b2d26,color:#fff
```

```javascript
function introduce(greeting, punctuation) {
    return `${greeting}, I'm ${this.name}${punctuation}`;
}

const person = { name: "Kartik" };

// call — pass args individually
introduce.call(person, "Hello", "!");     // "Hello, I'm Kartik!"

// apply — pass args as array
introduce.apply(person, ["Hi", "."]);     // "Hi, I'm Kartik."

// bind — returns NEW function with `this` locked
const kartikIntro = introduce.bind(person, "Hey");
kartikIntro("!");   // "Hey, I'm Kartik!"
kartikIntro("?");   // "Hey, I'm Kartik?"

// Real-world: Borrowing methods
const arr = { 0: "a", 1: "b", 2: "c", length: 3 };
const realArr = Array.prototype.slice.call(arr); // ["a", "b", "c"]
// or: [].slice.call(arr)
// or: Array.from(arr) (modern way)

// Real-world: Max of array
Math.max.apply(null, [1, 5, 3]);  // 5
Math.max(...[1, 5, 3]);           // 5 (modern way with spread)
```

---

## 🔨 TYPE-IT Challenges

### Challenge 1: Create a `once()` function
```
Write a function `once(fn)` that takes a function and returns a new function
that can only be called ONCE. Subsequent calls return the first result.

const onceAdd = once((a, b) => a + b);
console.log(onceAdd(2, 3)); // 5
console.log(onceAdd(4, 5)); // 5 (returns cached result)
console.log(onceAdd(6, 7)); // 5
```

<details>
<summary>Answer</summary>

```javascript
function once(fn) {
    let called = false;
    let result;
    return function(...args) {
        if (!called) {
            called = true;
            result = fn.apply(this, args);
        }
        return result;
    };
}
```
</details>

### Challenge 2: Create a counter with reset
```
Write createCounter(initial) that returns an object with:
- increment() → returns ++count
- decrement() → returns --count
- reset() → sets count back to initial, returns initial
- getCount() → returns current count

const counter = createCounter(5);
counter.increment(); // 6
counter.increment(); // 7
counter.decrement(); // 6
counter.reset();     // 5
counter.getCount();  // 5
```

<details>
<summary>Answer</summary>

```javascript
function createCounter(initial) {
    let count = initial;
    return {
        increment: () => ++count,
        decrement: () => --count,
        reset: () => (count = initial),
        getCount: () => count,
    };
}
```
</details>

### Challenge 3: The Classic Loop Problem
```
WITHOUT running it, predict the output:

for (var i = 0; i < 5; i++) {
    setTimeout(function() {
        console.log(i);
    }, i * 1000);
}

Then write 3 different fixes to make it print 0, 1, 2, 3, 4.
```

<details>
<summary>Answer</summary>

Output: `5, 5, 5, 5, 5` (all print 5, each 1 second apart)

Fix 1: `let`
```javascript
for (let i = 0; i < 5; i++) {
    setTimeout(() => console.log(i), i * 1000);
}
```

Fix 2: IIFE
```javascript
for (var i = 0; i < 5; i++) {
    (function(j) {
        setTimeout(() => console.log(j), j * 1000);
    })(i);
}
```

Fix 3: setTimeout third arg
```javascript
for (var i = 0; i < 5; i++) {
    setTimeout((j) => console.log(j), i * 1000, i);
}
```
</details>

### Challenge 4: Implement `bind` yourself
```
Write Function.prototype.myBind that works like the native bind.
It should:
- Set `this` context
- Support partial application
- Return a new function

function greet(greeting, punct) {
    return `${greeting}, ${this.name}${punct}`;
}
const bound = greet.myBind({ name: "Kartik" }, "Hello");
bound("!"); // "Hello, Kartik!"
```

<details>
<summary>Answer</summary>

```javascript
Function.prototype.myBind = function(context, ...args) {
    const fn = this;
    return function(...newArgs) {
        return fn.apply(context, [...args, ...newArgs]);
    };
};
```
</details>

### Challenge 5: Closure Scope Chain
```
Predict the output WITHOUT running:

function outer() {
    let a = 1;
    function middle() {
        let b = 2;
        function inner() {
            let c = 3;
            console.log(a + b + c);
        }
        inner();
        a = 10;
    }
    middle();
    middle();
}
outer();
```

<details>
<summary>Answer</summary>

```
6   → first middle(): a=1, b=2, c=3 → 1+2+3=6, then a becomes 10
15  → second middle(): a=10, b=2 (new b), c=3 (new c) → 10+2+3=15
```

Key: `a` is in outer's scope (shared). `b` and `c` are created fresh each call.
</details>

### Challenge 6: Create `partial()` function
```
Write a function `partial(fn, ...presetArgs)` that returns a new function
with some arguments pre-filled.

function add(a, b, c) { return a + b + c; }
const add5 = partial(add, 5);
console.log(add5(3, 2)); // 10

const add5and3 = partial(add, 5, 3);
console.log(add5and3(2)); // 10
```

<details>
<summary>Answer</summary>

```javascript
function partial(fn, ...presetArgs) {
    return function(...laterArgs) {
        return fn(...presetArgs, ...laterArgs);
    };
}
```
</details>

---

## 🏢 Company-Asked Questions

> [!example] **Frequently asked by**: Amazon, Flipkart, Razorpay, Juspay, startups

| # | Question | Difficulty | Asked At |
|---|----------|------------|----------|
| 1 | Explain closure with an example | Basic | Everywhere |
| 2 | var vs let vs const differences | Basic | Everywhere |
| 3 | What is hoisting? Does let hoist? | Medium | Amazon, Flipkart |
| 4 | for loop with var + setTimeout output | Medium | 90% of interviews |
| 5 | Implement `once()`, `memoize()`, `debounce()` | Medium-Hard | Razorpay, startups |
| 6 | Implement `bind()` polyfill | Hard | Juspay, Amazon |
| 7 | Explain event loop + setTimeout + Promise order | Hard | Everywhere |
| 8 | What is the module pattern? | Medium | Startups |
| 9 | Difference between call, apply, bind | Medium | Everywhere |
| 10 | IIFE — why use it? When? | Medium | Startups, Amazon |

---

## 🧪 Self-Test

> Close this file. Can you write from memory:

- [ ] A closure-based counter (increment, decrement, reset)
- [ ] `once()` function implementation
- [ ] The classic `var + setTimeout` bug and 3 fixes
- [ ] Difference between `call`, `apply`, `bind`
- [ ] `bind` polyfill (5 lines)
- [ ] `memoize()` function using closure

---

#javascript #closures #scope #functions #placement-arsenal
