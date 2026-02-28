# 🚂 IRCTC Architecture — The Deep Dive

> *How India's railway booking system handles 25 lakh+ concurrent users at 10:00 AM Tatkal — and the engineering behind it.*

---

## 📊 IRCTC at Scale — The Numbers

<table>
<tr><th>Metric</th><th>Number</th></tr>
<tr style="background:#ef444430"><td>Peak Concurrent Users</td><td>25 lakh+ (2.5 million)</td></tr>
<tr style="background:#3b82f620"><td>Tickets Booked/day (peak)</td><td>15 lakh+ (1.5 million)</td></tr>
<tr style="background:#22c55e20"><td>Transactions/minute (Tatkal)</td><td>~25,000</td></tr>
<tr style="background:#f59e0b30"><td>Login Attempts at 10 AM</td><td>50 lakh+ in first minute</td></tr>
<tr style="background:#8b5cf620"><td>Trains Running Daily</td><td>13,000+</td></tr>
<tr style="background:#3b82f620"><td>Stations</td><td>7,000+</td></tr>
<tr style="background:#ef444430"><td>Revenue/year</td><td>₹50,000+ Crore</td></tr>
<tr style="background:#22c55e20"><td>Average Booking Time</td><td>Target: &lt; 30 seconds end-to-end</td></tr>
</table>

---

## ⚡ The Tatkal Problem — India's Biggest Traffic Spike

### What Makes Tatkal Special?

```
Regular Booking: Opens 120 days before journey → Demand spread over weeks
Tatkal Booking: Opens at 10:00 AM, 1 day before journey → ALL demand in 2 minutes

Timeline:
  9:55 AM:   10 lakh users pre-logged in, fingers on mouse
  9:59 AM:   Page refresh tsunami begins
  10:00:00:  Server receives 50 lakh+ requests within 60 seconds
  10:00:05:  Popular routes (Delhi-Mumbai, Delhi-Bangalore) gone
  10:00:30:  Most Tatkal tickets sold out
  10:02:00:  It's over. 99% of users didn't get tickets.

Delta Factor: ~100x (100 users per available Tatkal seat)
```

### The Pre-Login Surge

```mermaid
flowchart TD
    A[50 Lakh Users<br/>9:50-9:59 AM] --> B{Pre-login<br/>Authentication}
    B -->|Valid Session| C[Waiting Room<br/>Lobby Page]
    B -->|New Login| D[CAPTCHA]
    D --> E[Auth Service<br/>Rate Limited]
    E --> C
    C -->|10:00:00 AM<br/>Sharp| F[Queue System]
    F --> G[Booking Engine<br/>Controlled Admission]
    
    style F fill:#3b82f620,stroke:#3b82f6
    style G fill:#22c55e20,stroke:#22c55e
```

---

## 🏗️ Architecture for 25 Lakh+ Concurrent Users

### Evolution of IRCTC Architecture

<table>
<tr><th>Era</th><th>Architecture</th><th>Result</th></tr>
<tr style="background:#ef444430"><td><strong>2002-2014</strong></td><td>Monolith on NIC data center, Oracle DB</td><td>Constant crashes at Tatkal. "Server busy" was a meme.</td></tr>
<tr style="background:#f59e0b30"><td><strong>2014-2019</strong></td><td>Moved to CDN + cloud hybrid, added caching</td><td>Better but still slow. 7,000 tickets/min capacity.</td></tr>
<tr style="background:#22c55e20"><td><strong>2019-Present</strong></td><td>Cloud-native, microservices, Redis, virtual queue, autoscaling</td><td>25,000+ tickets/min. Much fewer crashes.</td></tr>
</table>

### High-Level Architecture

```mermaid
flowchart TD
    subgraph Client["Client Layer"]
        W[Web App]
        M[Mobile App]
        B2B[B2B API<br/>MakeMyTrip/Goibibo]
    end
    
    subgraph Edge["Edge Layer"]
        CDN[CDN<br/>Akamai/CloudFlare<br/>Static Content]
        WAF[WAF<br/>Bot Protection]
        LB4[L4 Load Balancer<br/>TCP Level]
        LB7[L7 Load Balancer<br/>Application Level]
    end
    
    subgraph Queue["Queue Layer"]
        VWR[Virtual Waiting Room<br/>Token-based Queue]
        RL[Rate Limiter<br/>Per-User + Per-IP]
    end
    
    subgraph App["Application Layer"]
        AG[API Gateway]
        AS[Auth Service]
        TS[Train Service<br/>Search + Availability]
        BK[Booking Engine<br/>Core Transaction]
        PS[Payment Service]
        WL[Waitlist Engine]
        NS[Notification Service]
    end
    
    subgraph Cache["Cache Layer"]
        RC[Redis Cluster<br/>Session + Locks + Queue]
        MC[CDN Cache<br/>Train Schedules]
    end
    
    subgraph Data["Data Layer"]
        PG[PostgreSQL / Oracle<br/>Booking Records]
        KF[Kafka<br/>Event Streaming]
        ES[Elasticsearch<br/>Train Search]
    end
    
    subgraph Payment["Payment Layer"]
        PG1[Payment Gateway 1<br/>SBI ePay]
        PG2[Payment Gateway 2<br/>Paytm/UPI]
        PG3[Payment Gateway 3<br/>Net Banking]
    end
    
    W --> CDN
    M --> CDN
    B2B --> WAF
    CDN --> WAF
    WAF --> LB4
    LB4 --> LB7
    LB7 --> VWR
    VWR --> AG
    AG --> AS
    AG --> TS
    AG --> BK
    BK --> RC
    BK --> PG
    BK --> PS
    PS --> PG1
    PS --> PG2
    PS --> PG3
    BK --> WL
    BK --> KF
    NS --> KF
    TS --> ES
    TS --> MC
    
    style VWR fill:#3b82f620,stroke:#3b82f6
    style BK fill:#22c55e20,stroke:#22c55e
    style RC fill:#f59e0b30,stroke:#f59e0b
```

