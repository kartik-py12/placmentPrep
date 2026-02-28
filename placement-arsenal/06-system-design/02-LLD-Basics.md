# 🔧 LLD (Low Level Design) — Basics

---

## 1. What is LLD?

Designing the **internal structure** of a system: classes, interfaces, relationships, methods. This is what freshers get asked most.

```mermaid
flowchart LR
    HLD["HLD: WHAT components<br/>Boxes + arrows"] --> LLD["LLD: HOW each component works<br/>Classes + methods"]
    
    style HLD fill:#3b82f6,color:#fff
    style LLD fill:#22c55e,color:#000
```

---

## 2. SOLID Principles (with JS/TS Examples)

### S — Single Responsibility
Each class/module does ONE thing.

```javascript
// ❌ BAD
class User {
  saveToDatabase() {}
  sendEmail() {}
  generateReport() {}
}

// ✅ GOOD
class User { /* user data only */ }
class UserRepository { saveToDatabase(user) {} }
class EmailService { sendEmail(user) {} }
class ReportGenerator { generate(user) {} }
```

### O — Open/Closed
Open for extension, closed for modification.

```javascript
// ❌ BAD — modifying existing code for every new shape
function area(shape) {
  if (shape.type === 'circle') return Math.PI * shape.r ** 2;
  if (shape.type === 'rect') return shape.w * shape.h;
  // adding triangle means modifying this function!
}

// ✅ GOOD — extend via new classes
class Circle { area() { return Math.PI * this.r ** 2; } }
class Rectangle { area() { return this.w * this.h; } }
class Triangle { area() { return 0.5 * this.b * this.h; } }
```

### L — Liskov Substitution
Subclass should be usable wherever parent class is expected.

```javascript
// ❌ BAD
class Bird { fly() {} }
class Penguin extends Bird { fly() { throw 'Cannot fly!'; } }
// Code expecting Bird.fly() breaks with Penguin

// ✅ GOOD
class Bird {}
class FlyingBird extends Bird { fly() {} }
class Penguin extends Bird { swim() {} }
```

### I — Interface Segregation
Don't force classes to implement interfaces they don't use.

```javascript
// ❌ BAD — one fat interface
class Worker {
  work() {}
  eat() {}
  sleep() {}
}
// Robot implements Worker but doesn't eat/sleep!

// ✅ GOOD — split interfaces
// Workable { work() }
// Eatable { eat() }
// Sleepable { sleep() }
// Human implements all three, Robot implements only Workable
```

### D — Dependency Inversion
Depend on abstractions, not concretions.

```javascript
// ❌ BAD — directly depends on MySQL
class UserService {
  constructor() { this.db = new MySQLDatabase(); }
}

// ✅ GOOD — depends on abstract interface
class UserService {
  constructor(database) { this.db = database; } // inject any DB
}
new UserService(new MySQLDatabase());
new UserService(new MongoDatabase()); // easy to swap
```

---

## 3. Key Design Patterns

### Creational Patterns

#### Singleton
One instance, global access.

```javascript
class Database {
  static instance = null;
  
  static getInstance() {
    if (!Database.instance) {
      Database.instance = new Database();
    }
    return Database.instance;
  }
}

const db1 = Database.getInstance();
const db2 = Database.getInstance();
console.log(db1 === db2); // true
```

#### Factory
Create objects without specifying exact class.

```javascript
class NotificationFactory {
  static create(type) {
    switch (type) {
      case 'email': return new EmailNotification();
      case 'sms': return new SMSNotification();
      case 'push': return new PushNotification();
      default: throw new Error('Unknown type');
    }
  }
}

const notif = NotificationFactory.create('email');
notif.send('Hello!');
```

#### Builder
Construct complex objects step by step.

```javascript
class QueryBuilder {
  constructor() { this.query = ''; }
  
  select(fields) { this.query += `SELECT ${fields} `; return this; }
  from(table) { this.query += `FROM ${table} `; return this; }
  where(condition) { this.query += `WHERE ${condition} `; return this; }
  build() { return this.query.trim(); }
}

const q = new QueryBuilder()
  .select('*')
  .from('users')
  .where('age > 18')
  .build();
// "SELECT * FROM users WHERE age > 18"
```

### Behavioral Patterns

#### Observer (Pub/Sub)
When one object changes, all dependents are notified.

```javascript
class EventEmitter {
  constructor() { this.events = {}; }
  
  on(event, callback) {
    if (!this.events[event]) this.events[event] = [];
    this.events[event].push(callback);
  }
  
  emit(event, data) {
    (this.events[event] || []).forEach(cb => cb(data));
  }
  
  off(event, callback) {
    this.events[event] = (this.events[event] || []).filter(cb => cb !== callback);
  }
}

const emitter = new EventEmitter();
emitter.on('order', (data) => console.log('Email sent:', data));
emitter.on('order', (data) => console.log('SMS sent:', data));
emitter.emit('order', { id: 1, item: 'Laptop' });
```

