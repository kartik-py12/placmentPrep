# 🧰 Arrays & Strings — Complete Toolkit

> [!quote] "90% of JS interview coding questions are solved with array methods. Know them cold."

---

## 1. Array Creation

```javascript
// Literals
const arr = [1, 2, 3];
const empty = [];

// Array constructor
const sized = new Array(5);           // [empty × 5] (5 holes!)
const filled = new Array(5).fill(0);  // [0, 0, 0, 0, 0]

// Array.from — THE SWISS ARMY KNIFE
Array.from({ length: 5 });                     // [undefined, undefined, ...]
Array.from({ length: 5 }, (_, i) => i);         // [0, 1, 2, 3, 4]
Array.from({ length: 5 }, (_, i) => i + 1);     // [1, 2, 3, 4, 5]
Array.from("hello");                             // ["h", "e", "l", "l", "o"]
Array.from(new Set([1, 2, 2, 3]));               // [1, 2, 3]
Array.from({ length: 3 }, () => []);             // [[], [], []] (separate arrays!)

// Array.of
Array.of(5);        // [5] (not [empty × 5])
Array.of(1, 2, 3);  // [1, 2, 3]

// 2D array creation
const grid = Array.from({ length: 3 }, () => Array(3).fill(0));
// [[0,0,0], [0,0,0], [0,0,0]]
// ⚠️ DON'T do: Array(3).fill(Array(3).fill(0)) — all rows share same reference!
```

---

## 2. Mutating Methods (Modify Original Array)

> [!danger] These change the original array! Be careful.

```javascript
const arr = [3, 1, 4, 1, 5];

// push — add to END, returns new length
arr.push(9);           // arr = [3,1,4,1,5,9], returns 6
arr.push(2, 6);        // arr = [3,1,4,1,5,9,2,6], returns 8

// pop — remove from END, returns removed element
arr.pop();             // returns 6, arr = [3,1,4,1,5,9,2]

// unshift — add to START, returns new length
arr.unshift(0);        // arr = [0,3,1,4,1,5,9,2], returns 8

// shift — remove from START, returns removed element
arr.shift();           // returns 0, arr = [3,1,4,1,5,9,2]

// splice — insert/remove at ANY position
//   splice(startIndex, deleteCount, ...itemsToInsert)
const a = [1, 2, 3, 4, 5];
a.splice(2, 1);         // removes 1 element at index 2 → [1,2,4,5], returns [3]
a.splice(1, 0, 99);     // inserts 99 at index 1 → [1,99,2,4,5], returns []
a.splice(1, 2, 77, 88); // replaces 2 elements → [1,77,88,4,5], returns [99,2]

// sort — MODIFIES original, sorts IN-PLACE
[3,1,4,1,5].sort();                    // [1,1,3,4,5] (works for single digits)
[10,9,20].sort();                      // [10,20,9] ← 🚨 SORTS AS STRINGS!
[10,9,20].sort((a, b) => a - b);       // [9,10,20] ← ✅ Numeric ascending
[10,9,20].sort((a, b) => b - a);       // [20,10,9] ← Numeric descending

// reverse — MODIFIES original
[1,2,3].reverse();     // [3,2,1]

// fill — fills all/part of array
[0,0,0,0].fill(7);        // [7,7,7,7]
[0,0,0,0].fill(7, 1, 3);  // [0,7,7,0] (from index 1 to 3)

// copyWithin
[1,2,3,4,5].copyWithin(0, 3);  // [4,5,3,4,5] (copy from idx 3 to idx 0)
```

---

## 3. Non-Mutating Methods (Return New Array/Value)

### Iteration & Transformation

