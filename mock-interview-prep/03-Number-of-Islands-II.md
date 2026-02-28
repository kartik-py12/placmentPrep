# 🏝️ Number of Islands II — Learning Journey

> [!quote] 🎯 This problem teaches you why **Union-Find (DSU)** exists and why BFS/DFS isn't always enough. By the end, you'll understand DSU as naturally as arrays.

---

## Chapter 1: Setting the Scene

### 🌊 The Minecraft Ocean

You're playing on a flat ocean world. Each turn, you **place one block of land**. After each placement, someone asks: *"How many separate islands are there now?"*

Sometimes placing land **creates** a new island (alone in water).  
Sometimes it **merges** two existing islands (placed between them).  
Sometimes it connects to just one island (extending it).

```mermaid
graph TD
    subgraph "Turn 1: Place (0,0)"
        A["🟫⬜⬜<br>⬜⬜⬜<br>⬜⬜⬜"]
    end
    subgraph "Turn 2: Place (2,2)"
        B["🟫⬜⬜<br>⬜⬜⬜<br>⬜⬜🟨"]
    end
    subgraph "Turn 3: Place (1,1)"
        C["🟫⬜⬜<br>⬜🟩⬜<br>⬜⬜🟨"]
    end
    A -->|"islands: 1"| B -->|"islands: 2"| C
```

Turn 3 is interesting — (1,1) has no land neighbors, so it becomes island #3.

> [!question]- 🤔 **What if we now place (0,1)?**
> (0,1) touches (0,0) and is diagonal to (1,1). Since we only count horizontal/vertical neighbors, it merges with just (0,0)'s island. Count stays 3.
> 
> But if we then place (1,0)? It touches BOTH (0,0) and (1,1) — merging two islands into one! Count drops to 2.

---

## Chapter 2: Why BFS/DFS Fails Here

Your instinct: *"After each placement, run BFS/DFS to count islands!"*

> [!warning] **That's O(Q × m × n)** — for Q additions, each requiring a full grid scan. 
> If Q = 10,000 and grid is 1000×1000... that's 10 BILLION operations. 😵

We need something that can answer *"how many islands NOW?"* after each addition in nearly **O(1) time**.

> [!question]- 🤔 **What data structure lets you merge groups efficiently?**
> **Union-Find (DSU)!** It's literally designed for this: "Which group does X belong to?" and "Merge X's group with Y's group" — both in nearly O(1).

---

## Chapter 3: Learning DSU From Scratch

Before solving Islands II, you need to **understand DSU**. Let's build it from the ground up.

### 🏠 The Village Analogy

Imagine villages. Initially, every person is their own "chief." When two villages ally, one chief becomes the leader of both.

```mermaid
graph TD
    subgraph "Initially: Everyone is their own chief"
        A((A)) 
        B((B))
        C((C))
        D((D))
    end
```

```mermaid
graph TD
    subgraph "After union(A,B) and union(C,D)"
        A2((A)) --> B2((B))
        C2((C)) --> D2((D))
    end
```

```mermaid
graph TD
    subgraph "After union(A,C): B's chief A allies with D's chief C"
        A3((A)) --> B3((B))
        A3 --> C3((C)) --> D3((D))
    end
```

### The Two Operations

| Operation | What it does | Analogy |
|-----------|-------------|---------|
| `find(x)` | Who is x's chief? Follow the chain up. | "Who's in charge of my village?" |
| `union(x, y)` | Make x's chief and y's chief allies | "Our villages merge!" |

### The Two Speedups (crucial!)

> [!tip]- 🚀 **Speedup 1: Path Compression** — makes `find()` nearly O(1)
> When you ask "Who's A's chief?", you walk up the chain: A→B→C→D (chief). **Path compression** means after this walk, you make A point DIRECTLY to D. Next time, A→D in one step!
> ```
> Before find(A): A → B → C → D(chief)
> After find(A):  A → D,  B → D,  C → D   (everyone points to chief directly!)
> ```

> [!tip]- 🚀 **Speedup 2: Union by Rank** — keeps trees flat
> When merging two groups, attach the **shorter tree under the taller tree**. This prevents long chains from forming.
> ```
> Bad:  A → B → C → D → E  (tall chain, slow find)
> Good: All point to same root (flat, fast find)
> ```

> [!abstract] With both speedups, `find()` and `union()` are **O(α(n))** — inverse Ackermann function, which is ≤ 4 for any n up to the number of atoms in the universe. Basically **O(1)**.

### DSU Code (understand this FIRST!)

```cpp
class DSU {
    vector<int> parent, rank_;
public:
    DSU(int n) : parent(n), rank_(n, 0) {
        iota(parent.begin(), parent.end(), 0);  // everyone is their own chief
    }
    
    int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);  // Path compression magic
        return parent[x];
    }
    
    bool unite(int x, int y) {  // returns true if actually merged (were different)
        int px = find(x), py = find(y);
        if (px == py) return false;  // Already same group!
        if (rank_[px] < rank_[py]) swap(px, py);  // Union by rank
        parent[py] = px;
        if (rank_[px] == rank_[py]) rank_[px]++;
        return true;
    }
};
```

