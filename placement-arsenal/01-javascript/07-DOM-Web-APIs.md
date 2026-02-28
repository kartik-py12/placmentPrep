# 🖥️ DOM & Web APIs

> [!tip] Frontend interviews and take-home tasks need this. Less common in OAs but crucial for React understanding.

---

## 1. DOM Selection

```javascript
// By ID (returns single element)
document.getElementById("myId");

// By CSS selector (returns first match)
document.querySelector(".myClass");
document.querySelector("#myId");
document.querySelector("div.card > h2");
document.querySelector("[data-id='5']");

// All matching (returns NodeList — NOT array!)
document.querySelectorAll(".card");
document.querySelectorAll("div, span");
// Convert to array:
[...document.querySelectorAll(".card")];
Array.from(document.querySelectorAll(".card"));

// Older methods (still valid)
document.getElementsByClassName("card");   // HTMLCollection (live)
document.getElementsByTagName("div");      // HTMLCollection (live)

// Traversal
element.parentElement;
element.children;            // HTMLCollection of child elements
element.firstElementChild;
element.lastElementChild;
element.nextElementSibling;
element.previousElementSibling;
element.closest(".parent");  // walks UP the tree to find ancestor matching selector
```

---

## 2. DOM Manipulation

```javascript
// ━━━ Content ━━━
el.textContent = "Safe text (no HTML parsing)";
el.innerHTML = "<b>Parsed as HTML</b>"; // ⚠️ XSS risk with user input
el.innerText = "Visible text only";     // respects CSS display

// ━━━ Attributes ━━━
el.getAttribute("href");
el.setAttribute("href", "https://example.com");
el.removeAttribute("disabled");
el.hasAttribute("disabled");
el.dataset.userId;     // reads data-user-id attribute
el.dataset.userId = 5; // sets data-user-id="5"

// ━━━ Classes ━━━
el.classList.add("active", "visible");
el.classList.remove("hidden");
el.classList.toggle("dark-mode");     // add if absent, remove if present
el.classList.contains("active");      // boolean
el.classList.replace("old", "new");
el.className = "class1 class2";       // replaces ALL classes

// ━━━ Styles ━━━
el.style.color = "red";
el.style.backgroundColor = "#333";    // camelCase!
el.style.cssText = "color: red; font-size: 16px;"; // set multiple
getComputedStyle(el).color;           // computed final style

// ━━━ Create & Insert ━━━
const div = document.createElement("div");
div.textContent = "Hello";
div.classList.add("card");

parent.appendChild(div);              // add as last child
parent.prepend(div);                  // add as first child
parent.insertBefore(newEl, referenceEl);
reference.after(newEl);               // insert after
reference.before(newEl);              // insert before

// ━━━ Remove ━━━
el.remove();                          // remove from DOM
parent.removeChild(child);            // older way

// ━━━ Clone ━━━
const clone = el.cloneNode(true);     // true = deep clone (with children)

// ━━━ Document Fragment (batch DOM updates) ━━━
const frag = document.createDocumentFragment();
for (let i = 0; i < 100; i++) {
    const li = document.createElement("li");
    li.textContent = `Item ${i}`;
    frag.appendChild(li);
}
ul.appendChild(frag); // single reflow instead of 100
```

---

## 3. Events

```javascript
// ━━━ Adding Events ━━━
element.addEventListener("click", (e) => {
    console.log("Clicked!", e.target);
});

// With options
element.addEventListener("click", handler, {
    once: true,      // auto-remove after first trigger
    capture: true,   // fire during capture phase
    passive: true,   // won't call preventDefault (scroll perf)
});

// Remove event
element.removeEventListener("click", handler); // same reference needed!

// ━━━ Event Object ━━━
element.addEventListener("click", (e) => {
    e.target;           // element that triggered the event
    e.currentTarget;    // element the listener is attached to
    e.type;             // "click"
    e.preventDefault(); // stop default behavior (form submit, link nav)
    e.stopPropagation(); // stop event from bubbling up
});

// ━━━ Event Delegation (IMPORTANT PATTERN) ━━━
// Instead of adding listeners to every <li>, add ONE to parent
document.querySelector("ul").addEventListener("click", (e) => {
    if (e.target.tagName === "LI") {
        console.log("Clicked:", e.target.textContent);
    }
});

// ━━━ Common Events ━━━
// Mouse: click, dblclick, mouseenter, mouseleave, mousemove
// Keyboard: keydown, keyup, keypress (deprecated)
// Form: submit, change, input, focus, blur
// Window: load, DOMContentLoaded, resize, scroll
// Touch: touchstart, touchmove, touchend

// Keyboard event
document.addEventListener("keydown", (e) => {
    console.log(e.key);       // "Enter", "a", "ArrowUp"
    console.log(e.code);      // "Enter", "KeyA", "ArrowUp"
    console.log(e.ctrlKey);   // true if Ctrl held
    console.log(e.shiftKey);  // true if Shift held
});
```

