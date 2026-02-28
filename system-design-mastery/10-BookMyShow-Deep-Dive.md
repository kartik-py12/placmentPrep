# 🎬 BookMyShow Architecture — The Deep Dive

> *When 500,000 users try to book the same Coldplay concert seat at the same second — how do you not oversell?*

---

## 📊 BookMyShow at Scale — The Numbers

<table>
<tr><th>Metric</th><th>Number</th></tr>
<tr style="background:#ef444430"><td>Monthly Active Users</td><td>50 million+</td></tr>
<tr style="background:#3b82f620"><td>Peak Concurrent Users (big events)</td><td>500,000+</td></tr>
<tr style="background:#22c55e20"><td>Tickets Sold/month</td><td>20 million+</td></tr>
<tr style="background:#f59e0b30"><td>Movies Listed</td><td>10,000+</td></tr>
<tr style="background:#8b5cf620"><td>Cities</td><td>650+</td></tr>
<tr style="background:#ef444430"><td>Screens (theaters)</td><td>6,000+</td></tr>
<tr style="background:#3b82f620"><td>Event Ticket Sales (peak burst)</td><td>Millions in minutes</td></tr>
</table>

---

## 💀 The Core Problem — Seat Booking at Scale

### The Nightmare Scenario

```
Coldplay Concert: 50,000 seats
Users trying to book: 500,000 (10x oversupply)
Window: First 2 minutes after sale opens

What can go wrong:
  ❌ User A and User B both see Seat R5-C12 as "available"
  ❌ Both click "Book" at the same millisecond
  ❌ Both get charged
  ❌ Both get confirmation
  ❌ One person shows up and gets turned away → LAWSUIT
```

### Evolution of Solutions

```mermaid
flowchart TD
    A[Level 1: Naive<br/>No Locking] -->|Double booking| B[Level 2: DB Row Lock<br/>SELECT FOR UPDATE]
    B -->|Connection exhaustion| C[Level 3: Optimistic Locking<br/>Version Column]
    C -->|High retry rate| D[Level 4: Redis Lua<br/>Atomic Lock]
    D -->|Too many users on page| E[Level 5: Virtual<br/>Waiting Room]
    
    style A fill:#ef444430,stroke:#ef4444
    style B fill:#f59e0b30,stroke:#f59e0b
    style C fill:#f59e0b30,stroke:#f59e0b
    style D fill:#22c55e20,stroke:#22c55e
    style E fill:#3b82f620,stroke:#3b82f6
```

---

## ❌ Level 1: Naive Approach (No Locking)

```java
// DISASTER — Never do this
public Booking bookSeat(String showId, String seatId, String userId) {
    Seat seat = db.query("SELECT * FROM seats WHERE show_id=? AND seat_id=?", showId, seatId);
    
    if (seat.status == "AVAILABLE") {   // ← Race condition here!
        db.update("UPDATE seats SET status='BOOKED', user_id=? WHERE show_id=? AND seat_id=?", 
                  userId, showId, seatId);
        return new Booking(SUCCESS);
    }
    return new Booking(SEAT_TAKEN);
}

// Problem: Two threads both read "AVAILABLE" → both UPDATE → double booking
```

---

## ⚠️ Level 2: Database Row Lock (SELECT FOR UPDATE)

```sql
-- Pessimistic locking
BEGIN TRANSACTION;

SELECT * FROM seats 
WHERE show_id = 'coldplay_2024' AND seat_id = 'R5-C12'
FOR UPDATE;  -- ← Acquires exclusive row lock

-- Only one transaction can hold this lock
IF status = 'AVAILABLE' THEN
    UPDATE seats SET status = 'LOCKED', user_id = 'user_123', lock_time = NOW();
    COMMIT;
ELSE
    ROLLBACK;  -- Seat already taken
END IF;
```

### Why This Fails at Scale — The Delta Factor

