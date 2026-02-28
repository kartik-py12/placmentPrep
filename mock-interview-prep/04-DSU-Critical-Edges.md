# 🌉 DSU + Critical & Pseudo-Critical Edges — Learning Journey

> [!quote] 🎯 This problem is a puzzle that teaches you to think about edges in MSTs not as "in or out" but as a spectrum: essential, optional, or useless.

---

## Chapter 1: The Village Road Budget Problem

You're managing a cluster of villages. You need to build roads so every village is connected, at **minimum total cost**. This minimum-cost connected network is called a **Minimum Spanning Tree (MST)**.

But your boss asks a harder question:

> *"Which roads are ESSENTIAL (the whole budget breaks without them)? Which are OPTIONAL (nice to have but not necessary)? Which are USELESS (always too expensive)?"*

```mermaid
graph LR
    0((0)) ---|"1"| 1((1))
    1 ---|"2"| 2((2))
    0 ---|"2"| 2
    2 ---|"3"| 3((3))
    0 ---|"5"| 3
    
    style 0 fill:#ff6b6b,color:#fff
    style 1 fill:#4ecdc4,color:#fff
    style 2 fill:#ffe66d,color:#000
    style 3 fill:#a8e6cf,color:#000
```

> [!example] **Let's think about each edge:**
> - Edge 0-1 (cost 1): The ONLY cheap way to connect node 1. Remove it → MST gets more expensive. **CRITICAL!** 🔴
> - Edge 1-2 (cost 2): We could use this OR edge 0-2 (same cost). Either works for MST. **PSEUDO-CRITICAL!** 🟡
> - Edge 0-2 (cost 2): Same deal — interchangeable with 1-2. **PSEUDO-CRITICAL!** 🟡
> - Edge 2-3 (cost 3): Only reasonable way to reach node 3. **CRITICAL!** 🔴
> - Edge 0-3 (cost 5): Way too expensive compared to alternatives. **USELESS!** ⚪

---

## Chapter 2: Formal Definitions

> [!abstract] **Three categories for an edge `e`:**
> 
> | Type | Definition | Intuition |
> |------|-----------|-----------|
> | **Critical** | Removing `e` makes MST weight **increase** (or disconnects graph) | This road is a must-have |
> | **Pseudo-critical** | `e` appears in **some** MST but not **all** MSTs | Nice to have — one of several equally-good options |
> | **Neither** | `e` never appears in any MST | Too expensive, always skipped |

> [!question]- 🤔 **When can there be multiple MSTs?**
> When edges have **equal weights**! If two edges provide the same connectivity at the same cost, either can be in the MST. All MSTs have the same total weight, just different edge selections.

---

## Chapter 3: How Do We Test Each Edge?

Here's the beautiful technique — two simple experiments per edge:

### 🧪 Test 1: "Would we miss this edge?" (Critical test)

**Remove** the edge from the graph. Build an MST without it.
- If the MST cost went UP or the graph got disconnected → the edge is **CRITICAL**

### 🧪 Test 2: "Can we use this edge without penalty?" (Pseudo-critical test)

**Force-include** the edge (add it to the MST first). Then build the rest of the MST normally.
- If the total MST cost is STILL the same as normal → the edge is **PSEUDO-CRITICAL**
- If the cost went up → it's **NEITHER** (it was forced in but made things worse)

```mermaid
flowchart TD
    A["For each edge e"] --> B{"Remove e<br>Build MST<br>Cost went up?"}
    B -->|"YES"| C["🔴 CRITICAL"]
    B -->|"NO"| D{"Force e in<br>Build MST<br>Cost same?"}
    D -->|"YES"| E["🟡 PSEUDO-CRITICAL"]
    D -->|"NO"| F["⚪ NEITHER"]
```

> [!question]- 🤔 **Why do we need both tests? Can't we just do one?**
> Test 1 alone doesn't distinguish pseudo-critical from neither. Both pass "removal doesn't hurt." But pseudo-critical edges CAN be included without cost increase, while "neither" edges can't. That's what Test 2 checks.

---

## Chapter 4: How Kruskal's MST Works (Quick Refresher)

Since we'll be running Kruskal's multiple times, let's make sure you understand it:

> [!tip]- 📖 **Kruskal's in 30 seconds**
> 1. Sort all edges by weight (cheapest first)
> 2. Go through edges in order. For each edge (u, v):
>    - If u and v are in **different components** → add this edge to MST (use DSU!)
>    - If u and v are in the **same component** → skip (would create cycle)
> 3. Stop when you have n-1 edges
> 
> ```
> Sorted edges: (0-1,1), (1-2,2), (0-2,2), (2-3,3), (0-3,5)
> 
> Pick 0-1(1): 0 and 1 separate → ADD ✅   Components: {0,1}, {2}, {3}
> Pick 1-2(2): 1 and 2 separate → ADD ✅   Components: {0,1,2}, {3}
> Pick 0-2(2): 0 and 2 same → SKIP ❌      (would create cycle!)
> Pick 2-3(3): 2 and 3 separate → ADD ✅   Components: {0,1,2,3}
> 
> MST weight = 1 + 2 + 3 = 6
> ```

---

## Chapter 5: The Complete Algorithm

The trick is building **one flexible Kruskal function** that can optionally skip or force an edge:

```cpp
#include <bits/stdc++.h>
using namespace std;

class DSU {
public:
    vector<int> parent, rank_;
    DSU(int n) : parent(n), rank_(n, 0) {
        iota(parent.begin(), parent.end(), 0);
    }
    int find(int x) {
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    }
    bool unite(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false;
        if (rank_[px] < rank_[py]) swap(px, py);
        parent[py] = px;
        if (rank_[px] == rank_[py]) rank_[px]++;
        return true;
    }
};

class Solution {
public:
    // Flexible Kruskal: can skip one edge and/or force one edge
    int kruskal(int n, vector<vector<int>>& edges, vector<int>& order,
                int skipIdx, int forceIdx) {
        DSU dsu(n);
        int weight = 0, used = 0;
        
        // Force an edge first (if asked)
        if (forceIdx != -1) {
            dsu.unite(edges[forceIdx][0], edges[forceIdx][1]);
            weight += edges[forceIdx][2];
            used++;
        }
        
        // Normal Kruskal, but skip one edge (if asked)
        for (int idx : order) {
            if (idx == skipIdx) continue;
            if (dsu.unite(edges[idx][0], edges[idx][1])) {
                weight += edges[idx][2];
                used++;
            }
        }
        
        return (used == n - 1) ? weight : INT_MAX;  // INT_MAX = disconnected!
    }
    
    vector<vector<int>> findCriticalAndPseudoCriticalEdges(
            int n, vector<vector<int>>& edges) {
        int m = edges.size();
        
        // Sort edge indices by weight (keep original indices for the answer)
        vector<int> order(m);
        iota(order.begin(), order.end(), 0);
        sort(order.begin(), order.end(), [&](int a, int b) {
            return edges[a][2] < edges[b][2];
        });
        
        int normalMST = kruskal(n, edges, order, -1, -1);  // Baseline
        
        vector<int> critical, pseudo;
        for (int i = 0; i < m; i++) {
            // Test 1: Remove edge i → cost goes up?
            if (kruskal(n, edges, order, i, -1) > normalMST) {
                critical.push_back(i);
            }
            // Test 2: Force edge i → cost stays same?
            else if (kruskal(n, edges, order, -1, i) == normalMST) {
                pseudo.push_back(i);
            }
            // else: neither
        }
        return {critical, pseudo};
    }
};
```

> [!question]- 🧪 **Why sort INDICES instead of edges themselves?**
> Because the answer asks for edge **indices** from the original input! If we sorted the edges directly, we'd lose track of which edge was originally at index 3 vs index 7.

---

## Chapter 6: Complexity

| Metric | Value | Why? |
|--------|-------|------|
| Time | **O(E² × α(V))** | For each of E edges, run Kruskal O(E × α(V)) |
| Space | **O(V + E)** | DSU + edge storage |

---

## 🎤 Your Board Script

> [!abstract]- 📋 Presentation script (5 min)
> *"Given a weighted graph, classify each edge as critical, pseudo-critical, or neither for MST.*
> 
> *Critical = removing it increases MST weight. Pseudo-critical = can be included in some MST without cost increase. Neither = always too expensive.*
> 
> *Algorithm: First compute normal MST weight W. Then for each edge, two tests:*
> 1. *Remove it, recompute MST. If cost > W → critical*
> 2. *Force-include it, recompute MST. If cost = W → pseudo-critical*
> 
> *I use one flexible Kruskal function with optional skip/force parameters. Time O(E²·α(V))."*

---

> [!success] **Memory Anchor 🧠**
> **Skip → hurts?** CRITICAL. **Force → harmless?** PSEUDO. **Otherwise?** NEITHER.
