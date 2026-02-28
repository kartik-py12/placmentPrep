# 🏗️ HLD (High Level Design) — Basics

---

## 1. System Design Framework (4 Steps)

```mermaid
flowchart LR
    A["1. Requirements<br/>Functional + Non-functional"] 
    --> B["2. Estimation<br/>Scale, storage, bandwidth"]
    --> C["3. High-Level Design<br/>Components, data flow"]
    --> D["4. Deep Dive<br/>Bottlenecks, trade-offs"]
    
    style A fill:#3b82f6,color:#fff
    style B fill:#8b5cf6,color:#fff
    style C fill:#22c55e,color:#000
    style D fill:#dc2626,color:#fff
```

---

## 2. Scaling

### Vertical vs Horizontal Scaling

| | Vertical (Scale Up) | Horizontal (Scale Out) |
|---|---|---|
| How | Bigger machine (more RAM, CPU) | More machines |
| Limit | Hardware ceiling | Virtually unlimited |
| Cost | Expensive at scale | Cost-effective |
| Complexity | Simple | Need load balancer, distributed systems |
| Example | Upgrade to 64GB RAM server | Add 10 more servers |

---

## 3. Load Balancer

Distributes incoming traffic across multiple servers.

```mermaid
flowchart TD
    Client["Clients"] --> LB["Load Balancer"]
    LB --> S1["Server 1"]
    LB --> S2["Server 2"]
    LB --> S3["Server 3"]
    
    style LB fill:#f59e0b,color:#000
```

### Algorithms
| Algorithm | How it works | Best for |
|-----------|-------------|----------|
| Round Robin | Rotate through servers | Equal capacity servers |
| Weighted Round Robin | More traffic to stronger servers | Mixed capacity |
| Least Connections | Send to server with fewest active connections | Varying request times |
| IP Hash | Same client IP → same server | Session stickiness |

### Layer 4 vs Layer 7
- **L4**: Routes based on IP/port. Faster, no content inspection.
- **L7**: Routes based on HTTP content (URL, headers, cookies). Smarter, can cache.

---

## 4. Caching

Store frequently accessed data in fast storage (RAM) to reduce DB hits.

```mermaid
flowchart LR
    App["App Server"] -->|"1. Check cache"| Cache["Cache<br/>(Redis/Memcached)"]
    Cache -->|"2a. Cache HIT"| App
    Cache -->|"2b. Cache MISS"| DB["Database"]
    DB -->|"3. Return data"| App
    App -->|"4. Update cache"| Cache
    
    style Cache fill:#dc2626,color:#fff
```

### Caching Strategies

| Strategy | Write | Read | Use Case |
|----------|-------|------|----------|
| **Cache-Aside** | App writes to DB only. Cache filled on read miss. | App checks cache first | General purpose. Most common. |
| **Write-Through** | Write to cache AND DB simultaneously | Read from cache | Strong consistency needed |
| **Write-Behind** | Write to cache, async write to DB later | Read from cache | High write throughput |
| **Read-Through** | Cache sits between app and DB | Cache handles reads | Simplifies app logic |

### Eviction Policies
- **LRU** (Least Recently Used) — Most common
- **LFU** (Least Frequently Used)
- **FIFO** (First In, First Out)
- **TTL** (Time To Live) — Auto-expire

### Cache Invalidation Issues
- **Cache stampede**: Many requests simultaneously miss cache → all hit DB
- **Stale data**: Cache has old data after DB update
- **Solution**: TTL + write-through, or pub/sub invalidation

---

## 5. Database Design

### SQL vs NoSQL (When to choose)
```mermaid
flowchart TD
    Q1{"Need ACID<br/>transactions?"} -->|Yes| SQL["SQL<br/>(PostgreSQL, MySQL)"]
    Q1 -->|No| Q2{"Flexible schema?<br/>Rapid iteration?"}
    Q2 -->|Yes| NoSQL["NoSQL<br/>(MongoDB)"]
    Q2 -->|No| Q3{"Need blazing<br/>fast reads?"}
    Q3 -->|Yes| KV["Key-Value<br/>(Redis)"]
    Q3 -->|No| SQL
    
    style SQL fill:#3b82f6,color:#fff
    style NoSQL fill:#22c55e,color:#000
    style KV fill:#dc2626,color:#fff
```

### Database Replication
- **Master-Slave**: Writes to master, reads from replicas. Read scaling.
- **Master-Master**: Writes to any node. More complex, conflict resolution needed.

### Database Sharding (Partitioning)
Split data across multiple databases.

| Strategy | Approach | Example |
|----------|----------|---------|
| Range-based | By value range | Users A-M → Shard 1, N-Z → Shard 2 |
| Hash-based | Hash of key | hash(user_id) % num_shards |
| Geographic | By region | India → Shard 1, US → Shard 2 |

**Consistent Hashing**: Avoids reshuffling all data when adding/removing shards. Used by DynamoDB, Cassandra.

---

## 6. Message Queues

Decouple producers from consumers. Async processing.

```mermaid
flowchart LR
    P["Producer<br/>(API Server)"] -->|"Push message"| Q["Message Queue<br/>(Kafka, RabbitMQ, SQS)"]
    Q -->|"Pull/Push"| C1["Consumer 1"]
    Q -->|"Pull/Push"| C2["Consumer 2"]
    
    style Q fill:#f59e0b,color:#000
```

**Use cases**: Email sending, image processing, order processing, notifications.
**Key Players**: Kafka (high throughput, log-based), RabbitMQ (traditional, AMQP), SQS (AWS managed).

---

## 7. CDN (Content Delivery Network)

Cache static content (images, CSS, JS) at edge servers close to users.

**Why**: Reduce latency, reduce origin server load, handle traffic spikes.
**How**: User requests → Nearest edge server → If cached, serve. If not, fetch from origin, cache, serve.
**Examples**: CloudFront, Cloudflare, Akamai.

---

## 8. API Design

### REST Principles
1. **Stateless**: Each request has all info needed
2. **Resource-based**: URLs represent resources (`/users/123`)
3. **HTTP methods**: GET, POST, PUT, PATCH, DELETE
4. **Consistent naming**: Plural nouns (`/users` not `/getUser`)

### Rate Limiting
Prevent abuse. Algorithms:
- **Token Bucket**: Bucket fills at fixed rate, requests consume tokens
- **Sliding Window**: Count requests in rolling time window
- **Leaky Bucket**: Requests processed at constant rate, excess queued/dropped

### Pagination
- **Offset-based**: `?page=2&limit=20` — Simple but slow for large offsets
- **Cursor-based**: `?cursor=abc123&limit=20` — Better performance, no skipping

---

## 9. Key Concepts Cheat Sheet

| Concept | One-liner |
|---------|-----------|
| Latency | Time for a request to travel from source to destination and back |
| Throughput | Number of requests a system handles per second |
| Availability | % of time system is operational (99.9% = 8.7 hrs downtime/year) |
| Consistency | All nodes see the same data at the same time |
| Partition Tolerance | System works despite network failures |
| Redundancy | Duplicating critical components to avoid single points of failure |
| Microservices | Independent, deployable services communicating via APIs |
| Monolith | Single deployable unit containing all functionality |
| API Gateway | Single entry point for all client requests. Routing, auth, rate limiting. |
| Service Discovery | How services find each other dynamically (Consul, Eureka) |

---

#hld #system-design #placement-arsenal