> [!danger] The Delta Problem
> ```
> Scenario: 500,000 users, 50,000 seats
> "Delta Factor" = Users / Seats = 10x
> 
> What happens with SELECT FOR UPDATE:
> 
> User 1: Locks Seat A1 ────── Processing (2-5 sec) ────── Releases
> User 2: Waiting for A1 lock... ─────────────────────────  Gets lock
> User 3: Waiting...
> User 4: Waiting...
> ...
> User 10: DB connection timeout ❌
> User 50: DB connection pool EXHAUSTED ❌
> User 100: Application server OOM ❌
> User 500: Load balancer returning 503 ❌
> 
> With delta = 10x:
>   - Average 10 users competing per seat
>   - Each lock held for 2-5 seconds (validation + payment)
>   - Last user in queue waits 20-50 SECONDS
>   - DB connection pool (typically 100-200): EXHAUSTED
>   - DB thread pool: MAXED OUT
>   - Cascading failure → ENTIRE SYSTEM DOWN
> ```

<table>
<tr><th>Problem</th><th>Why It Happens</th><th>Impact</th></tr>
<tr style="background:#ef444430"><td><strong>Connection Pool Exhaustion</strong></td><td>Each waiting transaction holds a DB connection</td><td>No new queries can execute — site goes down</td></tr>
<tr style="background:#ef444430"><td><strong>Lock Contention</strong></td><td>Popular seats have 100s queued for same row lock</td><td>Massive wait times, timeouts</td></tr>
<tr style="background:#f59e0b30"><td><strong>Deadlocks</strong></td><td>User A locks Seat 1, wants Seat 2. User B locks Seat 2, wants Seat 1.</td><td>Both transactions killed, must retry</td></tr>
<tr style="background:#f59e0b30"><td><strong>Long Transactions</strong></td><td>Lock held during payment processing (5-30 sec)</td><td>Multiplies all above problems</td></tr>
</table>

> [!info] 🗣️ Interview Answer
> "Database row locks (`SELECT FOR UPDATE`) fail at high scale because of the **delta factor** — when users >> seats, hundreds of transactions queue for the same row lock. Each holds a DB connection while waiting, which exhausts the connection pool (typically 100-200 connections). With a delta of 10x and 2-second lock hold time, tail latency explodes to 20+ seconds, creating cascading failure. The database becomes the bottleneck, not the application."

---

## ⚠️ Level 3: Optimistic Locking (Version Column)

```sql
-- No lock acquired during SELECT
SELECT seat_id, status, version FROM seats 
WHERE show_id = 'coldplay_2024' AND seat_id = 'R5-C12';
-- Returns: status='AVAILABLE', version=5

-- Try to update with version check
UPDATE seats 
SET status = 'LOCKED', user_id = 'user_123', version = 6
WHERE show_id = 'coldplay_2024' AND seat_id = 'R5-C12' AND version = 5;
-- ↑ If another transaction changed version to 6, this affects 0 rows

IF rows_affected == 0:
    -- Someone else got it first → show "Seat no longer available"
    RETRY or SHOW_ERROR
```

### Why Optimistic Locking Is Better But Still Not Enough

<table>
<tr><th>Advantage over Pessimistic</th><th>Remaining Problem</th></tr>
<tr style="background:#22c55e20"><td>No long-held locks — read doesn't block</td><td>High retry rate when delta is high (90% of attempts fail)</td></tr>
<tr style="background:#22c55e20"><td>DB connection released immediately</td><td>Retries create thundering herd — users keep refreshing</td></tr>
<tr style="background:#22c55e20"><td>No deadlocks possible</td><td>Still hitting DB for every attempt — DB becomes bottleneck at 500K users</td></tr>
</table>

---

## ✅ Level 4: Redis Lua Scripts — The Real Solution

### Why Redis?

<table>
<tr><th>Property</th><th>Why It Matters</th></tr>
<tr style="background:#22c55e20"><td><strong>Single-threaded</strong></td><td>NO race conditions — commands execute one at a time</td></tr>
<tr style="background:#3b82f620"><td><strong>In-memory</strong></td><td>Microsecond operations vs millisecond for DB</td></tr>
<tr style="background:#f59e0b30"><td><strong>Lua Scripts</strong></td><td>Multiple commands execute ATOMICALLY — check + lock in one operation</td></tr>
<tr style="background:#8b5cf620"><td><strong>TTL</strong></td><td>Auto-expire locks — no zombie locks if user abandons</td></tr>
<tr style="background:#ef444430"><td><strong>Throughput</strong></td><td>100K+ ops/sec per instance</td></tr>
</table>

