# 🗺️ Types of DP — The Skill Tree

> *Every hunter has a class. Every DP problem has a type.*
> *Learn the types → instantly know HOW to approach any new problem.*

---

## 🌳 The DP Skill Tree

```mermaid
graph TD
    ROOT["🧠 DYNAMIC PROGRAMMING"]
    
    L["📏 Linear 1D"]
    G["🗺️ Grid 2D"]
    K["🎒 Knapsack<br/>Pick / Not Pick"]
    S["📜 String DP"]
    ST["📈 Stock DP<br/>State Machine"]
    LIS["📊 LIS"]
    MCM["🔨 MCM /<br/>Interval DP"]
    
    ROOT --> L
    ROOT --> G
    ROOT --> K
    ROOT --> S
    ROOT --> ST
    ROOT --> LIS
    ROOT --> MCM
    
    style ROOT fill:#7950f2,color:#fff
    style L fill:#ff6b6b,color:#fff
    style G fill:#ff922b,color:#fff
    style K fill:#ffd43b,color:#333
    style S fill:#51cf66,color:#fff
    style ST fill:#339af0,color:#fff
    style LIS fill:#e599f7,color:#333
    style MCM fill:#20c997,color:#fff
```

---

## 📏 Type 1: Linear DP (1D)

> *Think: Walking through a dungeon corridor — one step at a time*

| Attribute | Detail |
|-----------|--------|
| **Pattern** | Process elements left → right (or right → left) |
| **State** | `dp[i]` = answer considering elements 0 to i |
| **Think** | "At position i, what are my choices?" |

> [!example]- Problems in this category
> | Problem | What `dp[i]` means |
> |---------|-------------------|
> | Climbing Stairs | Ways to reach step i |
> | Frog Jump | Min energy to reach stone i |
> | Frog Jump K | Min energy to reach stone i (K possible jumps) |
> | Max Sum Non-Adjacent | Max sum using elements 0..i (no adjacent) |
> | House Robber | Max money robbing houses 0..i |

---

## 🗺️ Type 2: Grid DP (2D)

> *Think: Navigating a dungeon GRID — choose right or down at each cell*

| Attribute | Detail |
|-----------|--------|
| **Pattern** | Move through a 2D grid (usually right/down) |
| **State** | `dp[i][j]` = answer for reaching cell (i, j) |
| **Think** | "How did I get to cell (i, j)?" |

> [!example]- Problems in this category
> | Problem | What `dp[i][j]` means |
> |---------|----------------------|
> | Grid Unique Paths | # of ways to reach (i, j) |
> | Unique Paths II | # of ways to reach (i, j) with obstacles |
> | Min Falling Path Sum | Min sum path ending at (i, j) |
> | Triangle | Min path sum reaching position (i, j) |
> | Cherry Pickup II | Max cherries, robots at (i, j1) and (i, j2) |

---

## 🎒 Type 3: Knapsack (Pick or Not Pick)

> *Think: "Do I take this treasure or leave it?" — like Nami choosing which loot to grab* 🏴‍☠️

| Attribute | Detail |
|-----------|--------|
| **Pattern** | For each item: TAKE or SKIP |
| **State** | `dp[i][capacity]` = best answer using items 0..i with remaining capacity |
| **Think** | "Pick this item or leave it?" |

> [!info] Two sub-types
> - **0/1 Knapsack:** Each item used **at most once** (pick once or skip)
> - **Unbounded Knapsack:** Each item can be used **unlimited times**

> [!example]- Problems in this category
> | Problem | Sub-type |
> |---------|----------|
> | Subset Sum = Target | 0/1 (possible?) |
> | Partition Equal Subset | 0/1 |
> | Partition Min Difference | 0/1 |
> | Count Subsets with Sum K | 0/1 (count) |
> | Count Partitions w/ Diff | 0/1 (count) |
> | 0/1 Knapsack | Classic 0/1 |
> | Minimum Coins | Unbounded |
> | Target Sum | 0/1 (count) |
> | Coin Change II | Unbounded (count) |
> | Unbounded Knapsack | Classic Unbounded |
> | Rod Cutting | Unbounded |

---

## 📜 Type 4: String DP

> *Think: Two scrolls side by side. Compare character by character.* 📜↔️📜

| Attribute | Detail |
|-----------|--------|
| **Pattern** | Two strings, build a 2D grid: rows = A, cols = B |
| **State** | `dp[i][j]` = answer for first i chars of A and first j chars of B |
| **Think** | "Do the current characters match? What if they don't?" |

> [!tip] 🔑 Master LCS, and 5+ problems become easy!
> LCS (Longest Common Subsequence) is the "parent jutsu" of this family.

> [!example]- Problems in this category
> | Problem | Key Idea |
> |---------|----------|
> | Longest Common Subsequence | Match → +1, else → skip one char |
> | Longest Common Substring | Match → +1, else → reset to 0 |
> | Longest Palindromic Subseq | LCS(string, reverse(string)) |
> | Min Insertions Palindrome | n - LPS length |
> | Min Insert/Delete A→B | Uses LCS |
> | Shortest Common Superseq | Built from LCS |
> | Distinct Subsequences | Count ways to form B from A |
> | Edit Distance | Insert / Delete / Replace |
> | Wildcard Matching | ? and * pattern matching |

