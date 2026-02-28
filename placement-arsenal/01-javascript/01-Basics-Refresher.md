# 🔤 JavaScript Basics — Quick Refresher

> [!tip] You know this stuff. This is just getting your fingers to remember. Speed through it.

---

## 1. Variable Declarations

```mermaid
flowchart LR
    subgraph VAR["var (avoid)"]
        V1["Function scoped"]
        V2["Hoisted + initialized undefined"]
        V3["Can be redeclared"]
    end
    
    subgraph LET["let (use this)"]
        L1["Block scoped"]
        L2["Hoisted but NOT initialized (TDZ)"]
        L3["Cannot be redeclared"]
    end
    
    subgraph CONST["const (prefer this)"]
        C1["Block scoped"]
        C2["Must be initialized"]
        C3["Reference cannot change"]
        C4["Object properties CAN change"]
    end
    
    style VAR fill:#7b2d26,color:#fff
    style LET fill:#1e3a5f,color:#fff
    style CONST fill:#2d6a4f,color:#fff
```

```javascript
// var — function scoped, hoisted
console.log(a); // undefined (hoisted)
var a = 10;

// let — block scoped, TDZ
// console.log(b); // ❌ ReferenceError (Temporal Dead Zone)
let b = 20;

// const — must initialize, can't reassign reference
const c = 30;
// c = 40; // ❌ TypeError

// BUT — object properties CAN change with const
const obj = { name: "Kartik" };
obj.name = "Updated"; // ✅ This works!
obj.age = 21;         // ✅ This works too!
// obj = {};           // ❌ Can't reassign the reference

// Same with arrays
const arr = [1, 2, 3];
arr.push(4);    // ✅ Works
arr[0] = 99;    // ✅ Works
// arr = [];     // ❌ Can't reassign
```

> [!warning] **Interview Trap**: `const` doesn't make things immutable — it prevents reassignment of the variable binding. Object/array contents can still change.

---

## 2. Data Types

```mermaid
flowchart TD
    JS["JavaScript Types"] --> PRIM["Primitive (7)"]
    JS --> REF["Reference (1)"]
    
    PRIM --> S["string"]
    PRIM --> N["number"]
    PRIM --> BI["bigint"]
    PRIM --> B["boolean"]
    PRIM --> U["undefined"]
    PRIM --> NL["null"]
    PRIM --> SY["symbol"]
    
    REF --> O["object"]
    O --> AR["Array"]
    O --> FN["Function"]
    O --> DT["Date"]
    O --> RE["RegExp"]
    O --> MP["Map/Set"]
    
    style PRIM fill:#2d6a4f,color:#fff
    style REF fill:#1e3a5f,color:#fff
```

```javascript
// typeof checks — MEMORIZE these gotchas
typeof "hello"     // "string"
typeof 42          // "number"
typeof true        // "boolean"
typeof undefined   // "undefined"
typeof null        // "object"    ← 🚨 FAMOUS BUG! null is NOT an object
typeof {}          // "object"
typeof []          // "object"    ← 🚨 Arrays are objects!
typeof function(){} // "function"
typeof Symbol()    // "symbol"
typeof 10n         // "bigint"

// How to PROPERLY check types
Array.isArray([1,2,3]);           // true (use this for arrays!)
obj === null;                      // true (check null explicitly)
obj instanceof Date;               // true for Date objects
Object.prototype.toString.call([]); // "[object Array]" (nuclear option)
```

---

## 3. Type Coercion — The Tricky Part

```javascript
// == (loose equality) — coerces types
"5" == 5        // true  (string → number)
0 == false      // true  (both become 0)
"" == false     // true  (both become 0)
null == undefined // true (special case)
null == 0       // false (null only == undefined)
NaN == NaN      // false (NaN is not equal to anything, even itself!)

// === (strict equality) — NO coercion, always use this
"5" === 5       // false
0 === false     // false

// + operator (string concatenation vs addition)
"5" + 3         // "53"  (number → string, concatenation)
5 + "3"         // "53"  (same)
5 + 3           // 8     (addition)
"5" - 3         // 2     (string → number, subtraction)
"5" * "3"       // 15    (both → number)
true + true     // 2     (both → 1)
[] + []         // ""    (both → "")
[] + {}         // "[object Object]"
{} + []         // 0     (block + unary plus)

// Truthy / Falsy — MEMORIZE the falsy values
// FALSY (only 8): false, 0, -0, 0n, "", null, undefined, NaN
// EVERYTHING ELSE is truthy (including [], {}, "0", "false")

Boolean([])       // true!  ← 🚨 Empty array is truthy
Boolean({})       // true!  ← 🚨 Empty object is truthy
Boolean("")       // false
Boolean("0")      // true!  ← 🚨 Non-empty string is truthy
Boolean(0)        // false
```