### Redis Data Model for Seat Map

```
# Seat Map stored as Redis Hash
Key: "show:{showId}:seats"

HSET "show:coldplay_2024:seats" "R5-C12" "AVAILABLE"
HSET "show:coldplay_2024:seats" "R5-C13" "AVAILABLE"
HSET "show:coldplay_2024:seats" "R5-C14" "LOCKED:user_123:1704067200"
HSET "show:coldplay_2024:seats" "R5-C15" "BOOKED:user_456"

# Lock expiry tracked separately
Key: "show:{showId}:lock:{seatId}"
SET "show:coldplay_2024:lock:R5-C14" "user_123" EX 300  (5 min TTL)
```

### The Lua Script — Atomic Check-and-Lock

```lua
-- KEYS[1] = "show:coldplay_2024:seats"       (seat map hash)
-- KEYS[2] = "show:coldplay_2024:lock:R5-C12" (lock key)
-- ARGV[1] = "R5-C12"                          (seat ID)
-- ARGV[2] = "user_123"                         (user ID)
-- ARGV[3] = "300"                              (lock TTL in seconds)

-- This ENTIRE script executes atomically (Redis is single-threaded)

-- Step 1: Check current seat status
local current = redis.call('HGET', KEYS[1], ARGV[1])

if current == false or current == 'AVAILABLE' then
    -- Step 2: Lock the seat
    redis.call('HSET', KEYS[1], ARGV[1], 'LOCKED:' .. ARGV[2])
    
    -- Step 3: Set TTL lock (auto-expires if user doesn't pay)
    redis.call('SET', KEYS[2], ARGV[2], 'EX', ARGV[3])
    
    return 1  -- SUCCESS: Seat locked for you
    
elseif string.find(current, 'LOCKED:' .. ARGV[2]) then
    -- User already has this seat locked (duplicate request)
    return 2  -- ALREADY_LOCKED: Idempotent — safe to retry
    
else
    return 0  -- FAILED: Seat taken by someone else
end
```

### Multi-Seat Atomic Booking

```lua
-- Book multiple seats atomically (e.g., 4 seats together)
-- KEYS[1] = seat map hash
-- ARGV = [userId, ttl, seat1, seat2, seat3, seat4]

local userId = ARGV[1]
local ttl = ARGV[2]

-- First pass: Check ALL seats are available
for i = 3, #ARGV do
    local current = redis.call('HGET', KEYS[1], ARGV[i])
    if current ~= false and current ~= 'AVAILABLE' then
        return {0, ARGV[i]}  -- FAILED: This specific seat is taken
    end
end

-- Second pass: Lock ALL seats (only reached if all are available)
for i = 3, #ARGV do
    redis.call('HSET', KEYS[1], ARGV[i], 'LOCKED:' .. userId)
    redis.call('SET', 
        'show:' .. KEYS[1] .. ':lock:' .. ARGV[i], 
        userId, 'EX', ttl)
end

return {1, 'OK'}  -- SUCCESS: All seats locked
```

### The Full Booking Flow with Redis

```mermaid
flowchart TD
    A[User Selects Seats] --> B[API Server]
    B --> C[Redis Lua Script<br/>Atomic Check + Lock]
    C -->|Success: Locked| D[Start 5-min Timer]
    C -->|Failed: Taken| E[Show Error<br/>Pick Other Seats]
    D --> F[Payment Page]
    F -->|Payment Success| G[Confirm Booking]
    F -->|Payment Failed/<br/>Timeout 5 min| H[Release Lock]
    G --> I[Update DB<br/>seat → BOOKED]
    G --> J[Send Confirmation<br/>Email + SMS]
    H --> K[Redis: seat → AVAILABLE<br/>TTL auto-expires lock]
    
    style C fill:#22c55e20,stroke:#22c55e
    style D fill:#f59e0b30,stroke:#f59e0b
    style H fill:#ef444430,stroke:#ef4444
```