### Multi-Layer Traffic Reduction

```
50 Lakh users at 10 AM

Layer 1 — CDN: Serve static content (train schedule, seat layout, station list)
  → 80% of requests never reach origin server
  → 50L → 10L requests to edge servers

Layer 2 — WAF + Rate Limiting: Block bots, limit per-IP requests
  → Block 3L bot requests
  → 10L → 7L legitimate requests

Layer 3 — Virtual Waiting Room: Queue users, admit 10K at a time
  → 7L queued, 10K active
  → Booking engine sees 10K concurrent users (manageable!)

Layer 4 — CAPTCHA: Second CAPTCHA before payment
  → Filter remaining automated traffic

Net Result: 50 Lakh → 10K concurrent on booking engine
  That's a 500x reduction!
```

> [!info] 🗣️ Interview Answer
> "IRCTC handles the Tatkal surge through **multi-layer traffic reduction**: (1) CDN serves 80% of static requests, (2) WAF + rate limiting blocks bots and limits per-IP requests, (3) Virtual waiting room queues users and admits only ~10K at a time to the booking engine, (4) CAPTCHA at critical points. This reduces 50 lakh concurrent users to ~10K on the actual booking system — a 500x reduction. The booking engine uses session-based tokens and Redis for seat availability caching."

---

## 🚪 IRCTC Virtual Waiting Room — Detailed Design

### How the Queue Works

```
Step 1: User visits IRCTC at 9:55 AM
         → Gets a QUEUE TOKEN (JWT) with position number
         → Sees: "You are #234,567 in line"

Step 2: At 10:00 AM, booking opens
         → System admits users in batches of 5,000
         → Batch 1: Users #1-5,000 enter booking page
         → Each user gets 5-minute session

Step 3: As users complete/timeout, next batch enters
         → Batch 2: Users #5,001-10,000
         → Batch 3: Users #10,001-15,000
         → ...

Step 4: Queue position updates via SSE every 3 seconds
         → "Your position: #12,345 → #8,211 → #3,456 → YOUR TURN!"
```

### Queue Token Design

```python
# Queue token (JWT) contains:
{
    "user_id": "USR_123456",
    "show_id": "TATKAL_12345_DEL_MUM_2024-01-15",
    "queue_position": 23456,
    "join_time": 1704067200,  # Unix timestamp
    "ttl": 600,               # 10 min queue validity
    "signature": "HMAC-SHA256(...)"
}

# Why JWT? 
# - Stateless verification (any server can validate without DB call)
# - Tamper-proof (can't change queue_position)
# - Self-expiring (ttl prevents stale tokens)
```

### CAPTCHA as Rate Limiting

> [!note] IRCTC's Multi-CAPTCHA Strategy
> 1. **Login CAPTCHA**: Prevents automated login attempts
> 2. **Booking CAPTCHA**: Before seat selection (proves human)
> 3. **Payment CAPTCHA**: Before final payment (prevents automated checkout)
> 4. **Progressive difficulty**: Simple text CAPTCHA for normal users → image CAPTCHA for suspicious patterns → Google reCAPTCHA for flagged IPs

---

## 🔌 B2B API Gateway — Travel Agent Integration

### Who Uses the B2B API?

<table>
<tr><th>Client</th><th>Type</th><th>Volume</th></tr>
<tr style="background:#3b82f620"><td><strong>MakeMyTrip</strong></td><td>OTA (Online Travel Agency)</td><td>High</td></tr>
<tr style="background:#22c55e20"><td><strong>Goibibo</strong></td><td>OTA</td><td>High</td></tr>
<tr style="background:#f59e0b30"><td><strong>Yatra</strong></td><td>OTA</td><td>Medium</td></tr>
<tr style="background:#8b5cf620"><td><strong>Licensed Travel Agents</strong></td><td>Authorized agents (1 lakh+)</td><td>Bulk</td></tr>
<tr style="background:#ef444430"><td><strong>Corporate Portals</strong></td><td>TCS, Infosys employee booking</td><td>Medium</td></tr>
</table>