```javascript
const nums = [1, 2, 3, 4, 5];

// map — transform each element → NEW array
nums.map(x => x * 2);             // [2, 4, 6, 8, 10]
nums.map((val, idx) => `${idx}:${val}`); // ["0:1", "1:2", ...]

// filter — keep elements that pass test → NEW array
nums.filter(x => x > 3);          // [4, 5]
nums.filter(x => x % 2 === 0);    // [2, 4]

// reduce — accumulate to single value
nums.reduce((acc, x) => acc + x, 0);     // 15 (sum)
nums.reduce((acc, x) => acc * x, 1);     // 120 (product)
nums.reduce((max, x) => Math.max(max, x), -Infinity); // 5 (max)

// reduceRight — same but from right to left
[1,2,3].reduceRight((acc, x) => acc + x, ""); // "321"

// forEach — iterate (no return value!)
nums.forEach((val, idx) => {
    console.log(val, idx);
});
// ⚠️ Cannot break out of forEach! Use for...of or for loop if you need break.

// flatMap — map + flatten one level
[[1,2], [3,4]].flatMap(x => x);         // [1,2,3,4]
[1,2,3].flatMap(x => [x, x * 2]);       // [1,2,2,4,3,6]
["hello world", "foo bar"].flatMap(s => s.split(" ")); // ["hello","world","foo","bar"]
```

### Searching

```javascript
const arr = [1, 2, 3, 4, 5, 3];

// find — first element passing test (or undefined)
arr.find(x => x > 3);           // 4
arr.find(x => x > 10);          // undefined

// findIndex — index of first element passing test (or -1)
arr.findIndex(x => x > 3);      // 3
arr.findIndex(x => x > 10);     // -1

// findLast / findLastIndex (ES2023)
arr.findLast(x => x === 3);     // 3 (the second one)
arr.findLastIndex(x => x === 3); // 5

// indexOf / lastIndexOf — exact value search
arr.indexOf(3);         // 2 (first occurrence)
arr.lastIndexOf(3);     // 5 (last occurrence)
arr.indexOf(99);        // -1 (not found)

// includes — boolean check
arr.includes(3);        // true
arr.includes(99);       // false

// some — at least ONE element passes
arr.some(x => x > 4);  // true

// every — ALL elements pass
arr.every(x => x > 0);  // true
arr.every(x => x > 3);  // false
```

### Combining & Slicing

```javascript
// concat — merge arrays → NEW array
[1, 2].concat([3, 4]);          // [1, 2, 3, 4]
[1, 2].concat([3], [4, 5]);     // [1, 2, 3, 4, 5]

// spread — modern concat
[...[1, 2], ...[3, 4]];         // [1, 2, 3, 4]

// slice — extract portion → NEW array (does NOT modify original)
//   slice(startIndex, endIndex) — end is exclusive
const a = [0, 1, 2, 3, 4];
a.slice(1, 3);    // [1, 2]
a.slice(2);       // [2, 3, 4] (from index 2 to end)
a.slice(-2);      // [3, 4] (last 2 elements)
a.slice();        // [0, 1, 2, 3, 4] (shallow copy)

// flat — flatten nested arrays
[1, [2, [3, [4]]]].flat();          // [1, 2, [3, [4]]] (1 level)
[1, [2, [3, [4]]]].flat(2);         // [1, 2, 3, [4]] (2 levels)
[1, [2, [3, [4]]]].flat(Infinity);  // [1, 2, 3, 4] (all levels)

// join — array → string
[1, 2, 3].join(", ");    // "1, 2, 3"
[1, 2, 3].join("");       // "123"
[1, 2, 3].join("-");      // "1-2-3"

// at — negative indexing!
[10, 20, 30].at(0);    // 10
[10, 20, 30].at(-1);   // 30 (last element)
[10, 20, 30].at(-2);   // 20 (second from last)
```

---

## 4. Common Array Patterns — Interview Gold

