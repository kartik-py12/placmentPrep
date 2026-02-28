# 🌉 Tarjan's Algorithm — Learning Journey

> [!quote] 🎯 You'll learn to find bridges (critical connections) by understanding ONE simple question: "Can my children reach above me through a back door?"

---

## Chapter 1: The Earthquake Problem

A country's cities are connected by roads (undirected). An earthquake can **destroy exactly one road**. Your job: find which roads, if destroyed, would split the country into disconnected parts.

These roads are called **bridges** (or critical connections).

```mermaid
graph LR
    A((A)) --- B((B))
    B --- C((C))
    C --- D((D))
    D --- A
    C ---|"🌉 BRIDGE!"| E((E))
    E --- F((F))
    F --- E
    
    style C fill:#ff6b6b,color:#fff
    style E fill:#ff6b6b,color:#fff
```

> [!example] In this map:
> - Removing A-B? Cities still connected through A-D-C-B. **Not a bridge.**
> - Removing C-E? Cities {A,B,C,D} get cut off from {E,F}. **BRIDGE!** 🌉
> - The cycle A-B-C-D-A protects those edges — there's always another way around.
> - C-E has NO backup route. It's the only connection.

> [!question]- 🤔 **What makes an edge a bridge vs. not?**
> An edge is a bridge when there's **no alternative path** between its endpoints. Cycles protect edges — if an edge is part of a cycle, removing it still leaves the alternative path through the rest of the cycle. Bridges are edges that are NOT part of any cycle.

---

## Chapter 2: DFS Creates a Tree — And That's the Key

When you run DFS on a connected graph, it naturally creates a **tree** (the DFS tree). Some edges become **tree edges** (edges DFS follows) and some become **back edges** (edges to already-visited nodes).

> [!tip] **The crucial insight: Back edges create cycles. Cycles protect tree edges from being bridges.**

```mermaid
graph TD
    A((A<br>disc=0)) --> B((B<br>disc=1))
    B --> C((C<br>disc=2))
    C --> D((D<br>disc=3))
    D -.->|"back edge!"| A
    C --> E((E<br>disc=4))
    E --> F((F<br>disc=5))
    F -.->|"back edge"| E
    
    style D fill:#ffe66d,color:#000
    style A fill:#ffe66d,color:#000
```

In this DFS tree:
- Solid arrows = tree edges (DFS followed them)
- Dotted arrows = back edges (found an already-visited node)
- The back edge D→A means there's a cycle A-B-C-D-A protecting all those tree edges
- The back edge F→E means there's a tiny cycle E-F-E, but C-E has NO back edge protecting it!

---

## Chapter 3: The Two Magic Numbers — disc[] and low[]

Tarjan's algorithm gives every node two numbers:

> **`disc[u]`** = Discovery time — when DFS first visits this node (a timestamp, increasing)
> 
> **`low[u]`** = The earliest (lowest) discovery time reachable from u's subtree using back edges

### Building intuition for `low[]`

Think of `low[u]` as answering: *"How high up the tree can node u (or any of u's descendants) reach through a back door (back edge)?"*

> [!example]- 🎬 **Let's compute disc[] and low[] step by step**
> 
> ```mermaid
> graph TD
>     A((A)) --- B((B))
>     B --- C((C))
>     C --- D((D))
>     D --- A
>     C --- E((E))
> ```
> 
> DFS from A:
> 
> | Visit | disc | Initial low | Back edges found | Final low |
> |-------|------|-------------|-----------------|-----------|
> | A | 0 | 0 | | **0** |
> | B (from A) | 1 | 1 | | updates from children |
> | C (from B) | 2 | 2 | | updates from children |
> | D (from C) | 3 | 3 | D sees A (already visited!) → back edge! low[D] = min(3, disc[A]) = **0** | **0** |
> | back to C | | | C updates: low[C] = min(low[C], low[D]) = min(2, 0) = **0** | **0** |
> | E (from C) | 4 | 4 | E has no unvisited neighbors (C is parent, skip) | **4** |
> | back to C | | | C updates: low[C] = min(0, low[E]) = min(0, 4) = **0** | stays 0 |
> | back to B | | | B updates: low[B] = min(1, low[C]) = min(1, 0) = **0** | **0** |
> | back to A | | | A updates: low[A] = min(0, low[B]) = **0** | **0** |
> 
> Final:
> | Node | disc | low |
> |------|------|-----|
> | A | 0 | 0 |
> | B | 1 | 0 |
> | C | 2 | 0 |
> | D | 3 | 0 |
> | E | 4 | **4** ← can't reach above itself! |

---

## Chapter 4: THE Bridge Condition

Now comes the punchline. For a tree edge `u → v` (where u is the parent):

