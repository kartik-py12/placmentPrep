# 🏝️ Graph — BFS / DFS for OA

> [!quote] "If you see a grid with 0s and 1s → DFS. If you see shortest path → BFS. Done."

> [!info] You already know BFS, DFS, Topo Sort, Dijkstra implementations. Tonight's goal: **application** problems — connecting your knowledge to real OA questions.

---

## 🧠 Quick Pattern Detection for Graphs

```mermaid
flowchart TD
    A["Graph/Grid Problem"] --> B{"What's being asked?"}
    B -->|"Count components/islands"| C["🏝️ DFS/BFS<br/>Mark visited"]
    B -->|"Shortest path (unweighted)"| D["📏 BFS<br/>Level by level"]
    B -->|"Shortest path (weighted)"| E["📍 Dijkstra<br/>Priority Queue"]
    B -->|"Cycle detection"| F["🔄 DFS with colors<br/>or Union-Find"]
    B -->|"Task ordering"| G["📊 Topological Sort<br/>Kahn's BFS"]
    B -->|"Spread/infection/rotten"| H["🦠 Multi-source BFS"]
    
    style C fill:#22c55e,color:#000
    style D fill:#3b82f6,color:#fff
    style E fill:#f97316,color:#000
    style F fill:#ef4444,color:#fff
    style G fill:#a855f7,color:#fff
    style H fill:#eab308,color:#000
```

---

## ⭐ Problem 1: Number of Islands (LC 200) — ==HIGH PROBABILITY==

> [!danger] Grid + connected components = most common graph OA question

### Problem
Given `m × n` grid of `'1'`(land) and `'0'`(water), count number of islands.

### 🧠 Intuition

> [!example]- **How to think about it (click)**
> 
> **Grid = Graph.** Each cell is a node. Adjacent cells (up/down/left/right) share edges.
> 
> **Island = Connected Component.** A group of `'1'`s connected to each other.
> 
> **Algorithm:**
> 1. Scan every cell
> 2. When you find a `'1'`, that's a new island! → `count++`
> 3. DFS/BFS from that cell to mark ALL connected `'1'`s as visited
> 4. Continue scanning (visited cells won't trigger new islands)
> 
> ```
> Grid:          After finding island 1 (mark as '0'):
> 1 1 0 0 0     0 0 0 0 0
> 1 1 0 0 0     0 0 0 0 0
> 0 0 1 0 0     0 0 1 0 0
> 0 0 0 1 1     0 0 0 1 1
>                ↑ island 1 fully explored, continue scanning...
> ```

### ✅ Solution — DFS (C++)

```cpp
class Solution {
public:
    int numIslands(vector<vector<char>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        int count = 0;
        
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == '1') {
                    count++;          // Found new island!
                    dfs(grid, r, c);  // Sink the entire island
                }
            }
        }
        return count;
    }
    
private:
    void dfs(vector<vector<char>>& grid, int r, int c) {
        // Boundary check + water check
        if (r < 0 || r >= grid.size() || c < 0 || c >= grid[0].size() 
            || grid[r][c] == '0') return;
        
        grid[r][c] = '0';  // Mark as visited (sink the land)
        
        // Explore 4 directions
        dfs(grid, r + 1, c); // down
        dfs(grid, r - 1, c); // up
        dfs(grid, r, c + 1); // right
        dfs(grid, r, c - 1); // left
    }
};
```

### 🔍 Dry Run

```
Grid:
1 1 1 1 0
1 1 0 1 0
1 1 0 0 0
0 0 0 0 0

(0,0) = '1' → count=1, DFS sinks all connected 1s
After DFS: entire top-left component becomes 0

No more '1's found.
Answer: 1 ✅
```

> [!tip] **Grid DFS Template (memorize this skeleton)**
> ```cpp
> int dx[] = {0, 0, 1, -1};  // right, left, down, up
> int dy[] = {1, -1, 0, 0};
> 
> void dfs(grid, r, c) {
>     if (out of bounds || not valid cell) return;
>     mark visited;
>     for (int d = 0; d < 4; d++)
>         dfs(grid, r + dx[d], c + dy[d]);
> }
> ```

---

## ⭐ Problem 2: Rotting Oranges (LC 994) — Multi-source BFS

### Problem
Grid with 0=empty, 1=fresh, 2=rotten. Each minute, rotten oranges rot adjacent fresh ones. Return minutes until no fresh oranges, or -1 if impossible.

### 🧠 Intuition

> [!example]- **Why multi-source BFS? (click)**
> 
> Multiple rotten oranges spread **simultaneously** → they're all starting points.
> BFS level = 1 minute. All rotten oranges start at level 0.
> 
> Unlike DFS which goes deep, BFS processes ALL cells at the same distance before moving further — perfect for "time steps" / "simultaneous spread".

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int orangesRotting(vector<vector<int>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        queue<pair<int,int>> q;
        int fresh = 0;
        
        // Step 1: Find all rotten oranges and count fresh
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 2) q.push({r, c});
                if (grid[r][c] == 1) fresh++;
            }
        }
        
        if (fresh == 0) return 0; // No fresh oranges!
        
        int dx[] = {0, 0, 1, -1};
        int dy[] = {1, -1, 0, 0};
        int minutes = 0;
        
        // Step 2: BFS — level by level
        while (!q.empty()) {
            int size = q.size();
            bool rotted = false;
            
            for (int i = 0; i < size; i++) {
                auto [r, c] = q.front(); q.pop();
                
                for (int d = 0; d < 4; d++) {
                    int nr = r + dx[d], nc = c + dy[d];
                    if (nr >= 0 && nr < rows && nc >= 0 && nc < cols 
                        && grid[nr][nc] == 1) {
                        grid[nr][nc] = 2;    // Rot it!
                        q.push({nr, nc});
                        fresh--;
                        rotted = true;
                    }
                }
            }
            if (rotted) minutes++;
        }
        return fresh == 0 ? minutes : -1;
    }
};
```

---

## ⭐ Problem 3: Course Schedule (LC 207) — Topological Sort

### Problem
`n` courses with prerequisites. Can you finish all courses? (Detect cycle in directed graph)

### 🧠 Intuition
> Build directed graph. If there's a **cycle**, impossible to finish all courses.
> **Kahn's algorithm:** Process nodes with 0 in-degree first.

### ✅ Solution (C++)

```cpp
class Solution {
public:
    bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
        vector<vector<int>> graph(numCourses);
        vector<int> inDegree(numCourses, 0);
        
