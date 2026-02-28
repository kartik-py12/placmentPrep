# 🌐 HLD Fundamentals Bible — Every Concept You Need

> [!quote] 🎯 Goal
> From "What is scaling?" to "I can explain CAP theorem, consistent hashing, and microservices to a senior engineer." Every HLD concept, visually explained, with interview-speakable answers.

---

## 🗺️ HLD Component Map

Open [[HLD-Architecture-Map.canvas]] for the full visual.

```mermaid
flowchart TD
    CLIENT["👤 Client"]:::gray
    --> LB["⚖️ Load Balancer"]:::blue
    --> APP["🖥️ Application Servers"]:::green
    --> CACHE["⚡ Cache Layer"]:::amber
    --> DB["🗄️ Database"]:::red
    
    APP --> MQ["📨 Message Queue"]:::purple
    MQ --> WORKER["👷 Workers"]:::purple
    
    APP --> CDN["🌍 CDN"]:::teal
    
    classDef gray fill:#6b7280,color:#fff
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
    classDef purple fill:#8b5cf6,color:#fff
    classDef teal fill:#14b8a6,color:#000
```

---

## 📋 Concepts Index

| # | Topic | One-Line |
|---|-------|----------|
| 1 | Scaling | Vertical vs Horizontal |
| 2 | Load Balancer | Distribute traffic evenly |
| 3 | Caching | Speed up reads dramatically |
| 4 | Database Design | SQL vs NoSQL, Replication, Sharding |
| 5 | CAP Theorem | Pick 2 of 3 — always |
| 6 | Consistent Hashing | Distribute data across nodes |
| 7 | Message Queues | Async processing, decoupling |
| 8 | CDN | Serve static content fast globally |
| 9 | API Design | REST, Rate Limiting, Pagination |
| 10 | Microservices | Break monolith into services |
| 11 | Estimation | Back-of-envelope calculations |

---

# 1️⃣ Scaling — Vertical vs Horizontal

> [!info] 🗣️ Interview Answer
> "There are two ways to scale: **Vertical** (scale UP — bigger machine, more CPU/RAM) and **Horizontal** (scale OUT — add more machines). Vertical has a ceiling and a single point of failure. Horizontal is preferred for distributed systems — it's what Netflix, Google, and every modern system uses."

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Aspect</th>
<th style="background:#3b82f620;padding:8px">Vertical (Scale Up)</th>
<th style="background:#22c55e20;padding:8px">Horizontal (Scale Out)</th>
</tr>
<tr>
<td style="padding:8px"><b>What</b></td>
<td>Bigger machine (more RAM, CPU)</td>
<td>More machines</td>
</tr>
<tr>
<td style="padding:8px"><b>Cost</b></td>
<td>Exponential ($$$ for high-end)</td>
<td>Linear (add cheap servers)</td>
</tr>
<tr>
<td style="padding:8px"><b>Limit</b></td>
<td>Hardware ceiling exists</td>
<td>Theoretically unlimited</td>
</tr>
<tr>
<td style="padding:8px"><b>Failure</b></td>
<td>Single point of failure</td>
<td>Distributed — one dies, others continue</td>
</tr>
<tr>
<td style="padding:8px"><b>Complexity</b></td>
<td>Simple — just one machine</td>
<td>Complex — need LB, sync, consistency</td>
</tr>
<tr>
<td style="padding:8px"><b>Example</b></td>
<td>Upgrade EC2 from t2.micro → r5.xlarge</td>
<td>Run 10 EC2 instances behind a load balancer</td>
</tr>
</table>

---

# 2️⃣ Load Balancer

> [!info] 🗣️ Interview Answer
> "A load balancer sits between clients and servers, distributing incoming traffic across multiple servers to ensure no single server gets overwhelmed. It improves **availability** (if one server dies, traffic goes to others) and **throughput** (parallel processing). Common algorithms are Round Robin, Least Connections, and Weighted."

