# 🎬 Netflix Architecture — The Deep Dive

> *How Netflix streams to 260M+ subscribers with 99.99% uptime — and breaks things on purpose.*

---

## 📊 Netflix at Scale — The Numbers

<table>
<tr><th>Metric</th><th>Number</th></tr>
<tr style="background:#ef444430"><td>Paid Subscribers</td><td>260 million+</td></tr>
<tr style="background:#3b82f620"><td>Countries</td><td>190+</td></tr>
<tr style="background:#22c55e20"><td>Daily Viewing Hours</td><td>~500 million hours</td></tr>
<tr style="background:#f59e0b30"><td>Peak Internet Traffic</td><td>~15% of ALL downstream internet traffic globally</td></tr>
<tr style="background:#8b5cf620"><td>Microservices</td><td>1000+</td></tr>
<tr style="background:#3b82f620"><td>API Requests/day</td><td>Billions</td></tr>
<tr style="background:#ef444430"><td>Content Library</td><td>17,000+ titles</td></tr>
<tr style="background:#22c55e20"><td>Open Connect CDN Servers</td><td>17,000+ deployed worldwide</td></tr>
</table>

---

## 🌐 The Two Sides of Netflix

```mermaid
flowchart LR
    subgraph Control["Control Plane (AWS)"]
        direction TB
        A[User Auth]
        B[Recommendations]
        C[Search]
        D[Billing]
        E[API Gateway]
    end
    
    subgraph Data["Data Plane (Open Connect)"]
        direction TB
        F[Video Streaming]
        G[CDN Servers]
        H[ISP Appliances]
    end
    
    U[User] -->|Login, Browse,<br/>Search, Pay| Control
    U -->|Stream Video| Data
    
    style Control fill:#3b82f620,stroke:#3b82f6
    style Data fill:#22c55e20,stroke:#22c55e
```

> [!tip] Key Architecture Insight
> Netflix splits into **two planes**:
> - **Control Plane (AWS)**: Everything except video — auth, recommendations, billing, search, API. Runs on AWS (they're AWS's biggest customer).
> - **Data Plane (Open Connect)**: Actual video bytes. Netflix's **own CDN** deployed inside ISPs worldwide. This is what uses 15% of internet traffic.

---

## 📡 Open Connect CDN — Netflix's Secret Weapon

### Why Netflix Built Their Own CDN

<table>
<tr><th>Option</th><th>Problem</th></tr>
<tr style="background:#ef444430"><td><strong>Third-party CDN (Akamai/CloudFlare)</strong></td><td>15% of global internet traffic through someone else's servers? Prohibitively expensive + no control over quality</td></tr>
<tr style="background:#22c55e20"><td><strong>Open Connect (own CDN)</strong></td><td>Free for ISPs to host. Netflix controls quality. Saves ISPs bandwidth (local traffic stays local).</td></tr>
</table>

### How Open Connect Works

```mermaid
flowchart TD
    subgraph Netflix["Netflix HQ"]
        EN[Encoding Pipeline<br/>Multiple bitrates]
        ST[Storage<br/>S3 / Origin]
        OCS[Open Connect<br/>Steering Service]
    end
    
    subgraph ISP["ISP Data Center"]
        OCA1[OCA Server 1<br/>Popular Content]
        OCA2[OCA Server 2<br/>Popular Content]
    end
    
    subgraph IXP["Internet Exchange Point"]
        OCA3[OCA Server 3<br/>Full Catalog]
    end
    
    U[User in Delhi] -->|1. Browse/Select| Netflix
    Netflix -->|2. Here's your OCA| U
    U -->|3. Stream directly| ISP
    
    EN -->|Night: Pre-fill content| OCA1
    EN -->|Night: Pre-fill content| OCA3
    
    style ISP fill:#22c55e20,stroke:#22c55e
    style IXP fill:#3b82f620,stroke:#3b82f6
```

### Open Connect Appliances (OCAs)

> [!abstract] What is an OCA?
> An **Open Connect Appliance** is a custom server Netflix deploys inside ISPs:
> - **Hardware**: High-density storage (100-200 TB SSD), 100+ Gbps network
> - **Software**: FreeBSD-based, custom file server (no nginx/apache)
> - **Cost to ISP**: **FREE** — Netflix gives hardware + maintenance
> - **Why ISPs want it**: Local traffic = lower transit costs, better customer experience

### Content Pre-positioning Algorithm

```python
def nightly_fill(oca_server, region):
    """
    Every night, push content to OCAs based on predicted demand.
    Called the "proactive caching" or "pre-fill" algorithm.
    """
    # Step 1: Predict what this region will watch tomorrow
    predictions = recommendation_engine.predict_regional_demand(
        region=region,
        date=tomorrow,
        top_n=5000  # Top 5000 titles
    )
    
    # Step 2: Encode priorities
    content_list = []
    for title, predicted_views in predictions:
        for bitrate in [480, 720, 1080, 4K]:
            priority = predicted_views * bitrate_weight[bitrate]
            content_list.append((title, bitrate, priority))
    
    content_list.sort(key=lambda x: -x[2])  # Highest priority first
    
    # Step 3: Fill OCA until full
    available_space = oca_server.free_space
    for title, bitrate, priority in content_list:
        file_size = get_encoded_size(title, bitrate)
        if file_size <= available_space:
            transfer(title, bitrate, oca_server)
            available_space -= file_size
    
    # Result: ~95% of requests served from local OCA
    # Remaining 5%: fallback to IXP OCA or origin
```