```javascript
// 🏆 Remove duplicates
const unique = [...new Set([1, 2, 2, 3, 3, 4])]; // [1, 2, 3, 4]

// 🏆 Frequency counter
const freq = arr.reduce((acc, val) => {
    acc[val] = (acc[val] || 0) + 1;
    return acc;
}, {});

// 🏆 Chunk array
function chunk(arr, size) {
    const result = [];
    for (let i = 0; i < arr.length; i += size) {
        result.push(arr.slice(i, i + size));
    }
    return result;
}
chunk([1,2,3,4,5], 2); // [[1,2], [3,4], [5]]

// 🏆 Intersection of two arrays
const intersect = (a, b) => a.filter(x => b.includes(x));
// For better performance with large arrays:
const intersectFast = (a, b) => {
    const setB = new Set(b);
    return a.filter(x => setB.has(x));
};

// 🏆 Difference
const diff = (a, b) => a.filter(x => !b.includes(x));

// 🏆 Zip two arrays
const zip = (a, b) => a.map((val, i) => [val, b[i]]);
zip([1,2,3], ["a","b","c"]); // [[1,"a"], [2,"b"], [3,"c"]]

// 🏆 Sum / Average
const sum = arr.reduce((a, b) => a + b, 0);
const avg = sum / arr.length;

// 🏆 Max / Min
const max = Math.max(...arr);
const min = Math.min(...arr);
// For large arrays (avoid stack overflow):
const maxSafe = arr.reduce((a, b) => Math.max(a, b), -Infinity);

// 🏆 Shuffle (Fisher-Yates)
function shuffle(arr) {
    const result = [...arr];
    for (let i = result.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [result[i], result[j]] = [result[j], result[i]];
    }
    return result;
}

// 🏆 Rotate array
const rotateLeft = (arr, k) => [...arr.slice(k), ...arr.slice(0, k)];
const rotateRight = (arr, k) => [...arr.slice(-k), ...arr.slice(0, -k)];

// 🏆 Partition (split by condition)
function partition(arr, predicate) {
    return arr.reduce(
        ([pass, fail], item) => predicate(item) ? [[...pass, item], fail] : [pass, [...fail, item]],
        [[], []]
    );
}
partition([1,2,3,4,5], x => x % 2 === 0); // [[2,4], [1,3,5]]

// 🏆 Sort array of objects
const people = [{ name: "B", age: 25 }, { name: "A", age: 30 }, { name: "C", age: 20 }];
people.sort((a, b) => a.age - b.age);          // by age ascending
people.sort((a, b) => a.name.localeCompare(b.name)); // by name alphabetical
// Multi-level sort
people.sort((a, b) => a.age - b.age || a.name.localeCompare(b.name));
```

---

## 5. String Methods — Complete Reference

```javascript
const str = "Hello, World!";

// ✅ ESSENTIAL — use these daily
str.length;                     // 13
str[0];                         // "H"
str.at(-1);                     // "!" (negative indexing)
str.includes("World");          // true
str.startsWith("Hello");        // true
str.endsWith("!");              // true
str.indexOf("World");           // 7 (-1 if not found)
str.slice(0, 5);                // "Hello"
str.slice(-6);                  // "orld!"
str.split(", ");                // ["Hello", "World!"]
str.split("");                  // ["H","e","l","l","o",",",...]
str.trim();                     // "Hello, World!" (removes whitespace)
str.toLowerCase();              // "hello, world!"
str.toUpperCase();              // "HELLO, WORLD!"
str.replace("World", "JS");    // "Hello, JS!"
str.replaceAll("l", "L");      // "HeLLo, WorLd!"

// Template literals
`He said ${"hello"}`;           // "He said hello"
`Sum: ${1 + 2}`;               // "Sum: 3"

// 🔤 String → Array → manipulate → String pattern
"hello world"
    .split(" ")        // ["hello", "world"]
    .map(w => w[0].toUpperCase() + w.slice(1))  // ["Hello", "World"]
    .join(" ");        // "Hello World"

// Repeat & Pad
"ha".repeat(3);                 // "hahaha"
"5".padStart(3, "0");           // "005"
"hi".padEnd(10, ".");           // "hi........"

// Regex matching
"hello123world".match(/\d+/);        // ["123"]
"hello123world456".match(/\d+/g);    // ["123", "456"]
"hello".search(/llo/);               // 2 (index of match)
"2025-01-15".replace(/(\d{4})-(\d{2})-(\d{2})/, "$3/$2/$1"); // "15/01/2025"
```

