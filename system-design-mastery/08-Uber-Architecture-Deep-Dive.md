# 🚗 Uber Architecture — The Deep Dive

> *From raw GPS noise to matching you a driver in 3 seconds — every system explained.*

---

## 📊 Uber at Scale — The Numbers

<table>
<tr><th>Metric</th><th>Number</th></tr>
<tr style="background:#3b82f620"><td>Daily Trips</td><td>~25 million</td></tr>
<tr style="background:#22c55e20"><td>Countries</td><td>72+</td></tr>
<tr style="background:#f59e0b30"><td>Active Drivers</td><td>5 million+</td></tr>
<tr style="background:#8b5cf620"><td>Trip Matching Latency</td><td>&lt; 3 seconds</td></tr>
<tr style="background:#ef444430"><td>Location Updates/sec</td><td>Millions (every 4 sec per driver)</td></tr>
<tr style="background:#3b82f620"><td>Microservices</td><td>4000+</td></tr>
<tr style="background:#22c55e20"><td>Peak Messages/sec (Kafka)</td><td>Trillions/day</td></tr>
</table>

---

## 🔄 Trip Lifecycle — The Full Journey

```mermaid
flowchart LR
    A[Rider Opens App] --> B[Request Ride]
    B --> C[Dispatch System]
    C --> D[Match Driver]
    D --> E[Driver Accepts]
    E --> F[Driver En Route]
    F --> G[Trip Starts]
    G --> H[Live Tracking]
    H --> I[Trip Ends]
    I --> J[Fare Calculation]
    J --> K[Payment]
    K --> L[Rating]
```

> [!info] 🗣️ Interview Answer
> "A trip goes through: **Request → Dispatch → Match → Pickup → Ride → Drop → Fare → Pay → Rate**. Each stage is an event in Kafka. The dispatch system queries the H3 hex grid to find nearby drivers, ranks them by ETA + rating, and sends an offer. The entire match happens in under 3 seconds."

---

## ⬡ H3 Hexagonal Grid System

### Why Hexagons? Not Squares? Not Circles?

<table>
<tr><th>Shape</th><th>Problem</th><th>Verdict</th></tr>
<tr style="background:#ef444430"><td><strong>Circles</strong></td><td>Can't tile a plane — gaps or overlaps</td><td>❌</td></tr>
<tr style="background:#f59e0b30"><td><strong>Squares</strong></td><td>Diagonal neighbors are √2x farther — distance distortion</td><td>⚠️</td></tr>
<tr style="background:#22c55e20"><td><strong>Hexagons</strong></td><td>All 6 neighbors equidistant, best circle approximation, no gaps</td><td>✅</td></tr>
</table>

> [!tip] Key Insight
> In a square grid, your corner neighbor is 1.41x farther than your edge neighbor. In a hexagonal grid, **ALL 6 neighbors are the same distance away**. This makes distance calculations uniform — critical for "find nearest driver."

### H3 Resolution Levels

<table>
<tr><th>Resolution</th><th>Avg Hex Area</th><th>Use Case</th></tr>
<tr style="background:#3b82f620"><td>0</td><td>4,357,449 km²</td><td>Continental regions</td></tr>
<tr style="background:#8b5cf620"><td>4</td><td>1,770 km²</td><td>City-level analysis</td></tr>
<tr style="background:#22c55e20"><td>7</td><td>5.16 km²</td><td>Neighborhood-level</td></tr>
<tr style="background:#f59e0b30"><td>9</td><td>0.1 km²</td><td>⭐ Uber driver matching (block-level)</td></tr>
<tr style="background:#ef444430"><td>12</td><td>0.003 km²</td><td>Precise pickup points</td></tr>
<tr style="background:#3b82f620"><td>15</td><td>0.0000009 km²</td><td>Sub-meter precision</td></tr>
</table>

### How H3 Indexing Works

```
                    ___
                ___/ 2 \___
            ___/ 3  ___  1 \___
           / 4  ___/ R  ___  8 \
           \___/ 5  ___  7 \___/
               \___/ 6 \___/
                   \___/

     R = Rider's hexagon
     1-8 = Neighboring hexagons (k-ring, k=1)
     
     Query: Find all drivers in hex R + hexes 1-8
```