### Client Steering — Picking the Right OCA

```
User presses Play:

1. Client → Netflix API: "I want to watch Stranger Things"
2. Netflix Steering Service:
   a. Find user's ISP (BGP routing info)
   b. Find all OCAs in/near that ISP
   c. Check OCA health (load, bandwidth, has content?)
   d. Return ranked list of OCAs
3. Client tries OCA #1
4. If slow → automatically switches to OCA #2
5. If all OCAs fail → fallback to AWS origin (rare)
```

> [!info] 🗣️ Interview Answer
> "Netflix operates **Open Connect**, their own CDN with 17,000+ servers deployed inside ISPs worldwide. During off-peak hours, a **proactive caching algorithm** pre-positions content based on predicted regional demand. When you press play, a **steering service** determines the best local OCA based on your ISP, OCA health, and content availability. ~95% of video bytes are served from an OCA inside your ISP — the video never crosses the internet backbone. Netflix gives these servers to ISPs for free because it reduces ISP transit costs and improves quality for subscribers."

---

## 🚪 Zuul — API Gateway

### What Zuul Does

```mermaid
flowchart LR
    C[Client] --> Z[Zuul Gateway]
    Z --> A[Auth Filter]
    A --> B[Rate Limit Filter]
    B --> C2[Routing Filter]
    C2 --> D[Circuit Breaker]
    D --> S1[Service A]
    D --> S2[Service B]
    D --> S3[Service C]
    
    style Z fill:#f59e0b30,stroke:#f59e0b
```

### Zuul Filter Chain

<table>
<tr><th>Filter Type</th><th>When</th><th>What It Does</th></tr>
<tr style="background:#3b82f620"><td><strong>Pre-filters</strong></td><td>Before routing</td><td>Auth, rate limiting, request decoration, logging</td></tr>
<tr style="background:#22c55e20"><td><strong>Route filters</strong></td><td>During routing</td><td>Forward request to correct microservice</td></tr>
<tr style="background:#f59e0b30"><td><strong>Post-filters</strong></td><td>After response</td><td>Add headers, metrics, response logging</td></tr>
<tr style="background:#ef444430"><td><strong>Error filters</strong></td><td>On error</td><td>Fallback responses, error transformation</td></tr>
</table>

### Zuul 1 vs Zuul 2

<table>
<tr><th>Feature</th><th>Zuul 1</th><th>Zuul 2</th></tr>
<tr style="background:#ef444430"><td><strong>I/O Model</strong></td><td>Blocking (thread-per-connection)</td><td>Non-blocking (Netty event loop)</td></tr>
<tr style="background:#22c55e20"><td><strong>Concurrency</strong></td><td>~200-500 connections/instance</td><td>~10,000+ connections/instance</td></tr>
<tr style="background:#3b82f620"><td><strong>Filters</strong></td><td>Groovy-based, hot-reloadable</td><td>Same, plus async support</td></tr>
<tr style="background:#f59e0b30"><td><strong>Connection</strong></td><td>HTTP only</td><td>HTTP/2, WebSocket, mutual TLS</td></tr>
<tr style="background:#8b5cf620"><td><strong>Use Case</strong></td><td>Legacy</td><td>Current production</td></tr>
</table>

> [!info] 🗣️ Interview Answer
> "Zuul is Netflix's **API gateway** that sits between clients and 1000+ microservices. It runs a filter chain: pre-filters (auth, rate-limit), route-filters (forward to right service), post-filters (metrics), error-filters (fallbacks). Zuul 2 is built on **Netty** with non-blocking I/O — handling 10K+ connections per instance vs ~500 for Zuul 1. Filters are written in Groovy and **hot-reloadable** without restarting — Netflix can push a new routing rule in minutes."

---

## 🔍 Eureka — Service Discovery

### The Problem

> With 1000+ microservices, each running dozens of instances, how does Service A find Service B?
> - IPs change constantly (auto-scaling, deployments, failures)
> - Hard-coded endpoints = impossible at scale

### How Eureka Works

```mermaid
flowchart TD
    subgraph Eureka["Eureka Server Cluster"]
        E1[Eureka Node 1]
        E2[Eureka Node 2]
        E3[Eureka Node 3]
        E1 <-->|Replicate| E2
        E2 <-->|Replicate| E3
    end
    
    SA[Service A<br/>Instance 1] -->|Register: I'm alive<br/>at 10.0.1.5:8080| E1
    SA2[Service A<br/>Instance 2] -->|Register: I'm alive<br/>at 10.0.1.6:8080| E2
    
    SB[Service B] -->|Query: Where is<br/>Service A?| E1
    E1 -->|Response:<br/>10.0.1.5:8080<br/>10.0.1.6:8080| SB
    SB -->|Direct call<br/>with client-side LB| SA
    
    SA -.->|Heartbeat every<br/>30 sec| E1
    
    style Eureka fill:#8b5cf620,stroke:#8b5cf6
```

### Key Design Decisions