### B2B API Architecture

```mermaid
flowchart TD
    subgraph Clients["B2B Clients"]
        MMT[MakeMyTrip<br/>API Key: MMT_001]
        GOI[Goibibo<br/>API Key: GOI_002]
        AGT[Travel Agent<br/>API Key: AGT_xxx]
    end
    
    subgraph Gateway["B2B API Gateway"]
        AUTH[API Key<br/>Authentication]
        RL[Per-Client<br/>Rate Limiter]
        QT[Quota Manager<br/>Daily Limits]
        TR[Request<br/>Transformer]
    end
    
    subgraph Backend["IRCTC Backend"]
        BK[Booking<br/>Engine]
    end
    
    MMT -->|API Key + HMAC| AUTH
    GOI -->|API Key + HMAC| AUTH
    AGT -->|API Key + HMAC| AUTH
    AUTH --> RL
    RL --> QT
    QT --> TR
    TR --> BK
    
    style Gateway fill:#f59e0b30,stroke:#f59e0b
```

### Rate Limiting Per Client

```python
# Each B2B client has different rate limits based on their SLA

RATE_LIMITS = {
    "MMT_001": {
        "search_per_sec": 100,      # Train search queries
        "booking_per_min": 50,       # Actual bookings
        "daily_quota": 50000,        # Max bookings/day
        "tatkal_quota": 5000,        # Tatkal bookings/day
        "priority": "PREMIUM",       # Higher priority in queue
    },
    "GOI_002": {
        "search_per_sec": 80,
        "booking_per_min": 40,
        "daily_quota": 40000,
        "tatkal_quota": 4000,
        "priority": "PREMIUM",
    },
    "AGT_generic": {
        "search_per_sec": 10,
        "booking_per_min": 5,
        "daily_quota": 500,
        "tatkal_quota": 50,
        "priority": "STANDARD",
    }
}

def check_rate_limit(client_id, endpoint):
    """Token bucket per client per endpoint"""
    key = f"ratelimit:{client_id}:{endpoint}"
    limits = RATE_LIMITS.get(client_id, RATE_LIMITS["AGT_generic"])
    
    # Redis token bucket
    tokens = redis.get(key)
    if tokens and int(tokens) <= 0:
        raise RateLimitExceeded(
            retry_after=redis.ttl(key),
            limit=limits[endpoint]
        )
    
    redis.decr(key)
    return True
```

### B2B API Endpoints

```
# Search
GET /api/v2/trains/search
  ?from=NDLS&to=BCT&date=2024-01-15&class=3A
  Headers: X-API-Key, X-HMAC-Signature, X-Timestamp

# Availability
GET /api/v2/trains/{trainNo}/availability
  ?date=2024-01-15&class=3A&quota=TQ

# Book (two-phase)
POST /api/v2/bookings/init
  Body: { passengers: [...], train: "12301", class: "3A", quota: "TQ" }
  → Returns: { booking_id: "BK_123", seats_locked: true, payment_deadline: "10:05:30" }

POST /api/v2/bookings/{booking_id}/confirm
  Body: { payment_ref: "PAY_456", amount: 2350 }
  → Returns: { pnr: "4587234156", status: "CONFIRMED" }

# PNR Status
GET /api/v2/pnr/{pnrNumber}
  → Returns: { status: "CNF", coach: "B2", berth: "45-SL" }
```

> [!info] 🗣️ Interview Answer
> "IRCTC's B2B API gateway handles integrations with MakeMyTrip, Goibibo, and 1 lakh+ licensed travel agents. Each client gets an API key with **per-client rate limits** — premium OTAs get higher quotas (100 searches/sec, 50 bookings/min) vs agents (10 searches/sec, 5 bookings/min). Rate limiting uses **token bucket** in Redis per client. Booking is two-phase: `init` locks seats for 5 minutes → `confirm` with payment reference completes the booking. All requests are HMAC-signed for authenticity."

---

## 🔢 Waitlist Algorithm — RAC, WL, PQWL, RLWL, GNWL

### Understanding Indian Railway Quotas

<table>
<tr><th>Quota</th><th>Full Name</th><th>What It Means</th></tr>
<tr style="background:#22c55e20"><td><strong>GN</strong></td><td>General</td><td>Regular booking (120 days advance)</td></tr>
<tr style="background:#3b82f620"><td><strong>TQ</strong></td><td>Tatkal</td><td>Emergency booking (1 day advance, premium price)</td></tr>
<tr style="background:#f59e0b30"><td><strong>LD</strong></td><td>Ladies</td><td>Reserved for solo women travelers</td></tr>
<tr style="background:#8b5cf620"><td><strong>HP</strong></td><td>Physically Handicapped</td><td>Reserved quota</td></tr>
<tr style="background:#ef444430"><td><strong>SS</strong></td><td>Senior Citizen</td><td>Reserved with lower berth preference</td></tr>
</table>

