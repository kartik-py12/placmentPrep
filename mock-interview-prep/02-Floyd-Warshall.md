# 🛤️ Floyd-Warshall — Learning Journey

> [!quote] 🎯 We'll start from a problem you've definitely had, build the simple idea, and then discover why Floyd-Warshall is secretly a DP algorithm in disguise.

---

## Chapter 1: The Problem You Already Know

You're planning a road trip. You have a map with cities and direct roads between them (with distances). You want to know:

> **"What's the shortest drive between EVERY pair of cities?"**

Not just A→B, but also A→C, B→D, C→A, ... every possible pair.

```mermaid
graph LR
    A((Delhi)) -->|4| B((Mumbai))
    A -->|11| C((Kolkata))
    B -->|2| C
    C -->|3| A
    B -->|8| D((Chennai))
    C -->|5| D
```

> [!question]- 🤔 **Your first instinct?**
> "Run Dijkstra from every city!" That works — but Floyd-Warshall is simpler to code (just 5 lines of logic!) and handles **negative edges** too. Plus, for dense graphs, it's actually competitive.

---

## Chapter 2: The Middleman Idea 💡

Here's the entire algorithm in ONE sentence:

> **For every pair of cities (A, B), check if going through some middleman city M makes the trip shorter.**

That's it. That's Floyd-Warshall.

> [!example] **The middleman at work**
> 
> Direct route: Delhi → Kolkata costs **11**
> 
> But what if we go through Mumbai?
> Delhi → Mumbai (4) + Mumbai → Kolkata (2) = **6** 
> 
> That's shorter! Mumbai is a useful middleman! ✅

> [!question]- 🤔 **But there are many possible middlemen... how do we try them all?**
> We add middlemen **one at a time**. First, try using ONLY city 0 as middleman. Then allow cities 0 AND 1. Then 0, 1, AND 2... and so on. Each round, we check if the new middleman helps.

---

## Chapter 3: Building It Up — The DP You Didn't See Coming

This is where it gets beautiful. Floyd-Warshall is actually **dynamic programming**.

### The State

> `dp[k][i][j]` = shortest path from city `i` to city `j`, where you're **only allowed to use cities {0, 1, ..., k} as middlemen** (intermediaries along the way)

### The Transition

When we add city `k` as a potential middleman, for every pair (i, j) we ask:

> *"Is it better to go i→j WITHOUT using k? Or to go i→**k**→j (using k as a pit-stop)?"*

```
dp[k][i][j] = min(
    dp[k-1][i][j],              ← don't use city k
    dp[k-1][i][k] + dp[k-1][k][j]   ← go through city k
)
```

> [!question]- 🤔 **Wait, this is 3D... isn't that expensive?**
> Here's the elegant trick — **we can drop the `k` dimension!** 
> 
> Why? Think about it: `dp[k][i][k]` = shortest path from i to k using middlemen {0..k}. But using k as a middleman to reach k doesn't help (you're already there!). So `dp[k][i][k] = dp[k-1][i][k]`.
> 
> This means when we compute the k-th round, the values we read for `dp[?][i][k]` and `dp[?][k][j]` are the same whether we use the old or new array. **We can safely update in place with just a 2D array!**
> 
> That's why the code is so tiny — just `dist[i][j]`, no 3D array needed.

---

## Chapter 4: Watch It Work 🎬

Let's trace through a concrete example:

```mermaid
graph LR
    0((0)) -->|3| 1((1))
    0 -->|8| 2((2))
    1 -->|2| 2
    2 -->|1| 1
```

**Initial distance matrix** (direct edges only, ∞ = no direct road):

|  | →0 | →1 | →2 |
|--|---|---|---|
| **0→** | 0 | 3 | 8 |
| **1→** | ∞ | 0 | 2 |
| **2→** | ∞ | 1 | 0 |

> [!example]- 🔄 **Round k=0: Try city 0 as middleman (click to expand)**
> 
> For every pair (i,j), check: is `dist[i][0] + dist[0][j] < dist[i][j]`?
> 
> - dist[1][2]: min(2, dist[1][0]+dist[0][2]) = min(2, ∞+8) = **2** (no change)
> - dist[2][1]: min(1, dist[2][0]+dist[0][1]) = min(1, ∞+3) = **1** (no change)
> 
> Nobody can even reach city 0, so city 0 is useless as middleman. No changes!

> [!example]- 🔄 **Round k=1: Try city 1 as middleman**
> 
> Now check if routing through city 1 helps anyone:
> 
> - **dist[0][2]**: min(8, dist[0][1]+dist[1][2]) = min(8, 3+2) = **5** ← UPDATED! 🎉
>   - *Going 0→1→2 (cost 5) is cheaper than 0→2 directly (cost 8)*
> - dist[2][0]: min(∞, dist[2][1]+dist[1][0]) = min(∞, 1+∞) = ∞ (no help)
> 
> |  | →0 | →1 | →2 |
> |--|---|---|---|
> | **0→** | 0 | 3 | **5** ← was 8 |
> | **1→** | ∞ | 0 | 2 |
> | **2→** | ∞ | 1 | 0 |