> [!abstract] How Uber Uses H3
> 1. Every 4 seconds, each driver sends `(lat, lng, timestamp)` to Uber
> 2. Uber computes the **H3 index** at resolution 9: `h3_index = lat_lng_to_h3(lat, lng, resolution=9)`
> 3. This index is stored in a **hash map**: `Map<H3Index, List<DriverID>>`
> 4. When a rider requests → compute rider's H3 → query **center + k-ring** neighbors
> 5. If no drivers found → expand to k=2 (next ring of hexagons)

### Pseudocode: H3 Driver Matching

```python
def find_nearest_drivers(rider_lat, rider_lng, k=1, max_k=5):
    """Find drivers near rider using H3 hexagonal grid"""
    rider_hex = lat_lng_to_h3(rider_lat, rider_lng, resolution=9)
    
    for ring in range(0, max_k + 1):
        # Get all hexagons within k rings
        hex_ring = h3_k_ring(rider_hex, k=ring)
        
        candidates = []
        for hex_id in hex_ring:
            drivers = driver_index.get(hex_id, [])  # O(1) lookup
            candidates.extend(drivers)
        
        if candidates:
            # Filter: available, correct vehicle type, not in a trip
            available = [d for d in candidates if d.is_available]
            
            # Rank by: ETA (primary), rating, acceptance_rate
            available.sort(key=lambda d: (
                compute_eta(d.location, rider_location),
                -d.rating,
                -d.acceptance_rate
            ))
            
            return available[:10]  # Top 10 candidates
    
    return []  # No drivers found — show "No cars available"
```

> [!info] 🗣️ Interview Answer
> "Uber uses Uber's open-source **H3 hexagonal grid** to partition the Earth into hexagonal cells. At resolution 9 (~100m blocks), each driver's GPS coordinates map to a hex ID. When a rider requests, we compute their hex and query the center cell plus its **k-ring neighbors** (6 at k=1, 18 at k=2). This gives O(1) lookup per hex vs O(n) scanning all drivers. Hexagons are chosen over squares because all 6 neighbors are equidistant — no diagonal distance distortion."

---

## 🗺️ Hidden Markov Model (HMM) — GPS Snap-to-Road

### The Problem: Raw GPS is Garbage

```
     Real Road:    ═══════════════════
     
     GPS Points:       •    •
                    •      •   •
                      •  •       •
     
     Error: 5-50 meters in cities (urban canyon effect)
     Buildings reflect GPS signals → multipath errors
```

> [!warning] Why This Matters
> - **Fare calculation** uses distance traveled ON ROAD, not straight-line
> - **Navigation** needs to know which road you're on
> - **ETA** depends on knowing the exact road segment (highway vs side street)
> - Wrong road = wrong turn instructions = angry customer

### HMM for Map Matching — How It Works

<table>
<tr><th>HMM Concept</th><th>In Map Matching</th><th>Example</th></tr>
<tr style="background:#3b82f620"><td><strong>Hidden States</strong></td><td>Road segments</td><td>Main St, 1st Ave, Highway 101</td></tr>
<tr style="background:#22c55e20"><td><strong>Observations</strong></td><td>GPS coordinates</td><td>(37.7749, -122.4194) every 4 sec</td></tr>
<tr style="background:#f59e0b30"><td><strong>Emission Probability</strong></td><td>P(GPS point | road segment)</td><td>How likely is this GPS reading if driver is on this road?</td></tr>
<tr style="background:#8b5cf620"><td><strong>Transition Probability</strong></td><td>P(road_i → road_j)</td><td>How likely to go from Main St to 1st Ave?</td></tr>
<tr style="background:#ef444430"><td><strong>Viterbi Algorithm</strong></td><td>Find most likely road sequence</td><td>The actual path the driver took</td></tr>
</table>

### The Math (Simplified)

```
Emission Probability:
  P(GPS | road_segment) ∝ exp(-distance² / (2σ²))
  
  σ = GPS noise standard deviation (~10-25m in cities)
  distance = perpendicular distance from GPS point to road

Transition Probability:
  P(road_i → road_j) ∝ exp(-|route_dist - great_circle_dist|)
  
  If route distance ≈ straight-line distance → high probability
  If route distance >> straight-line distance → low probability (unlikely detour)

Viterbi: Find argmax P(road_sequence | GPS_sequence)
```

### Visual Example