### Waitlist Types

<table>
<tr><th>Waitlist</th><th>Full Name</th><th>When You Get It</th><th>Confirmation Chances</th></tr>
<tr style="background:#22c55e20"><td><strong>CNF</strong></td><td>Confirmed</td><td>Seat immediately available</td><td>100% ✅</td></tr>
<tr style="background:#3b82f620"><td><strong>RAC</strong></td><td>Reservation Against Cancellation</td><td>No full berth, but you CAN board. Share a side-lower berth.</td><td>Very High (~90%)</td></tr>
<tr style="background:#f59e0b30"><td><strong>GNWL</strong></td><td>General Wait List</td><td>End-to-end journey, no seat yet</td><td>Medium (~60-70%)</td></tr>
<tr style="background:#8b5cf620"><td><strong>RLWL</strong></td><td>Remote Location Wait List</td><td>Boarding from an intermediate station</td><td>Low (~30-40%)</td></tr>
<tr style="background:#ef444430"><td><strong>PQWL</strong></td><td>Pooled Quota Wait List</td><td>Shared quota for intermediate stations</td><td>Low (~20-30%)</td></tr>
</table>

### How the Waitlist Algorithm Works

```mermaid
flowchart TD
    A[Booking Request] --> B{Seats Available?}
    B -->|Yes| C[CNF - Confirmed<br/>Assign Coach + Berth]
    B -->|No| D{RAC Available?}
    D -->|Yes| E[RAC - Can Board<br/>Share Side-Lower]
    D -->|No| F{Within WL Limit?}
    F -->|Yes| G[WL - Wait Listed<br/>GNWL / RLWL / PQWL]
    F -->|No| H[Booking Refused<br/>Train Full]
    
    G --> I{Before Chart<br/>Preparation}
    I -->|Cancellation<br/>happens| J[Move Up:<br/>WL → RAC → CNF]
    I -->|No movement| K{Chart Prepared<br/>4 hours before departure}
    K -->|Still WL| L[Auto-Cancel<br/>Refund Issued]
    K -->|Moved to RAC/CNF| M[Confirmed!<br/>Board the train]
    
    style C fill:#22c55e20,stroke:#22c55e
    style E fill:#3b82f620,stroke:#3b82f6
    style G fill:#f59e0b30,stroke:#f59e0b
    style L fill:#ef444430,stroke:#ef4444
```

### The Cascade Effect (Cancellation → Promotion)

```
Train 12301: Delhi → Mumbai (Sleeper Class)
Total Berths: 70 per coach, 20 coaches = 1400 berths
RAC: 20 berths (side-lower sharing)
WL Limit: 200

Current State:
  CNF: 1400/1400 (Full)
  RAC: 20/20 (Full)
  WL:  1-GNWL → 200-GNWL

Passenger #50 cancels their CNF ticket. Cascade:
  1. RAC-1 gets promoted to CNF → gets the cancelled berth
  2. WL-1 gets promoted to RAC → gets RAC-1's old spot
  3. WL-2 becomes WL-1
  4. WL-3 becomes WL-2
  ... (entire waitlist shifts up by 1)

This cascade runs in REAL-TIME as cancellations happen.
```

### Pseudocode: Waitlist Promotion Engine

```python
def process_cancellation(train_id, coach, berth, cancelled_pnr):
    """
    When a CNF ticket is cancelled, cascade promotions.
    Must be ATOMIC — use database transaction.
    """
    with db.transaction():
        # Step 1: Free the berth
        db.execute("""
            UPDATE berths SET status='AVAILABLE', pnr=NULL 
            WHERE train_id=? AND coach=? AND berth=?
        """, train_id, coach, berth)
        
        # Step 2: Promote RAC → CNF
        rac_passenger = db.query("""
            SELECT * FROM bookings 
            WHERE train_id=? AND status='RAC' 
            ORDER BY rac_number ASC LIMIT 1
        """, train_id)
        
        if rac_passenger:
            # Assign the freed berth to RAC passenger
            db.execute("""
                UPDATE bookings SET status='CNF', coach=?, berth=? 
                WHERE pnr=?
            """, coach, berth, rac_passenger.pnr)
            
            db.execute("""
                UPDATE berths SET status='OCCUPIED', pnr=? 
                WHERE train_id=? AND coach=? AND berth=?
            """, rac_passenger.pnr, train_id, coach, berth)
            
            # Step 3: Promote WL → RAC
            wl_passenger = db.query("""
                SELECT * FROM bookings 
                WHERE train_id=? AND status='WL' 
                ORDER BY wl_number ASC LIMIT 1
            """, train_id)
            
            if wl_passenger:
                db.execute("""
                    UPDATE bookings SET status='RAC', 
                    rac_number=(SELECT MAX(rac_number)+1 FROM bookings 
                                WHERE train_id=? AND status='RAC')
                    WHERE pnr=?
                """, train_id, wl_passenger.pnr)
                
                # Step 4: Shift all WL numbers down
                db.execute("""
                    UPDATE bookings SET wl_number = wl_number - 1 
                    WHERE train_id=? AND status='WL'
                """, train_id)
            
            # Notify promoted passengers
            notify_user(rac_passenger.user_id, "Your RAC ticket is now CONFIRMED!")
            if wl_passenger:
                notify_user(wl_passenger.user_id, "Your WL ticket moved to RAC!")
        
        # Step 5: Process refund for cancelled ticket
        refund_amount = calculate_refund(cancelled_pnr)
        initiate_refund(cancelled_pnr, refund_amount)
```

