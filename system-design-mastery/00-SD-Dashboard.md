# 🏗️ System Design Mastery — LLD + HLD in 3 Days

> [!quote] 🏆 Goal
> Go from "I don't know OOPs or design" to "I can design a Parking Lot LLD AND explain URL Shortener HLD" in **3 focused days**. Even SDE interns in 2026 are getting asked this stuff.

---

## 🗺️ Big Picture

Open [[SD-Mastery-Map.canvas]] for the full bird's-eye view.

---

## ⏱️ The 3-Day Battle Plan

```mermaid
flowchart TD
    subgraph "📅 DAY 1 — OOPs + Patterns (LLD Foundation)"
        direction TB
        D1M["🌅 Morning (3-4 hrs)<br/>01-OOPs-Masterclass<br/>4 Pillars + SOLID"]:::blue
        --> D1A["☀️ Afternoon (3-4 hrs)<br/>02-Design-Patterns<br/>Singleton → Observer → Strategy"]:::green
        --> D1E["🌙 Evening (2-3 hrs)<br/>03-UML-Class-Design<br/>Draw class diagrams for real systems"]:::amber
    end
    
    subgraph "📅 DAY 2 — LLD Problems + HLD Start"
        direction TB
        D2M["🌅 Morning (4 hrs)<br/>04-LLD-Problems<br/>Parking Lot + BookMyShow"]:::blue
        --> D2A["☀️ Afternoon (3-4 hrs)<br/>04-LLD-Problems contd.<br/>Elevator + Tic-Tac-Toe"]:::green
        --> D2E["🌙 Evening (3-4 hrs)<br/>05-HLD-Fundamentals<br/>Scaling, LB, Caching, DB, Queues"]:::amber
    end
    
    subgraph "📅 DAY 3 — HLD Deep + Practice"
        direction TB
        D3M["🌅 Morning (3-4 hrs)<br/>05-HLD-Fundamentals contd.<br/>CAP, Consistent Hashing, Microservices"]:::blue
        --> D3A["☀️ Afternoon (4 hrs)<br/>06-HLD-Problems<br/>URL Shortener + Chat + Rate Limiter"]:::green
        --> D3E["🌙 Evening (2-3 hrs)<br/>07-Speed-Run-Cheatsheet<br/>Revise everything, practice speaking"]:::red
    end
    
    D1E --> D2M
    D2E --> D3M

    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
```

---

## 📁 Complete File Index

### 🧱 LLD Track (Day 1-2)

| # | File | What You'll Learn | Time |
|---|------|-------------------|------|
| 01 | [[01-OOPs-Masterclass]] | 4 Pillars (Encapsulation → Polymorphism) + SOLID + Interview Answers | ~4 hrs |
| 02 | [[02-Design-Patterns-Handbook]] | 8 patterns that actually get asked — with real-world examples | ~3 hrs |
| 03 | [[03-UML-and-Class-Design]] | Class diagrams, sequence diagrams, relationships — all in Mermaid | ~2 hrs |
| 04 | [[04-LLD-Problem-Solutions]] | 5 full LLD problems: Parking Lot, BookMyShow, Elevator, Tic-Tac-Toe, Splitwise | ~5 hrs |

### 🌐 HLD Track (Day 2-3)

| # | File | What You'll Learn | Time |
|---|------|-------------------|------|
| 05 | [[05-HLD-Fundamentals-Bible]] | Every HLD concept: Scaling → Caching → DB → Queues → CAP → Microservices | ~5 hrs |
| 06 | [[06-HLD-Problem-Solutions]] | 5 full HLD problems: URL Shortener, Chat, Rate Limiter, Twitter Feed, Notification | ~4 hrs |

### ⚡ Revision

| # | File | Purpose |
|---|------|---------|
| 07 | [[07-SD-Speed-Run-Cheatsheet]] | 30 min before interview — every pattern, every component, one page |

### � Real-World Architecture Deep Dives (Bonus)