```mermaid
flowchart TD
    subgraph CAPTURE["⬇️ Capture Phase"]
        C1["document"] --> C2["html"] --> C3["body"] --> C4["div"] --> C5["button"]
    end
    
    subgraph BUBBLE["⬆️ Bubble Phase"]
        B5["button"] --> B4["div"] --> B3["body"] --> B2["html"] --> B1["document"]
    end
    
    C5 --> TARGET["🎯 Target Phase"]
    TARGET --> B5
    
    style CAPTURE fill:#1e3a5f,color:#fff
    style TARGET fill:#e6b800,color:#000
    style BUBBLE fill:#2d6a4f,color:#fff
```

---

## 4. Web Storage

```javascript
// ━━━ localStorage (persists forever) ━━━
localStorage.setItem("name", "Kartik");
localStorage.getItem("name");    // "Kartik"
localStorage.removeItem("name");
localStorage.clear();            // remove all

// Store objects (must serialize!)
localStorage.setItem("user", JSON.stringify({ name: "Kartik" }));
const user = JSON.parse(localStorage.getItem("user"));

// ━━━ sessionStorage (cleared when tab closes) ━━━
sessionStorage.setItem("token", "abc123");
sessionStorage.getItem("token");

// ━━━ Cookies ━━━
document.cookie = "name=Kartik; max-age=3600; path=/";
document.cookie; // "name=Kartik; other=value"
```

---

## 5. Timers & requestAnimationFrame

```javascript
setTimeout(fn, delay);         // once after delay
setInterval(fn, interval);     // repeatedly
requestAnimationFrame(fn);     // synced to screen refresh (~60fps)

// Smooth animation
function animate() {
    element.style.left = `${position++}px`;
    if (position < 500) requestAnimationFrame(animate);
}
requestAnimationFrame(animate);
```

---

## 🔨 TYPE-IT Challenges

### Challenge 1: Todo List (No Framework)
```
Build a simple todo list with:
- Input field + "Add" button
- Click on todo to toggle strikethrough
- "X" button to delete
Using only vanilla JS. Use event delegation.
```

<details>
<summary>Answer</summary>

```javascript
const ul = document.querySelector("#todo-list");
const input = document.querySelector("#todo-input");
const addBtn = document.querySelector("#add-btn");

addBtn.addEventListener("click", () => {
    if (!input.value.trim()) return;
    const li = document.createElement("li");
    li.innerHTML = `<span>${input.value}</span> <button class="delete">X</button>`;
    ul.appendChild(li);
    input.value = "";
});

// Event delegation
ul.addEventListener("click", (e) => {
    if (e.target.tagName === "SPAN") {
        e.target.style.textDecoration =
            e.target.style.textDecoration === "line-through" ? "none" : "line-through";
    }
    if (e.target.classList.contains("delete")) {
        e.target.parentElement.remove();
    }
});
```
</details>

### Challenge 2: Debounce a Search Input
```
Attach a debounced input handler to a search field.
Only log the value after the user stops typing for 300ms.
```

<details>
<summary>Answer</summary>

```javascript
function debounce(fn, delay) {
    let timer;
    return function(...args) {
        clearTimeout(timer);
        timer = setTimeout(() => fn.apply(this, args), delay);
    };
}

const search = document.querySelector("#search");
search.addEventListener("input", debounce((e) => {
    console.log("Searching:", e.target.value);
}, 300));
```
</details>

---

## 🧪 Self-Test

- [ ] `querySelector` vs `querySelectorAll` vs `getElementById`
- [ ] Create element, add class, set text, append to DOM
- [ ] Event delegation pattern from memory
- [ ] Capture vs Bubble phase
- [ ] `e.target` vs `e.currentTarget`
- [ ] localStorage get/set with JSON serialization
- [ ] `debounce` attached to an input event

---

#javascript #dom #events #web-apis #placement-arsenal