```
GPS Points:     G1 -------- G2 -------- G3 -------- G4

Road A:    ═════════════════════════════════════
                                              \
Road B:    ─────────────────                   \═══════
                            \
Road C:                      ─────────────────────────

Without HMM: G3 is closest to Road B → WRONG (driver is on A→B junction)
With HMM: Considering the SEQUENCE, driver clearly went A → A → A → B
           Transition A→A→A→B is much more likely than A→A→B→B
```

### Pseudocode: Viterbi Map Matching

```python
def viterbi_map_match(gps_points, road_network):
    """
    Find most likely road sequence for GPS observations.
    Time complexity: O(T * S²) where T=timesteps, S=candidate roads
    """
    T = len(gps_points)
    
    # For each GPS point, find candidate road segments (within 50m)
    candidates = []
    for gps in gps_points:
        nearby_roads = road_network.find_within_radius(gps, radius=50)
        candidates.append(nearby_roads)
    
    # Initialize: first GPS point
    V = [{} for _ in range(T)]  # Viterbi table
    path = [{} for _ in range(T)]
    
    for road in candidates[0]:
        V[0][road] = emission_prob(gps_points[0], road)
        path[0][road] = [road]
    
    # Recurse: for each subsequent GPS point
    for t in range(1, T):
        for curr_road in candidates[t]:
            max_prob = -1
            best_prev = None
            
            for prev_road in candidates[t-1]:
                prob = (V[t-1][prev_road] 
                        * transition_prob(prev_road, curr_road)
                        * emission_prob(gps_points[t], curr_road))
                
                if prob > max_prob:
                    max_prob = prob
                    best_prev = prev_road
            
            V[t][curr_road] = max_prob
            path[t][curr_road] = path[t-1][best_prev] + [curr_road]
    
    # Find best final state
    best_final = max(V[T-1], key=V[T-1].get)
    return path[T-1][best_final]  # Most likely road sequence
```

> [!info] 🗣️ Interview Answer
> "Raw GPS has 5-50m error in cities due to multipath reflections off buildings. Uber uses a **Hidden Markov Model** where hidden states are road segments and observations are GPS pings. The **emission probability** measures how likely a GPS point is given a road (Gaussian based on perpendicular distance). The **transition probability** measures how likely a route change is (penalizes unrealistic detours). The **Viterbi algorithm** finds the most likely road sequence in O(T·S²) time. This gives accurate distance for fare calculation and correct road identity for navigation."

---

## 🎯 Dispatch System — DISCO

### Architecture Overview

```mermaid
flowchart TD
    A[Rider Request] --> B[Dispatch Service<br/>DISCO]
    B --> C[H3 Hex Lookup]
    C --> D[Candidate Drivers]
    D --> E[ETA Computation]
    D --> F[Supply-Demand Score]
    D --> G[Driver Preferences]
    E --> H[Ranking Engine]
    F --> H
    G --> H
    H --> I[Best Match]
    I --> J{Driver Accepts?}
    J -->|Yes| K[Trip Created]
    J -->|No/Timeout 15s| L[Next Best Driver]
    L --> J
```

### How DISCO Ranks Drivers

<table>
<tr><th>Factor</th><th>Weight</th><th>Why</th></tr>
<tr style="background:#22c55e20"><td><strong>ETA to Pickup</strong></td><td>Highest</td><td>Rider wants fastest pickup — #1 priority</td></tr>
<tr style="background:#3b82f620"><td><strong>Driver Rating</strong></td><td>Medium</td><td>Better experience for premium tiers</td></tr>
<tr style="background:#f59e0b30"><td><strong>Acceptance Rate</strong></td><td>Medium</td><td>Don't waste offers on drivers who decline</td></tr>
<tr style="background:#8b5cf620"><td><strong>Cancellation Rate</strong></td><td>Low-Medium</td><td>Penalize unreliable drivers</td></tr>
<tr style="background:#ef444430"><td><strong>Trip Direction</strong></td><td>Low</td><td>Driver heading toward rider is bonus</td></tr>
</table>

### Batch Matching vs Greedy Matching

