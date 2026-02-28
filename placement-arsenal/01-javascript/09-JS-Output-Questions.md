# 🧠 JS Output Questions — "What's the Output?"

> [!quote] "Companies LOVE these. They test if you truly understand JS internals, not just syntax."

> [!danger] **For each question: predict the output FIRST, then check. If wrong, understand WHY before moving on.**

---

## 🔥 Hoisting & Scope

### Q1
```javascript
console.log(a);
console.log(b);
var a = 1;
let b = 2;
```
<details><summary>Output</summary>

```
undefined
ReferenceError: Cannot access 'b' before initialization
```
`var` is hoisted (initialized to `undefined`). `let` is hoisted but in TDZ.
</details>

### Q2
```javascript
var x = 1;
function foo() {
    console.log(x);
    var x = 2;
    console.log(x);
}
foo();
```
<details><summary>Output</summary>

```
undefined
2
```
Local `var x` is hoisted inside `foo()`, shadowing global `x`. First log sees hoisted `undefined`.
</details>

### Q3
```javascript
function test() {
    var a = b = 5;
}
test();
console.log(b);
console.log(typeof a);
```
<details><summary>Output</summary>

```
5
"undefined"
```
`b = 5` creates a global variable (no `var`!). `var a` is local to `test()`.
</details>

---

## 🔥 Closures

### Q4
```javascript
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 100);
}
```
<details><summary>Output</summary>

```
3
3
3
```
`var` is function-scoped. By the time callbacks run, loop is done, `i = 3`.
</details>

### Q5
```javascript
for (let i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 100);
}
```
<details><summary>Output</summary>

```
0
1
2
```
`let` creates new binding per iteration.
</details>

### Q6
```javascript
const funcs = [];
for (var i = 0; i < 3; i++) {
    funcs.push(() => i);
}
console.log(funcs.map(f => f()));
```
<details><summary>Output</summary>

```
[3, 3, 3]
```
All closures share same `i` (var). After loop, `i = 3`.
</details>

### Q7
```javascript
function createCounter() {
    let count = 0;
    return {
        increment: () => ++count,
        getCount: () => count,
    };
}
const c1 = createCounter();
const c2 = createCounter();
c1.increment();
c1.increment();
c2.increment();
console.log(c1.getCount());
console.log(c2.getCount());
```
<details><summary>Output</summary>

```
2
1
```
Each call to `createCounter()` creates a separate closure with its own `count`.
</details>

---

## 🔥 `this` Keyword

### Q8
```javascript
const obj = {
    name: "Kartik",
    greet: function() {
        console.log(this.name);
    },
    greetArrow: () => {
        console.log(this.name);
    }
};
obj.greet();
obj.greetArrow();
```
<details><summary>Output</summary>

```
"Kartik"
undefined
```
Regular function: `this` = `obj`. Arrow function: `this` = enclosing scope (global/module).
</details>

### Q9
```javascript
const obj = {
    name: "Kartik",
    greet() {
        return function() {
            console.log(this.name);
        };
    }
};
obj.greet()();
```
<details><summary>Output</summary>

```
undefined
```
`obj.greet()` returns a regular function. When called as `fn()`, `this` = global/undefined.
</details>

### Q10
```javascript
const obj = {
    name: "Kartik",
    greet() {
        return () => {
            console.log(this.name);
        };
    }
};
obj.greet()();
```
<details><summary>Output</summary>

```
"Kartik"
```
Arrow function inherits `this` from `greet()`, where `this = obj`.
</details>

### Q11
```javascript
function Person(name) {
    this.name = name;
    this.greet = () => console.log(this.name);
}
const p = new Person("Kartik");
const greet = p.greet;
greet();
```
<details><summary>Output</summary>

```
"Kartik"
```
Arrow function captures `this` from constructor call, which is the new instance. Even when extracted, `this` is locked.
</details>

---

## 🔥 Event Loop & Async

### Q12
```javascript
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
```
<details><summary>Output</summary>

```
1
4
3
2
```
Sync (1, 4) → Microtask (3) → Macrotask (2)
</details>

### Q13
```javascript
console.log("start");

setTimeout(() => console.log("timeout"), 0);

Promise.resolve()
    .then(() => console.log("promise 1"))
    .then(() => console.log("promise 2"));

console.log("end");
```
<details><summary>Output</summary>

```
start
end
promise 1
promise 2
timeout
```
</details>

### Q14
```javascript
async function foo() {
    console.log("A");
    const val = await Promise.resolve("B");
    console.log(val);
}
console.log("C");
foo();
console.log("D");
```
<details><summary>Output</summary>

```
C
A
D
B
```
`"C"` first. `foo()` logs `"A"`, hits `await` (rest becomes microtask). `"D"` runs. Then microtask `"B"`.
</details>

### Q15
```javascript
setTimeout(() => console.log("1"), 0);
setTimeout(() => console.log("2"), 0);

Promise.resolve().then(() => {
    console.log("3");
    Promise.resolve().then(() => console.log("4"));
});

Promise.resolve().then(() => console.log("5"));
```
<details><summary>Output</summary>

```
3
5
4
1
2
```
Microtasks: "3" (queues "4"), "5", then "4" (microtask queued during microtask phase). Then macrotasks: "1", "2".
</details>

### Q16
```javascript
console.log("start");

setTimeout(() => {
    console.log("timeout 1");
    Promise.resolve().then(() => console.log("promise inside timeout"));
}, 0);

setTimeout(() => console.log("timeout 2"), 0);

Promise.resolve().then(() => console.log("promise 1"));

console.log("end");
```
<details><summary>Output</summary>

```
start
end
promise 1
timeout 1
promise inside timeout
timeout 2
```
After each macrotask, all microtasks drain. So after "timeout 1", "promise inside timeout" runs before "timeout 2".
</details>