#### Strategy
Swap algorithms at runtime.

```javascript
class PaymentProcessor {
  constructor(strategy) { this.strategy = strategy; }
  
  pay(amount) { return this.strategy.pay(amount); }
}

const creditCard = { pay: (amt) => `Paid ₹${amt} via Credit Card` };
const upi = { pay: (amt) => `Paid ₹${amt} via UPI` };
const cod = { pay: (amt) => `Paid ₹${amt} via Cash on Delivery` };

const processor = new PaymentProcessor(upi);
processor.pay(500); // "Paid ₹500 via UPI"
```

### Structural Patterns

#### Decorator
Add behavior to objects dynamically.

```javascript
class Coffee {
  cost() { return 100; }
  description() { return 'Coffee'; }
}

function withMilk(coffee) {
  const originalCost = coffee.cost.bind(coffee);
  const originalDesc = coffee.description.bind(coffee);
  coffee.cost = () => originalCost() + 30;
  coffee.description = () => originalDesc() + ' + Milk';
  return coffee;
}

function withSugar(coffee) {
  const originalCost = coffee.cost.bind(coffee);
  const originalDesc = coffee.description.bind(coffee);
  coffee.cost = () => originalCost() + 10;
  coffee.description = () => originalDesc() + ' + Sugar';
  return coffee;
}

let myCoffee = new Coffee();
myCoffee = withMilk(myCoffee);
myCoffee = withSugar(myCoffee);
console.log(myCoffee.description()); // "Coffee + Milk + Sugar"
console.log(myCoffee.cost()); // 140
```

#### Adapter
Makes incompatible interfaces work together.

```javascript
// Old system returns XML
class OldPaymentGateway {
  processXML(xmlData) { return '<payment>success</payment>'; }
}

// New system expects JSON
class PaymentAdapter {
  constructor() { this.gateway = new OldPaymentGateway(); }
  
  processJSON(jsonData) {
    const xml = this.jsonToXml(jsonData);
    const result = this.gateway.processXML(xml);
    return this.xmlToJson(result);
  }
  
  jsonToXml(json) { /* conversion logic */ }
  xmlToJson(xml) { /* conversion logic */ }
}
```

---

## 4. UML Class Diagrams (Quick Reference)

```
Relationships:
─────── Association (uses)
──────▶ Dependency (loose)
──────▷ Inheritance (IS-A, solid line + open arrow)
╌╌╌╌╌╌▷ Implementation (interface, dashed + open arrow)
◆────── Composition (HAS-A, strong — part dies with whole)
◇────── Aggregation (HAS-A, weak — part exists independently)

Class Box:
┌──────────────┐
│  ClassName    │
├──────────────┤
│ - private     │
│ + public      │
│ # protected   │
├──────────────┤
│ + method()    │
│ - helper()    │
└──────────────┘
```

---

## 5. Common LLD Interview Questions

### Parking Lot System
```
Classes:
- ParkingLot (floors, capacity)
- ParkingFloor (spots[])
- ParkingSpot (type: compact/large/handicapped, isAvailable)
- Vehicle (licensePlate, type)
- Ticket (entryTime, spot, vehicle)
- PaymentProcessor (calculateFee, processPayment)

Key patterns: Strategy (payment), Factory (vehicle types)
```

### Library Management System
```
Classes:
- Library (books[], members[])
- Book (isbn, title, author, copies)
- Member (id, name, borrowedBooks[], fine)
- Librarian extends Member (addBook, removeBook)
- BookItem (book, isAvailable, dueDate)
- Fine (calculate, pay)

Key patterns: Observer (notify on availability)
```

### Elevator System
```
Classes:
- Building (elevators[], floors)
- Elevator (currentFloor, direction, state, requests)
- Request (floor, direction)
- ElevatorController (assignElevator — uses strategy)
- Door (open, close, state)

Key patterns: Strategy (SCAN, LOOK, FCFS), State (idle, moving, stopped)
```

---

## 6. LLD Interview Approach

```mermaid
flowchart TD
    A["1. Clarify Requirements<br/>Ask questions, scope down"] 
    --> B["2. Identify Core Objects<br/>Nouns = classes"]
    --> C["3. Define Relationships<br/>IS-A, HAS-A, USES"]
    --> D["4. Define Key Methods<br/>Verbs = methods"]
    --> E["5. Apply Design Patterns<br/>If they naturally fit"]
    --> F["6. Handle Edge Cases<br/>Concurrency, errors"]
```

> [!important] Interview Tip
> Start with requirements gathering. Interviewers want to see your thought process, not just code. Spend 5 min clarifying before designing.

---

#lld #design-patterns #placement-arsenal