> [!danger] **Edge u-v is a BRIDGE if `low[v] > disc[u]`**
> 
> Translation: *"Node v and its entire subtree CANNOT reach back to u or above u through any back edge. So u-v is the ONLY path connecting v's subtree to the rest. Remove it → disconnect!"*

In our example:
- Edge C→E: low[E] = 4 > disc[C] = 2 → **BRIDGE!** ✅ (E can't reach above C)
- Edge C→D: low[D] = 0 ≤ disc[C] = 2 → **Not a bridge** (D can reach A, which is above C)
- Edge B→C: low[C] = 0 ≤ disc[B] = 1 → **Not a bridge** (C's subtree reaches A through D)

> [!question]- 🤔 **Why "strictly greater" and not "greater or equal"?**
> If `low[v] == disc[u]`, it means v's subtree can reach EXACTLY u (through a back edge to u). So removing u-v doesn't disconnect v — it can still reach u via the back edge! Hence, `low[v] > disc[u]` (strictly greater).
> 
> ⚠️ For **Articulation Points** (critical nodes, not edges), the condition IS `low[v] >= disc[u]`. Different concept, slightly different condition!

---

## Chapter 5: The Complete Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    int timer = 0;
    
    void dfs(int u, int parent, vector<vector<int>>& adj,
             vector<int>& disc, vector<int>& low,
             vector<vector<int>>& bridges) {
        
        disc[u] = low[u] = timer++;  // Timestamp on discovery
        
        for (int v : adj[u]) {
            if (v == parent) continue;  // Don't go back the way you came!
            
            if (disc[v] == -1) {
                // Tree edge: v is unvisited, explore it
                dfs(v, u, adj, disc, low, bridges);
                
                // After exploring v's subtree, v knows how high it can reach
                low[u] = min(low[u], low[v]);  // I can reach whatever my child can reach
                
                // THE bridge check
                if (low[v] > disc[u]) {
                    bridges.push_back({u, v});  // 🌉 v's subtree is isolated without this edge!
                }
            } else {
                // Back edge: v was already visited (it's an ancestor)
                low[u] = min(low[u], disc[v]);  // I can reach this ancestor!
            }
        }
    }
    
public:
    vector<vector<int>> criticalConnections(int n, vector<vector<int>>& connections) {
        vector<vector<int>> adj(n);
        for (auto& e : connections) {
            adj[e[0]].push_back(e[1]);
            adj[e[1]].push_back(e[0]);
        }
        
        vector<int> disc(n, -1), low(n, -1);
        vector<vector<int>> bridges;
        
        for (int i = 0; i < n; i++)
            if (disc[i] == -1)
                dfs(i, -1, adj, disc, low, bridges);
        
        return bridges;
    }
};
```

> [!question]- 🧪 **Why do we skip `if (v == parent)`?**
> In undirected graphs, the edge u-v appears in both directions. Without this check, when DFS goes u→v and then processes v's neighbors, it would see u and think "back edge to ancestor!" But that's just the edge we came from — not a real back edge. Skipping the parent prevents this false detection.

---

## Chapter 6: Complexity

| Metric | Value | Why? |
|--------|-------|------|
| Time | **O(V + E)** | Single DFS pass, each edge visited once per direction |
| Space | **O(V + E)** | Adjacency list + disc/low arrays |

---

## Chapter 7: Tarjan vs Kosaraju (Quick Comparison)

Both find SCCs, but they're different algorithms:

| | Tarjan | Kosaraju |
|--|--------|----------|
| **Passes** | 1 DFS | 2 DFS |
| **Extra data** | disc[], low[], stack | Reversed graph |
| **Complexity** | O(V+E) | O(V+E) |
| **Easier to explain** | Harder | Easier |
| **Also finds bridges/APs** | ✅ | ❌ |

> [!tip] For bridges → Tarjan's is the tool. For SCCs → either works, but Kosaraju's story is simpler on a whiteboard.

---

## 🎤 Your Board Script

> [!abstract]- 📋 Presentation script (5 min)
> *"Tarjan's algorithm finds bridges — edges whose removal disconnects the graph — in one DFS pass.*
> 
> *Each node gets two values: disc (when discovered) and low (earliest ancestor reachable from its subtree via back edges).*
> 
> *For a tree edge u→v: if low[v] > disc[u], then v's subtree has NO back edge reaching u or above. The edge u-v is the only connection → it's a bridge.*
> 
> *The DFS updates low values bottom-up: from back edges (low[u] = min(low[u], disc[ancestor])) and from children (low[u] = min(low[u], low[child])).*
> 
> *Time O(V+E), Space O(V+E). One clean pass."*

---

> [!success] **Memory Anchor 🧠**
> **"Can my child reach above me through a back door?"**
> - Yes (low[v] ≤ disc[u]) → safe, not a bridge
> - No (low[v] > disc[u]) → child is trapped → **BRIDGE!**