---

## 🔥 Type Coercion & Operators

### Q17
```javascript
console.log([] + []);
console.log([] + {});
console.log({} + []);
console.log([] == false);
console.log(!![] == true);
```
<details><summary>Output</summary>

```
""
"[object Object]"
"[object Object]"  (or 0, depends on context — as expression it's string)
true
true
```
`[]` converts to `""`. `{}` converts to `"[object Object]"`.
`[] == false`: both coerce to 0 → `0 == 0` → `true`.
`!![]`: `[]` is truthy → `![] = false` → `!![] = true`.
</details>

### Q18
```javascript
console.log(typeof null);
console.log(typeof undefined);
console.log(typeof NaN);
console.log(null == undefined);
console.log(null === undefined);
console.log(NaN === NaN);
```
<details><summary>Output</summary>

```
"object"
"undefined"
"number"
true
false
false
```
</details>

### Q19
```javascript
console.log(0.1 + 0.2 === 0.3);
console.log(1 < 2 < 3);
console.log(3 > 2 > 1);
```
<details><summary>Output</summary>

```
false     → 0.1 + 0.2 = 0.30000000000000004
true      → (1 < 2) = true, true < 3 → 1 < 3 → true
false     → (3 > 2) = true, true > 1 → 1 > 1 → false
```
</details>

### Q20
```javascript
console.log("5" + 3);
console.log("5" - 3);
console.log("5" * "3");
console.log("5" + - + - + "3");
console.log(+true);
console.log(!"");
```
<details><summary>Output</summary>

```
"53"
2
15
"53"     → (- + - + "3") = (-(+(-(+"3")))) = -(+(-3)) = -(+(-3)) = -(-3) = 3, "5" + 3 = "53"
1
true
```
</details>

---

## 🔥 Objects & References

### Q21
```javascript
const a = { x: 1 };
const b = a;
b.x = 2;
console.log(a.x);
```
<details><summary>Output</summary>

```
2
```
Objects are passed by reference. `b` points to same object.
</details>

### Q22
```javascript
const a = { x: 1 };
const b = { ...a };
b.x = 2;
console.log(a.x);
```
<details><summary>Output</summary>

```
1
```
Spread creates shallow copy. Primitive values are independent.
</details>

### Q23
```javascript
const a = { x: { y: 1 } };
const b = { ...a };
b.x.y = 2;
console.log(a.x.y);
```
<details><summary>Output</summary>

```
2
```
Shallow copy! `b.x` still references same nested object.
</details>

### Q24
```javascript
let a = 1;
let b = a;
b = 2;
console.log(a);
console.log(b);
```
<details><summary>Output</summary>

```
1
2
```
Primitives are copied by value.
</details>

---

## 🔥 Tricky Ones

### Q25
```javascript
const arr = [10, 12, 15, 21];
for (var i = 0; i < arr.length; i++) {
    setTimeout(function() {
        console.log(`Index: ${i}, element: ${arr[i]}`);
    }, 3000);
}
```
<details><summary>Output</summary>

```
Index: 4, element: undefined
Index: 4, element: undefined
Index: 4, element: undefined
Index: 4, element: undefined
```
`var i` is shared. After loop, `i = 4`, `arr[4] = undefined`.
</details>

### Q26
```javascript
console.log(1);
setTimeout(() => console.log(2), 1000);
setTimeout(() => console.log(3), 0);
Promise.resolve(true).then(() => console.log(4));
console.log(5);
```
<details><summary>Output</summary>

```
1
5
4
3
2
```
Sync (1, 5) → Microtask (4) → Macrotask 0ms (3) → Macrotask 1000ms (2)
</details>

### Q27
```javascript
const obj = {
    a: "foo",
    b: function() { return this.a; },
    c: () => this.a,
};

const { b, c } = obj;
console.log(obj.b());
console.log(obj.c());
console.log(b());
console.log(c());
```
<details><summary>Output</summary>

```
"foo"       → method call, this = obj
undefined   → arrow fn, this = enclosing (global/module)
undefined   → extracted, plain call, this = global
undefined   → arrow fn, this = enclosing (global/module)
```
</details>

### Q28
```javascript
let x = 10;
const fn = () => {
    console.log(x);
    let x = 20;
};
fn();
```
<details><summary>Output</summary>

```
ReferenceError: Cannot access 'x' before initialization
```
Local `let x` is hoisted but in TDZ. It shadows the outer `x`.
</details>

### Q29
```javascript
console.log(typeof typeof 1);
```
<details><summary>Output</summary>

```
"string"
```
`typeof 1` = `"number"` (a string). `typeof "number"` = `"string"`.
</details>

### Q30
```javascript
const a = [1, 2, 3];
const b = [1, 2, 3];
console.log(a == b);
console.log(a === b);
console.log(JSON.stringify(a) === JSON.stringify(b));
```
<details><summary>Output</summary>

```
false
false
true
```
Arrays are objects. `==` and `===` compare references, not values. JSON comparison works for value equality.
</details>

---

## 📊 Score Tracker

| Section | Total | Correct (1st try) | Review Needed |
|---------|-------|-------------------|---------------|
| Hoisting & Scope (1-3) | 3 | /3 | |
| Closures (4-7) | 4 | /4 | |
| `this` (8-11) | 4 | /4 | |
| Event Loop (12-16) | 5 | /5 | |
| Coercion (17-20) | 4 | /4 | |
| References (21-24) | 4 | /4 | |
| Tricky (25-30) | 6 | /6 | |
| **Total** | **30** | **/30** | |

> [!tip] Target: **25+/30** without peeking. If < 20, re-read the concept files.

---

#javascript #output-questions #interview #placement-arsenal