### Lock Expiry — Handling Abandoned Bookings

```python
# TTL-based auto-release in Redis
# If user locks seat but never pays → lock auto-expires after 5 min

# Option 1: TTL key expires → seat becomes available
# But: We need to also update the HSET (seat map)

# Solution: Background worker that cleans up expired locks
def lock_cleanup_worker():
    """Runs every 30 seconds"""
    while True:
        for show_id in active_shows:
            seats = redis.hgetall(f"show:{show_id}:seats")
            for seat_id, status in seats.items():
                if status.startswith("LOCKED:"):
                    lock_key = f"show:{show_id}:lock:{seat_id}"
                    if not redis.exists(lock_key):
                        # TTL expired → release seat
                        redis.hset(f"show:{show_id}:seats", seat_id, "AVAILABLE")
                        notify_waiting_users(show_id, seat_id)
        
        time.sleep(30)
```

> [!info] 🗣️ Interview Answer
> "For high-demand events, we use **Redis Lua scripts** for atomic seat locking. Redis is single-threaded — a Lua script runs atomically, so check-and-lock is one operation with zero race conditions. The script checks seat status in a hash, locks it, and sets a TTL key for auto-expiry if the user doesn't complete payment. For multi-seat bookings, the Lua script checks ALL seats first, then locks ALL — preventing partial locks. This handles 100K+ lock operations/second on a single Redis instance, far exceeding what a database can do."

---

## 🚪 Level 5: Virtual Waiting Room

### Why You Need a Waiting Room

> [!warning] The Problem Redis Can't Solve
> Redis handles 100K ops/sec — great! But what if 500,000 users are ALL on the seat selection page, clicking seats, seeing real-time updates, and hitting your API every second?
> 
> 500K × 1 req/sec = **500K requests/sec** → Even Redis + your API servers can't handle this.
> 
> Solution: **Don't let 500K users reach the seat page simultaneously.**

### How Virtual Waiting Room Works

```mermaid
flowchart TD
    A[500K Users] --> B[Virtual Waiting Room]
    B --> C{Your Position?}
    C -->|Position 1-5000| D[Enter Seat Selection<br/>5000 at a time]
    C -->|Position 5001+| E[Wait Page<br/>Show position + ETA]
    D --> F[Select Seats]
    F --> G[Redis Lua Lock]
    G --> H[Payment]
    H -->|Done/Timeout| I[Slot freed<br/>Next user enters]
    I --> B
    
    style B fill:#3b82f620,stroke:#3b82f6
    style D fill:#22c55e20,stroke:#22c55e
    style E fill:#f59e0b30,stroke:#f59e0b
```

### Implementation with Redis Sorted Set

```python
# Using Redis Sorted Set for queue management
# Score = timestamp (ensures FIFO ordering)

def join_waiting_room(user_id, show_id):
    """User joins the queue"""
    queue_key = f"waitroom:{show_id}"
    timestamp = time.time()
    
    # Add to sorted set (score = join time)
    redis.zadd(queue_key, {user_id: timestamp})
    
    # Get position
    position = redis.zrank(queue_key, user_id)  # 0-indexed
    total = redis.zcard(queue_key)
    
    # Generate access token (used later to enter seat selection)
    token = generate_jwt(user_id=user_id, show_id=show_id, position=position)
    
    return {
        "position": position + 1,
        "total": total,
        "estimated_wait": position * AVG_SESSION_TIME / BATCH_SIZE,
        "token": token
    }

def can_enter_seat_selection(user_id, show_id):
    """Check if user's turn has come"""
    queue_key = f"waitroom:{show_id}"
    active_key = f"active:{show_id}"
    
    active_count = redis.scard(active_key)
    
    if active_count < MAX_CONCURRENT_USERS:  # e.g., 5000
        position = redis.zrank(queue_key, user_id)
        if position is not None and position < MAX_CONCURRENT_USERS:
            # User's turn! Move from queue to active set
            redis.zrem(queue_key, user_id)
            redis.sadd(active_key, user_id)
            redis.expire(f"active_session:{user_id}", SESSION_TIMEOUT)  # 10 min
            return True
    
    return False
```