## Algorithms

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Algorithm</th>
<th style="background:#1e293b;color:#fff;padding:8px">How It Works</th>
<th style="background:#1e293b;color:#fff;padding:8px">Best For</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Round Robin</td>
<td>Cycle through servers: 1→2→3→1→2→3</td>
<td>Equal-capacity servers</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Weighted Round Robin</td>
<td>Powerful servers get more requests</td>
<td>Mixed-capacity servers</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Least Connections</td>
<td>Send to server with fewest active connections</td>
<td>Variable-length requests</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px">IP Hash</td>
<td>Hash client IP → always same server</td>
<td>Session persistence (sticky sessions)</td>
</tr>
<tr>
<td style="background:#8b5cf620;padding:8px">Least Response Time</td>
<td>Fastest responding server gets next request</td>
<td>Performance-critical apps</td>
</tr>
</table>

## L4 vs L7 Load Balancing

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Type</th>
<th style="background:#3b82f620;padding:8px">Layer 4 (Transport)</th>
<th style="background:#f59e0b20;padding:8px">Layer 7 (Application)</th>
</tr>
<tr>
<td style="padding:8px"><b>Looks at</b></td>
<td>IP address + port</td>
<td>URL, headers, cookies, content</td>
</tr>
<tr>
<td style="padding:8px"><b>Speed</b></td>
<td>⚡ Very fast</td>
<td>Slower (inspects content)</td>
</tr>
<tr>
<td style="padding:8px"><b>Routing</b></td>
<td>Can't route by content</td>
<td>Route /api to API servers, /static to CDN</td>
</tr>
<tr>
<td style="padding:8px"><b>Example</b></td>
<td>AWS NLB</td>
<td>AWS ALB, Nginx</td>
</tr>
</table>

---

# 3️⃣ Caching

> [!info] 🗣️ Interview Answer
> "Caching stores frequently accessed data in a **fast but smaller** storage (like Redis/Memcached) to reduce load on the database and improve response times. The typical pattern is: check cache first → if **hit**, return immediately → if **miss**, query DB, store in cache, return. A good cache can reduce DB load by 80-90%."

## Caching Strategies

```mermaid
flowchart TD
    subgraph "Cache-Aside (Lazy Loading)"
        CA1["App checks cache"]:::blue --> CA2{Hit?}
        CA2 -->|Yes| CA3["Return cached data ⚡"]:::green
        CA2 -->|No| CA4["Query DB"]:::amber --> CA5["Store in cache"]:::blue --> CA6["Return data"]:::green
    end
```

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Strategy</th>
<th style="background:#1e293b;color:#fff;padding:8px">How</th>
<th style="background:#1e293b;color:#fff;padding:8px">Pros</th>
<th style="background:#1e293b;color:#fff;padding:8px">Cons</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px"><b>Cache-Aside</b></td>
<td>App manages cache manually</td>
<td>Most flexible, cache only what's needed</td>
<td>Cache miss = slow; stale data possible</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px"><b>Write-Through</b></td>
<td>Write to cache AND DB simultaneously</td>
<td>Cache always consistent</td>
<td>Slower writes; cache may hold unread data</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px"><b>Write-Behind</b></td>
<td>Write to cache first, async write to DB</td>
<td>Fast writes</td>
<td>Risk of data loss if cache crashes</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px"><b>Read-Through</b></td>
<td>Cache library loads from DB on miss</td>
<td>Simpler code</td>
<td>First request always slow</td>
</tr>
</table>

## Eviction Policies

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Policy</th>
<th style="background:#1e293b;color:#fff;padding:8px">Evicts</th>
<th style="background:#1e293b;color:#fff;padding:8px">Use When</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px"><b>LRU</b> (Least Recently Used)</td>
<td>Oldest accessed item</td>
<td>Most common — good default choice</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px"><b>LFU</b> (Least Frequently Used)</td>
<td>Least-accessed item</td>
<td>When some items are always hot</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px"><b>FIFO</b></td>
<td>First item inserted</td>
<td>Simple queue-like behavior</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px"><b>TTL</b> (Time-To-Live)</td>
<td>Expired items</td>
<td>Data that naturally becomes stale</td>
</tr>
</table>