<table>
<tr><th>Decision</th><th>Choice</th><th>Why</th></tr>
<tr style="background:#22c55e20"><td><strong>Discovery Pattern</strong></td><td>Client-side</td><td>Client gets full instance list + does load balancing locally (Ribbon)</td></tr>
<tr style="background:#3b82f620"><td><strong>Consistency Model</strong></td><td>AP (Available + Partition-tolerant)</td><td>Better to return stale data than no data during partition</td></tr>
<tr style="background:#f59e0b30"><td><strong>Heartbeat</strong></td><td>Every 30 seconds</td><td>Dead instances detected in ~90 seconds (3 missed heartbeats)</td></tr>
<tr style="background:#8b5cf620"><td><strong>Self-Preservation</strong></td><td>If &gt;15% instances miss heartbeat → stop evicting</td><td>Prevents cascade eviction during network partition</td></tr>
</table>

### Self-Preservation Mode — Why It's Genius

```
Normal: 1000 instances registered, 2-3 miss heartbeat → evict them ✓

Network Partition: 1000 instances registered, 400 miss heartbeat
  Without self-preservation: Evict 400 instances → DISASTER
    All traffic now goes to remaining 600 → they crash → cascade failure
  
  With self-preservation: "Hmm, 40% missing? Probably network issue, not 400 dead servers."
    Keep all registrations → stale data is better than no data
    Clients still have cached instance list → continue working
```

> [!info] 🗣️ Interview Answer
> "Eureka is Netflix's **service discovery** system. Services register on startup and send heartbeats every 30 seconds. It's **AP** (available + partition-tolerant) — during network issues, it enters **self-preservation mode**: if >15% of instances miss heartbeats, it assumes network partition and stops evicting, because stale data is better than removing healthy instances. It uses **client-side discovery** — clients get the full instance list and do local load balancing with Ribbon, reducing Eureka as a bottleneck."

### Eureka vs Consul vs Zookeeper

<table>
<tr><th>Feature</th><th>Eureka</th><th>Consul</th><th>Zookeeper</th></tr>
<tr style="background:#22c55e20"><td><strong>CAP</strong></td><td>AP</td><td>CP</td><td>CP</td></tr>
<tr style="background:#3b82f620"><td><strong>Health Check</strong></td><td>Client heartbeat</td><td>Agent-based</td><td>Session-based</td></tr>
<tr style="background:#f59e0b30"><td><strong>Language</strong></td><td>Java</td><td>Go</td><td>Java</td></tr>
<tr style="background:#8b5cf620"><td><strong>KV Store</strong></td><td>No</td><td>Yes</td><td>Yes</td></tr>
<tr style="background:#ef444430"><td><strong>Best For</strong></td><td>Spring Cloud / Netflix stack</td><td>Multi-language, HashiCorp stack</td><td>Hadoop/Kafka ecosystem</td></tr>
</table>

---

## 🔌 Hystrix — Circuit Breaker

### Why Circuit Breakers?

```
Without Circuit Breaker:
  Service A → Service B → Service C (DOWN)
  
  Service A calls B, B calls C, C is down...
  B waits... A waits... threads pile up...
  B's thread pool exhausted... B is now effectively down...
  A's thread pool exhausted... A is now down...
  
  ONE service failure → CASCADING FAILURE → ENTIRE SYSTEM DOWN
```

### Circuit Breaker States

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Failure rate ><br/>threshold (50%)
    Open --> HalfOpen: After timeout<br/>(5 seconds)
    HalfOpen --> Closed: Test request<br/>succeeds
    HalfOpen --> Open: Test request<br/>fails
```

<table>
<tr><th>State</th><th>Behavior</th><th>Analogy</th></tr>
<tr style="background:#22c55e20"><td><strong>Closed</strong></td><td>Normal — requests flow through. Track failure count.</td><td>Circuit working normally</td></tr>
<tr style="background:#ef444430"><td><strong>Open</strong></td><td>BLOCKED — all requests immediately get fallback response. Don't even try the failing service.</td><td>Circuit tripped — no current flows</td></tr>
<tr style="background:#f59e0b30"><td><strong>Half-Open</strong></td><td>Allow ONE test request through. If it succeeds → Close. If it fails → Open again.</td><td>Testing if circuit is safe</td></tr>
</table>

### Hystrix in Code (Conceptual)

```java
// Without Hystrix — dangerous
public Movie getMovieDetails(String movieId) {
    return movieService.getDetails(movieId);  // If this hangs for 30s... you're dead
}

// With Hystrix — safe
@HystrixCommand(
    fallbackMethod = "getMovieDetailsFallback",
    commandProperties = {
        @HystrixProperty(name = "circuitBreaker.requestVolumeThreshold", value = "20"),
        @HystrixProperty(name = "circuitBreaker.errorThresholdPercentage", value = "50"),
        @HystrixProperty(name = "execution.isolation.thread.timeoutInMilliseconds", value = "1000"),
        @HystrixProperty(name = "circuitBreaker.sleepWindowInMilliseconds", value = "5000")
    }
)
public Movie getMovieDetails(String movieId) {
    return movieService.getDetails(movieId);
}

