# 📏 Array Sizing, Initialization & Base Cases

> *"Prepare your equipment before entering the dungeon."* 🗡️  
> *Get the array size wrong, and your code crashes. Get the init wrong, and your answer is garbage.*

---

## 📦 Part 1: Array Sizing — "How Big is My Inventory?"

> [!abstract] The Simple Rule
> **dp array size = range of your state + 1**
> 
> State `i` goes from `0` to `n`? → You need `dp[n + 1]`  
> State `i` goes from `0` to `n-1`? → You need `dp[n]`

### Why `n+1` and not `n`?

```c
// If n = 5, I need cells: dp[0], dp[1], dp[2], dp[3], dp[4], dp[5]
// That's 6 cells → dp[n + 1] = dp[6]

int dp[n + 1];   // ✅ indices 0 to n → n+1 elements
int dp[n];       // ❌ only indices 0 to n-1 → dp[n] is out of bounds!
```

> [!tip] Common Sizing Patterns
> 
> | Problem Type | State Range | Array Size |
> |-------------|:-----------:|:----------:|
> | Climbing n stairs | 0 to n | `dp[n+1]` |
> | Array of size n (0-indexed) | 0 to n-1 | `dp[n]` |
> | Two strings length m, n | (0..m) × (0..n) | `dp[m+1][n+1]` |
> | Knapsack capacity W | (0..n) × (0..W) | `dp[n+1][W+1]` |
> | Grid m × n | (0..m-1) × (0..n-1) | `dp[m][n]` |

---

### 0-Indexed vs 1-Indexed

> [!info] Two styles — both are valid. Choose one and stick with it.
> 
> **0-Indexed** (most common):
> ```
> dp[0] dp[1] dp[2] dp[3] dp[4]    → size = n = 5
>   ↑                         ↑
> first                     last
> ```
> 
> **1-Indexed** (cleaner for strings/knapsack):
> ```
> dp[0] dp[1] dp[2] dp[3] dp[4] dp[5]  → size = n+1 = 6
>   ↑                               ↑
> base                             last
> case!
> ```
> 
> **When to use 1-indexed?**
> - String DP (LCS, Edit Distance) — `dp[0]` = "empty string"
> - Knapsack — `dp[0][W]` = "no items, W capacity"

---

## 🎨 Part 2: Initialization — "What Color is the Empty Canvas?"

> *"Setting up your DP table wrong is like Zoro starting a fight facing the wrong direction."* 🗡️😅

### Memoization: Always `-1`

```c
int memo[1001];
memset(memo, -1, sizeof(memo));  // -1 = "not yet computed"

// In the function:
if (memo[i] != -1) return memo[i];  // "Have I been here before?"
```

> [!warning] When `-1` doesn't work
> If the answer CAN legitimately be -1 (negative values possible), use a different sentinel:
> ```c
> #define NOT_COMPUTED -1000000007  // something no real answer would ever be
> ```

### Tabulation: Depends on Problem Type!

> [!danger] THIS IS WHERE BEGINNERS MESS UP THE MOST!

> [!info] The Init Cheat Sheet
> 
> | Problem Asks For... | Initialize dp[] to | Why |
> |:---:|:---:|------|
> | 🔢 **Count ways** | `0` | 0 ways initially |
> | ⬇️ **Minimum** | `INF` (like `1e9`) | So any real value beats it in `min()` |
> | ⬆️ **Maximum** | `-INF` or `0` | So any real value beats it in `max()` |
> | ✅ **Is possible?** | `false` | Assume impossible until proven |
> | ➕ **Sum** | `0` | Sum starts at 0 |

> [!example]- 🔍 Why INF? (click to understand)
> 
> **Problem:** "Find minimum cost to reach step n"
> 
> ```c
> // ❌ WRONG: init to 0
> dp[i] = 0;
> dp[i] = min(dp[i], dp[i-1] + cost[i]);
> // min(0, anything) = 0 always! Answer is always 0. 💀
> 
> // ✅ CORRECT: init to INF
> dp[i] = 1000000000;  // INF
> dp[i] = min(dp[i], dp[i-1] + cost[i]);
> // min(INF, real_value) = real_value ✓
> ```
> 
> Same logic for maximum — init to 0 or -INF so real values beat it in `max()`.