> [!warning]+ ⚠️ Cache Invalidation Problems
> - **Thundering Herd**: Cache expires → thousands of requests hit DB simultaneously
>   - Fix: Lock + single requester OR staggered TTL
> - **Stale Data**: Cache has old data, DB has new
>   - Fix: Write-through OR short TTL
> - **Cache Penetration**: Querying keys that don't exist in DB (always miss)
>   - Fix: Cache null results OR Bloom filter

---

# 4️⃣ Database Design

## SQL vs NoSQL

> [!info] 🗣️ Interview Answer
> "I choose SQL when I need **ACID transactions, complex joins, and structured data** — like banking, e-commerce orders. I choose NoSQL when I need **scale, flexible schema, and fast reads/writes** — like user profiles, social media feeds, logging. It's not one-is-better; it's about the use case."

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Aspect</th>
<th style="background:#3b82f620;padding:8px">SQL (Relational)</th>
<th style="background:#f59e0b20;padding:8px">NoSQL</th>
</tr>
<tr>
<td style="padding:8px"><b>Schema</b></td>
<td>Fixed — defined upfront</td>
<td>Flexible — schema-less</td>
</tr>
<tr>
<td style="padding:8px"><b>Scaling</b></td>
<td>Vertical (usually)</td>
<td>Horizontal (sharding built-in)</td>
</tr>
<tr>
<td style="padding:8px"><b>Transactions</b></td>
<td>Strong ACID</td>
<td>Eventually consistent (usually)</td>
</tr>
<tr>
<td style="padding:8px"><b>Joins</b></td>
<td>Powerful multi-table joins</td>
<td>No joins — denormalize</td>
</tr>
<tr>
<td style="padding:8px"><b>Best For</b></td>
<td>Banking, Orders, Inventory</td>
<td>Social feeds, IoT, Logging, User profiles</td>
</tr>
<tr>
<td style="padding:8px"><b>Examples</b></td>
<td>PostgreSQL, MySQL</td>
<td>MongoDB, Cassandra, DynamoDB, Redis</td>
</tr>
</table>

### NoSQL Types

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Type</th>
<th style="background:#1e293b;color:#fff;padding:8px">What</th>
<th style="background:#1e293b;color:#fff;padding:8px">Example</th>
<th style="background:#1e293b;color:#fff;padding:8px">Use Case</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Key-Value</td>
<td>Simple key → value store</td>
<td>Redis, DynamoDB</td>
<td>Caching, sessions, leaderboards</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Document</td>
<td>JSON-like documents</td>
<td>MongoDB, CouchDB</td>
<td>User profiles, CMS, catalogs</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Column-Family</td>
<td>Columns grouped by family</td>
<td>Cassandra, HBase</td>
<td>Time-series, analytics, logging</td>
</tr>
<tr>
<td style="background:#8b5cf620;padding:8px">Graph</td>
<td>Nodes + edges + relationships</td>
<td>Neo4j, Amazon Neptune</td>
<td>Social networks, recommendations</td>
</tr>
</table>

## Replication

> [!info] 🗣️ Interview Answer
> "Replication copies data across multiple servers for **availability and read scaling**. In master-slave replication, the master handles writes and slaves handle reads. If the master dies, one slave gets promoted. This gives us fault tolerance + read scaling."