> [!note] The Evolution of Dispatch
> **v1 — Greedy (2010-2014):** Match each request to closest driver immediately. Fast but globally suboptimal.
> 
> **v2 — Batch (2014+):** Collect requests in ~2 second windows. Solve a **bipartite matching** problem: minimize total ETA across ALL rider-driver pairs.
> 
> **Example:**
> ```
> Greedy:  Rider A → Driver 1 (3 min), Rider B → Driver 2 (8 min)  Total: 11 min
> Batch:   Rider A → Driver 2 (4 min), Rider B → Driver 1 (4 min)  Total: 8 min
> ```
> Batch matching uses the **Hungarian Algorithm** or auction-based algorithms to solve this optimization.

### Pseudocode: Batch Dispatch

```python
def batch_dispatch(pending_requests, available_drivers, window=2.0):
    """
    Collect requests over a time window, then solve optimal matching.
    Uses modified Hungarian Algorithm.
    """
    # Step 1: Build cost matrix (ETA from each driver to each rider)
    cost_matrix = []
    for rider in pending_requests:
        row = []
        for driver in available_drivers:
            eta = compute_road_eta(driver.location, rider.pickup)
            # Adjust for: driver rating, acceptance rate, heading direction
            adjusted_cost = eta * rating_factor(driver) * direction_bonus(driver, rider)
            row.append(adjusted_cost)
        cost_matrix.append(row)
    
    # Step 2: Solve assignment problem (minimize total cost)
    assignments = hungarian_algorithm(cost_matrix)
    
    # Step 3: Send offers
    for rider_idx, driver_idx in assignments:
        send_offer(
            driver=available_drivers[driver_idx],
            rider=pending_requests[rider_idx],
            timeout=15  # seconds to accept
        )
    
    return assignments
```

---

## 💰 Surge Pricing — Supply vs Demand

### How Surge Works

```
Normal:     Demand ████████      Supply ████████████   Surge: 1.0x
            (balanced — enough drivers)

Surge:      Demand ████████████████   Supply ████      Surge: 2.3x
            (NYE, rain, concert ending — not enough drivers)

Mega Surge: Demand █████████████████████  Supply ██   Surge: 5.0x+
            (extreme events)
```

### Surge Computation Per Hexagon

```python
def compute_surge(hex_id, time_window=5_minutes):
    """Compute surge multiplier for a hexagon"""
    # Count requests in this hex in last 5 min
    demand = count_requests(hex_id, time_window)
    
    # Count available drivers in this hex + neighbors
    supply = count_available_drivers(hex_id, k_ring=1)
    
    if supply == 0:
        return MAX_SURGE  # Cap at platform maximum
    
    ratio = demand / supply
    
    # Piecewise surge function
    if ratio <= 1.0:
        return 1.0  # No surge
    elif ratio <= 2.0:
        return 1.0 + (ratio - 1.0) * 0.5  # Gradual: 1.0x → 1.5x
    elif ratio <= 4.0:
        return 1.5 + (ratio - 2.0) * 0.75  # Steeper: 1.5x → 3.0x
    else:
        return min(ratio * 0.8, MAX_SURGE)  # Aggressive but capped
```

> [!info] 🗣️ Interview Answer
> "Surge pricing is computed **per H3 hexagon** in real-time. Every 1-2 minutes, Uber calculates the supply-demand ratio for each hex: demand = ride requests in last 5 min, supply = available drivers in hex + k-ring. When demand/supply > 1, a multiplier kicks in. This serves two purposes: (1) **demand reduction** — price-sensitive riders wait, and (2) **supply increase** — higher fares attract drivers from neighboring areas. The surge map creates a gradient that naturally redistributes supply."

---

## 🗄️ Schemaless — Uber's Custom Database

### Why Uber Built Their Own DB Layer

> [!warning] The Problem with MySQL at Scale
> - Uber operates in 72+ countries, thousands of cities
> - **Schema migrations** on billion-row tables → hours of downtime
> - Adding a single column to `trips` table → ALT TABLE takes forever
> - Different cities need different data (tuk-tuk ≠ luxury sedan)

### Schemaless Architecture

```mermaid
flowchart TD
    A[Application] --> B[Schemaless API]
    B --> C[Mezzanine<br/>Routing Layer]
    C --> D[MySQL Shard 1]
    C --> E[MySQL Shard 2]
    C --> F[MySQL Shard N]
    
    D --> G[Base Table]
    D --> H[Cell Table]
    
    style G fill:#3b82f620,stroke:#3b82f6
    style H fill:#22c55e20,stroke:#22c55e
```