> [!danger] **Company Favorite**: "Is `[]` truthy or falsy?" → **Truthy!** But `[] == false` is **true** (because coercion converts both to 0).

---

## 4. Operators — Quick Hits

```javascript
// Nullish coalescing (??) — only null/undefined
let val = null ?? "default";     // "default"
let val2 = 0 ?? "default";      // 0 (0 is NOT null/undefined)
let val3 = "" ?? "default";     // "" (empty string is NOT null/undefined)

// OR (||) — any falsy value
let val4 = 0 || "default";      // "default" (0 is falsy)
let val5 = "" || "default";     // "default" (empty string is falsy)

// Optional chaining (?.)
const user = { address: { city: "Jalandhar" } };
user?.address?.city;       // "Jalandhar"
user?.phone?.number;       // undefined (no error!)
user?.getAge?.();          // undefined (safe method call)
user?.friends?.[0];        // undefined (safe array access)

// Ternary
const status = age >= 18 ? "adult" : "minor";

// Short-circuit evaluation
true && "hello"     // "hello" (returns last truthy)
false && "hello"    // false   (short-circuits)
true || "hello"     // true    (short-circuits)
false || "hello"    // "hello" (returns first truthy)

// Spread & Rest (more in ES6+ file)
const merged = [...arr1, ...arr2];
const { a, ...rest } = { a: 1, b: 2, c: 3 }; // rest = {b:2, c:3}
```

---

## 5. Conditionals & Loops

```javascript
// if-else (you know this)
if (condition) { } else if (other) { } else { }

// switch — REMEMBER the break!
switch (value) {
    case "a": doA(); break;
    case "b": doB(); break;
    default: doDefault();
}

// for loops
for (let i = 0; i < n; i++) { }           // classic
for (const item of arr) { }                // for...of (iterables: arrays, strings, maps)
for (const key in obj) { }                 // for...in (object keys — AVOID on arrays)
arr.forEach((item, index) => { });         // forEach (no break/continue!)

// while / do-while
while (condition) { }
do { } while (condition);  // runs at least once

// for...of vs for...in — IMPORTANT DISTINCTION
const arr = ['a', 'b', 'c'];
for (const val of arr) console.log(val);   // 'a', 'b', 'c' (VALUES)
for (const idx in arr) console.log(idx);   // '0', '1', '2' (KEYS as strings!)

const obj = { x: 1, y: 2 };
// for (const val of obj) { }  // ❌ Objects are NOT iterable
for (const key in obj) console.log(key);   // 'x', 'y' (KEYS)
```

> [!tip] **Rule of thumb**: `for...of` = arrays/strings (values), `for...in` = objects (keys)

---

## 6. String Essentials

```javascript
const str = "Hello, World!";

// Methods you MUST know cold
str.length;                    // 13
str.charAt(0);                 // "H"
str[0];                        // "H" (same, bracket notation)
str.indexOf("World");          // 7
str.lastIndexOf("l");          // 10
str.includes("World");         // true
str.startsWith("Hello");       // true
str.endsWith("!");             // true
str.slice(0, 5);               // "Hello" (start, end)
str.slice(-6);                 // "orld!" (negative = from end)
str.substring(0, 5);           // "Hello" (no negatives)
str.toUpperCase();             // "HELLO, WORLD!"
str.toLowerCase();             // "hello, world!"
str.trim();                    // removes whitespace both sides
str.trimStart();               // left only
str.trimEnd();                 // right only
str.replace("World", "JS");   // "Hello, JS!" (first occurrence)
str.replaceAll("l", "L");     // "HeLLo, WorLd!"
str.split(", ");               // ["Hello", "World!"]
str.repeat(2);                 // "Hello, World!Hello, World!"
str.padStart(20, "*");         // "*******Hello, World!"
str.padEnd(20, "*");           // "Hello, World!*******"
str.at(-1);                    // "!" (negative indexing!)

// Template literals
const name = "Kartik";
const greeting = `Hello ${name}, you are ${2026 - 2003} years old`;
// Multi-line
const multi = `Line 1
Line 2
Line 3`;

// String to Array and back
"hello".split("");           // ["h", "e", "l", "l", "o"]
["h", "e", "l", "l", "o"].join("");  // "hello"

// String comparison
"abc" < "def"     // true (lexicographic)
"abc".localeCompare("def");  // -1 (use for sorting)
```

---

## 7. Number & Math

