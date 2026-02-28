# 🟢 Node.js Fundamentals

---

## 1. What is Node.js?

- **JavaScript runtime** built on Chrome's V8 engine
- **Single-threaded** with **event-driven, non-blocking I/O**
- NOT a framework, NOT a language

```mermaid
flowchart LR
    A["JS Code"] --> B["V8 Engine<br/>(compiles to machine code)"]
    B --> C["libuv<br/>(async I/O, event loop)"]
    C --> D["OS Kernel<br/>(file system, network)"]
    
    style A fill:#22c55e,color:#000
    style C fill:#3b82f6,color:#fff
```

---

## 2. Event Loop (Node.js)

```mermaid
flowchart TD
    A["Timers<br/>(setTimeout, setInterval)"] --> B["Pending Callbacks<br/>(I/O callbacks deferred)"]
    B --> C["Idle / Prepare<br/>(internal)"]
    C --> D["Poll<br/>(retrieve new I/O events)"]
    D --> E["Check<br/>(setImmediate)"]
    E --> F["Close Callbacks<br/>(socket.on close)"]
    F --> A
    
    MQ["Microtasks<br/>(Promise.then, process.nextTick)<br/>Run between EVERY phase"] -.-> A
    MQ -.-> B
    MQ -.-> D
    MQ -.-> E
    
    style MQ fill:#dc2626,color:#fff
    style A fill:#eab308,color:#000
    style D fill:#3b82f6,color:#fff
```

### Priority Order
```
1. process.nextTick()     ← highest priority
2. Promise.then()         ← microtask
3. setTimeout(fn, 0)      ← timers phase
4. setImmediate()         ← check phase
```

```javascript
console.log("1");
setTimeout(() => console.log("2"), 0);
setImmediate(() => console.log("3"));
process.nextTick(() => console.log("4"));
Promise.resolve().then(() => console.log("5"));
console.log("6");

// Output: 1, 6, 4, 5, 2, 3
// (nextTick before Promise, both before timers/immediate)
```

---

## 3. Modules

### CommonJS (Node.js default)
```javascript
// math.js
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;
module.exports = { add, subtract };
// or: exports.add = add;

// app.js
const { add, subtract } = require("./math");
const express = require("express");
```

### ES Modules (ESM)
```javascript
// math.js
export const add = (a, b) => a + b;
export default function subtract(a, b) { return a - b; }

// app.js
import subtract, { add } from "./math.js";
```

To use ESM in Node: Add `"type": "module"` in `package.json` or use `.mjs` extension.

---

## 4. Core Modules

### `fs` (File System)
```javascript
const fs = require("fs");
const fsPromises = require("fs/promises"); // async/await version

// Read file
const data = fs.readFileSync("file.txt", "utf-8");               // sync
fs.readFile("file.txt", "utf-8", (err, data) => { ... });        // callback
const data = await fsPromises.readFile("file.txt", "utf-8");      // async

// Write file
fs.writeFileSync("file.txt", "Hello");
await fsPromises.writeFile("file.txt", "Hello");

// Append
await fsPromises.appendFile("log.txt", "New line\n");

// Other
await fsPromises.mkdir("dir", { recursive: true });
await fsPromises.rm("file.txt");
const files = await fsPromises.readdir(".");
const stats = await fsPromises.stat("file.txt");
console.log(stats.isFile(), stats.isDirectory(), stats.size);
```

### `path`
```javascript
const path = require("path");

path.join("/users", "kartik", "docs");     // /users/kartik/docs
path.resolve("src", "index.js");           // absolute path
path.basename("/a/b/c.txt");               // c.txt
path.extname("file.js");                   // .js
path.dirname("/a/b/c.txt");               // /a/b
path.parse("/a/b/c.txt");                 // { root, dir, base, ext, name }
__dirname;                                 // current directory
__filename;                                // current file
```

