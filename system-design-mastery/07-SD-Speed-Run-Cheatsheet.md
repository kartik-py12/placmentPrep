# ⚡ System Design Speed-Run Cheatsheet — 30 Minutes Before Interview

> [!quote] Read this and you can answer ANY basic system design question.

---

## 🧱 OOPs — 4 Pillars

| Pillar | One-Line | Key Code |
|--------|----------|----------|
| **Encapsulation** | Private data + public methods | `private` fields, getters/setters |
| **Abstraction** | Hide complexity, show interface | `abstract class` / `interface` |
| **Inheritance** | Child reuses parent | `extends` (IS-A) |
| **Polymorphism** | Same call, different behavior | Overloading (compile) / Overriding (runtime) |

**Overloading** = same name, different params (compile-time)
**Overriding** = same name, same params, child class (runtime)
**Dynamic dispatch** = `Animal a = new Dog(); a.makeSound();` → Dog's version

---

## 🧩 SOLID

| Letter | Principle | 5-Word Summary |
|:-:|---|---|
| **S** | Single Responsibility | One class, one job |
| **O** | Open/Closed | Extend, don't modify |
| **L** | Liskov Substitution | Child replaces parent safely |
| **I** | Interface Segregation | Small, focused interfaces |
| **D** | Dependency Inversion | Depend on abstractions, not concretions |

---

## 🎨 Design Patterns Quick-Fire

| Pattern | Type | When | Real Example |
|---------|------|------|-------------|
| **Singleton** | Creational | One instance | DB pool, Logger |
| **Factory** | Creational | Create without knowing type | `ShapeFactory.create("circle")` |
| **Builder** | Creational | Complex object, many params | Query builder, UserProfile |
| **Adapter** | Structural | Incompatible interfaces | Power adapter, API wrapper |
| **Decorator** | Structural | Add features dynamically | Java I/O, Coffee + Milk + Sugar |
| **Observer** | Behavioral | Notify many | YouTube subscribe, event bus |
| **Strategy** | Behavioral | Swap algorithms | Payment methods, sorting |
| **Command** | Behavioral | Undo + queue | Remote control, Ctrl+Z |

---

## 📐 UML Relationships

| Symbol | Type | Example |
|--------|------|---------|
| ───▷ solid | **Inheritance** | Dog extends Animal |
| ---▷ dashed | **Implements** | Dog implements Runnable |
| ◆───── filled | **Composition** (dies together) | House owns Rooms |
| ◇───── empty | **Aggregation** (independent) | Team has Players |
| ────── plain | **Association** | Driver uses Car |

---

## 🅿️ LLD Problems — Key Points

| Problem | Key Pattern | Critical Detail |
|---------|------------|-----------------|
| **Parking Lot** | Singleton + Strategy | `canFit()` logic: Bike→any, Car→Med/Large, Truck→Large |
| **BookMyShow** | Observer + Concurrency | **Lock → Pay → Confirm** flow to prevent double-booking |
| **Elevator** | Strategy (selection) | TreeSet for sorted stops, SCAN algorithm |
| **Tic-Tac-Toe** | - | O(1) win check with row/col/diag counters |
| **Splitwise** | Strategy (split type) | EqualSplit, PercentSplit, ExactSplit |

---

## 🌐 HLD Components

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:6px">Component</th>
<th style="background:#1e293b;color:#fff;padding:6px">Purpose</th>
<th style="background:#1e293b;color:#fff;padding:6px">Key Choice</th>
</tr>
<tr><td style="background:#3b82f620;padding:6px">Load Balancer</td><td>Distribute traffic</td><td>Round Robin vs Least Connections</td></tr>
<tr><td style="background:#22c55e20;padding:6px">Cache</td><td>Speed up reads (80-90% hit)</td><td>Redis, Cache-Aside strategy, LRU eviction</td></tr>
<tr><td style="background:#f59e0b20;padding:6px">SQL DB</td><td>ACID, joins, structured</td><td>PostgreSQL — banking, orders</td></tr>
<tr><td style="background:#ef444420;padding:6px">NoSQL DB</td><td>Scale, flexible, fast</td><td>MongoDB/Cassandra — feeds, profiles</td></tr>
<tr><td style="background:#8b5cf620;padding:6px">Message Queue</td><td>Async, decouple services</td><td>Kafka (streaming) vs RabbitMQ (tasks)</td></tr>
<tr><td style="background:#14b8a620;padding:6px">CDN</td><td>Serve static content fast</td><td>CloudFront — images, CSS, JS, video</td></tr>
</table>

---

## 🔑 Key Concepts One-Liners

| Concept | Speak This |
|---------|-----------|
| **Scaling** | Vertical (bigger machine) vs Horizontal (more machines) |
| **CAP** | Pick 2/3: Consistency, Availability, Partition Tolerance. Really: CP vs AP |
| **Sharding** | Split data across DBs. Hash-based (even) vs Range-based (range queries) |
| **Replication** | Master writes, slaves read. Fault tolerance + read scaling |
| **Consistent Hashing** | Add/remove server → only 1/N data moves. Virtual nodes for balance |
| **Rate Limiting** | Token Bucket in Redis. Return 429 when exceeded |
| **WebSocket** | Persistent bidirectional connection. For chat, real-time |

---

## 🌐 HLD Problems — Key Points

| Problem | Core Architecture | Key Decision |
|---------|------------------|--------------|
| **URL Shortener** | LB → API → Cache → DB | Base62 encoding, 301 vs 302, counter-based ID |
| **Chat System** | WebSocket → Message Service → Cassandra | Push on connect, queue if offline, Kafka for delivery |
| **Rate Limiter** | Middleware + Redis counters | Token Bucket algorithm, 429 response |
| **News Feed** | Fan-out service → Feed cache | **Hybrid**: Push for normal users, Pull for celebrities |
| **Notification** | Priority queue → Channel services | Multi-channel, user prefs, template engine, rate limit |

---

## 📊 Estimation Shortcuts

| If you need... | Remember |
|---------------|----------|
| 1 day in seconds | ~100K (86,400) |
| 1M users, 1 req/day | ~12 QPS |
| 1 tweet | ~0.5 KB |
| 1 photo | ~2 MB |
| QPS from daily active users | DAU × actions/day ÷ 86400 |

---

## 🎯 Interview Flow

```
1. CLARIFY (3 min) → Ask about users, scale, key features
2. ESTIMATE (3 min) → QPS, storage, bandwidth  
3. DESIGN (15 min) → Draw: Client → LB → Server → Cache → DB
4. DEEP DIVE (10 min) → Bottleneck? Scale? Trade-off?
```

**Always mention:**
- Trade-offs ("I chose X over Y because...")
- Bottlenecks ("The hot spot could be...")
- Single points of failure ("To avoid SPOF, I'd...")

---

#cheatsheet #system-design #quick-reference
