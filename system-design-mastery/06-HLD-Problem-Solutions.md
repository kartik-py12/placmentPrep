# 🌐 HLD Problem Solutions — 5 Complete System Designs

> [!quote] 🎯 Goal
> These are the **classic HLD interview questions**. For each: requirements clarification → estimation → architecture diagram → deep dive on components → interview walkthrough.

---

## 📋 Problems Covered

| # | System | Key Concepts | Frequency |
|---|--------|-------------|:---:|
| 1 | 🔗 URL Shortener (TinyURL) | Hashing, Base62, Read-heavy, Caching | 🔥🔥🔥 |
| 2 | 💬 Chat System (WhatsApp) | WebSocket, Presence, Message Queue | 🔥🔥🔥 |
| 3 | 🚦 Rate Limiter | Token Bucket, Redis, Distributed | 🔥🔥🔥 |
| 4 | 📰 News Feed (Twitter/Instagram) | Fan-out, Timeline, Push vs Pull | 🔥🔥 |
| 5 | 🔔 Notification System | Multi-channel, Priority Queue, Templates | 🔥🔥 |

---

# 🔗 Problem 1: URL Shortener (TinyURL)

## Step 1: Requirements

> [!note]+ 📝 Functional
> - Given a long URL → generate a short URL (e.g., `tiny.url/abc123`)
> - Given a short URL → redirect to original
> - Custom short links (optional)
> - Expiration time (optional)
> - Analytics (click count)

> [!note]+ 📊 Non-Functional
> - **Read-heavy**: 100:1 read/write ratio
> - **Low latency**: < 100ms redirect
> - **100M URLs/month** created
> - **Highly available** (links should never be broken)

## Step 2: Estimation

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Metric</th>
<th style="background:#1e293b;color:#fff;padding:8px">Calculation</th>
<th style="background:#1e293b;color:#fff;padding:8px">Result</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Write QPS</td>
<td>100M / (30 × 86400)</td>
<td>~40 writes/sec</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Read QPS</td>
<td>40 × 100 (read-heavy)</td>
<td>~4,000 reads/sec</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Storage per URL</td>
<td>shortURL(7) + longURL(200) + metadata(100)</td>
<td>~500 bytes</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px">Storage/year</td>
<td>100M × 12 × 500B</td>
<td>~600 GB/year</td>
</tr>
<tr>
<td style="background:#8b5cf620;padding:8px">5-year storage</td>
<td>600 × 5</td>
<td>~3 TB</td>
</tr>
</table>

## Step 3: Architecture

```mermaid
flowchart TD
    Client["👤 Client"]:::gray
    --> LB["⚖️ Load Balancer"]:::blue
    
    LB --> API["🖥️ API Servers<br/>(Stateless)"]:::green
    
    API --> Cache["⚡ Redis Cache<br/>(Hot URLs)"]:::amber
    API --> DB["🗄️ Database<br/>(URL mappings)"]:::red
    API --> IDGen["🔑 ID Generator<br/>(Base62 encoding)"]:::purple
    
    subgraph "Read Flow (99% of traffic)"
        R1["GET /abc123"]:::gray --> R2["Check Cache"]:::amber
        R2 -->|Hit| R3["301 Redirect ⚡"]:::green
        R2 -->|Miss| R4["Query DB"]:::red --> R5["Cache it"]:::amber --> R3
    end
    
    subgraph "Write Flow"
        W1["POST /shorten"]:::gray --> W2["Generate ID"]:::purple --> W3["Store in DB"]:::red --> W4["Return short URL"]:::green
    end

    classDef gray fill:#6b7280,color:#fff
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
    classDef purple fill:#8b5cf6,color:#fff
```

## Key Design Decisions

### URL Generation: Base62 Encoding