// Fallback: return cached/default data instead of error
public Movie getMovieDetailsFallback(String movieId) {
    return cachedMovies.get(movieId);  // Return stale data — better than error
}
```

### Bulkhead Pattern — Thread Pool Isolation

```
Without Bulkhead:
  ┌──────────────────────────────────────┐
  │ Shared Thread Pool (200 threads)     │
  │ Movie Service: 150 threads (hanging) │
  │ Billing Service: 50 threads          │
  │ Recommendations: 0 threads ← STARVED│
  └──────────────────────────────────────┘

With Bulkhead (Hystrix):
  ┌──────────────────┐ ┌──────────────┐ ┌──────────────────┐
  │ Movie Pool (50)  │ │ Billing (30) │ │ Recommendations  │
  │ 50/50 (hanging)  │ │ 10/30 (ok)   │ │ 15/50 (ok) ✅   │
  │ Circuit: OPEN    │ │              │ │                  │
  └──────────────────┘ └──────────────┘ └──────────────────┘
  
  Movie service failure is CONTAINED. Other services unaffected.
```

> [!info] 🗣️ Interview Answer
> "Hystrix implements the **circuit breaker pattern** to prevent cascading failures. Each downstream dependency gets its own **thread pool** (bulkhead pattern) — if one service hangs, it only exhausts its own pool, not the entire application. The circuit has 3 states: Closed (normal), Open (all calls fail fast with fallback), Half-Open (test one call). When error rate exceeds 50% over 20+ calls, the circuit opens for 5 seconds. Fallbacks return cached data — users see slightly stale recommendations rather than an error page. Hystrix is now in maintenance mode; Netflix migrated to **Resilience4j**."

---

## 🐒 Chaos Engineering — The Simian Army

### Philosophy

> [!quote] Netflix's Core Belief
> "The best way to avoid failure is to **fail constantly**."
> — Netflix Engineering

### The Simian Army

<table>
<tr><th>Tool</th><th>What It Does</th><th>Why</th></tr>
<tr style="background:#ef444430"><td><strong>Chaos Monkey</strong></td><td>Randomly kills EC2 instances during business hours</td><td>Ensure each service handles instance failure gracefully</td></tr>
<tr style="background:#f59e0b30"><td><strong>Latency Monkey</strong></td><td>Injects artificial delays into service calls</td><td>Test timeout handling and fallback logic</td></tr>
<tr style="background:#8b5cf620"><td><strong>Conformity Monkey</strong></td><td>Shuts down instances that don't follow best practices</td><td>Enforce architecture standards (no persistent local storage, etc.)</td></tr>
<tr style="background:#3b82f620"><td><strong>Chaos Gorilla</strong></td><td>Takes down an entire AWS Availability Zone</td><td>Test multi-AZ failover</td></tr>
<tr style="background:#ef444430"><td><strong>Chaos Kong</strong></td><td>Takes down an <strong>entire AWS Region</strong></td><td>Test cross-region failover (us-east-1 → us-west-2)</td></tr>
<tr style="background:#22c55e20"><td><strong>Janitor Monkey</strong></td><td>Cleans up unused resources</td><td>Cost optimization — kill orphaned instances/volumes</td></tr>
</table>

### How Chaos Monkey Works

```python
# Simplified Chaos Monkey logic
def chaos_monkey_run():
    """Runs during business hours (Mon-Fri, 9AM-3PM)"""
    
    # 1. Pick a random service
    service = random.choice(production_services)
    
    # 2. Pick a random instance of that service
    instances = eureka.get_instances(service)
    victim = random.choice(instances)
    
    # 3. Kill it
    aws.terminate_instance(victim.instance_id)
    
    # 4. Log + alert
    log(f"Chaos Monkey terminated {victim.instance_id} of {service}")
    slack.notify(f"🐒 Chaos Monkey killed {service}/{victim.instance_id}")
    
    # 5. Monitor: Does the service recover?
    # If not → team gets paged → they fix their resilience
```

### Chaos Kong — Regional Failover

```
Normal Operation:
  Users ──→ us-east-1 (primary)     ← 60% traffic
  Users ──→ eu-west-1 (secondary)   ← 40% traffic

Chaos Kong activates (simulates us-east-1 failure):
  Users ──→ us-east-1 ✗ (DEAD)
  Users ──→ eu-west-1 ← 100% traffic
  
  Everything must work:
  ✅ Eureka discovers services in eu-west-1
  ✅ Cassandra replication has data in eu-west-1
  ✅ EVCache is replicated to eu-west-1
  ✅ Users might see slight degradation but NO downtime
```

> [!info] 🗣️ Interview Answer
> "Netflix practices **Chaos Engineering** — intentionally injecting failures in production. **Chaos Monkey** randomly kills instances during business hours to ensure every service handles instance failure. **Chaos Kong** takes down an entire AWS region to test cross-region failover. The philosophy: 'if you don't test failure in production, production will test you.' This forced Netflix engineers to build systems that are resilient by default — every service must have fallbacks, circuit breakers, and multi-region replication."

---

## 🎥 Adaptive Streaming (ABR)

### The Problem

> Your internet speed fluctuates: 50 Mbps → 5 Mbps (someone starts a download) → 30 Mbps.
> Streaming one fixed quality = either constant buffering OR wasted bandwidth.

### How Adaptive Bitrate Streaming Works

```
Video: "Stranger Things S4E01" (60 minutes)