        // Build graph
        for (auto& p : prerequisites) {
            graph[p[1]].push_back(p[0]); // p[1] → p[0]
            inDegree[p[0]]++;
        }
        
        // Kahn's BFS
        queue<int> q;
        for (int i = 0; i < numCourses; i++) {
            if (inDegree[i] == 0) q.push(i);
        }
        
        int processed = 0;
        while (!q.empty()) {
            int node = q.front(); q.pop();
            processed++;
            
            for (int next : graph[node]) {
                if (--inDegree[next] == 0) {
                    q.push(next);
                }
            }
        }
        return processed == numCourses; // All courses processed = no cycle
    }
};
```

---

## ⭐ Problem 4: Clone Graph (LC 133) — BFS/DFS with HashMap

### ✅ Solution (C++)

```cpp
class Solution {
public:
    unordered_map<Node*, Node*> visited;
    
    Node* cloneGraph(Node* node) {
        if (!node) return nullptr;
        if (visited.count(node)) return visited[node];
        
        Node* clone = new Node(node->val);
        visited[node] = clone;
        
        for (Node* neighbor : node->neighbors) {
            clone->neighbors.push_back(cloneGraph(neighbor));
        }
        return clone;
    }
};
```

---

## ⭐ Problem 5: Shortest Path in Binary Matrix (LC 1091) — BFS

```cpp
class Solution {
public:
    int shortestPathBinaryMatrix(vector<vector<int>>& grid) {
        int n = grid.size();
        if (grid[0][0] == 1 || grid[n-1][n-1] == 1) return -1;
        
        queue<pair<int,int>> q;
        q.push({0, 0});
        grid[0][0] = 1; // mark visited
        int len = 1;
        
        int dirs[8][2] = {{0,1},{0,-1},{1,0},{-1,0},{1,1},{1,-1},{-1,1},{-1,-1}};
        
        while (!q.empty()) {
            int size = q.size();
            for (int i = 0; i < size; i++) {
                auto [r, c] = q.front(); q.pop();
                if (r == n-1 && c == n-1) return len;
                
                for (auto& d : dirs) {
                    int nr = r + d[0], nc = c + d[1];
                    if (nr >= 0 && nr < n && nc >= 0 && nc < n && grid[nr][nc] == 0) {
                        grid[nr][nc] = 1;
                        q.push({nr, nc});
                    }
                }
            }
            len++;
        }
        return -1;
    }
};
```

---

## 🧩 Graph Quick Reference

| Problem Type | Algorithm | Time Complexity |
|-------------|-----------|----------------|
| Connected components | DFS/BFS | O(V + E) |
| Shortest path (unweighted) | BFS | O(V + E) |
| Shortest path (weighted, non-neg) | Dijkstra | O((V+E) log V) |
| Cycle detection (directed) | Topo Sort / DFS colors | O(V + E) |
| Task ordering | Kahn's BFS (Topo Sort) | O(V + E) |
| Minimum Spanning Tree | Kruskal / Prim | O(E log E) |

---

## 🏋️ Practice Checklist

- [ ] LC 200 — Number of Islands ⭐ ==HIGH PRIORITY==
- [ ] LC 994 — Rotting Oranges
- [ ] LC 207 — Course Schedule (Topo Sort)
- [ ] LC 133 — Clone Graph
- [ ] LC 1091 — Shortest Path in Binary Matrix
- [ ] LC 733 — Flood Fill (easy DFS warmup)

---

> [!success] **Graph patterns loaded. Next →** [[07-Intervals-Sorting]]

#graph #bfs #dfs #topological-sort #optmyzr
