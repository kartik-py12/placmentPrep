# 🏗️ OOPs Concepts — Complete Reference

---

## The 4 Pillars

```mermaid
flowchart LR
    A["🏛️ Encapsulation<br/>Data Hiding"] --> B["🧬 Inheritance<br/>Code Reuse"]
    B --> C["🎭 Polymorphism<br/>Many Forms"]
    C --> D["🎨 Abstraction<br/>Hide Complexity"]
```

### 1. Encapsulation

**Bundling data + methods** that operate on it. Restricting direct access to some components.

```javascript
class BankAccount {
    #balance = 0; // private

    deposit(amount) {
        if (amount <= 0) throw new Error("Invalid amount");
        this.#balance += amount;
    }

    getBalance() {
        return this.#balance; // controlled access
    }
}
```

**Why?** Prevents invalid state. External code can't set `balance = -1000`.

### 2. Inheritance

Child class **inherits** properties/methods from parent. Enables code reuse.

```javascript
class Animal {
    constructor(name) { this.name = name; }
    speak() { return `${this.name} makes a sound`; }
}

class Dog extends Animal {
    speak() { return `${this.name} barks`; } // override
}
```

Types: Single, Multilevel, Hierarchical, Multiple (via interfaces), Hybrid.

### 3. Polymorphism

Same interface, **different implementations**.

**Compile-time (Overloading)**: Same method name, different parameters. (JS doesn't have real overloading)
**Runtime (Overriding)**: Child class overrides parent's method.

```javascript
class Shape {
    area() { throw new Error("Must implement"); }
}
class Circle extends Shape {
    constructor(r) { super(); this.r = r; }
    area() { return Math.PI * this.r ** 2; }
}
class Rectangle extends Shape {
    constructor(w, h) { super(); this.w = w; this.h = h; }
    area() { return this.w * this.h; }
}

// Same method call, different behavior
[new Circle(5), new Rectangle(4, 6)].forEach(s => console.log(s.area()));
```

### 4. Abstraction

**Hide complex implementation**, expose simple interface.

```javascript
// User doesn't need to know HOW sort works
class Database {
    query(sql) { /* complex internal implementation */ }
    // User just calls db.query("SELECT * FROM users")
}
```

In Java/C++: `abstract` classes and `interfaces`. In JS: conventions or throwing errors for unimplemented methods.

---

## SOLID Principles

| Principle | Meaning | Example |
|-----------|---------|---------|
| **S** - Single Responsibility | One class = one reason to change | UserAuth handles ONLY auth, not email sending |
| **O** - Open/Closed | Open for extension, closed for modification | Add new shapes without modifying Shape class |
| **L** - Liskov Substitution | Subclass should be usable anywhere parent is used | Square extends Rectangle should work for all Rectangle operations |
| **I** - Interface Segregation | Many specific interfaces > one fat interface | Separate Printable, Scannable instead of one AllInOneMachine |
| **D** - Dependency Inversion | Depend on abstractions, not concretions | Pass `Database` interface, not `MySQLDatabase` specifically |

---

## Other Key Concepts

### Class vs Object
- **Class** = Blueprint (template). `class Car { }`
- **Object** = Instance (actual thing). `const myCar = new Car()`

### Constructor
Special method called when creating an object. Initializes state.

### `this` Keyword
Refers to the current instance of the class.

### Static Methods
Belong to the **class itself**, not instances. Called as `ClassName.method()`.
```javascript
class MathHelper {
    static add(a, b) { return a + b; }
}
MathHelper.add(1, 2); // 3 (no instance needed)
```

### Access Modifiers
| Modifier | Access |
|----------|--------|
| **public** | Everywhere |
| **protected** | Class + subclasses |
| **private** | Class only |

JS: `#` prefix = private. No `protected` keyword (convention: `_` prefix).

### Composition vs Inheritance
> [!tip] **"Favor composition over inheritance"** — Gang of Four

```javascript
// Inheritance: IS-A (Dog IS-A Animal)
class Dog extends Animal { }

// Composition: HAS-A (Car HAS-A Engine)
class Car {
    constructor() {
        this.engine = new Engine();   // composed
        this.wheels = new Wheels(4);
    }
}
```

Composition is more flexible — you can swap components at runtime.

### Design Patterns (Top 5 for interviews)

1. **Singleton**: Only one instance exists (DB connection)
2. **Factory**: Create objects without specifying exact class
3. **Observer**: Pub-sub (EventEmitter)
4. **Strategy**: Swap algorithms at runtime
5. **Decorator**: Add behavior to objects dynamically

```javascript
// Singleton
class Database {
    static #instance;
    static getInstance() {
        if (!Database.#instance) Database.#instance = new Database();
        return Database.#instance;
    }
}

// Factory
class NotificationFactory {
    static create(type) {
        switch (type) {
            case "email": return new EmailNotification();
            case "sms": return new SMSNotification();
            case "push": return new PushNotification();
        }
    }
}

// Observer
class EventEmitter {
    #listeners = {};
    on(event, fn) { (this.#listeners[event] ??= []).push(fn); }
    emit(event, ...args) { this.#listeners[event]?.forEach(fn => fn(...args)); }
}
```

---

#oops #cs-fundamentals #placement-arsenal