### GNWL vs RLWL vs PQWL — Why Multiple Waitlists?

```
Train Route: Delhi → Jaipur → Ahmedabad → Mumbai

GNWL (General Waitlist):
  For Delhi → Mumbai passengers (end-to-end)
  Separate queue from intermediate passengers
  
RLWL (Remote Location Waitlist):
  For Jaipur → Mumbai or Ahmedabad → Mumbai
  Boarding from intermediate station, NOT origin
  Lower priority — these seats are "shared" with end-to-end
  
PQWL (Pooled Quota Waitlist):
  For short segments: Jaipur → Ahmedabad
  These passengers use the seat for only PART of the journey
  Lowest priority — seat is reused for other passengers

Why separate queues? FAIRNESS.
  End-to-end passenger pays full fare → higher priority
  Intermediate passenger → separate, smaller quota
  This prevents all seats being consumed by short-distance travelers
```

> [!info] 🗣️ Interview Answer
> "Indian Railways uses a **multi-queue waitlist system**: GNWL for end-to-end passengers, RLWL for passengers boarding from intermediate stations, and PQWL for shared pooled quota. When a confirmed ticket is cancelled, a **cascade promotion** runs: RAC moves to CNF, WL moves to RAC, and the entire waitlist shifts up. This cascade must be atomic (database transaction) to prevent inconsistencies. Separate queues ensure fairness — end-to-end passengers (who pay full fare) get priority over intermediate-station passengers."

---

## 💰 Payment Under Extreme Load

### The 10 AM Payment Tsunami

> [!warning] The Challenge
> At 10:00 AM, thousands of users simultaneously:
> 1. Select Tatkal tickets (2-5 seconds)
> 2. Fill passenger details (10-20 seconds)
> 3. Hit "Pay Now" (all at once, ~10:00:30)
> 
> Result: 10,000+ payment requests in 30 seconds → payment gateway melts

### Multi-Gateway Strategy

```mermaid
flowchart TD
    A[User Hits Pay] --> B[Payment Router]
    B --> C{Primary Gateway<br/>Health Check}
    C -->|Healthy| D[SBI ePay<br/>Net Banking]
    C -->|Circuit Open| E{Backup 1}
    E -->|Healthy| F[Paytm/PhonePe<br/>UPI]
    E -->|Circuit Open| G{Backup 2}
    G -->|Healthy| H[Razorpay<br/>Cards + UPI]
    G -->|All Down| I[Payment Unavailable<br/>Extend Seat Lock + Retry]
    
    D --> J{Result?}
    J -->|Success| K[Confirm Booking]
    J -->|Timeout| L[Check Status API<br/>with Idempotency Key]
    J -->|Failed| M[Release Lock<br/>Show Retry]
    
    style B fill:#f59e0b30,stroke:#f59e0b
    style I fill:#ef444430,stroke:#ef4444
```

### The Payment Timeout Problem

```
The WORST scenario in railway booking:

Timeline:
  10:00:30 — User clicks "Pay"
  10:00:31 — IRCTC sends ₹1200 charge to SBI ePay
  10:00:35 — SBI processes... (5 sec is normal)
  10:00:40 — SBI says "Success" → BUT response is lost in transit!
  10:00:45 — IRCTC timeout (15 sec) → "Payment failed"
  10:00:46 — User's ₹1200 is DEDUCTED but IRCTC says booking failed
  10:00:47 — Seat lock released → someone else books it

User has: No ticket + ₹1200 gone = CHAOS
```

### How IRCTC Handles Payment Uncertainty