> [!example]+ How Base62 Works
> Characters: `[a-z, A-Z, 0-9]` → 62 characters
> 
> - 6 chars → 62⁶ = **56 billion** unique URLs
> - 7 chars → 62⁷ = **3.5 trillion** unique URLs ← way more than enough
> 
> **Approach: Counter + Base62**
> ```
> 1. Auto-increment counter: 1, 2, 3, ...
> 2. Convert to Base62: 1→"b", 100→"bM", 100000→"q0U"
> 3. Short URL: tiny.url/q0U
> ```
> 
> **Distributed counter**: Use a range-based ID allocator
> - Server 1 gets IDs: 1 - 1,000,000
> - Server 2 gets IDs: 1,000,001 - 2,000,000
> - No collision, no coordination needed!

### 301 vs 302 Redirect

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Status</th>
<th style="background:#1e293b;color:#fff;padding:8px">Meaning</th>
<th style="background:#1e293b;color:#fff;padding:8px">When to Use</th>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">301 Permanent</td>
<td>Browser caches the redirect</td>
<td>When you don't need analytics (saves server load)</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">302 Temporary</td>
<td>Browser asks server every time</td>
<td>When you want to track clicks</td>
</tr>
</table>

> [!info] 🗣️ Interview Walkthrough
> "For the URL shortener, I'd use **Base62 encoding** with a distributed counter for generating unique short codes. The system is heavily read-biased (100:1), so I'd put a **Redis cache** in front — hot URLs (top 20%) will be cached. DB choice is **NoSQL** (like DynamoDB) since it's simple key-value lookups with no joins. For scaling, the API servers are **stateless** behind a load balancer — can add more anytime. Estimated 3TB over 5 years, handled by a single sharded NoSQL cluster."

---

# 💬 Problem 2: Chat System (WhatsApp)

## Requirements

> [!note]+ 📝 Requirements
> - **1:1 messaging** + **group chat** (up to 500 members)
> - **Online/offline** presence indicator
> - **Read receipts** (sent ✓, delivered ✓✓, read ✓✓blue)
> - **Push notifications** when offline
> - **Message storage** — history available across devices
> - Media sharing (images, video)

## Architecture

```mermaid
flowchart TD
    subgraph "Clients"
        C1["📱 User A"]:::gray
        C2["📱 User B"]:::gray
    end
    
    C1 <-->|WebSocket| WS["🔌 WebSocket Servers<br/>(Persistent connections)"]:::blue
    C2 <-->|WebSocket| WS
    
    WS --> MS["💬 Message Service<br/>(Route + Store)"]:::green
    MS --> MQ["📨 Kafka<br/>(Message Queue)"]:::amber
    MS --> DB["🗄️ Cassandra<br/>(Message Store)"]:::red
    
    MQ --> PUSH["🔔 Push Notification<br/>Service"]:::purple
    
    WS --> PS["👁️ Presence Service<br/>(Online/Offline)"]:::teal
    PS --> Redis["⚡ Redis<br/>(Last seen + Status)"]:::amber
    
    subgraph "Media"
        MEDIA["📷 Object Store<br/>(S3 / CDN)"]:::gray
    end
    
    MS -.-> MEDIA

    classDef gray fill:#6b7280,color:#fff
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
    classDef purple fill:#8b5cf6,color:#fff
    classDef teal fill:#14b8a6,color:#000
```

## Key Design Decisions

### Why WebSocket?

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Approach</th>
<th style="background:#1e293b;color:#fff;padding:8px">How</th>
<th style="background:#1e293b;color:#fff;padding:8px">Problem</th>
</tr>
<tr>
<td style="background:#ef444420;padding:8px">Polling</td>
<td>Client asks "any messages?" every 5 sec</td>
<td>Wasteful — 99% of requests return empty</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Long Polling</td>
<td>Hold connection until new message</td>
<td>Server holds thousands of connections open</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px"><b>WebSocket ✅</b></td>
<td>Persistent bidirectional connection</td>
<td>Best! Real-time, server can push directly</td>
</tr>
</table>

### Message Flow

```mermaid
sequenceDiagram
    participant A as User A
    participant WS as WebSocket Server
    participant MS as Message Service
    participant DB as Cassandra
    participant WS2 as WebSocket Server 2
    participant B as User B
    
    A->>WS: Send "Hello!" to User B
    WS->>MS: Route message
    MS->>DB: Store message
    MS->>MS: Is User B online?
    
    alt User B is ONLINE
        MS->>WS2: Deliver to B's WebSocket
        WS2->>B: "Hello!" ✓✓ delivered
        B-->>WS2: Ack (read receipt)
        WS2-->>MS: Update: READ
        MS-->>WS: Notify A: ✓✓ blue
    else User B is OFFLINE
        MS->>MS: Queue message
        MS->>PUSH: Push notification
        Note over PUSH: "User A: Hello!"
    end
```