```javascript
// Number gotchas
0.1 + 0.2 === 0.3;          // false! (0.30000000000000004)
Number.isInteger(5.0);       // true
Number.isFinite(Infinity);   // false
Number.isNaN(NaN);           // true (use this, NOT global isNaN)
isNaN("hello");              // true (coerces string → NaN)
Number.isNaN("hello");       // false (strict, no coercion)

// Parsing
parseInt("42px");            // 42
parseInt("0xFF", 16);        // 255
parseFloat("3.14abc");       // 3.14
Number("42");                // 42
Number("42px");              // NaN (stricter than parseInt)
+"42";                       // 42 (unary plus = Number())

// Math methods
Math.floor(4.7);     // 4
Math.ceil(4.1);      // 5
Math.round(4.5);     // 5
Math.trunc(4.7);     // 4 (removes decimal, doesn't round)
Math.abs(-5);        // 5
Math.max(1, 2, 3);   // 3
Math.min(1, 2, 3);   // 1
Math.max(...arr);     // max of array (spread)
Math.pow(2, 3);       // 8
2 ** 3;               // 8 (same, exponentiation operator)
Math.sqrt(16);        // 4
Math.random();        // 0 to <1
Math.floor(Math.random() * 10);  // 0-9

// Random int between min and max (inclusive)
const randomInt = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min;
```

---

## 🔨 TYPE-IT Challenges

> [!danger] **Don't just read. Open VS Code. Type these. Run them. Fix errors.**

### Challenge 1: Variable Scoping
```
WITHOUT running this, predict the output. Then type it and verify.

function test() {
    console.log(a);
    console.log(b);
    var a = 1;
    let b = 2;
}
test();
```

<details>
<summary>Answer</summary>

```
undefined (var is hoisted, initialized to undefined)
ReferenceError (let is in TDZ — Temporal Dead Zone)
```
</details>

### Challenge 2: Type Coercion
```
Predict ALL outputs:

console.log(1 + "2" + "2");
console.log(1 + +"2" + "2");
console.log(1 + -"1" + "2");
console.log(+"1" + "1" + "2");
console.log("A" - "B" + "2");
console.log("A" - "B" + 2);
```

<details>
<summary>Answer</summary>

```
"122"   → 1+"2"="12", "12"+"2"="122"
"32"    → +"2"=2, 1+2=3, 3+"2"="32"
"02"    → -"1"=-1, 1+(-1)=0, 0+"2"="02"
"112"   → +"1"=1, 1+"1"="11", "11"+"2"="112"
"NaN2"  → "A"-"B"=NaN, NaN+"2"="NaN2"
NaN     → "A"-"B"=NaN, NaN+2=NaN
```
</details>

### Challenge 3: Truthy/Falsy
```
Predict true or false for each:

Boolean([])
Boolean({})
Boolean("")
Boolean("0")
Boolean(0)
Boolean(null)
Boolean(undefined)
Boolean(NaN)
Boolean(-0)
Boolean(Infinity)
```

<details>
<summary>Answer</summary>

```
true, true, false, true, false, false, false, false, false, true
```

Remember: Only 8 falsy values — `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`
</details>

### Challenge 4: String Manipulation
```
Write a function that:
1. Takes a string "  Hello World  "
2. Trims it
3. Converts to lowercase
4. Splits into words
5. Reverses the array
6. Joins with "-"
7. Expected output: "world-hello"

Write it as a ONE-LINER using method chaining.
```

<details>
<summary>Answer</summary>

```javascript
const transform = str => str.trim().toLowerCase().split(" ").reverse().join("-");
console.log(transform("  Hello World  ")); // "world-hello"
```
</details>

### Challenge 5: Nullish vs OR
```
Predict ALL outputs:

console.log(0 || "fallback");
console.log(0 ?? "fallback");
console.log("" || "fallback");
console.log("" ?? "fallback");
console.log(null || "fallback");
console.log(null ?? "fallback");
console.log(undefined || "fallback");
console.log(undefined ?? "fallback");
console.log(false || "fallback");
console.log(false ?? "fallback");
```

<details>
<summary>Answer</summary>

```
"fallback"  ← || treats 0 as falsy
0           ← ?? only cares about null/undefined
"fallback"  ← || treats "" as falsy
""          ← ?? doesn't care about ""
"fallback"  ← both handle null
"fallback"  ← both handle null
"fallback"  ← both handle undefined
"fallback"  ← both handle undefined
"fallback"  ← || treats false as falsy
false       ← ?? doesn't care about false
```
</details>

---

## 🧪 Self-Test

> Close this file. Open a blank `.js` file. Can you write from memory:

- [ ] The 8 falsy values
- [ ] `typeof null` and `typeof []` gotchas
- [ ] Difference between `??` and `||`
- [ ] Optional chaining for object, method, and array access
- [ ] String: `split` → `reverse` → `join` chain
- [ ] `parseInt` vs `Number()` difference
- [ ] Random integer between min and max formula

**If you missed any → come back tomorrow and retry.**

---

#javascript #basics #placement-arsenal