Encoding Pipeline (done offline):
  Original 4K master → encode into multiple bitrates:
  
  ┌────────────────────────────────────────────────────────────┐
  │ Quality    │ Resolution │ Bitrate  │ Segment Size (4 sec) │
  │────────────│────────────│──────────│──────────────────────│
  │ 4K HDR     │ 3840×2160  │ 16 Mbps  │ 8 MB                │
  │ Full HD    │ 1920×1080  │ 8 Mbps   │ 4 MB                │
  │ HD         │ 1280×720   │ 5 Mbps   │ 2.5 MB              │
  │ SD         │ 854×480    │ 2.5 Mbps │ 1.25 MB             │
  │ Low        │ 640×360    │ 1 Mbps   │ 0.5 MB              │
  │ Lowest     │ 320×240    │ 0.3 Mbps │ 0.15 MB             │
  └────────────────────────────────────────────────────────────┘

Each quality level is split into 4-second segments:
  
  4K:    [seg1][seg2][seg3][seg4]...[seg900]
  1080p: [seg1][seg2][seg3][seg4]...[seg900]
  720p:  [seg1][seg2][seg3][seg4]...[seg900]
  ...
```

### Client-Side Adaptation

```
Time →  0s     4s     8s     12s    16s    20s    24s
        ┌──────┬──────┬──────┬──────┬──────┬──────┐
Speed:  │50Mbps│45Mbps│ 5Mbps│ 3Mbps│20Mbps│40Mbps│
        └──────┴──────┴──────┴──────┴──────┴──────┘
Quality:  4K     4K     720p   480p   1080p   4K
                        ↑      ↑      ↑
                   Speed dropped  Recovering
                   → adapt down   → adapt up
```

### Netflix's Adaptation Algorithm

```python
def select_next_segment_quality(buffer_level, throughput_history):
    """
    Netflix uses a buffer-based + throughput-based hybrid algorithm.
    DASH (Dynamic Adaptive Streaming over HTTP).
    """
    # Measure: what was the download speed for last 3 segments?
    avg_throughput = weighted_average(throughput_history[-3:])
    
    # Safety margin: pick quality that needs < 85% of measured throughput
    safe_bitrate = avg_throughput * 0.85
    
    # Buffer-based adjustment
    if buffer_level < 5:  # seconds
        # Low buffer → be conservative, pick lower quality
        safe_bitrate *= 0.7
    elif buffer_level > 30:  # seconds
        # High buffer → can afford to try higher quality
        safe_bitrate *= 1.2
    
    # Find highest quality that fits within safe_bitrate
    available_qualities = [0.3, 1, 2.5, 5, 8, 16]  # Mbps
    selected = max(q for q in available_qualities if q <= safe_bitrate)
    
    return selected
```

### Per-Title Encoding Optimization

> [!tip] Netflix's Secret: Not All Content is Encoded the Same
> - **Animated movie** (simple scenes): 1080p at 3 Mbps looks great
> - **Action movie** (explosions, fast motion): 1080p needs 8 Mbps
> - Netflix runs **per-title analysis**: for each title, find the optimal bitrate ladder
> - This saves **20% bandwidth** compared to fixed encoding profiles

> [!info] 🗣️ Interview Answer
> "Netflix uses **adaptive bitrate streaming (ABR)** with DASH protocol. Each video is encoded at 6-8 quality levels and split into 4-second segments. The client measures download throughput and buffer level, then picks the highest quality that won't cause buffering — using 85% of measured throughput as a safety margin. If buffer is low, it drops quality aggressively. Netflix also uses **per-title encoding** — an animated movie needs less bitrate than an action movie at the same visual quality, saving ~20% bandwidth. The actual video bytes come from Open Connect OCAs, not AWS."

---

## ⚡ EVCache — Distributed Caching

### What is EVCache?

> [!abstract] Definition
> **EVCache** (Ephemeral Volatile Cache) is Netflix's distributed caching solution built on top of **Memcached**. It handles:
> - User session data
> - Recommendation results
> - Viewing history
> - Authentication tokens
> - Pretty much anything that's read-heavy

### Architecture

```mermaid
flowchart TD
    A[Application] --> B[EVCache Client Library]
    B --> C1[Zone A Cache Cluster<br/>Memcached × 50]
    B --> C2[Zone B Cache Cluster<br/>Memcached × 50]
    B --> C3[Zone C Cache Cluster<br/>Memcached × 50]
    
    B -->|Write: ALL zones| C1
    B -->|Write: ALL zones| C2
    B -->|Write: ALL zones| C3
    B -->|Read: LOCAL zone| C1
    
    style B fill:#f59e0b30,stroke:#f59e0b