```python
def handle_payment_response(booking_id, payment_response):
    """Three-state payment handling"""
    
    if payment_response.status == "SUCCESS":
        confirm_booking(booking_id)
        send_ticket(booking_id)
        return "CONFIRMED"
    
    elif payment_response.status == "FAILED":
        release_seat_lock(booking_id)
        return "FAILED — Try again"
    
    elif payment_response.status == "TIMEOUT" or payment_response.status == "UNKNOWN":
        # THE CRITICAL CASE — we don't know if money was charged
        
        # Step 1: Don't release the seat lock yet! Extend it.
        extend_seat_lock(booking_id, extra_minutes=10)
        
        # Step 2: Query payment gateway for actual status
        for attempt in range(5):
            time.sleep(2 ** attempt)  # Exponential backoff: 1, 2, 4, 8, 16 sec
            actual_status = payment_gateway.check_status(
                booking_id=booking_id,
                idempotency_key=booking_id  # Same key = same transaction
            )
            
            if actual_status == "SUCCESS":
                confirm_booking(booking_id)
                return "CONFIRMED (delayed)"
            elif actual_status == "FAILED":
                release_seat_lock(booking_id)
                return "FAILED — Money not charged"
        
        # Step 3: If still unknown after 5 retries
        mark_as_pending(booking_id)
        return "PENDING — Will resolve in 30 min"
        # Background reconciliation job will sort it out
```

### Reconciliation — The Safety Net

```python
def payment_reconciliation_job():
    """
    Runs every 5 minutes. Matches IRCTC bookings with payment gateway records.
    Resolves: orphan payments, unconfirmed bookings, double charges.
    """
    # Get all bookings in PENDING state (older than 5 min)
    pending_bookings = db.query("""
        SELECT * FROM bookings 
        WHERE status = 'PENDING' AND created_at < NOW() - INTERVAL 5 MINUTE
    """)
    
    for booking in pending_bookings:
        # Ask payment gateway: "Did you actually charge this?"
        pg_record = payment_gateway.get_transaction(booking.payment_ref)
        
        if pg_record.status == "SUCCESS" and not booking.confirmed:
            # Money charged but booking not confirmed → CONFIRM IT
            confirm_booking(booking.id)
            notify_user(booking.user_id, "Your booking is now confirmed!")
        
        elif pg_record.status == "FAILED" and booking.seat_locked:
            # Money not charged but seat still locked → RELEASE IT
            release_seat_lock(booking.id)
            mark_booking_failed(booking.id)
        
        elif pg_record.status == "SUCCESS" and booking.confirmed:
            # Already resolved → skip
            pass
        
        elif pg_record.status is None:
            # PG has no record → money was never charged
            release_seat_lock(booking.id)
            mark_booking_failed(booking.id)
    
    # Also check for DOUBLE CHARGES
    all_today = payment_gateway.get_transactions(date=today)
    for user_id, transactions in group_by_user(all_today):
        if has_duplicate(transactions):
            initiate_auto_refund(transactions)
            alert_support_team(user_id, transactions)
```

> [!info] 🗣️ Interview Answer
> "IRCTC uses a **three-state payment model**: Success → confirm, Failed → release seats, Unknown/Timeout → extend seat lock + retry with exponential backoff. For the 'money deducted but no confirmation' case, a **reconciliation job** runs every 5 minutes: it matches IRCTC bookings with payment gateway records and auto-confirms orphan payments or auto-refunds false charges. Multiple payment gateways (SBI ePay, UPI, cards) with **circuit breaker failover** ensure if one gateway melts under load, traffic switches to the backup."

---

## 🗄️ Train Availability Computation

### Why It's Complex

```
Train 12301: Delhi → Mumbai
Stops: Delhi → Mathura → Kota → Vadodara → Mumbai
Class: 3AC, Coach B1-B4

Question: How many seats available for Delhi → Mumbai?

Not simple! Because:
  - Someone booked Delhi → Kota (uses seat for part of journey)
  - Same seat is free Kota → Mumbai
  - Need to track availability PER SEGMENT, not just total

Segments for this train:
  Delhi → Mathura     | Seat occupied: yes
  Mathura → Kota      | Seat occupied: yes  
  Kota → Vadodara     | Seat occupied: no ← FREE
  Vadodara → Mumbai   | Seat occupied: no ← FREE

For Delhi → Mumbai query: This seat is NOT available (occupied for first 2 segments)
For Kota → Mumbai query: This seat IS available
```

### Segment-Based Availability Model

```python
# Each berth has a bitfield representing segment occupancy
# Train with 5 segments: bits = [0, 0, 0, 0, 0]

# Berth 45 in Coach B2:
berth_segments = {
    "B2-45": [1, 1, 0, 0, 0]  # Occupied for segments 0-1 (Delhi→Kota)
}

def check_availability(berth, from_station_idx, to_station_idx):
    """Check if berth is free for ALL segments in the requested journey"""
    segments = berth_segments[berth]
    for i in range(from_station_idx, to_station_idx):
        if segments[i] == 1:
            return False  # At least one segment occupied
    return True

def book_segments(berth, from_station_idx, to_station_idx):
    """Mark segments as occupied"""
    segments = berth_segments[berth]
    for i in range(from_station_idx, to_station_idx):
        segments[i] = 1

# This is why availability queries are expensive:
# For each berth × each segment → bitwise check
# Optimization: Use actual bitwise operations
#   availability_bitmap = 0b00000  (5 segments, all free)
#   booking Delhi→Kota:  0b11000  (segments 0-1 occupied)
#   query Kota→Mumbai:   0b00111  (segments 2-4)
#   AND: 0b11000 & 0b00111 = 0b00000 → No conflict → AVAILABLE!
```

