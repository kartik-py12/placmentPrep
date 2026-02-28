# 🧭 Pattern Recognition — The Superpower for OA

> [!quote] "You don't solve problems. You **recognize** them."

The #1 skill for an OA isn't knowing algorithms — it's **seeing a problem and instantly mapping it to a pattern you've solved before**. Let's build that skill.

---

## 🧠 The 5-Second Pattern Detection Framework

When you read a problem, ask these questions **in order**:

```mermaid
flowchart TD
    A["Read Problem"] --> B{"Subarray / Substring?"}
    B -->|Yes| C{"Sum/Product constraint?"}
    B -->|No| D{"Sorted input or need sorting?"}
    
    C -->|"Fixed window size"| E["🪟 Fixed Sliding Window"]
    C -->|"Variable condition"| F["🪟 Variable Sliding Window"]
    C -->|"Sum = exact K"| G["➕ Prefix Sum + HashMap"]
    
    D -->|"Pair/triplet finding"| H["👆 Two Pointers"]
    D -->|"Merge overlapping"| I["📏 Interval Merging"]
    D -->|No| J{"Optimization? Min/Max?"}
    
    J -->|"Local choice = global best"| K["🤑 Greedy"]
    J -->|"Overlapping subproblems"| L["📈 DP"]
    J -->|No| M{"Grid / Graph?"}
    
    M -->|"Connected components"| N["🏝️ BFS/DFS"]
    M -->|"Shortest path"| O["📍 BFS / Dijkstra"]
    M -->|"Dependencies"| P["🔄 Topological Sort"]
    
    style E fill:#22c55e,color:#000
    style F fill:#22c55e,color:#000
    style G fill:#3b82f6,color:#fff
    style H fill:#eab308,color:#000
    style I fill:#a855f7,color:#fff
    style K fill:#ef4444,color:#fff
    style L fill:#f97316,color:#000
    style N fill:#06b6d4,color:#000
    style O fill:#06b6d4,color:#000
    style P fill:#06b6d4,color:#000
```

---

## 🎯 Keyword → Pattern Cheat Table

> [!tip] **Bookmark this.** When you see these keywords in a problem, your brain should auto-fire the pattern.

| 🔑 Keywords in Problem | 🎯 Pattern | 📝 Example |
|------------------------|-----------|-----------|
| "subarray", "contiguous", "window" | **Sliding Window** | LC 713, LC 209 |
| "subarray sum equals K" | **Prefix Sum + HashMap** | LC 560 |
| "pair", "sorted array", "two elements" | **Two Pointers** | LC 167, LC 15 |
| "minimum operations to sort" | **Greedy (process from end)** | LC 2366 |
| "minimum jumps", "reach end" | **Greedy (interval jump)** | LC 45 |
| "longest increasing/decreasing" | **DP (LIS)** | LC 300 |
| "number of ways", "count paths" | **DP** | LC 62, LC 322 |
| "connected components", "island" | **BFS/DFS** | LC 200 |
| "grid traversal", "shortest path" | **BFS** | LC 994 |
| "merge intervals", "overlapping" | **Sort + Merge** | LC 56 |
| "parentheses", "balanced" | **Stack** | LC 20, LC 761 |
| "top K", "Kth largest" | **Heap / Quick Select** | LC 215 |
| "duplicate", "frequency" | **HashMap** | LC 217 |

---

## 🔄 Pattern Similarity Map

> [!info] Problems that **look** different but use the **same** pattern

### 🪟 Sliding Window Family
```
LC 713 (Product < K)  ←→  LC 209 (Min size subarray sum)  ←→  LC 3 (Longest substring no repeat)
        ↓ Same Core Logic ↓
   "Expand right, shrink left when condition breaks"
```

### 👆 Two Pointer Family
```
LC 167 (Two Sum Sorted)  ←→  LC 15 (3Sum)  ←→  LC 11 (Container Water)
        ↓ Same Core Logic ↓
   "Left + Right pointers, move the one that improves answer"
```

### 🤑 Greedy "Process from Back" Family
```
LC 2366 (Min Replacements to Sort)  ←→  LC 45 (Jump Game II)
        ↓ Same Core Logic ↓
   "Last element is fixed. Work backwards, make locally optimal choice."
```

---

## 🧪 5-Step Problem Solving Protocol (USE THIS TOMORROW)

> [!danger] Follow this EVERY time you open a coding question

```
Step 1: READ — Read problem twice. Underline constraints.
         ↓
Step 2: PATTERN — Match keywords to pattern table above.
         ↓
Step 3: DRY RUN — Small example (size 3-5). Trace by hand.
         ↓
Step 4: CODE — Write the template, then customize.
         ↓
Step 5: EDGE — Test: empty array, single element, all same, sorted, reverse sorted.
```

> [!example] **Example: "Find number of subarrays with product less than K"**
> 1. READ → "subarray", "product", "less than K"
> 2. PATTERN → **subarray** + **condition** = Sliding Window!
> 3. DRY RUN → `[10, 5, 2, 6]`, K=100 → expand right, shrink when product ≥ K
> 4. CODE → Use sliding window template
> 5. EDGE → K ≤ 1? Return 0 (product of positive nums always ≥ 1)

---

## 🎓 The Intuition Builder Framework

> [!abstract] How to build intuition that transfers to NEW problems

### Rule 1: Ask "What changes when I add one more element?"
- If answer depends only on **recent window** → Sliding Window
- If answer depends on **all previous elements** → Prefix Sum / DP
- If answer depends on **sorted order** → Sort + Two Pointers

### Rule 2: Ask "Can I make a local decision without hurting future?"
- **YES** → Greedy (e.g., always split as evenly as possible)
- **NO** → DP (need to try all options)

### Rule 3: Ask "Does the problem have a graph structure?"
- **Grid with 0/1** → BFS/DFS
- **Dependencies between tasks** → Topological Sort
- **Shortest weighted path** → Dijkstra

---

> [!success] **Mental Model Loaded. Now go to specific patterns →**
> - [[01-Sliding-Window]] — Your most likely Easy question pattern
> - [[04-Greedy]] — Your most likely Hard question pattern
> - [[08-PYQ-Solutions]] — Exact past questions with solutions

#pattern-recognition #dsa #intuition