### The User Experience

```
┌─────────────────────────────────────────────┐
│           🎫 Virtual Waiting Room            │
│                                              │
│  Event: Coldplay Mumbai 2024                 │
│                                              │
│  Your Position: 23,456 of 487,231            │
│  ████████░░░░░░░░░░░░░░░░░░░░░░ 5%         │
│                                              │
│  ⏱️ Estimated Wait: ~12 minutes              │
│                                              │
│  ⚠️ Don't refresh! You'll lose your place.   │
│     Keep this tab open.                      │
│                                              │
│  Fun Fact: 🎸 Coldplay has performed in      │
│  60+ countries across 9 world tours!         │
└─────────────────────────────────────────────┘

Position updates via WebSocket every 5 seconds.
When your turn comes → auto-redirected to seat selection page.
```

> [!info] 🗣️ Interview Answer
> "For high-demand events, we add a **Virtual Waiting Room** before the seat selection page. Users enter a queue (Redis Sorted Set, scored by join time). Only N users (e.g., 5000) are allowed on the seat selection page simultaneously. When a user completes or times out, the next queued user enters. This prevents overwhelming our API/Redis with 500K concurrent users. It's similar to Ticketmaster's queue system — the key insight is that **controlling concurrency at the entry point** is cheaper than handling it at the database level."

---

## 💳 Payment Integration Under Load

### The Two-Phase Booking Pattern

```mermaid
sequenceDiagram
    participant U as User
    participant API as BookMyShow API
    participant R as Redis
    participant PG as Payment Gateway
    participant DB as Database
    
    U->>API: Select seats
    API->>R: Lua Script: Lock seats (5 min TTL)
    R-->>API: Locked ✅
    API-->>U: Proceed to payment
    
    U->>API: Pay ₹5000
    API->>PG: Create order (idempotency_key)
    PG-->>API: Payment success
    
    API->>R: HSET seats → BOOKED
    API->>DB: INSERT booking record
    API-->>U: Booking confirmed! 🎉
    
    Note over R: If payment fails/timeout:
    R->>R: TTL expires → seats auto-released
```

### Idempotency — Preventing Double Charge

```python
def process_payment(user_id, booking_id, amount, idempotency_key):
    """
    Idempotency key ensures: if this function is called twice
    with the same key, the user is only charged ONCE.
    """
    # Check if this payment was already processed
    existing = redis.get(f"payment:{idempotency_key}")
    if existing:
        return json.loads(existing)  # Return cached result
    
    # Acquire distributed lock (prevent concurrent same-key calls)
    lock = redis.set(f"payment_lock:{idempotency_key}", "1", 
                     nx=True, ex=30)  # 30 sec lock
    if not lock:
        raise RetryableError("Payment in progress")
    
    try:
        # Call payment gateway
        result = payment_gateway.charge(
            amount=amount,
            customer_id=user_id,
            idempotency_key=idempotency_key,  # PG also respects this
            metadata={"booking_id": booking_id}
        )
        
        # Cache result (24 hour TTL)
        redis.set(f"payment:{idempotency_key}", json.dumps(result), ex=86400)
        
        return result
    finally:
        redis.delete(f"payment_lock:{idempotency_key}")
```

### Payment Failure Handling

<table>
<tr><th>Scenario</th><th>What Happens</th><th>Resolution</th></tr>
<tr style="background:#22c55e20"><td><strong>Payment succeeds</strong></td><td>Seats confirmed in DB, email sent</td><td>Happy path ✅</td></tr>
<tr style="background:#f59e0b30"><td><strong>Payment times out</strong></td><td>We don't know if PG charged user</td><td>Query PG with idempotency key. If charged → confirm. If not → release seats.</td></tr>
<tr style="background:#ef444430"><td><strong>Payment fails</strong></td><td>Card declined, insufficient funds</td><td>Release Redis lock immediately. User can retry with different payment method (within 5 min TTL).</td></tr>
<tr style="background:#8b5cf620"><td><strong>Our server crashes after PG charges</strong></td><td>Money charged but booking not confirmed</td><td>Reconciliation job runs every 5 min: match PG transactions with bookings. Auto-confirm or auto-refund orphans.</td></tr>
<tr style="background:#3b82f620"><td><strong>PG is down</strong></td><td>Can't process payment at all</td><td>Show "try again" or switch to backup PG (Razorpay → Paytm failover).</td></tr>
</table>