### Why Cassandra?

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Requirement</th>
<th style="background:#1e293b;color:#fff;padding:8px">Why Cassandra?</th>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Write-heavy (millions of messages/sec)</td>
<td>Cassandra excels at writes</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Partition by chat_id</td>
<td>Messages for a chat are on same partition → fast reads</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Time-series data</td>
<td>Messages ordered by timestamp naturally</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">AP system (availability)</td>
<td>Chat should always work > perfect consistency</td>
</tr>
</table>

> [!info] 🗣️ Interview Walkthrough
> "I'd use **WebSocket** for real-time bidirectional communication — each user maintains a persistent connection. Messages are routed through a **Message Service**, stored in **Cassandra** (write-optimized, partition by conversation_id), and delivered via the recipient's WebSocket connection. If offline, the message is queued and a **push notification** is sent via FCM/APNs. For presence tracking, I use **Redis** with TTL-based heartbeats — user sends heartbeat every 30 seconds, if missed, they're marked offline."

---

# 🚦 Problem 3: Rate Limiter

## Requirements

> [!note]+ 📝 Requirements
> - Limit X requests per user per time window
> - Multiple rules: 100 req/min per user, 1000 req/day per IP
> - Return 429 (Too Many Requests) when exceeded
> - Distributed — works across multiple servers
> - Low latency — don't slow down normal requests

## Architecture

```mermaid
flowchart TD
    Client["👤 Client"]:::gray
    --> LB["⚖️ Load Balancer"]:::blue
    --> RL["🚦 Rate Limiter<br/>(Middleware)"]:::red
    
    RL -->|Allowed| API["🖥️ API Server"]:::green
    RL -->|Rejected| REJECT["❌ 429 Too Many<br/>Requests"]:::reject
    RL <--> Redis["⚡ Redis<br/>(Counters + TTL)"]:::amber
    
    classDef gray fill:#6b7280,color:#fff
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
    classDef reject fill:#7f1d1d,color:#fff
```

## Token Bucket Algorithm (Most Common)

> [!example]+ 💻 How Token Bucket Works
> ```
> Bucket capacity: 10 tokens
> Refill rate: 1 token/second
> 
> [████████░░]  8 tokens available
>      ↓ Request arrives
> [███████░░░]  7 tokens (used 1)
>      ↓ 3 more requests
> [████░░░░░░]  4 tokens
>      ↓ Wait 6 seconds... (refills 6 tokens)
> [██████████]  10 tokens (capped at max)
>      ↓ 11 requests at once!
> [░░░░░░░░░░]  0 tokens → next request rejected! ❌
> ```

```mermaid
flowchart TD
    REQ["📨 Request arrives"]:::gray
    --> CHECK{Tokens > 0?}
    CHECK -->|Yes| ALLOW["✅ Allow request<br/>tokens -= 1"]:::green
    CHECK -->|No| REJECT["❌ 429 Rejected<br/>Return retry-after header"]:::red
    
    REFILL["⏰ Timer: Add 1 token/sec<br/>(up to max)"]:::amber --> CHECK
    
    classDef gray fill:#6b7280,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef red fill:#ef4444,color:#fff
    classDef amber fill:#f59e0b,color:#000
```

### Algorithm Comparison

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Algorithm</th>
<th style="background:#1e293b;color:#fff;padding:8px">Pros</th>
<th style="background:#1e293b;color:#fff;padding:8px">Cons</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px"><b>Token Bucket</b></td>
<td>Allows bursts, smooth rate limiting</td>
<td>Need to track refill time</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px"><b>Sliding Window Log</b></td>
<td>Most accurate</td>
<td>Memory-intensive (stores all timestamps)</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px"><b>Sliding Window Counter</b></td>
<td>Memory efficient, smooth</td>
<td>Approximate (not 100% accurate)</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px"><b>Fixed Window</b></td>
<td>Simple to implement</td>
<td>Burst at window edges</td>
</tr>
</table>