---

## 📈 Type 5: Stock DP (State Machine)

> *Think: You're a trader in a dungeon marketplace. Each day: BUY, SELL, or WAIT.*

| Attribute | Detail |
|-----------|--------|
| **Pattern** | On each day, choose an action based on current state |
| **State** | `dp[day][holding_stock?]` (and maybe transaction count) |
| **Think** | "Am I holding a stock or not? What can I do today?" |

```
State Machine:
                    buy
    ┌────────┐  ──────────►  ┌────────┐
    │  FREE  │               │HOLDING │
    │  (can  │  ◄──────────  │ (must  │
    │  buy)  │     sell      │  sell) │
    └────────┘               └────────┘
       │ ▲                      │ ▲
       └─┘ wait                 └─┘ wait
```

> [!example]- Problems in this category
> | Problem | Constraint |
> |---------|-----------|
> | Buy & Sell I | 1 transaction max |
> | Buy & Sell II | Unlimited transactions |
> | Buy & Sell III | At most 2 transactions |
> | Buy & Sell IV | At most K transactions |
> | Buy & Sell w/ Fee | Fee per transaction |

---

## 📊 Type 6: LIS (Longest Increasing Subsequence)

> *Think: Finding the longest "power level increase streak" in a sequence*

| Attribute | Detail |
|-----------|--------|
| **Pattern** | Find ordered subsequences |
| **State** | `dp[i]` = length of LIS **ending at** index i |
| **Think** | "What's the best I can build ending HERE?" |

> [!example]- Problems in this category
> | Problem | Twist |
> |---------|-------|
> | LIS | Classic — O(n²) and O(n log n) |
> | Print LIS | Backtrack to find the sequence |
> | Largest Divisible Subset | `a[j] % a[i] == 0` instead of `<` |
> | Longest String Chain | Insert one char instead of `<` |
> | Longest Bitonic Subseq | LIS from left + LIS from right |
> | Number of LIS | Count all max-length subsequences |

---

## 🔨 Type 7: MCM / Interval DP

> *Think: "Where should I cut?" — like choosing where to slice a chakra rod* 🗡️

| Attribute | Detail |
|-----------|--------|
| **Pattern** | Try every possible split point in a range |
| **State** | `dp[i][j]` = optimal answer for the range [i, j] |
| **Think** | "If I split at position k, what happens to left and right?" |

> [!abstract] The Template
> ```
> for length = 1 to n:
>     for i = 0 to n-length:
>         j = i + length
>         for k = i to j:          // try ALL split points
>             dp[i][j] = best(dp[i][k] + dp[k][j] + cost)
> ```

> [!example]- Problems in this category
> | Problem | What you're splitting |
> |---------|---------------------|
> | Matrix Chain Multiplication | Where to multiply matrices |
> | Min Cost to Cut Stick | Where to make cuts |
> | Burst Balloons | Which balloon to burst last |
> | Palindrome Partitioning II | Where to cut string |

---

## 🗂️ Your Syllabus → Category Map

> [!info] Quick Reference: What category is each problem?

| # | Problem | Category | Icon |
|:---:|---------|----------|:---:|
| 1 | Climbing Stairs | 1D Linear | 📏 |
| 2 | Frog Jump | 1D Linear | 📏 |
| 3 | Frog Jump K | 1D Linear | 📏 |
| 4 | Max Sum Non-Adjacent | 1D Linear | 📏 |
| 5 | House Robber | 1D Linear | 📏 |
| 6 | Ninja's Training | 2D DP | 🗺️ |
| 7-8 | Unique Paths I & II | Grid DP | 🗺️ |
| 9 | Min Falling Path | Grid DP | 🗺️ |
| 10 | Triangle | Grid DP | 🗺️ |
| 11 | Cherry Pickup II | Grid DP (3D!) | 🗺️ |
| 12-16 | Stock I–IV + Fee | Stock DP | 📈 |
| 17-27 | All Knapsack problems | Knapsack | 🎒 |
| 28-33 | LIS family | LIS DP | 📊 |
| 34-42 | String problems | String DP | 📜 |
| 43-46 | MCM problems | Interval DP | 🔨 |

---

## 🌊 How Topics Flow Into Each Other

```mermaid
graph TD
    A["📏 1D DP<br/>(foundation)"] --> B["🗺️ 2D DP<br/>(add a dimension)"]
    B --> C["🗺️ Grid DP<br/>(2D on grids)"]
    A --> D["🎒 Knapsack<br/>(pick / not pick)"]
    D --> D1["0/1 Knapsack"]
    D --> D2["Unbounded Knapsack"]
    A --> E["📊 LIS<br/>(ordering)"]
    A --> F["📈 Stock DP<br/>(state machine)"]
    A --> G["📜 String DP<br/>(2D on strings)"]
    G --> G1["LCS Family"]
    A --> H["🔨 MCM / Interval<br/>(final boss)"]
    
    style A fill:#ff6b6b,color:#fff
    style H fill:#7950f2,color:#fff
```

---

**← [[02-DP-Thought-Framework]] | Next: [[04-Is-This-DP-Practice]] →**

---
#dp #mental-map #categories #overview #reference