---

## 6. Common String Patterns

```javascript
// 🏆 Reverse a string
const reverse = str => str.split("").reverse().join("");
// or: [...str].reverse().join("");

// 🏆 Check palindrome
const isPalindrome = str => {
    const clean = str.toLowerCase().replace(/[^a-z0-9]/g, "");
    return clean === clean.split("").reverse().join("");
};

// 🏆 Count character occurrences
const charCount = str => [...str].reduce((acc, ch) => {
    acc[ch] = (acc[ch] || 0) + 1;
    return acc;
}, {});

// 🏆 Capitalize first letter of each word
const capitalize = str => str.split(" ").map(
    w => w.charAt(0).toUpperCase() + w.slice(1).toLowerCase()
).join(" ");
capitalize("hello world"); // "Hello World"

// 🏆 Truncate string with ellipsis
const truncate = (str, max) => str.length > max ? str.slice(0, max - 3) + "..." : str;

// 🏆 Convert camelCase ↔ snake_case ↔ kebab-case
const camelToSnake = str => str.replace(/[A-Z]/g, m => `_${m.toLowerCase()}`);
const snakeToCamel = str => str.replace(/_([a-z])/g, (_, c) => c.toUpperCase());
const camelToKebab = str => str.replace(/[A-Z]/g, m => `-${m.toLowerCase()}`);

camelToSnake("helloWorld");  // "hello_world"
snakeToCamel("hello_world"); // "helloWorld"

// 🏆 Check anagram
const isAnagram = (a, b) => {
    const sort = s => s.toLowerCase().split("").sort().join("");
    return sort(a) === sort(b);
};
isAnagram("listen", "silent"); // true

// 🏆 Most frequent character
function mostFrequent(str) {
    const freq = {};
    let maxChar = "", maxCount = 0;
    for (const ch of str) {
        freq[ch] = (freq[ch] || 0) + 1;
        if (freq[ch] > maxCount) {
            maxCount = freq[ch];
            maxChar = ch;
        }
    }
    return maxChar;
}

// 🏆 Compress string: "aaabbbcc" → "a3b3c2"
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

---

## 7. Map & Set — Modern Collections

```javascript
// Map — ordered key-value pairs (any type as key)
const map = new Map();
map.set("key", "value");
map.set(42, "number key");
map.set({}, "object key");      // objects as keys!
map.get("key");                 // "value"
map.has("key");                 // true
map.delete("key");
map.size;                       // 2
map.clear();

// Map from entries
const map2 = new Map([["a", 1], ["b", 2]]);
// Map to object
Object.fromEntries(map2);      // { a: 1, b: 2 }
// Object to Map
new Map(Object.entries({ a: 1, b: 2 }));

// Iterate Map
for (const [key, value] of map2) { }
map2.forEach((value, key) => { });

// Set — unique values only
const set = new Set([1, 2, 2, 3, 3, 4]); // Set {1, 2, 3, 4}
set.add(5);
set.has(3);         // true
set.delete(3);
set.size;           // 4

// Set operations
const a = new Set([1, 2, 3]);
const b = new Set([2, 3, 4]);
const union = new Set([...a, ...b]);                    // {1,2,3,4}
const intersection = new Set([...a].filter(x => b.has(x))); // {2,3}
const difference = new Set([...a].filter(x => !b.has(x)));  // {1}
```

---

## 🔨 TYPE-IT Challenges

### Challenge 1: Array Methods Chain
```
Given an array of products:
const products = [
    { name: "Laptop", price: 999, inStock: true },
    { name: "Phone", price: 599, inStock: false },
    { name: "Tablet", price: 399, inStock: true },
    { name: "Watch", price: 199, inStock: true },
    { name: "Headphones", price: 149, inStock: false },
];