> [!info] 🗣️ Interview Walkthrough
> "I'd implement a **Token Bucket** rate limiter as a middleware before the API servers. I use **Redis** to store counters (key: `rate:userId`, value: remaining tokens, TTL: window size). Redis is perfect because it's fast (in-memory), atomic (INCR + EXPIRE in one command), and shared across all API servers. When rate exceeded, return 429 with `Retry-After` header."

---

# 📰 Problem 4: News Feed (Twitter/Instagram)

## Requirements

> [!note]+ 📝 Requirements
> - User sees posts from people they follow, **sorted by time**
> - Users can create posts (text, images)
> - **Push new posts** to followers' feeds
> - Scalable — some users have **millions** of followers

## The Core Challenge: Fan-Out

> [!warning]+ The Fan-Out Problem
> When User A (10M followers) posts something:
> - **Fan-out on write (Push):** Immediately push to all 10M followers' feeds → writing to 10M caches
> - **Fan-out on read (Pull):** Each follower queries A's posts when they open the app → reading at request time
> 
> **Hybrid approach (what Twitter uses):**
> - Normal users (< 10K followers): Fan-out on **write** (push)
> - Celebrities (> 10K followers): Fan-out on **read** (pull — compute at view time)

## Architecture

```mermaid
flowchart TD
    subgraph "Post Creation"
        U["👤 User posts"]:::gray --> PS["📝 Post Service"]:::blue
        PS --> DB["🗄️ Post DB"]:::red
        PS --> FO["📢 Fan-Out Service"]:::green
    end
    
    subgraph "Fan-Out (Push for regular users)"
        FO --> MQ["📨 Message Queue"]:::amber
        MQ --> W1["👷 Worker: Write to<br/>follower feed caches"]:::purple
    end
    
    subgraph "Feed Reading"
        Reader["👤 User opens feed"]:::gray
        --> FS["📰 Feed Service"]:::blue
        FS --> FC["⚡ Feed Cache<br/>(Redis sorted sets)"]:::amber
        FS --> CELEB["Fetch celebrity posts<br/>(fan-out on read)"]:::green
        FC --> MERGE["🔀 Merge + Rank"]:::purple
        CELEB --> MERGE
        MERGE --> FEED["📱 Final Feed"]:::gray
    end

    classDef gray fill:#6b7280,color:#fff
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
    classDef purple fill:#8b5cf6,color:#fff
```

### Push vs Pull Tradeoff

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Approach</th>
<th style="background:#3b82f620;padding:8px">Push (Fan-Out on Write)</th>
<th style="background:#f59e0b20;padding:8px">Pull (Fan-Out on Read)</th>
</tr>
<tr>
<td style="padding:8px"><b>When post created</b></td>
<td>Push to all followers' caches</td>
<td>Do nothing</td>
</tr>
<tr>
<td style="padding:8px"><b>When feed read</b></td>
<td>Just read cache — super fast</td>
<td>Query all followed users' posts — slow</td>
</tr>
<tr>
<td style="padding:8px"><b>Pro</b></td>
<td>Fast reads</td>
<td>No wasted writes for inactive users</td>
</tr>
<tr>
<td style="padding:8px"><b>Con</b></td>
<td>Hot key: celebrity with 10M followers = 10M writes</td>
<td>Slow for users following 1000 people</td>
</tr>
<tr>
<td style="padding:8px"><b>Best for</b></td>
<td>Users with < 10K followers</td>
<td>Celebrities, inactive followers</td>
</tr>
</table>

> [!info] 🗣️ Interview Walkthrough
> "I'd use a **hybrid push/pull** approach. For normal users, when they post, the fan-out service pushes the post ID to each follower's feed cache (Redis sorted set, scored by timestamp). For celebrities with millions of followers, I skip the push and instead merge their latest posts at read time. This avoids the 'hot key' problem while keeping reads fast for most users."

---

# 🔔 Problem 5: Notification System