### Payment Gateway Failover

```python
PAYMENT_GATEWAYS = [
    {"name": "Razorpay", "priority": 1, "circuit_breaker": CircuitBreaker()},
    {"name": "Paytm", "priority": 2, "circuit_breaker": CircuitBreaker()},
    {"name": "Stripe", "priority": 3, "circuit_breaker": CircuitBreaker()},
]

def charge_with_failover(amount, user_id, idempotency_key):
    """Try primary PG, failover to secondary if circuit open"""
    for pg in sorted(PAYMENT_GATEWAYS, key=lambda x: x["priority"]):
        if pg["circuit_breaker"].is_closed():
            try:
                result = pg["client"].charge(amount, user_id, idempotency_key)
                pg["circuit_breaker"].record_success()
                return result
            except PaymentGatewayError:
                pg["circuit_breaker"].record_failure()
                continue  # Try next gateway
    
    raise AllGatewaysDownError("Please try again later")
```

---

## 📡 Real-Time Seat Map Updates

### The Problem

> When 5000 users are on the seat selection page simultaneously, they all need to see seats getting locked/booked in real-time. Otherwise they'll waste time selecting already-taken seats.

### WebSocket vs Server-Sent Events (SSE)

<table>
<tr><th>Feature</th><th>WebSocket</th><th>SSE</th></tr>
<tr style="background:#22c55e20"><td><strong>Direction</strong></td><td>Bidirectional</td><td>Server → Client only</td></tr>
<tr style="background:#3b82f620"><td><strong>Overhead</strong></td><td>Low (binary frames)</td><td>Slightly higher (HTTP text)</td></tr>
<tr style="background:#f59e0b30"><td><strong>Reconnection</strong></td><td>Manual</td><td>Automatic (built-in)</td></tr>
<tr style="background:#8b5cf620"><td><strong>Best for</strong></td><td>Chat, gaming</td><td>Live updates, notifications ✅</td></tr>
</table>

> For seat map updates, **SSE is sufficient** — server pushes updates, client just receives.

### Architecture for Real-Time Updates

```
When a seat is locked/booked in Redis:

1. Redis Lua script locks seat → publishes to Redis Pub/Sub channel
2. WebSocket/SSE server subscribes to that channel
3. Server pushes update to all connected clients for that show

redis.publish("show:coldplay_2024:updates", 
    json.dumps({"seat": "R5-C12", "status": "LOCKED", "by": "someone"}))

All 5000 connected clients receive: "R5-C12 is now taken" → seat grays out
```

---

## 🏗️ Overall BookMyShow Architecture

```mermaid
flowchart TD
    subgraph Client
        W[Web App]
        M[Mobile App]
    end
    
    subgraph Edge["Edge Layer"]
        CDN[CDN<br/>Static Assets]
        LB[Load Balancer]
        WR[Virtual<br/>Waiting Room]
    end
    
    subgraph API["API Layer"]
        AG[API Gateway<br/>Auth + Rate Limit]
        BS[Booking Service]
        PS[Payment Service]
        NS[Notification Service]
        SS[Search Service]
    end
    
    subgraph Cache["Cache Layer"]
        RC[Redis Cluster<br/>Seat Maps + Locks]
        MC[Memcached<br/>Movie/Show Data]
    end
    
    subgraph Data["Data Layer"]
        PG[PostgreSQL<br/>Bookings, Users]
        ES[Elasticsearch<br/>Search]
        KF[Kafka<br/>Events]
    end
    
    subgraph External["External"]
        PGW[Payment Gateway<br/>Razorpay/Paytm]
        SMS[SMS/Email<br/>Service]
    end
    
    W --> CDN
    M --> LB
    W --> LB
    LB --> WR
    WR --> AG
    AG --> BS
    AG --> PS
    AG --> SS
    BS --> RC
    BS --> PG
    PS --> PGW
    NS --> SMS
    BS --> KF
    SS --> ES
    
    style RC fill:#22c55e20,stroke:#22c55e
    style WR fill:#3b82f620,stroke:#3b82f6
```