### How Schemaless Works

<table>
<tr><th>Concept</th><th>Traditional MySQL</th><th>Uber Schemaless</th></tr>
<tr style="background:#ef444430"><td><strong>Schema</strong></td><td>Fixed columns, ALTER TABLE</td><td>Schema-free — store JSON blobs</td></tr>
<tr style="background:#22c55e20"><td><strong>Data Model</strong></td><td>Rows with typed columns</td><td>(RowKey, ColumnName, RefKey) → JSON blob</td></tr>
<tr style="background:#3b82f620"><td><strong>Versioning</strong></td><td>UPDATE overwrites</td><td>Append-only — every write is a new version</td></tr>
<tr style="background:#f59e0b30"><td><strong>Reads</strong></td><td>SELECT with WHERE</td><td>Get latest version of (RowKey, Column)</td></tr>
<tr style="background:#8b5cf620"><td><strong>Sharding</strong></td><td>Manual partitioning</td><td>Automatic by RowKey hash</td></tr>
</table>

### Data Model

```
Schemaless stores data as CELLS:

Cell = (RowKey, ColumnName, RefKey) → Value (JSON)

Example — Trip Data:
┌─────────────────────────────────────────────────────────┐
│ RowKey: "trip_abc123"                                   │
│ Column: "trip_info"                                     │
│ RefKey: 3  (version 3 — latest)                         │
│ Value:  {                                               │
│   "rider_id": "user_456",                               │
│   "driver_id": "driver_789",                            │
│   "pickup": {"lat": 37.77, "lng": -122.42},             │
│   "status": "completed",                                │
│   "fare_cents": 2350,                                   │
│   "surge_multiplier": 1.5,                              │
│   "city_specific": {                                    │
│     "payment_method": "cash",   // India-specific       │
│     "auto_type": "three_wheeler" // Not in US schema    │
│   }                                                     │
│ }                                                       │
└─────────────────────────────────────────────────────────┘
```

> [!info] 🗣️ Interview Answer
> "Uber Schemaless is a **schema-free database layer built on MySQL**. Data is stored as cells: (RowKey, ColumnName, RefKey) → JSON blob. It's append-only — every update creates a new version (RefKey increments), giving free audit trails. The key advantage: no ALTER TABLE migrations. Different cities can have different data fields in the same JSON column. It's sharded by RowKey hash across thousands of MySQL instances. This solved Uber's problem of needing schema flexibility at billion-row scale."

---

## 💍 Ringpop — Consistent Hashing for Services

### What is Ringpop?

> [!abstract] Definition
> **Ringpop** is Uber's open-source library for building cooperative, distributed systems. It provides:
> 1. **Consistent hash ring** — Route requests to the right server
> 2. **SWIM protocol** — Detect failed nodes quickly
> 3. **Forwarding** — If a request lands on the wrong node, forward it to the right one

### How It Works

```
        Node A
       /      \
      /        \
   Node F       Node B        ← Consistent Hash Ring
      \        /               Each node owns a range of hash keys
       \      /
   Node E --- Node C
         \  /
        Node D

Request for key "trip_123":
  hash("trip_123") = 0x7A3F → Falls in Node C's range
  Any node can receive it → forwards to Node C
```

### SWIM Protocol (Failure Detection)

```
Node A wants to check if Node C is alive:

1. A --[ping]--> C         (direct ping)
2. C --[ack]---> A         (C is alive!)

If C doesn't respond:
3. A --[ping-req]--> B     (ask B to check C)
4. B --[ping]--> C
5. If C still silent → A marks C as SUSPECT
6. After timeout → C is declared DEAD
7. C's hash range redistributed to neighbors
```

---

## 📨 Kafka Event Sourcing — The Immutable Trip Log

### Why Event Sourcing?

