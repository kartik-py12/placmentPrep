# 🎯 Common System Designs — Interview Ready

> [!tip] For Freshers
> You won't need to design Twitter at scale, but knowing the approach for 3-4 common systems shows maturity. Focus on the **thought process**.

---

## 1. URL Shortener (TinyURL)

### Requirements
- **Functional**: Shorten URL, redirect, optional custom alias, expiration
- **Non-functional**: Low latency, high availability, 100M URLs/day

### Design

```mermaid
flowchart LR
    C["Client"] --> API["API Server"]
    API --> Cache["Redis Cache"]
    API --> DB["Database"]
    API --> KG["Key Generator"]
    
    style Cache fill:#dc2626,color:#fff
    style DB fill:#3b82f6,color:#fff
```

### Key Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Short URL generation | Base62 encoding of auto-increment ID | Simple, unique, 6 chars = 56B combinations |
| Storage | NoSQL (DynamoDB) | Simple key-value, high write throughput |
| Caching | Redis (LRU) | 80/20 rule — cache hot URLs |
| Read:Write ratio | 100:1 | Far more redirects than shortens |

### API Design
```
POST /shorten
  Body: { longUrl, customAlias?, expiration? }
  Returns: { shortUrl }

GET /{shortCode}
  Returns: 301 Redirect to long URL
```

### Flow
1. **Shorten**: Generate unique ID → Base62 encode → Store mapping → Return short URL
2. **Redirect**: Check cache → If miss, check DB → 301 redirect → Update cache

---

## 2. Chat System (WhatsApp)

### Requirements
- 1:1 messaging, group chat, online status, read receipts
- Real-time delivery, message persistence

### Design

```mermaid
flowchart LR
    C1["User A"] <-->|WebSocket| WS["WebSocket<br/>Servers"]
    C2["User B"] <-->|WebSocket| WS
    WS --> MQ["Message Queue<br/>(Kafka)"]
    MQ --> MS["Message<br/>Service"]
    MS --> DB["Database"]
    WS --> PS["Presence<br/>Service"]
    
    style WS fill:#22c55e,color:#000
    style MQ fill:#f59e0b,color:#000
```

### Key Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Real-time | WebSocket | Full-duplex, persistent connection |
| Message storage | Cassandra | High write throughput, time-series data |
| Offline messages | Queue per user | Deliver when user comes online |
| Group messages | Fan-out on write | Pre-compute, write to each member's queue |
| Message ordering | Timestamp + sequence number | Clock sync issues → use server timestamp |

### Message Flow
1. User A sends message via WebSocket
2. Server validates, stores in DB, pushes to Kafka
3. If User B is online → deliver via WebSocket
4. If User B is offline → store in offline queue → deliver on reconnect

---

## 3. Notification System

### Requirements
- Push, SMS, Email notifications
- Template-based, scheduled, priority levels
- Millions of notifications/day

### Design

```mermaid
flowchart LR
    S["Services<br/>(Order, Auth)"] --> API["Notification<br/>API"]
    API --> Q["Priority Queue"]
    Q --> W["Workers"]
    W --> P["Push Service<br/>(FCM/APNs)"]
    W --> E["Email Service<br/>(SES)"]
    W --> SM["SMS Service<br/>(Twilio)"]
    W --> DB["Log DB"]
    
    style Q fill:#f59e0b,color:#000
    style W fill:#3b82f6,color:#fff
```

### Key Points
- **Rate limiting**: Don't spam users
- **Retry with backoff**: Handle delivery failures
- **Template engine**: Dynamic content with placeholders
- **User preferences**: Respect opt-out, channel preferences
- **Deduplication**: Prevent sending same notification twice (idempotency key)

---

## 4. Rate Limiter

### Algorithms

#### Token Bucket
```
- Bucket capacity: N tokens
- Refill rate: R tokens/second
- Each request consumes 1 token
- If bucket empty → reject (429)

Pros: Allows bursts (up to bucket size)
Used by: Stripe, Amazon
```

#### Sliding Window Counter
```
- Divide time into windows (e.g., 1 min)
- Count requests in current + weighted count from previous window
- If total > limit → reject

Pros: Smoother than fixed window
```

### Implementation (Redis)
```
Key: rate_limit:{user_id}
Value: request count
TTL: window size

INCR rate_limit:user123
EXPIRE rate_limit:user123 60
If count > limit → 429 Too Many Requests
```

---

## 5. E-Commerce (Key Components Only)

### Services
```
User Service → Auth, profiles
Product Service → Catalog, search
Cart Service → Add/remove items, sync
Order Service → Place order, status
Payment Service → Process payment, refund
Inventory Service → Stock management
Notification Service → Order updates
```

### Key Challenges
| Challenge | Solution |
|-----------|----------|
| Concurrent purchases | Distributed locking / Optimistic concurrency |
| Inventory overselling | Reserve stock on cart, release after timeout |
| Payment failures | Saga pattern (compensating transactions) |
| Search | Elasticsearch for product search |
| Cart persistence | Redis (logged-in) + localStorage (guest) |

---

## 6. System Design Template (Interview)

Use this for ANY system design question:

### Step 1: Requirements (2-3 min)
```
Functional:
- What does the system DO?
- Who are the users?
- Core features only (scope down!)

Non-functional:
- Scale? (users, requests/sec, data size)
- Latency requirements?
- Availability vs Consistency priority?
```

### Step 2: Estimation (2 min)
```
- DAU (Daily Active Users)
- Read:Write ratio
- Storage needed (per day, 5 years)
- Bandwidth
```

### Step 3: High-Level Design (10 min)
```
- Draw main components
- API design (key endpoints)
- Data model (key tables/collections)
- Data flow (how request travels through system)
```

### Step 4: Deep Dive (10 min)
```
- Database choice + sharding strategy
- Caching layer
- How to handle [the hardest part]
- Scaling bottlenecks
- Trade-offs made and why
```

> [!important] Golden Rule
> There's NO perfect design. Interviewers want to see:
> 1. You ask good clarifying questions
> 2. You identify trade-offs
> 3. You can reason about scale
> 4. You communicate clearly

---

#system-design #common-designs #placement-arsenal