In ONE chain, get the total price of all in-stock items sorted by price descending,
returning an array of strings like "Laptop: $999"
```

<details>
<summary>Answer</summary>

```javascript
const result = products
    .filter(p => p.inStock)
    .sort((a, b) => b.price - a.price)
    .map(p => `${p.name}: $${p.price}`);
// ["Laptop: $999", "Tablet: $399", "Watch: $199"]
```
</details>

### Challenge 2: Implement `chunk(arr, size)`
```
chunk([1,2,3,4,5,6,7], 3) → [[1,2,3], [4,5,6], [7]]
chunk([1,2,3,4], 2) → [[1,2], [3,4]]
chunk([1,2,3], 5) → [[1,2,3]]
```

<details>
<summary>Answer</summary>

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

### Challenge 3: Frequency Counter + Sorting
```
Given a string, return characters sorted by frequency (most first).
If frequencies are equal, sort alphabetically.

Input: "tree"
Output: "eert" (e appears 2 times, r and t appear 1 time each)
```

<details>
<summary>Answer</summary>

```javascript
function sortByFreq(str) {
    const freq = {};
    for (const ch of str) freq[ch] = (freq[ch] || 0) + 1;
    
    return [...str].sort((a, b) => {
        if (freq[b] !== freq[a]) return freq[b] - freq[a];
        return a.localeCompare(b);
    }).join("");
}
```
</details>

### Challenge 4: Implement `groupBy` using reduce
```
const people = [
    { name: "Kartik", age: 21 },
    { name: "Raj", age: 25 },
    { name: "Amit", age: 21 },
    { name: "Priya", age: 25 },
];

groupBy(people, "age");
// { 21: [{Kartik}, {Amit}], 25: [{Raj}, {Priya}] }
```

<details>
<summary>Answer</summary>

```javascript
function groupBy(arr, key) {
    return arr.reduce((acc, item) => {
        const group = item[key];
        (acc[group] = acc[group] || []).push(item);
        return acc;
    }, {});
}
```
</details>

### Challenge 5: Array Intersection, Union, Difference
```
Write 3 functions using Set:
const a = [1, 2, 3, 4, 5];
const b = [3, 4, 5, 6, 7];

intersection(a, b) → [3, 4, 5]
union(a, b) → [1, 2, 3, 4, 5, 6, 7]
difference(a, b) → [1, 2]
```

<details>
<summary>Answer</summary>

```javascript
const intersection = (a, b) => {
    const setB = new Set(b);
    return a.filter(x => setB.has(x));
};

const union = (a, b) => [...new Set([...a, ...b])];

const difference = (a, b) => {
    const setB = new Set(b);
    return a.filter(x => !setB.has(x));
};
```
</details>

### Challenge 6: Implement `pipe` and `compose`
```
const add1 = x => x + 1;
const double = x => x * 2;
const square = x => x * x;

pipe(add1, double, square)(3);     // ((3+1)*2)^2 = 64
compose(square, double, add1)(3);  // same: 64
```

<details>
<summary>Answer</summary>

```javascript
const pipe = (...fns) => x => fns.reduce((v, f) => f(v), x);
const compose = (...fns) => x => fns.reduceRight((v, f) => f(v), x);
```
</details>

---

## 🧪 Self-Test

- [ ] `map`, `filter`, `reduce` — chain them fluently from memory
- [ ] `splice` vs `slice` — write both with correct signatures
- [ ] `chunk` array from memory
- [ ] `groupBy` from memory
- [ ] Remove duplicates (3 ways: Set, filter+indexOf, reduce)
- [ ] Sort array of objects by multiple keys
- [ ] Set intersection, union, difference
- [ ] `pipe` and `compose` one-liners

---

#javascript #arrays #strings #placement-arsenal