```mermaid
flowchart TD
    subgraph "Master-Slave Replication"
        M["🟢 Master<br/>Handles ALL writes"]:::blue
        M -->|Replicates to| S1["📖 Slave 1<br/>Read-only"]:::green
        M -->|Replicates to| S2["📖 Slave 2<br/>Read-only"]:::green
        M -->|Replicates to| S3["📖 Slave 3<br/>Read-only"]:::green
    end
    
    W["✏️ Write requests"]:::red --> M
    R["📖 Read requests"]:::amber --> S1
    R --> S2
    R --> S3

    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
```

## Sharding (Partitioning)

> [!info] 🗣️ Interview Answer
> "Sharding splits data across multiple database servers, each holding a **portion** of the data. This enables horizontal scaling — no single DB holds everything. The challenge is choosing a good **shard key** so data is distributed evenly. Common strategies: hash-based (hash(userId) % num_shards), range-based (users A-M → shard 1, N-Z → shard 2)."

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Strategy</th>
<th style="background:#1e293b;color:#fff;padding:8px">How</th>
<th style="background:#1e293b;color:#fff;padding:8px">Pro</th>
<th style="background:#1e293b;color:#fff;padding:8px">Con</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Hash-Based</td>
<td>hash(key) % N shards</td>
<td>Even distribution</td>
<td>Adding shards = reshuffle everything</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Range-Based</td>
<td>Key ranges → specific shards</td>
<td>Range queries efficient</td>
<td>Hotspots if distribution uneven</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Directory-Based</td>
<td>Lookup table: key → shard</td>
<td>Most flexible</td>
<td>Lookup table = single point of failure</td>
</tr>
</table>

---

# 5️⃣ CAP Theorem

> [!info] 🗣️ Interview Answer
> "The CAP theorem says a distributed system can guarantee at most **two out of three**: **Consistency** (every read gets the latest write), **Availability** (every request gets a response), and **Partition Tolerance** (system works even if network between nodes fails). Since network partitions are inevitable, we really choose between **CP** (consistent but may reject requests) and **AP** (always available but may serve stale data)."

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Property</th>
<th style="background:#1e293b;color:#fff;padding:8px">Meaning</th>
<th style="background:#1e293b;color:#fff;padding:8px">Example</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px;font-weight:bold;font-size:1.2em">C — Consistency</td>
<td>Every read returns the <b>most recent write</b></td>
<td>Bank balance must be accurate</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px;font-weight:bold;font-size:1.2em">A — Availability</td>
<td>Every request gets a <b>non-error response</b></td>
<td>Website must always load</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px;font-weight:bold;font-size:1.2em">P — Partition Tolerance</td>
<td>System works despite <b>network failures</b></td>
<td>Some servers can't talk to others</td>
</tr>
</table>

### Real-World Choices

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Choice</th>
<th style="background:#1e293b;color:#fff;padding:8px">Guarantees</th>
<th style="background:#1e293b;color:#fff;padding:8px">Sacrifices</th>
<th style="background:#1e293b;color:#fff;padding:8px">System</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px"><b>CP</b></td>
<td>Consistency + Partition Tolerance</td>
<td>May reject requests during partition</td>
<td>MongoDB, Redis, HBase, Zookeeper</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px"><b>AP</b></td>
<td>Availability + Partition Tolerance</td>
<td>May serve stale data</td>
<td>Cassandra, DynamoDB, CouchDB</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px"><b>CA</b></td>
<td>Consistency + Availability</td>
<td>Can't handle partitions (single node!)</td>
<td>Traditional RDBMS (single machine)</td>
</tr>
</table>