```

### Key Design Decisions

<table>
<tr><th>Feature</th><th>Design</th><th>Why</th></tr>
<tr style="background:#22c55e20"><td><strong>Write: All zones</strong></td><td>Data written to ALL 3 AZ clusters</td><td>If one AZ fails, other two have the data</td></tr>
<tr style="background:#3b82f620"><td><strong>Read: Local zone</strong></td><td>Read from nearest AZ only</td><td>Lowest latency (sub-millisecond)</td></tr>
<tr style="background:#f59e0b30"><td><strong>Consistency</strong></td><td>Eventual</td><td>Stale data for 1-2 sec is acceptable for recommendations</td></tr>
<tr style="background:#8b5cf620"><td><strong>Fallback</strong></td><td>Read from remote zone if local miss</td><td>Cross-zone read rather than DB hit</td></tr>
<tr style="background:#ef444430"><td><strong>Scale</strong></td><td>Millions of operations/sec</td><td>Handles all of Netflix's caching needs</td></tr>
</table>

### Cache Warming

```python
def warm_cache_for_new_deployment(service, new_instances):
    """
    When deploying new instances, cache is cold → thundering herd to DB.
    Solution: Pre-warm cache before routing traffic.
    """
    # Step 1: Copy cache data from existing instances to new ones
    for key_range in partition_keyspace():
        data = existing_cache.get_range(key_range)
        for instance in new_instances:
            instance.bulk_set(data)
    
    # Step 2: Gradually shift traffic (canary deployment)
    for percentage in [1, 5, 10, 25, 50, 100]:
        route_traffic(new_instances, percentage)
        monitor_for(minutes=5)
        if error_rate_high():
            rollback()
            return
```

> [!info] 🗣️ Interview Answer
> "EVCache is Netflix's distributed caching layer built on Memcached. It writes to **all 3 AWS Availability Zones** for redundancy but reads from the **local zone** for sub-millisecond latency. This gives availability + low latency at the cost of eventual consistency (acceptable for recommendations, viewing history). It handles millions of ops/sec and is critical for keeping DB load manageable with 260M subscribers. Cache warming is done before deployments to prevent thundering herd on cold caches."

---

## 🧠 Personalization at 100M+ Scale

### What Gets Personalized?

> [!tip] Everything. Literally Everything.
> - **Which titles** appear on your homepage
> - **What ORDER** they appear in
> - **Which ROW** they're in ("Because you watched X", "Trending Now")
> - **The ARTWORK** shown for each title (different users see different thumbnails!)
> - **Search results** ranking
> - **Previews** shown when you hover

### Artwork Personalization — The Hidden Genius

```
Same movie: "Stranger Things"

User A (loves horror):     Sees thumbnail with the Demogorgon 🦷
User B (loves friendship): Sees thumbnail with the kids on bikes 🚲
User C (loves Winona Ryder): Sees thumbnail featuring Joyce 👩

Netflix tested: Personalized artwork → 20% more engagement with titles
```

### The Recommendation Architecture

```mermaid
flowchart TD
    subgraph Offline["Offline Pipeline (hours)"]
        A[Viewing History<br/>260M users] --> B[Collaborative<br/>Filtering]
        A --> C[Content-Based<br/>Filtering]
        D[Content Metadata<br/>17K titles] --> C
        B --> E[Candidate<br/>Generation]
        C --> E
        E --> F[Precomputed<br/>Recommendations<br/>stored in Cassandra]
    end
    
    subgraph Online["Online Layer (milliseconds)"]
        G[User Opens App] --> H[Fetch Precomputed<br/>Candidates]
        H --> I[Real-time<br/>Re-ranking]
        I --> J[Context Signals]
        J --> K[Time of Day]
        J --> L[Device Type]
        J --> M[Recent Activity]
        I --> N[Final Ranked<br/>Homepage]
    end
    
    F --> H
    
    style Offline fill:#3b82f620,stroke:#3b82f6
    style Online fill:#22c55e20,stroke:#22c55e
```

### Two-Phase Recommendation System

<table>
<tr><th>Phase</th><th>Where</th><th>Speed</th><th>What It Does</th></tr>
<tr style="background:#3b82f620"><td><strong>Phase 1: Candidate Generation</strong></td><td>Offline (Spark jobs)</td><td>Hours</td><td>For each user, generate 1000-2000 title candidates from 17K library using collaborative + content-based filtering</td></tr>
<tr style="background:#22c55e20"><td><strong>Phase 2: Re-ranking</strong></td><td>Online (real-time)</td><td>Milliseconds</td><td>Take 2000 candidates, re-rank based on current context (time, device, mood, recent watches) → show top ~40 per row</td></tr>
</table>

### Collaborative Filtering — How It Works

```
User-Item Matrix (simplified):

              Stranger  Breaking  The     Money   Dark
              Things    Bad       Crown   Heist
User A:       5         4         1       5       ?
User B:       4         5         2       ?       4
User C:       1         1         5       2       1
User D:       ?         4         1       4       5

Collaborative Filtering says:
  User D is similar to User A and User B (like action/thriller)
  User A rated "Stranger Things" = 5
  User B rated "Stranger Things" = 4
  → Recommend "Stranger Things" to User D

Matrix Factorization:
  Decompose this sparse matrix into User-feature × Feature-Item matrices
  Features are LATENT (not human-interpretable)
  Netflix uses ~100-200 latent features
```

### A/B Testing at Netflix Scale

> [!note] Everything is an A/B Test
> Netflix runs **hundreds of A/B tests simultaneously**:
> - New recommendation algorithm → 1% of users see it
> - New UI layout → 5% of users
> - New artwork selection → 10% of users
> 
> **Metric**: Primary = "Quality hours" (hours watched of content users later rate highly)
> Not just "hours watched" — they want **meaningful engagement**, not zombie scrolling.

```python
def assign_user_to_test(user_id, test_id, variants):
    """
    Deterministic assignment: same user always gets same variant.
    Uses hash to ensure uniform distribution.
    """
    hash_value = hash(f"{user_id}:{test_id}") % 100
    
    # Example: 50/50 split
    if hash_value < 50:
        return "control"
    else:
        return "treatment"
    
    # Key: assignment is deterministic (no cookies needed)
    # Even if user switches devices, they see same variant