> [!note] CRUD vs Event Sourcing
> **Traditional CRUD:**
> ```
> UPDATE trips SET status = 'completed' WHERE id = 'abc123';
> -- Previous status LOST. When did it change? Who changed it? Unknown.
> ```
> 
> **Event Sourcing:**
> ```
> Events for trip_abc123:
>   t=0:  TRIP_REQUESTED  {rider: "user_456", pickup: ..., dropoff: ...}
>   t=3:  DRIVER_MATCHED  {driver: "driver_789", eta: 4_min}
>   t=5:  DRIVER_ARRIVED  {location: ..., wait_start: ...}
>   t=7:  TRIP_STARTED    {actual_pickup: ..., route: ...}
>   t=25: LOCATION_UPDATE {lat: 37.78, lng: -122.40}  (every 4 sec)
>   t=26: LOCATION_UPDATE {lat: 37.79, lng: -122.39}
>   ...
>   t=180: TRIP_COMPLETED  {actual_dropoff: ..., distance_miles: 3.2}
>   t=181: FARE_CALCULATED {base: 500, distance: 1200, time: 650, total: 2350}
>   t=182: PAYMENT_CHARGED {method: "card_***4242", amount: 2350}
>   t=183: RATING_GIVEN    {rider_rating: 5, driver_rating: 4}
> ```
> **Every state change is an immutable event. The current state = replay all events.**

### Uber's Kafka Architecture

```mermaid
flowchart LR
    A[Trip Service] --> K[Kafka Cluster]
    B[Driver Service] --> K
    C[Payment Service] --> K
    K --> D[Real-time Analytics<br/>Apache Flink]
    K --> E[Data Warehouse<br/>HDFS/Hive]
    K --> F[Fraud Detection<br/>ML Pipeline]
    K --> G[ETA Model<br/>Training]
    K --> H[Billing Service]
    
    style K fill:#f59e0b30,stroke:#f59e0b
```

### Scale Numbers

<table>
<tr><th>Metric</th><th>Number</th></tr>
<tr style="background:#ef444430"><td>Kafka Messages/day</td><td>Trillions</td></tr>
<tr style="background:#3b82f620"><td>Kafka Clusters</td><td>Multiple (per data center)</td></tr>
<tr style="background:#22c55e20"><td>Topics</td><td>Thousands</td></tr>
<tr style="background:#f59e0b30"><td>Consumer Groups</td><td>Hundreds of microservices</td></tr>
<tr style="background:#8b5cf620"><td>Retention</td><td>Days to weeks depending on topic</td></tr>
</table>

### Why Event Sourcing is Perfect for Uber

<table>
<tr><th>Benefit</th><th>How Uber Uses It</th></tr>
<tr style="background:#22c55e20"><td><strong>Audit Trail</strong></td><td>Dispute resolution: "Show me exactly what happened at 10:23 PM"</td></tr>
<tr style="background:#3b82f620"><td><strong>Replay</strong></td><td>Recalculate fares if pricing bug found — replay events with fixed logic</td></tr>
<tr style="background:#f59e0b30"><td><strong>Analytics</strong></td><td>Feed all events to data warehouse for demand forecasting</td></tr>
<tr style="background:#8b5cf620"><td><strong>Decoupling</strong></td><td>Payment service doesn't call trip service — both read from Kafka</td></tr>
<tr style="background:#ef444430"><td><strong>ML Training</strong></td><td>Historical events train ETA prediction, surge forecasting models</td></tr>
</table>

> [!info] 🗣️ Interview Answer
> "Uber uses **event sourcing through Kafka** — every trip state change (requested, matched, started, location update, completed, paid) is an immutable event. The current trip state is derived by replaying events. This gives: (1) complete audit trail for disputes, (2) ability to replay and recalculate fares, (3) decoupled microservices — payment and analytics consume from Kafka independently, (4) ML training data. Uber processes **trillions of Kafka messages daily** across thousands of topics."

---

## ⏱️ Real-Time ETA Computation

### The Challenge

> Computing ETA isn't just "distance / speed." It requires:
> - Current traffic conditions (real-time)
> - Historical traffic patterns (this road at 5 PM on Friday)
> - Road type (highway vs residential)
> - Turn penalties (left turns take longer)
> - Traffic signals, construction zones

### How Uber Computes ETA

```mermaid
flowchart TD
    A[Route Request] --> B[Graph-Based Routing]
    B --> C[Road Network Graph<br/>Nodes = Intersections<br/>Edges = Road Segments]
    C --> D[Edge Weights]
    D --> E[Real-time Traffic<br/>from Driver GPS]
    D --> F[Historical Patterns<br/>Day + Time]
    D --> G[Road Properties<br/>Type, Speed Limit, Lanes]
    E --> H[Weighted Shortest Path<br/>Modified Dijkstra / A*]
    F --> H
    G --> H
    H --> I[Base ETA]
    I --> J[ML Correction Model]
    J --> K[Final ETA]
    
    style J fill:#8b5cf620,stroke:#8b5cf6
```