> [!question]- 🧪 **Self-test: what does `unite()` return `false` mean?**
> It means x and y were ALREADY in the same group. No merge needed. This is important for our island problem — if two neighboring land cells are already connected, the island count doesn't change!

---

## Chapter 4: Solving Islands II with DSU

Now we have the tool. Here's the beautiful logic:

> [!tip] **For each new land cell (r, c):**
> 1. It's born as a **brand new island** → `count++`
> 2. Check its 4 neighbors (up, down, left, right)
> 3. For each neighbor that's ALSO land:
>    - If they're in DIFFERENT groups → `unite()` them → `count--` (two islands merged!)
>    - If they're in the SAME group → already connected, do nothing

```mermaid
flowchart TD
    A["Place new land at (r,c)"] --> B["count++"]
    B --> C{"Check each<br>land neighbor"}
    C -->|"Different group"| D["unite() them<br>count--"]
    C -->|"Same group"| E["Skip<br>(already connected)"]
    C -->|"Water/out of bounds"| E
    D --> F["Record count"]
    E --> F
```

> [!example]- 🎬 **Step-by-step trace (click to expand)**
> 
> Grid 3×3, additions: (0,0), (0,1), (1,0), (1,1)
> 
> **Add (0,0):** count = 0+1 = **1**. No land neighbors.
> `[🟫 ⬜ ⬜ / ⬜ ⬜ ⬜ / ⬜ ⬜ ⬜]` → Answer: **1**
> 
> **Add (0,1):** count = 1+1 = 2. Check neighbors: (0,0) is land! Different group → union → count = 2-1 = **1**
> `[🟫 🟫 ⬜ / ⬜ ⬜ ⬜ / ⬜ ⬜ ⬜]` → Answer: **1**
> 
> **Add (1,0):** count = 1+1 = 2. Check neighbors: (0,0) is land! Different group → union → count = 2-1 = **1**
> `[🟫 🟫 ⬜ / 🟫 ⬜ ⬜ / ⬜ ⬜ ⬜]` → Answer: **1**
> 
> **Add (1,1):** count = 1+1 = 2. Check neighbors:
> - (0,1) is land! find(1,1)≠find(0,1) → union → count = 2-1 = **1**
> - (1,0) is land! find(1,1)==find(1,0) already? YES (both connected through 0,0)! → skip!
> `[🟫 🟫 ⬜ / 🟫 🟫 ⬜ / ⬜ ⬜ ⬜]` → Answer: **1**

---

## Chapter 5: The Code

```cpp
vector<int> numIslands2(int m, int n, vector<vector<int>>& positions) {
    DSU dsu(m * n);  // Flat array, 2D → 1D mapping
    vector<int> result;
    int count = 0;
    vector<vector<bool>> isLand(m, vector<bool>(n, false));
    
    int dirs[] = {0,1, 0,-1, 1,0, -1,0};  // 4 directions packed
    
    for (auto& pos : positions) {
        int r = pos[0], c = pos[1];
        
        if (isLand[r][c]) {    // Duplicate? Skip.
            result.push_back(count);
            continue;
        }
        
        isLand[r][c] = true;
        int id = r * n + c;   // 2D → 1D: row * numCols + col
        // Reset parent to self (this cell is now active)
        dsu.parent[id] = id;
        count++;               // 🏝️ New island born!
        
        for (int d = 0; d < 8; d += 2) {     // Check 4 neighbors
            int nr = r + dirs[d], nc = c + dirs[d+1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n && isLand[nr][nc]) {
                if (dsu.unite(id, nr * n + nc)) {
                    count--;   // 🔗 Two islands merged into one!
                }
            }
        }
        result.push_back(count);
    }
    return result;
}
```

> [!question]- 🤔 **Why `r * n + c` for the 2D→1D trick?**
> Think of flattening a grid row by row:
> ```
> (0,0)→0  (0,1)→1  (0,2)→2
> (1,0)→3  (1,1)→4  (1,2)→5
> ```
> Row `r`, column `c` in a grid with `n` columns → index `r*n + c`. Simple!

---

## Chapter 6: Complexity

| Metric | Value | Why? |
|--------|-------|------|
| Time | **O(Q × α(mn))** ≈ **O(Q)** | Q additions, each checks 4 neighbors with DSU ops |
| Space | **O(m×n)** | DSU arrays + isLand grid |

> [!abstract] Compare with naive BFS: O(Q × m × n) → DSU is dramatically faster!

---

## 🎤 Your Board Script

> [!abstract]- 📋 Presentation script (5 min)
> *"Number of Islands II: land cells are added dynamically. After each addition, report island count.*
> 
> *This is a dynamic connectivity problem — perfect for Union-Find (DSU).*
> 
> *For each new cell: count++ (new island). Then check 4 neighbors. If a neighbor is land AND in a different group, union them and count-- (merge). DSU handles this in O(α(n)) ≈ O(1) per operation.*
> 
> *2D→1D mapping: id = row × cols + col. Total time: O(Q) for Q queries."*

---

> [!success] **Memory Anchor 🧠**
> Born as new island (count++) → check neighbors → merge with land neighbors (count--) → that's it!