---

### ☠️ The INT_MAX Overflow TRAP!

> [!danger] THE MOST COMMON RUNTIME BUG IN DP!
> 
> ```c
> // ❌ DEADLY: INT_MAX + ANYTHING = OVERFLOW = UNDEFINED BEHAVIOR
> dp[i] = min(dp[i], dp[i-1] + cost[i]);
> // If dp[i-1] = INT_MAX → INT_MAX + cost[i] → 💣 OVERFLOW!
> 
> // ✅ SAFE Option 1: Guard the addition
> if (dp[i-1] != INT_MAX) {
>     dp[i] = min(dp[i], dp[i-1] + cost[i]);
> }
> 
> // ✅ SAFE Option 2: Use a big-but-safe value
> #define INF 1000000000  // 1e9, safe to add values up to ~1e9
> ```
> 
> **Rule:** Use `1e9` or `1000000007` as INF — they're big enough to "lose" in `min()` but small enough to not overflow when added to.

---

## 🏁 Part 3: Base Cases — "The Foundation Stones"

> *"Every jutsu starts with a hand sign. Every DP table starts with base cases."*

> [!abstract] How to Find Base Cases
> Ask yourself:
> 1. "What happens when the index is **0**?"
> 2. "What happens when the input is **empty**?"
> 3. "What happens at the **boundary/edge**?"

### Common Base Case Patterns

> [!example] Pattern A: Single Element
> ```c
> dp[0] = arr[0];  // "Answer for just the first element = the element itself"
> ```

> [!example] Pattern B: Zero / Empty State
> ```c
> dp[0] = 1;   // "1 way to stay at step 0 = do nothing"
> dp[0] = 0;   // "0 cost to reach start = already there"
> ```

> [!example] Pattern C: First Row / Column (2D Grid)
> ```c
> // First row: can only be reached from the LEFT
> for (int j = 0; j < n; j++) dp[0][j] = 1;
> 
> // First column: can only be reached from ABOVE
> for (int i = 0; i < m; i++) dp[i][0] = 1;
> ```

> [!example] Pattern D: Empty String (String DP)
> ```c
> // If either string is empty, LCS length = 0
> for (int i = 0; i <= m; i++) dp[i][0] = 0;  // string B empty
> for (int j = 0; j <= n; j++) dp[0][j] = 0;  // string A empty
> ```

> [!example] Pattern E: No Items (Knapsack)
> ```c
> // 0 items selected → can't achieve any target
> for (int w = 0; w <= W; w++) dp[0][w] = 0;
> ```

---

## 📋 Part 4: The Pre-Flight Checklist

> [!tip] Run through this BEFORE writing code every single time
> 
> ```
> □ Array size matches state range? (+1 if needed?)
> □ Default init value correct?
>     Count → 0  |  Min → INF  |  Max → 0/-INF  |  Bool → false
> □ Base cases filled?
>     dp[0] correct?  First row/col correct?
> □ No INT_MAX overflow risk? (use 1e9 instead)
> □ No out-of-bounds? (i-1 when i=0? i+1 when i=n?)
> ```

---

## 🎯 Quick Reference Card

> [!abstract] Stick this on your wall
> 
> ```
> ┌────────────────────────────────────────────┐
> │  MEMO INIT:    memset(memo, -1, sizeof)    │
> │                                             │
> │  TABULATION INIT:                           │
> │    Count? → 0         Min?  → INF (1e9)    │
> │    Max?   → 0/-INF    Bool? → false        │
> │                                             │
> │  ARRAY SIZE:                                │
> │    States 0..n   → dp[n+1]                 │
> │    States 0..n-1 → dp[n]                   │
> │    2D: dp[m+1][n+1] (1-indexed)            │
> │    2D: dp[m][n]     (0-indexed)            │
> │                                             │
> │  ⚠️ OVERFLOW GUARD:                        │
> │    Use 1e9 not INT_MAX                     │
> │    Or: if(dp[x] != INF) then add           │
> └────────────────────────────────────────────┘
> ```

---

**← [[07-Recursion-to-Tabulation-Conversion]] | Next: [[09-Space-Optimization-Guide]] →**

---
#dp #initialization #array-size #base-cases #INT_MAX #fundamentals #critical