### The ML Correction Layer

```python
# Base ETA from routing engine: 12 minutes
# But ML model knows:
#   - It's raining → +15% travel time
#   - It's Friday 5 PM → +20% congestion
#   - This area has construction → +3 min
#   - Similar trips last week: avg 16 min

features = {
    "base_eta": 12.0,
    "hour_of_day": 17,
    "day_of_week": 5,  # Friday
    "weather": "rain",
    "road_type": "urban_arterial",
    "historical_ratio": 1.33,  # actual/predicted for this route
    "current_traffic_speed": 22,  # km/h on this segment
}

corrected_eta = ml_model.predict(features)  # → 15.8 minutes
```

> [!info] 🗣️ Interview Answer
> "Uber's ETA uses a **three-layer approach**: (1) **Routing engine** — road network as a graph, use modified Dijkstra/A* with time-dependent edge weights. (2) **Edge weight computation** — combines real-time GPS speed from drivers on that road + historical patterns for this time/day + road properties. (3) **ML correction** — a gradient-boosted model adjusts for weather, events, construction, and systematic routing errors. The model is trained on millions of completed trips where we know the actual vs predicted ETA."

---

## 📍 Geofencing

### What is Geofencing?

> [!abstract] Definition
> A **geofence** is a virtual boundary around a real-world geographic area. Uber uses geofences for:
> - **Airport pickup zones** — Drivers must be in the airport queue
> - **City boundaries** — Different pricing, regulations per city
> - **Surge zones** — Fine-grained pricing regions
> - **Restricted areas** — Military bases, pedestrian zones
> - **Special event zones** — Concert venues, stadiums

### Implementation

```python
# Geofence stored as polygon (list of coordinates)
airport_pickup_zone = Polygon([
    (37.6213, -122.3790),
    (37.6195, -122.3810),
    (37.6180, -122.3785),
    (37.6198, -122.3765),
])

def is_in_geofence(point, polygon):
    """Ray casting algorithm — O(n) where n = polygon vertices"""
    # Cast a ray from point to infinity
    # Count intersections with polygon edges
    # Odd = inside, Even = outside
    intersections = 0
    n = len(polygon.vertices)
    
    for i in range(n):
        v1 = polygon.vertices[i]
        v2 = polygon.vertices[(i + 1) % n]
        
        if ray_intersects_segment(point, v1, v2):
            intersections += 1
    
    return intersections % 2 == 1  # Odd = inside
```

### Geofence Service at Scale

<table>
<tr><th>Challenge</th><th>Solution</th></tr>
<tr style="background:#22c55e20"><td>Millions of location updates/sec need geofence checks</td><td>Pre-compute H3 hex → geofence mapping. If hex is fully inside geofence, skip polygon check.</td></tr>
<tr style="background:#3b82f620"><td>Geofences overlap</td><td>Hierarchical checking: city → zone → special area</td></tr>
<tr style="background:#f59e0b30"><td>Geofences change (events, construction)</td><td>Dynamic geofence service with real-time updates</td></tr>
</table>

---

## 🏗️ Overall Uber Architecture

```mermaid
flowchart TD
    subgraph Client
        R[Rider App]
        D[Driver App]
    end
    
    subgraph Edge["Edge Layer"]
        LB[Load Balancer]
        AG[API Gateway<br/>Auth + Rate Limit]
    end
    
    subgraph Core["Core Services"]
        DISCO[Dispatch Service<br/>DISCO]
        TS[Trip Service]
        DS[Driver Service]
        PS[Payment Service]
        PR[Pricing Service<br/>Surge]
        ETA[ETA Service]
        MM[Map Matching<br/>HMM]
    end
    
    subgraph Data["Data Layer"]
        SL[Schemaless<br/>MySQL]
        RD[Redis<br/>Driver Locations]
        H3[H3 Index<br/>Hex → Drivers]
        KF[Kafka<br/>Event Bus]
    end
    
    subgraph Analytics["Analytics"]
        FL[Apache Flink<br/>Real-time]
        SP[Apache Spark<br/>Batch]
        ML[ML Models<br/>ETA + Surge]
    end
    
    R --> LB
    D --> LB
    LB --> AG
    AG --> DISCO
    AG --> TS
    AG --> PS
    DISCO --> H3
    DISCO --> ETA
    D -->|GPS every 4s| MM
    MM --> H3
    TS --> SL
    TS --> KF
    PS --> KF
    KF --> FL
    KF --> SP
    FL --> ML
    
    style KF fill:#f59e0b30,stroke:#f59e0b
    style SL fill:#3b82f620,stroke:#3b82f6
    style DISCO fill:#22c55e20,stroke:#22c55e
```