```

> [!info] 🗣️ Interview Answer
> "Netflix's recommendation engine has two phases: **Offline candidate generation** (Spark jobs run every few hours, collaborative + content-based filtering produces ~2000 candidates per user, stored in Cassandra) and **Online re-ranking** (when you open the app, candidates are re-ranked in milliseconds using real-time signals: time of day, device, recent activity). Even the **artwork** is personalized — different users see different thumbnails for the same title, which increased engagement by 20%. Everything is A/B tested on 'quality hours' — not just watch time, but time spent on content users later rate highly."

---

## 📊 Data Pipeline — From Click to Insight

### Architecture

```mermaid
flowchart LR
    A[User Events<br/>Clicks, Plays,<br/>Searches] --> K[Apache Kafka]
    K --> F[Apache Flink<br/>Real-time<br/>Processing]
    K --> S[Apache Spark<br/>Batch<br/>Processing]
    F --> C[Cassandra<br/>Real-time<br/>Results]
    F --> EV[EVCache<br/>Hot Data]
    S --> ES[Elasticsearch<br/>Search Index]
    S --> S3[S3 Data Lake]
    S3 --> R[Redshift / Presto<br/>Analytics Queries]
    
    style K fill:#f59e0b30,stroke:#f59e0b
```

### Keystone Pipeline

> [!abstract] Keystone
> Netflix's **Keystone** pipeline processes **trillions of events/day**:
> 1. **Collect**: Every click, play, search, scroll → Kafka
> 2. **Route**: Keystone Router sends events to appropriate consumers
> 3. **Process**: Real-time (Flink) for immediate actions, Batch (Spark) for deep analytics
> 4. **Store**: S3 for data lake, Elasticsearch for search, Cassandra for app reads

### Real-time vs Batch

<table>
<tr><th>Aspect</th><th>Real-time (Flink)</th><th>Batch (Spark)</th></tr>
<tr style="background:#22c55e20"><td><strong>Latency</strong></td><td>Seconds</td><td>Hours</td></tr>
<tr style="background:#3b82f620"><td><strong>Use Cases</strong></td><td>Trending now, real-time A/B test monitoring, anomaly detection</td><td>Recommendation model training, monthly reports, content valuation</td></tr>
<tr style="background:#f59e0b30"><td><strong>Accuracy</strong></td><td>Approximate (windowed)</td><td>Exact (complete data)</td></tr>
<tr style="background:#8b5cf620"><td><strong>Cost</strong></td><td>Higher (always running)</td><td>Lower (scheduled jobs)</td></tr>
</table>

---

## 🏗️ Netflix Microservices — The Full Picture

### How Netflix Decomposed the Monolith (2009-2012)

```
2008: Netflix = One Java monolith on data center
      ↓ Major outage: DB corruption → 3 days of no DVD shipping
      
2009: Decision: Move to AWS + microservices
      
2012: Fully on AWS, 500+ microservices
      
2024: 1000+ microservices, 260M users, 99.99% uptime
```

### Service Communication Patterns

<table>
<tr><th>Pattern</th><th>Used For</th><th>Technology</th></tr>
<tr style="background:#22c55e20"><td><strong>Sync REST</strong></td><td>User-facing API calls</td><td>HTTP/2 via Zuul</td></tr>
<tr style="background:#3b82f620"><td><strong>Async Events</strong></td><td>Background processing, analytics</td><td>Kafka</td></tr>
<tr style="background:#f59e0b30"><td><strong>gRPC</strong></td><td>Service-to-service (low latency)</td><td>Protobuf over HTTP/2</td></tr>
<tr style="background:#8b5cf620"><td><strong>GraphQL</strong></td><td>Client-facing API (federation)</td><td>Netflix Federated GraphQL</td></tr>
</table>

### GraphQL Federation

> [!note] The Latest Evolution
> Netflix moved from REST to **Federated GraphQL**:
> ```
> OLD: Client makes 5 REST calls to render homepage
>   GET /user/profile
>   GET /recommendations/homepage
>   GET /viewinghistory/recent
>   GET /mylist
>   GET /continue-watching
> 
> NEW: Client makes 1 GraphQL query
>   query {
>     user { name, plan }
>     homepage {
>       rows {
>         title, reason
>         titles { name, artwork, matchScore }
>       }
>     }
>     continueWatching { title, progress }
>   }
> ```
> Each field is resolved by a different microservice via **Apollo Federation**.

---

## 🏗️ Overall Netflix Architecture

```mermaid
flowchart TD
    subgraph Client
        W[Web App]
        M[Mobile App]
        T[Smart TV]
    end
    
    subgraph Edge["Edge (AWS)"]
        Z[Zuul<br/>API Gateway]
        EU[Eureka<br/>Service Discovery]
    end
    
    subgraph Services["Microservices (AWS)"]
        AU[Auth Service]
        RE[Recommendation<br/>Engine]
        SE[Search Service]
        BI[Billing Service]
        PL[Playback Service]
        AB[A/B Testing<br/>Service]
    end
    
    subgraph Resilience["Resilience"]
        HY[Hystrix<br/>Circuit Breaker]
        CM[Chaos Monkey<br/>Failure Injection]
    end
    
    subgraph Data["Data Layer"]
        CA[Cassandra<br/>User Data]
        EC[EVCache<br/>Hot Cache]
        KF[Kafka<br/>Event Bus]
        ES[Elasticsearch<br/>Search]
        S3[S3<br/>Data Lake]
    end
    
    subgraph CDN["Open Connect CDN"]
        OCA1[OCA at ISP]
        OCA2[OCA at IXP]
    end
    
    W --> Z
    M --> Z
    T --> Z
    Z --> EU
    Z --> AU
    Z --> RE
    Z --> SE
    Z --> BI
    Z --> PL
    
    PL -->|Redirect to OCA| OCA1
    
    RE --> CA
    RE --> EC
    AU --> EC
    SE --> ES
    
    Services --> KF
    KF --> S3
    
    HY -.->|Protects| Services
    CM -.->|Tests| Services
    
    style CDN fill:#22c55e20,stroke:#22c55e
    style Edge fill:#f59e0b30,stroke:#f59e0b
    style Resilience fill:#ef444430,stroke:#ef4444