---

## 🤔 Interview Q&A — Deep Cuts

> [!question] Q1: Why not just use a message queue (like Kafka) for seat booking instead of Redis?
> > [!success] Answer
> > Kafka gives ordering guarantees but not the sub-millisecond read-modify-write we need. When a user selects a seat, we need to check availability AND lock it in ONE atomic operation. With Kafka, we'd publish a "lock seat" event, then wait for a consumer to process it — adding latency and complexity. Redis Lua scripts give us atomic check-and-lock in microseconds. Kafka IS used downstream for event logging, analytics, and notification triggers.

> [!question] Q2: How do you handle partial failures in multi-seat booking?
> > [!success] Answer
> > The Redis Lua script checks ALL seats in the first pass before locking any. If seat 3 of 4 is taken, NONE are locked — the user gets a clear "Seat X is unavailable, please reselect." This prevents the nightmare of locking 3 seats, failing on the 4th, and then needing to handle cleanup. Atomicity in the Lua script means it's all-or-nothing.

> [!question] Q3: What if Redis goes down during a high-demand event?
> > [!success] Answer
> > Redis Cluster with 3+ replicas across availability zones. Redis Sentinel monitors and auto-promotes a replica if master fails (failover in ~10 seconds). During failover, new lock requests fail — users see "temporarily unavailable, retrying..." The waiting room absorbs the burst. Seat map is also persisted to PostgreSQL as source of truth — Redis can be rebuilt from DB if needed. RDB snapshots + AOF logging provide persistence.

> [!question] Q4: How do you prevent bots from grabbing all seats?
> > [!success] Answer
> > Multi-layered: (1) CAPTCHA at waiting room entry, (2) Device fingerprinting — detect multiple accounts from same device, (3) Rate limiting per IP and per user, (4) Behavioral analysis — bots select seats too fast (under 500ms after page load), (5) Progressive CAPTCHA — harder challenges for suspicious behavior, (6) Random delay injection — adds 1-3 second random delay for suspected bots to make automation harder.

> [!question] Q5: How would you scale this to handle 10 million concurrent users (like IPL finals)?
> > [!success] Answer
> > (1) Geo-distributed waiting rooms (separate queues per region), (2) Redis Cluster sharded by show_id + seat_section (Zone A seats on shard 1, Zone B on shard 2), (3) CDN for seat map images (static rendering, not real-time for initial view), (4) Pre-rendered seat layouts (only lock/book status is dynamic), (5) Multiple API server pools behind auto-scaling groups, (6) Circuit breaker on payment gateway with failover.

---

## ✅ Self-Test Checklist

- [ ] Can I explain why SELECT FOR UPDATE fails at scale (delta factor)?
- [ ] Can I contrast pessimistic vs optimistic locking with examples?
- [ ] Can I write (or explain) a Redis Lua script for atomic seat locking?
- [ ] Can I explain multi-seat atomic booking in Lua?
- [ ] Can I describe the virtual waiting room architecture?
- [ ] Can I explain TTL-based lock expiry and cleanup?
- [ ] Can I explain idempotency in payment processing?
- [ ] Can I describe payment gateway failover with circuit breakers?
- [ ] Can I explain real-time seat map updates (SSE/WebSocket + Redis Pub/Sub)?
- [ ] Can I draw the overall BookMyShow architecture from memory?
- [ ] Can I explain anti-bot measures for ticket booking?

---

> [!success] 🏆 If You Can Explain All This
> You know more about ticket booking architecture than most interviewers. The **"why row locks fail" → "Redis Lua" → "virtual waiting room"** progression shows you understand problems at increasing scale — exactly what interviewers want to see.

---

*← [[09-Netflix-Architecture-Deep-Dive]] | Next: [[11-IRCTC-Deep-Dive]] →*