### Through Coach Handling

> [!note] Through Coach Complexity
> Some coaches travel beyond the train's regular route:
> ```
> Train 12301: Delhi → Mumbai (terminates)
> Through Coach S1: Delhi → Mumbai → Goa (attached to another train at Mumbai)
> ```
> This through coach has a different availability calculation:
> - Segments include Mumbai → Goa
> - Passengers booking Delhi → Goa use through coach
> - Regular Delhi → Mumbai passengers can also use it (if seats available)
> - At Mumbai, the coach is physically detached and attached to Train 12345

---

## 🛡️ How IRCTC Handles Connection Limiting

### Per-IP and Per-User Limits

```python
# Connection limiting at multiple layers

# Layer 1: CDN level (Akamai)
# Max 30 requests/minute per IP for dynamic pages
# Static content: unlimited (cached)

# Layer 2: WAF level
# Block IPs with > 100 requests in 10 seconds
# Block known bot patterns (User-Agent, request timing)

# Layer 3: Application level
IRCTC_RATE_LIMITS = {
    "login": "3 attempts per minute per IP",
    "search": "10 searches per minute per user",
    "booking": "2 bookings per minute per user",
    "captcha_fail": "3 failures → 15 min cooldown",
}

# Layer 4: Session level
# Each user session is rate-limited
# Prevents: same user opening 10 tabs for same Tatkal booking
# How: Session token is fingerprinted to browser/device
#      Only 1 active booking flow per session
```

---

## 📊 Chart Preparation — The Critical Event

### What is Chart Preparation?

```
Chart preparation happens ~4 hours before departure:

Before chart preparation:
  - Cancellations → cascade promotions (WL moves up)
  - Waitlisted passengers have hope
  - RAC passengers may get confirmed

AT chart preparation:
  1. Freeze all waitlists
  2. Cancel all remaining WL tickets → auto-refund
  3. RAC tickets that didn't get confirmed → stay RAC (can board)
  4. Final seat assignment (berth numbers assigned to CNF passengers)
  5. Generate "reservation chart" displayed at station

After chart preparation:
  - No more cancellations/changes via IRCTC
  - Only TTE (Travelling Ticket Examiner) can make changes on train
  - Emergency boarding quota opens for platform bookings
```

```python
def prepare_chart(train_id, journey_date):
    """Called ~4 hours before departure"""
    with db.transaction():
        # Step 1: Cancel all remaining WL tickets
        wl_passengers = db.query("""
            SELECT * FROM bookings 
            WHERE train_id=? AND journey_date=? AND status='WL'
        """, train_id, journey_date)
        
        for passenger in wl_passengers:
            db.execute("UPDATE bookings SET status='CANCELLED_AUTO' WHERE pnr=?", 
                       passenger.pnr)
            initiate_refund(passenger.pnr, full_refund=True)
            notify_user(passenger.user_id, 
                       f"WL ticket {passenger.pnr} auto-cancelled. Full refund initiated.")
        
        # Step 2: Finalize berth assignments for CNF tickets
        cnf_passengers = db.query("""
            SELECT * FROM bookings 
            WHERE train_id=? AND journey_date=? AND status='CNF'
            ORDER BY booking_time ASC
        """, train_id, journey_date)
        
        assign_berths(cnf_passengers, train_id)  # Respects preferences (lower/upper)
        
        # Step 3: Mark chart as prepared
        db.execute("""
            UPDATE train_schedule 
            SET chart_prepared=TRUE, chart_time=NOW() 
            WHERE train_id=? AND journey_date=?
        """, train_id, journey_date)
        
        # Step 4: Generate printable chart for station display
        generate_station_chart(train_id, journey_date)
```

---

## 🏗️ Key Architecture Decisions

### Why IRCTC Moved from NIC to Cloud

<table>
<tr><th>NIC Era (Pre-2014)</th><th>Cloud Era (2019+)</th></tr>
<tr style="background:#ef444430"><td>Fixed capacity — can't scale for Tatkal peaks</td><td>Auto-scaling during peaks (10x at 10 AM, 1x at 3 AM)</td></tr>
<tr style="background:#ef444430"><td>Single data center — one failure = total outage</td><td>Multi-AZ, multi-region deployment</td></tr>
<tr style="background:#ef444430"><td>Hardware provisioned for PEAK = wasteful 23/24 hours</td><td>Pay-per-use — scale down after Tatkal rush</td></tr>
<tr style="background:#22c55e20"><td>Government security (air-gapped networks)</td><td>WAF + DDoS protection + CDN</td></tr>
<tr style="background:#22c55e20"><td>Full control over hardware</td><td>Managed services reduce ops burden</td></tr>
</table>