```

---

## 🤔 Interview Q&A — Deep Cuts

> [!question] Q1: Why doesn't Netflix use a third-party CDN like Akamai or CloudFlare?
> > [!success] Answer
> > Netflix streams 15% of all downstream internet traffic globally. Using a third-party CDN would be (1) prohibitively expensive at that scale, (2) no control over quality optimizations, and (3) dependent on someone else's infrastructure for their core product. Open Connect gives them full control, and ISPs happily host the servers for free because it reduces their transit costs — win-win.

> [!question] Q2: What happens if Eureka goes completely down?
> > [!success] Answer
> > Eureka is AP-favoring and runs replicated across AZs, so total failure is rare. But even if ALL Eureka instances die: clients cache the last-known instance list locally. Services continue calling each other using cached addresses. New deployments won't be discoverable, but existing traffic continues. This is a deliberate design choice — **availability over consistency**.

> [!question] Q3: How does Netflix handle a new region launch (e.g., launching in India)?
> > [!success] Answer
> > (1) Deploy OCAs at major ISPs in India weeks before launch. (2) Pre-fill them with content likely to be popular (localized + global hits). (3) Set up Cassandra replication to the nearest AWS region. (4) Configure Zuul routing for Indian users. (5) Run Chaos Gorilla to simulate AZ failures in the new region. Only go live when all resilience tests pass.

> [!question] Q4: Why Cassandra for Netflix? Why not PostgreSQL?
> > [!success] Answer
> > Netflix needs: (1) Multi-region replication (Cassandra is masterless — writes to any node in any region), (2) High write throughput for event logging, (3) Tunable consistency (QUORUM for billing, ONE for recommendations), (4) Linear horizontal scaling (add nodes without downtime). PostgreSQL is single-master — cross-region replication adds latency and complexity at Netflix's scale.

> [!question] Q5: How does Netflix ensure new code doesn't break production?
> > [!success] Answer
> > **Multi-layered**: (1) **Canary deployment** — new version deployed to 1 instance, traffic gradually shifted (1% → 5% → 25% → 100%). (2) **Automated canary analysis (Kayenta)** — compares metrics between canary and baseline instances. (3) **Red/Black deployment** — entire new cluster spun up, traffic switched at once. (4) **Chaos testing** — new deployments get Chaos Monkey treatment immediately. If any metric degrades beyond threshold → automatic rollback.

---

## ✅ Self-Test Checklist

- [ ] Can I explain the Control Plane vs Data Plane split?
- [ ] Can I describe Open Connect and why Netflix built their own CDN?
- [ ] Can I explain client steering and content pre-positioning?
- [ ] Can I describe Zuul's filter chain and Zuul 1 vs Zuul 2?
- [ ] Can I explain Eureka's self-preservation mode and why it's AP?
- [ ] Can I draw the circuit breaker state diagram (Closed/Open/Half-Open)?
- [ ] Can I explain the bulkhead pattern with a thread pool example?
- [ ] Can I describe Chaos Monkey, Chaos Gorilla, and Chaos Kong?
- [ ] Can I explain adaptive bitrate streaming with segment switching?
- [ ] Can I describe EVCache's write-all/read-local pattern?
- [ ] Can I explain the two-phase recommendation system (offline + online)?
- [ ] Can I explain artwork personalization and its impact?
- [ ] Can I compare Eureka vs Consul vs Zookeeper?
- [ ] Can I draw the overall Netflix architecture from memory?

---

> [!success] 🏆 If You Can Explain All This
> You can talk about Netflix's architecture at a level that impresses even senior system design interviewers. The **Open Connect CDN + Chaos Engineering + Personalization** trifecta is a conversation-stopper — most candidates have never heard of Open Connect.

---

*← [[08-Uber-Architecture-Deep-Dive]] | Next: [[10-BookMyShow-Deep-Dive]] →*