> [!example]- 🔄 **Round k=2: Try city 2 as middleman**
> 
> - dist[0][1]: min(3, dist[0][2]+dist[2][1]) = min(3, 5+1) = **3** (no change, direct is fine)
> - dist[1][0]: min(∞, dist[1][2]+dist[2][0]) = min(∞, 2+∞) = ∞ (still can't reach 0)
> 
> Final matrix:
> |  | →0 | →1 | →2 |
> |--|---|---|---|
> | **0→** | 0 | 3 | 5 |
> | **1→** | ∞ | 0 | 2 |
> | **2→** | ∞ | 1 | 0 |
> 
> Done! Every cell has the shortest possible distance. ✅

---

## Chapter 5: The Code — It's Shockingly Simple

The entire algorithm is essentially **4 lines** inside three loops:

```cpp
#include <bits/stdc++.h>
using namespace std;

const int INF = 1e9;

void floydWarshall(int n, vector<vector<int>>& dist) {
    // dist[i][j] already has direct edge weights (INF if no edge, 0 on diagonal)
    
    for (int k = 0; k < n; k++)           // 🔑 Middleman — MUST be outermost!
        for (int i = 0; i < n; i++)        // Source
            for (int j = 0; j < n; j++)    // Destination
                if (dist[i][k] < INF && dist[k][j] < INF)  // avoid overflow
                    dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j]);
    
    // Bonus: detect negative cycles
    for (int i = 0; i < n; i++)
        if (dist[i][i] < 0)
            cout << "Negative cycle exists!" << endl;
}
```

> [!danger] **THE biggest mistake people make**
> **`k` MUST be the outermost loop.** If you put `i` or `j` outside, the algorithm gives wrong answers. 
> 
> Why? Because we're gradually expanding the **set of allowed middlemen**. Round k needs ALL results from round k-1 to be complete. If k isn't outermost, we'd use incomplete data.

> [!question]- 🤔 **How would you reconstruct the actual path (not just the distance)?**
> Keep a `next[i][j]` matrix! Initialize `next[i][j] = j` for direct edges. When you update `dist[i][j]` through k, set `next[i][j] = next[i][k]`.
> 
> To get the path i→j: follow `i → next[i][j] → next[next[i][j]][j] → ... → j`
> ```cpp
> // During Floyd-Warshall, when updating:
> if (dist[i][k] + dist[k][j] < dist[i][j]) {
>     dist[i][j] = dist[i][k] + dist[k][j];
>     next[i][j] = next[i][k];  // "first step towards j is: go towards k"
> }
> ```

---

## Chapter 6: When Floyd vs Dijkstra vs Bellman-Ford?

> [!abstract] **Decision table**
> 
> | Need | Use | Time |
> |------|-----|------|
> | Single source, no negative edges | **Dijkstra** | O((V+E) log V) |
> | Single source, negative edges ok | **Bellman-Ford** | O(V·E) |
> | **ALL pairs** | **Floyd-Warshall** | O(V³) |
> | All pairs with Dijkstra | Run Dijkstra V times | O(V·(V+E)log V) |
> 
> For dense graphs (E ≈ V²), Floyd's O(V³) is the same as V × Dijkstra, but the code is 10x simpler!

---

## Chapter 7: Complexity

| Metric | Value | Why? |
|--------|-------|------|
| Time | **O(V³)** | Three nested loops, each V iterations |
| Space | **O(V²)** | The distance matrix |

---

## 🎤 Your Board Script

> [!abstract]- 📋 Presentation script (5 min)
> 
> *"Floyd-Warshall finds shortest paths between ALL pairs of nodes.*
> 
> *The idea: for every pair (i,j), try every node k as a middleman. Is going i→k→j shorter than i→j directly?*
> 
> *It's actually DP: dp[k][i][j] = best path from i to j using nodes {0..k} as possible intermediaries. We optimize this to 2D since the k dimension can be collapsed.*
> 
> *Three nested loops. KEY: k must be OUTERMOST (expanding the allowed middleman set). The update: dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j]).*
> 
> *Works with negative edges, can detect negative cycles via dist[i][i] < 0. Time O(V³), Space O(V²). Simplest all-pairs algorithm to code."*

---

> [!success] **Memory Anchor 🧠**
> Floyd = "For every pair, try every **F**riend as a middleman."
> **k** outermost = gradually adding more **k**ids to the allowed party guest list.