### `http`
```javascript
const http = require("http");

const server = http.createServer((req, res) => {
    if (req.method === "GET" && req.url === "/api/hello") {
        res.writeHead(200, { "Content-Type": "application/json" });
        res.end(JSON.stringify({ message: "Hello!" }));
    } else {
        res.writeHead(404);
        res.end("Not Found");
    }
});

server.listen(3000, () => console.log("Server running on port 3000"));
```

### `events`
```javascript
const EventEmitter = require("events");
const emitter = new EventEmitter();

emitter.on("order", (data) => console.log("Order received:", data));
emitter.once("boot", () => console.log("Booted!"));
emitter.emit("order", { id: 1, item: "Pizza" });
emitter.emit("boot");
emitter.emit("boot"); // Won't fire (once)
```

### `process`
```javascript
process.env.NODE_ENV         // environment variable
process.argv                 // command line arguments
process.cwd()                // current working directory
process.exit(0)              // exit with code
process.pid                  // process ID
process.memoryUsage()        // heap, rss, etc.
process.on("uncaughtException", (err) => { ... });
process.on("unhandledRejection", (reason) => { ... });
```

---

## 5. Streams

Streams = process data **chunk by chunk** without loading entire thing into memory.

```mermaid
flowchart LR
    R["Readable<br/>fs.createReadStream<br/>http request"] --> T["Transform<br/>zlib.createGzip<br/>crypto"]
    T --> W["Writable<br/>fs.createWriteStream<br/>http response"]
    
    style R fill:#3b82f6,color:#fff
    style T fill:#eab308,color:#000
    style W fill:#22c55e,color:#000
```

```javascript
const fs = require("fs");

// Copy large file efficiently
const readStream = fs.createReadStream("large-file.txt");
const writeStream = fs.createWriteStream("copy.txt");
readStream.pipe(writeStream);

// With error handling
readStream
    .on("data", (chunk) => console.log(`Received ${chunk.length} bytes`))
    .on("end", () => console.log("Done!"))
    .on("error", (err) => console.error(err));

// Gzip compression
const zlib = require("zlib");
fs.createReadStream("file.txt")
    .pipe(zlib.createGzip())
    .pipe(fs.createWriteStream("file.txt.gz"));
```

---

## 6. npm & package.json

```json
{
    "name": "my-app",
    "version": "1.0.0",
    "main": "index.js",
    "scripts": {
        "start": "node index.js",
        "dev": "nodemon index.js",
        "test": "jest"
    },
    "dependencies": {
        "express": "^4.18.2"
    },
    "devDependencies": {
        "nodemon": "^3.0.0"
    }
}
```

```bash
npm init -y              # create package.json
npm install express      # add dependency
npm install -D nodemon   # add dev dependency
npm install              # install from package.json
npm run dev              # run script
npx create-react-app     # run package without installing
```

### Version Semantics
```
^4.18.2 → >=4.18.2 < 5.0.0  (caret: minor + patch)
~4.18.2 → >=4.18.2 < 4.19.0 (tilde: patch only)
4.18.2  → exactly 4.18.2
```

---

## 🔨 TYPE-IT Drills

### Drill 1: Create a basic HTTP server without Express
<details><summary>Answer</summary>

```javascript
const http = require("http");

const server = http.createServer((req, res) => {
    if (req.method === "GET" && req.url === "/") {
        res.writeHead(200, { "Content-Type": "application/json" });
        res.end(JSON.stringify({ message: "Hello World" }));
    } else {
        res.writeHead(404);
        res.end("Not Found");
    }
});

server.listen(3000, () => console.log("Server on :3000"));
```
</details>

### Drill 2: Read a file, transform content, write to new file (async)
<details><summary>Answer</summary>

```javascript
const fs = require("fs/promises");

async function transform(input, output) {
    const data = await fs.readFile(input, "utf-8");
    const transformed = data.toUpperCase();
    await fs.writeFile(output, transformed);
    console.log("Done!");
}
transform("input.txt", "output.txt");
```
</details>

---

#node #fundamentals #placement-arsenal