## Requirements

> [!note]+ 📝 Requirements
> - **Multi-channel**: Push notification, SMS, Email
> - **Priority levels**: Urgent, High, Normal, Low
> - **Templates**: Reusable message templates with variables
> - **Rate limiting**: Don't spam users
> - **Preferences**: Users choose which channels they want

## Architecture

```mermaid
flowchart TD
    SRC["📡 Event Sources<br/>(Order, Payment, Social)"]:::gray
    --> NS["🔔 Notification Service"]:::blue
    --> PQ["📨 Priority Queue<br/>(Kafka topics by priority)"]:::amber
    
    PQ --> W["👷 Workers"]:::green
    
    W --> PUSH["📱 Push Service<br/>(FCM / APNs)"]:::purple
    W --> EMAIL["📧 Email Service<br/>(SES / SendGrid)"]:::purple
    W --> SMS["📲 SMS Service<br/>(Twilio)"]:::purple
    
    NS --> PREF["⚙️ User Preferences<br/>DB"]:::red
    NS --> TMPL["📝 Template<br/>Service"]:::teal
    NS --> RL["🚦 Rate Limiter"]:::red

    classDef gray fill:#6b7280,color:#fff
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
    classDef purple fill:#8b5cf6,color:#fff
    classDef teal fill:#14b8a6,color:#000
```

## Notification Flow

```mermaid
sequenceDiagram
    participant SRC as Event Source
    participant NS as Notification Service
    participant PREF as User Preferences
    participant TMPL as Templates
    participant PQ as Priority Queue
    participant W as Worker
    participant CH as Channel (Push/Email/SMS)
    
    SRC->>NS: triggerNotification(userId, type, data)
    NS->>PREF: Check user preferences
    PREF-->>NS: channels: [push, email], timezone
    NS->>TMPL: getTemplate(type, locale)
    TMPL-->>NS: "Hi {name}, your order #{orderId} is shipped!"
    NS->>NS: Render template with data
    NS->>NS: Rate limit check ✅
    NS->>PQ: Enqueue (priority: HIGH)
    PQ->>W: Dequeue by priority
    W->>CH: Send via each preferred channel
    CH-->>W: Delivery status
    W->>W: Log result + retry if failed
```

> [!info] 🗣️ Interview Walkthrough
> "I'd design a notification system with three layers: **Trigger** (services emit events), **Processing** (priority queue + template rendering + preference check + rate limiting), and **Delivery** (channel-specific services for push/email/SMS). I use **Kafka with multiple topic partitions** for priority — urgent notifications get a dedicated high-priority topic that workers consume first. User preferences are cached in Redis. Failed deliveries get retried with exponential backoff."

---

# 🧠 HLD Interview Framework

> [!success]+ 📋 The 4-Step Framework (Use for ANY HLD question!)

```mermaid
flowchart TD
    A["1️⃣ REQUIREMENTS<br/>(3-5 mins)<br/>Functional + Non-functional<br/>Ask: users, QPS, storage, latency"]:::blue
    --> B["2️⃣ ESTIMATION<br/>(3-5 mins)<br/>Back-of-envelope math<br/>QPS, Storage, Bandwidth"]:::green
    --> C["3️⃣ HIGH-LEVEL DESIGN<br/>(10-15 mins)<br/>Components + Data flow<br/>API design + Database schema"]:::amber
    --> D["4️⃣ DEEP DIVE<br/>(10-15 mins)<br/>Bottlenecks + Scaling<br/>Trade-offs + Edge cases"]:::red

    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
```

> [!tip]+ 🎯 Pro Tips
> 1. **Always start by asking questions** — "How many users? Read-heavy or write-heavy? Latency requirement?"
> 2. **Draw the diagram** — Clients → LB → Servers → Cache → DB is always the skeleton
> 3. **Mention trade-offs** — "I chose Cassandra over MySQL because..."
> 4. **Address bottlenecks** — "The hot key problem with celebrities..."
> 5. **Don't over-engineer** — Start simple, add complexity when asked

---

**Next →** [[07-SD-Speed-Run-Cheatsheet]]

#hld #system-design #architecture