| # | File | What You'll Learn | Time |
|---|------|-------------------|------|
| 08 | [[08-Uber-Architecture-Deep-Dive]] | H3 hex grid, HMM snap-to-road, dispatch system, Schemaless DB, Ringpop, surge pricing, Kafka event sourcing | ~3 hrs |
| 09 | [[09-Netflix-Architecture-Deep-Dive]] | Open Connect CDN, Zuul, Eureka, Hystrix, Chaos Monkey, adaptive streaming, EVCache, 100M+ personalization | ~3 hrs |
| 10 | [[10-BookMyShow-Deep-Dive]] | Why row locks fail (delta factor), Redis Lua scripts, virtual waiting room, payment failover | ~2 hrs |
| 11 | [[11-IRCTC-Deep-Dive]] | Tatkal 10AM surge, 25L+ concurrent users, B2B API gateway, RAC/WL/PQWL waitlist, payment under load | ~2 hrs |

### �🗺️ Canvas Files

| File | What it Shows |
|------|--------------|
| [[SD-Mastery-Map.canvas]] | Full syllabus bird's-eye with 3-day flow |
| [[LLD-Patterns-Map.canvas]] | All design patterns at a glance with when-to-use |
| [[HLD-Architecture-Map.canvas]] | All HLD components connected — how a real system is built |

---

## 🎯 How to Study

> [!warning] 🚫 Don't Just Read — SPEAK
> System design is an **oral exam**. Read each section, then **explain it out loud** as if an interviewer asked you. If you can't explain it without looking → you don't know it.

```mermaid
flowchart TD
    A["📖 Read the concept<br/>+ study the visual"]:::blue
    --> B["🗣️ Explain out loud<br/>'So basically what happens is...'"]:::green
    --> C["✏️ Draw the diagram<br/>from memory on paper"]:::amber
    --> D["💻 Code the key classes<br/>for LLD problems"]:::red
    --> E["✅ Move to next topic"]:::gray

    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
    classDef gray fill:#6b7280,color:#fff
```

---

## 📈 Progress Tracker

### Day 1 Milestones
| Milestone | Check |
|-----------|-------|
| Can explain all 4 OOPs pillars with real examples | ⬜ |
| Can explain all 5 SOLID principles | ⬜ |
| Know when to use Singleton vs Factory vs Builder | ⬜ |
| Can draw a basic UML class diagram on paper | ⬜ |

### Day 2 Milestones
| Milestone | Check |
|-----------|-------|
| Can design Parking Lot from scratch (classes + methods) | ⬜ |
| Can design BookMyShow LLD | ⬜ |
| Can explain Load Balancer, Caching, and DB Sharding | ⬜ |
| Know the difference between SQL vs NoSQL and when to use each | ⬜ |

### Day 3 Milestones
| Milestone | Check |
|-----------|-------|
| Can explain CAP theorem with real examples | ⬜ |
| Can design URL Shortener end-to-end | ⬜ |
| Can design a Chat System (WebSocket + Message Queue) | ⬜ |
| Read Speed-Run Cheatsheet and can explain any topic cold | ⬜ |

### Deep Dive Milestones (Bonus — Sets You Apart)
| Milestone | Check |
|-----------|-------|
| Can explain Uber's H3 hex grid and why hexagons > squares | ⬜ |
| Can explain HMM map matching (Viterbi algorithm, emission/transition probabilities) | ⬜ |
| Can explain Netflix Open Connect CDN and why they built their own | ⬜ |
| Can explain Hystrix circuit breaker states + bulkhead pattern | ⬜ |
| Can explain why DB row locks fail at scale (delta factor) | ⬜ |
| Can write a Redis Lua script for atomic seat locking | ⬜ |
| Can explain IRCTC's GNWL/RLWL/PQWL waitlist system | ⬜ |
| Can explain the cancellation cascade and payment reconciliation | ⬜ |

---

> [!success] 💡 The Secret
> For SDE intern interviews, they test:
> 1. **LLD**: "Can you think in objects?" → OOPs + Design Patterns + Class Design
> 2. **HLD**: "Do you understand how real systems work?" → Architecture + Trade-offs
> 
> Most freshers skip system design entirely. Knowing it = **instant edge**.

---

#system-design #lld #hld #placement