> [!warning]+ 🎯 Interview Nuance
> "In practice, partitions WILL happen. So the real choice is **CP vs AP**:
> - **Banking system** → CP (I'd rather the ATM says 'Service unavailable' than give wrong balance)
> - **Social media feed** → AP (It's OK to show a slightly stale feed rather than an error page)"

---

# 6️⃣ Consistent Hashing

> [!info] 🗣️ Interview Answer
> "Consistent hashing solves the problem of **adding/removing servers** in a distributed system. With simple hash (`hash % N`), adding a server reshuffles ALL data. With consistent hashing, servers are placed on a virtual ring, and each data item maps to the nearest server clockwise. Adding/removing a server only affects its immediate neighbors — roughly `1/N` of the data moves instead of all of it."

```mermaid
flowchart TD
    subgraph "Hash Ring"
        direction TB
        N0["Server A<br/>Position 0°"]:::blue
        N1["Server B<br/>Position 120°"]:::green
        N2["Server C<br/>Position 240°"]:::amber
    end
    
    K1["Key 'user123'<br/>hashes to 80°<br/>→ goes to Server B ✅"]:::gray
    K2["Key 'order456'<br/>hashes to 200°<br/>→ goes to Server C ✅"]:::gray
    
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef gray fill:#6b7280,color:#fff
```

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Aspect</th>
<th style="background:#ef444420;padding:8px">Simple Hash (hash % N)</th>
<th style="background:#22c55e20;padding:8px">Consistent Hashing</th>
</tr>
<tr>
<td style="padding:8px"><b>Add server</b></td>
<td>ALL keys redistributed</td>
<td>Only ~1/N keys move</td>
</tr>
<tr>
<td style="padding:8px"><b>Remove server</b></td>
<td>ALL keys redistributed</td>
<td>Only that server's keys move to next</td>
</tr>
<tr>
<td style="padding:8px"><b>Used by</b></td>
<td>Simple caches</td>
<td>DynamoDB, Cassandra, Memcached, CDNs</td>
</tr>
</table>

> [!tip]+ 🔑 Virtual Nodes
> Problem: With few servers, distribution can be uneven.
> Solution: Each physical server gets multiple "virtual nodes" on the ring.
> Server A might have 150 virtual positions instead of 1 → much more even distribution.

---

# 7️⃣ Message Queues

> [!info] 🗣️ Interview Answer
> "Message queues enable **asynchronous processing** and **decoupling** between services. Instead of Service A calling Service B directly (and waiting), A puts a message in the queue and continues. B processes it when ready. This improves reliability (messages aren't lost if B is down), scalability (add more consumers), and decoupling (A and B don't need to know about each other)."

```mermaid
flowchart LR
    P1["🖥️ Producer 1<br/>(Order Service)"]:::blue --> Q["📨 Message Queue<br/>Kafka / RabbitMQ / SQS"]:::amber
    P2["🖥️ Producer 2<br/>(Payment Service)"]:::blue --> Q
    Q --> C1["👷 Consumer 1<br/>(Email Service)"]:::green
    Q --> C2["👷 Consumer 2<br/>(Analytics)"]:::green
    Q --> C3["👷 Consumer 3<br/>(Inventory)"]:::green
    
    classDef blue fill:#3b82f6,color:#fff
    classDef amber fill:#f59e0b,color:#000
    classDef green fill:#22c55e,color:#000
```

### When to Use

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Use Case</th>
<th style="background:#1e293b;color:#fff;padding:8px">Example</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Async processing</td>
<td>User uploads video → queue → encode in background</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Decoupling services</td>
<td>Order placed → queue → email, analytics, inventory all process independently</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Rate limiting / throttling</td>
<td>Queue absorbs traffic spikes → workers process at steady rate</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px">Retry with reliability</td>
<td>Payment failed → back to queue → retry later</td>
</tr>
</table>

### Kafka vs RabbitMQ

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Feature</th>
<th style="background:#3b82f620;padding:8px">Kafka</th>
<th style="background:#f59e0b20;padding:8px">RabbitMQ</th>
</tr>
<tr>
<td style="padding:8px"><b>Model</b></td>
<td>Pub/Sub + Log</td>
<td>Traditional message queue</td>
</tr>
<tr>
<td style="padding:8px"><b>Throughput</b></td>
<td>Millions of messages/sec</td>
<td>Thousands/sec</td>
</tr>
<tr>
<td style="padding:8px"><b>Persistence</b></td>
<td>Messages stored on disk (replay-able)</td>
<td>Messages deleted after consuming</td>
</tr>
<tr>
<td style="padding:8px"><b>Best For</b></td>
<td>Event streaming, analytics, logs</td>
<td>Task queues, RPC, simple async</td>
</tr>
</table>

---

# 8️⃣ CDN (Content Delivery Network)

> [!info] 🗣️ Interview Answer
> "A CDN is a network of **geographically distributed servers** that cache static content (images, CSS, JS, videos) closer to the user. Instead of every request going to your origin server in US-East, a user in India gets content from a CDN server in Mumbai — reducing latency from 200ms to 20ms."

```mermaid
flowchart TD
    subgraph "Without CDN"
        U1["🇮🇳 User in India"]:::amber -->|200ms| O1["🇺🇸 Origin Server"]:::red
    end
    
    subgraph "With CDN"
        U2["🇮🇳 User in India"]:::amber -->|"20ms ⚡"| CDN["🌍 CDN Edge Mumbai"]:::green
        CDN -->|Cache miss only| O2["🇺🇸 Origin Server"]:::red
    end
    
    classDef amber fill:#f59e0b,color:#000
    classDef green fill:#22c55e,color:#000
    classDef red fill:#ef4444,color:#fff
```

---

# 9️⃣ API Design

> [!info] 🗣️ Interview Answer
> "I design APIs following **REST principles** — resource-based URLs, proper HTTP methods, meaningful status codes. For example, `GET /api/users/{id}` to fetch a user, `POST /api/users` to create. I always include pagination for list endpoints, rate limiting to prevent abuse, and versioning for backward compatibility."

### REST Conventions

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Method</th>
<th style="background:#1e293b;color:#fff;padding:8px">Endpoint</th>
<th style="background:#1e293b;color:#fff;padding:8px">Action</th>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px"><b>GET</b></td>
<td>/api/v1/users</td>
<td>List all users (paginated)</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px"><b>GET</b></td>
<td>/api/v1/users/{id}</td>
<td>Get specific user</td>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px"><b>POST</b></td>
<td>/api/v1/users</td>
<td>Create new user</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px"><b>PUT</b></td>
<td>/api/v1/users/{id}</td>
<td>Update entire user</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px"><b>PATCH</b></td>
<td>/api/v1/users/{id}</td>
<td>Partial update</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px"><b>DELETE</b></td>
<td>/api/v1/users/{id}</td>
<td>Delete user</td>
</tr>
</table>

### Rate Limiting Algorithms

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Algorithm</th>
<th style="background:#1e293b;color:#fff;padding:8px">How</th>
<th style="background:#1e293b;color:#fff;padding:8px">Used By</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Token Bucket</td>
<td>Bucket fills at fixed rate, each request takes a token</td>
<td>AWS API Gateway, Stripe</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Sliding Window</td>
<td>Count requests in last N seconds</td>
<td>GitHub API, Twitter</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Fixed Window</td>
<td>Count requests per time window (e.g., per minute)</td>
<td>Simple APIs</td>
</tr>
<tr>
<td style="background:#8b5cf620;padding:8px">Leaky Bucket</td>
<td>Requests processed at fixed rate, excess queued</td>
<td>Network traffic shaping</td>
</tr>
</table>

---

# 🔟 Microservices vs Monolith

> [!info] 🗣️ Interview Answer
> "A monolith is a single deployable unit — all features in one codebase. Microservices split the application into **small, independently deployable services**, each owning its own data. The trade-off: monolith is simpler to develop and deploy but harder to scale individual parts. Microservices scale independently but add complexity — network calls, service discovery, distributed transactions."

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Aspect</th>
<th style="background:#3b82f620;padding:8px">Monolith</th>
<th style="background:#f59e0b20;padding:8px">Microservices</th>
</tr>
<tr>
<td style="padding:8px"><b>Deployment</b></td>
<td>All-or-nothing</td>
<td>Deploy each service independently</td>
</tr>
<tr>
<td style="padding:8px"><b>Scaling</b></td>
<td>Scale the entire app</td>
<td>Scale only the busy service</td>
</tr>
<tr>
<td style="padding:8px"><b>Failure</b></td>
<td>One bug can crash everything</td>
<td>One service dies, others continue</td>
</tr>
<tr>
<td style="padding:8px"><b>Complexity</b></td>
<td>Simple to start</td>
<td>Network, service discovery, monitoring</td>
</tr>
<tr>
<td style="padding:8px"><b>Team</b></td>
<td>Everyone works on same code</td>
<td>Each team owns their service</td>
</tr>
<tr>
<td style="padding:8px"><b>Data</b></td>
<td>Shared database</td>
<td>Each service has own DB</td>
</tr>
</table>

**When to use what?**
- **Startup / small team** → Start monolith (simpler, faster to build)
- **Growing / scaling** → Break into microservices as needed
- **Netflix, Amazon** → Microservices (1000+ teams, 1000+ services)

---

# 1️⃣1️⃣ Back-of-Envelope Estimation

> [!info] 🗣️ Interview Answer
> "Before designing, I estimate the scale to make informed decisions. Key numbers: daily active users, read/write ratio, data size, bandwidth. These drive choices like 'do we need sharding?' or 'is a single server enough?'"

### Key Numbers to Memorize

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Metric</th>
<th style="background:#1e293b;color:#fff;padding:8px">Value</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">QPS a single server handles</td>
<td>~1,000 - 10,000 (depends on complexity)</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">1 day in seconds</td>
<td>~100,000 (86,400)</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">1 million users, 1 req/day</td>
<td>~12 QPS (1M / 86400)</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px">1 char = 1 byte, 1 int = 4 bytes</td>
<td>String "hello" = 5 bytes</td>
</tr>
<tr>
<td style="background:#8b5cf620;padding:8px">1 KB = 1,000 bytes</td>
<td>A tweet ≈ 0.5 KB</td>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">1 MB = 1,000 KB</td>
<td>A high-res photo ≈ 2 MB</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">1 GB = 1,000 MB</td>
<td>1 hour HD video ≈ 3 GB</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">1 TB = 1,000 GB</td>
<td>A large database table</td>
</tr>
</table>

### Quick Example: URL Shortener

> [!example]+ 📊 Estimation
> - **100M URLs created/month** → ~40 URLs/second (write QPS)
> - Read:Write = 100:1 → ~4,000 reads/sec
> - Each URL record: ~500 bytes
> - 100M × 500B × 12 months × 5 years = **300 TB over 5 years**
> - **Decision:** Need sharding? Yes! Need caching? Yes (hot URLs)! Need multiple servers? Yes!

---

# 🏁 Self-Test

| # | Question | ⬜ |
|---|----------|:-:|
| 1 | Vertical vs Horizontal scaling — trade-offs | ⬜ |
| 2 | Name 3 load balancer algorithms + when to use each | ⬜ |
| 3 | Explain Cache-Aside strategy step-by-step | ⬜ |
| 4 | SQL vs NoSQL — give 2 use cases for each | ⬜ |
| 5 | Explain CAP theorem — what does CP vs AP mean? | ⬜ |
| 6 | What problem does consistent hashing solve? | ⬜ |
| 7 | When would you use a message queue? Give 3 scenarios | ⬜ |
| 8 | Design a REST API for a bookstore with proper endpoints | ⬜ |
| 9 | Monolith vs Microservices — when to choose each? | ⬜ |
| 10 | Estimate: 50M users, 10 posts/day → what QPS? | ⬜ |

---

**Next →** [[06-HLD-Problem-Solutions]]

#hld #system-design #scaling #architecture