### Database Sharding Strategy

```
IRCTC Database Sharding:

Shard by: train_id + journey_date (composite shard key)

Why this works:
  - All bookings for one train on one date → same shard
  - Waitlist cascade is single-shard (no cross-shard transactions!)
  - Different trains never interfere with each other
  - Hot shard risk: Rajdhani trains → mitigated by replication

Shard 1: Train 12301-12400 (Jan 1-15)
Shard 2: Train 12301-12400 (Jan 16-31)
Shard 3: Train 12401-12500 (Jan 1-15)
...

Total: ~200 shards with 3x replication each
```

---

## 🤔 Interview Q&A — Deep Cuts

> [!question] Q1: How does IRCTC handle the exact 10:00:00 AM Tatkal opening?
> > [!success] Answer
> > Users pre-login by 9:55 AM and sit on a waiting/lobby page. At exactly 10:00:00 AM (NTP-synced server time), the booking engine "opens the gate." Users who were pre-logged in enter a virtual queue based on their session join time. The queue releases users in batches (5000 at a time) to the actual booking page. CAPTCHA at booking prevents automated scripts. Even so, popular routes sell out in 30 seconds because the queue processes 25,000+ transactions/minute.

> [!question] Q2: Why can't IRCTC just use a simple FIFO queue for Tatkal?
> > [!success] Answer
> > A simple FIFO would mean: first person in queue gets first seat. But IRCTC needs to handle: (1) different quotas (general vs Tatkal vs ladies), (2) different sources (web vs B2B vs agents), (3) passenger preferences (berth choice), (4) multi-passenger bookings (family of 4 needs 4 seats together). It's not just "next in line gets a seat" — it's a constraint satisfaction problem with multiple concurrent queues and fairness requirements.

> [!question] Q3: How does IRCTC ensure a travel agent (B2B) doesn't monopolize Tatkal tickets?
> > [!success] Answer
> > (1) **Per-agent Tatkal quota** — each agent has a daily Tatkal limit (e.g., 50 tickets). (2) **Per-IP rate limiting** — even within quota, requests are throttled. (3) **Priority separation** — B2B requests go through a separate queue, not mixed with retail users. (4) **Audit trails** — suspicious booking patterns (same agent, different passenger names, same route) trigger manual review. (5) **CAPTCHA on agent portal** — prevents fully automated booking scripts.

> [!question] Q4: What if the database shard for a popular train goes down during Tatkal?
> > [!success] Answer
> > Each shard has 3 replicas (1 primary + 2 read replicas). If primary fails, automatic failover promotes a replica in ~10-15 seconds. During failover, that train's bookings queue up (waiting room absorbs the burst). If the entire shard is lost (extremely rare), bookings for that specific train are temporarily unavailable — other trains on different shards continue normally. Post-recovery, reconciliation matches committed bookings with payment gateway records.

> [!question] Q5: How is refund processed for Tatkal auto-cancelled WL tickets?
> > [!success] Answer
> > At chart preparation (4 hours before departure), all remaining WL tickets are auto-cancelled with **full refund** (unlike manual cancellation which has deductions). The refund is initiated immediately but actual credit takes 5-7 business days because: (1) refund request goes to payment gateway, (2) PG processes reversal, (3) bank credits to user's account. IRCTC maintains a refund ledger that's reconciled daily with each payment gateway. Users can track refund status via PNR status page.

---

## ✅ Self-Test Checklist

- [ ] Can I explain the Tatkal booking surge and its delta factor?
- [ ] Can I describe the multi-layer traffic reduction strategy (CDN → WAF → Queue → CAPTCHA)?
- [ ] Can I explain the virtual waiting room with token-based admission?
- [ ] Can I describe the B2B API gateway architecture with per-client rate limits?
- [ ] Can I explain GNWL vs RLWL vs PQWL and why separate waitlists exist?
- [ ] Can I walk through the cancellation cascade (CNF cancelled → RAC promotes → WL promotes)?
- [ ] Can I describe the three-state payment handling (Success/Failed/Unknown)?
- [ ] Can I explain the reconciliation job and how it resolves orphan payments?
- [ ] Can I explain segment-based availability (bitwise occupancy) for intermediate stations?
- [ ] Can I describe chart preparation and what happens to WL tickets?
- [ ] Can I explain the database sharding strategy (train_id + journey_date)?
- [ ] Can I draw the overall IRCTC architecture from memory?

---

> [!success] 🏆 If You Can Explain All This
> You can speak about India's largest booking system with depth that shows real engineering understanding. The **waitlist cascade + segment availability + payment reconciliation** combo is uniquely Indian railway — interviewers at Indian companies will be impressed you understand these domain-specific challenges.

---

*← [[10-BookMyShow-Deep-Dive]] | Back to [[00-SD-Dashboard]] →*