---

## 🤔 Interview Q&A — Deep Cuts

> [!question] Q1: Why did Uber choose hexagons over geohashes?
> > [!success] Answer
> > Geohashes use rectangles — neighbors can be very different sizes, and edge/corner neighbors have different distances. H3 hexagons give **uniform neighbor distance**, no edge effects at boundaries, and 6 neighbors per cell (vs 8 for squares, where 4 are diagonal with 1.41x distance). H3 also supports multi-resolution: parent-child relationships between hex levels for hierarchical queries.

> [!question] Q2: How does Uber handle driver location updates at millions/sec?
> > [!success] Answer
> > Driver apps send (lat, lng, timestamp, heading, speed) every 4 seconds via UDP-like protocol to keep it lightweight. These hit a **location service** that: (1) runs HMM map matching, (2) updates the H3 index (remove from old hex, add to new), (3) publishes to Kafka for analytics. The H3 index is in-memory (Redis or custom store) for O(1) lookup speed. Only latest position is kept hot — historical positions go to Kafka.

> [!question] Q3: What happens if the dispatch system goes down?
> > [!success] Answer
> > Ringpop provides consistent hashing with automatic failover. If a dispatch node dies, the SWIM protocol detects it within seconds, and its hash range is redistributed. In-flight requests retry to the next node. Uber also has **multi-datacenter redundancy** — if an entire DC fails, DNS-based failover routes to the secondary DC. Trip state is replicated via Kafka, so the secondary DC can reconstruct ongoing trips.

> [!question] Q4: How is fare calculated for a completed trip?
> > [!success] Answer
> > Events are replayed: (1) Map-match all GPS points to roads using HMM → get actual route. (2) Compute distance along matched road segments. (3) Compute time (trip_completed - trip_started - stops). (4) Apply pricing: `fare = base + (distance × per_km) + (time × per_min) + surge_multiplier + tolls + booking_fee`. (5) Compare with upfront price (if quoted) — Uber shows upfront price but charges route-based if significantly different.

> [!question] Q5: How does Uber handle "no drivers available" gracefully?
> > [!success] Answer
> > The dispatch system expands the k-ring search (k=1 → k=2 → k=3). If still no drivers after max expansion, it checks nearby hexagons for "finishing soon" drivers (ETA for current trip completion). If truly no drivers, it shows the message and can optionally start surge pricing to attract supply. It also publishes a "demand_unmet" event to Kafka for analytics and future supply positioning.

---

## ✅ Self-Test Checklist

- [ ] Can I explain why hexagons > squares for spatial indexing?
- [ ] Can I describe H3 resolution levels and what resolution Uber uses for matching?
- [ ] Can I walk through the k-ring neighbor lookup algorithm?
- [ ] Can I explain HMM map matching (states, observations, emission, transition)?
- [ ] Can I describe the Viterbi algorithm at a high level?
- [ ] Can I explain batch dispatch vs greedy dispatch with an example?
- [ ] Can I describe how surge pricing is computed per hexagon?
- [ ] Can I explain Schemaless (cell model, append-only, why no ALTER TABLE)?
- [ ] Can I explain Ringpop and SWIM protocol?
- [ ] Can I describe event sourcing and why it's better than CRUD for Uber?
- [ ] Can I explain the 3-layer ETA computation approach?
- [ ] Can I draw the overall Uber architecture from memory?

---

> [!success] 🏆 If You Can Explain All This
> You know more about Uber's architecture than most senior engineers interviewing you. The H3 + HMM + Event Sourcing combo is a **killer answer** that shows you understand real-world systems, not just textbook patterns.

---

*Next: [[09-Netflix-Architecture-Deep-Dive]] →*
