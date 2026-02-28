# 🧩 DSA MCQ Practice Bank — Test Yourself

> [!quote] "If you can answer these 40 MCQs, those 6 OA MCQs are free marks."

> [!tip] **How to use:** Try to answer BEFORE unfolding the answer. The struggle = memory.

---

## 📊 Section 1: Time & Space Complexity (10 MCQs)

### Q1. What is the time complexity of Merge Sort?
> [!example]- **Answer (click)**
> **O(n log n)** — in ALL cases (best, average, worst).
> It always divides in half (log n levels) and merges n elements at each level.

### Q2. What is the worst-case time complexity of Quick Sort?
> [!example]- **Answer**
> **O(n²)** — occurs when the pivot is always the smallest or largest element (e.g., sorted array with first/last element as pivot).
> Average case is O(n log n).

### Q3. What is the time complexity of searching in a Hash Table?
> [!example]- **Answer**
> **O(1) average**, **O(n) worst case**.
> Worst case happens when all elements hash to the same bucket (collision).

### Q4. Which sorting algorithm is best for nearly sorted data?
> [!example]- **Answer**
> **Insertion Sort** — O(n) for nearly sorted data.
> Each element only needs to move a few positions → minimal comparisons.

### Q5. What is the space complexity of Merge Sort?
> [!example]- **Answer**
> **O(n)** — needs a temporary array for merging.
> This is why Quick Sort (O(log n) space) is often preferred despite worse worst case.

### Q6. Time complexity of building a heap from an unsorted array?
> [!example]- **Answer**
> **O(n)** — NOT O(n log n)!
> Using bottom-up heapify (sift-down from n/2 to 1). Mathematical proof via geometric series.

### Q7. What is the time complexity of BFS on a graph?
> [!example]- **Answer**
> **O(V + E)** where V = vertices, E = edges.
> Each vertex is visited once, each edge is traversed once.

### Q8. What is the recurrence relation for Binary Search?
> [!example]- **Answer**
> **T(n) = T(n/2) + O(1)** → solves to O(log n).
> Each step halves the search space with constant work.

### Q9. Which of the following is NOT O(n log n)?
a) Merge Sort  b) Heap Sort  c) Quick Sort (average)  d) Bubble Sort
> [!example]- **Answer**
> **d) Bubble Sort** — it's O(n²).
> All others are O(n log n) in their average/all cases.

### Q10. What is the time complexity of Dijkstra's algorithm with a binary heap?
> [!example]- **Answer**
> **O((V + E) log V)**
> Each vertex extracted from heap once (V log V), each edge relaxed once (E log V).

---

## 🏗️ Section 2: Data Structures (10 MCQs)

### Q11. Inorder traversal of a BST gives:
> [!example]- **Answer**
> **Sorted (ascending) order.**
> Because BST property: left < root < right, and inorder visits left → root → right.

### Q12. Maximum number of nodes in a binary tree of height h:
> [!example]- **Answer**
> **2^(h+1) - 1** (where height of root = 0).
> Or **2^h - 1** if height of root = 1 (varies by convention — check the question's definition!).

### Q13. Which data structure is used for BFS?
> [!example]- **Answer**
> **Queue** (FIFO).
> BFS processes nodes level by level — FIFO ensures we visit all nodes at distance d before distance d+1.

### Q14. Which data structure is used for DFS?
> [!example]- **Answer**
> **Stack** (or recursion, which uses the call stack).

### Q15. In a min-heap with n elements, where is the maximum element?
> [!example]- **Answer**
> **Among the leaf nodes** (last ⌈n/2⌉ elements).
> In a min-heap, parent ≤ children, so maximum can only be at a leaf.

### Q16. What is the height of a complete binary tree with n nodes?
> [!example]- **Answer**
> **⌊log₂(n)⌋**
> Example: 15 nodes → height = ⌊log₂(15)⌋ = ⌊3.9⌋ = 3.

### Q17. Number of edges in a tree with n nodes:
> [!example]- **Answer**
> **n - 1**
> A tree is a connected acyclic graph with exactly n-1 edges.

### Q18. Which collision resolution technique uses a linked list at each bucket?
> [!example]- **Answer**
> **Chaining** (Separate Chaining).
> Open Addressing (linear probing, quadratic probing, double hashing) uses the array itself.

### Q19. Which of these is a self-balancing BST?
a) Binary Tree  b) AVL Tree  c) Heap  d) Trie
> [!example]- **Answer**
> **b) AVL Tree** — maintains balance factor ≤ 1 at every node.
> Red-Black Tree is also self-balancing. Heap is not a BST. Trie is for strings.

### Q20. Stack is used for:
a) BFS  b) Function call management  c) Job scheduling  d) Printer queue
> [!example]- **Answer**
> **b) Function call management.**
> BFS = Queue. Job scheduling = Queue/Priority Queue. Printer = Queue.

---

## 🔀 Section 3: Sorting & Searching (10 MCQs)

### Q21. Which sorting algorithm is NOT stable?
a) Merge Sort  b) Bubble Sort  c) Selection Sort  d) Insertion Sort
> [!example]- **Answer**
> **c) Selection Sort** — it can swap non-adjacent elements, breaking relative order.
> Also: Quick Sort and Heap Sort are NOT stable.
> Stable sorts: Merge, Bubble, Insertion, Counting, Radix.

### Q22. Which sorting algorithm has the best worst-case AND is in-place?
> [!example]- **Answer**
> **Heap Sort** — O(n log n) worst case, O(1) extra space.
> Merge Sort has O(n log n) worst case but needs O(n) space.

### Q23. Binary Search requires:
> [!example]- **Answer**
> **Sorted array** (or monotonic function).
> You cannot binary search an unsorted array.

### Q24. What does `lower_bound` return in C++?
> [!example]- **Answer**
> Iterator to the **first element ≥ target**.
> `upper_bound` returns first element **> target**.
> If not found, both return `end()`.

### Q25. Counting Sort time complexity is:
> [!example]- **Answer**
> **O(n + k)** where k = range of input values.
> Only works for non-negative integers with known range. Not comparison-based.

### Q26. Best sorting algorithm for linked list?
> [!example]- **Answer**
> **Merge Sort** — O(n log n, O(1) extra space for linked list!
> Quick Sort is harder on linked lists (no random access for pivot).

### Q27. What is the minimum number of comparisons needed to find both min and max of n elements?
> [!example]- **Answer**
> **⌈3n/2⌉ - 2** comparisons.
> Tournament method: compare pairs first, then find min among losers and max among winners.

### Q28. Which is faster for small arrays — Merge Sort or Insertion Sort?
> [!example]- **Answer**
> **Insertion Sort** — lower constant factor, less overhead.
> That's why hybrid sorts (like TimSort, IntroSort) use Insertion Sort for small subarrays.

### Q29. Quick Sort's average case partition creates:
> [!example]- **Answer**
> **Two roughly equal halves** — leading to T(n) = 2T(n/2) + O(n) = O(n log n).
> Worst case creates one partition of size 0 and another of n-1.

### Q30. Can we sort in better than O(n log n)?
> [!example]- **Answer**
> **Not with comparison-based sorts** (proven lower bound Ω(n log n)).
> But non-comparison sorts (Counting, Radix, Bucket) can do O(n) with constraints.

---

## 🧮 Section 4: Algorithm Design & Graph Theory (10 MCQs)

### Q31. Dijkstra's algorithm fails when:
> [!example]- **Answer**
> **Graph has negative edge weights.**
> Use Bellman-Ford for graphs with negative weights. Dijkstra is greedy and assumes relaxed paths stay optimal.

### Q32. Topological sort is possible only on:
> [!example]- **Answer**
> **Directed Acyclic Graph (DAG).**
> If there's a cycle, no valid topological ordering exists.

### Q33. Which algorithm finds Minimum Spanning Tree?
a) Dijkstra  b) Bellman-Ford  c) Kruskal  d) Floyd-Warshall
> [!example]- **Answer**
> **c) Kruskal** (also Prim's).
> Dijkstra & Bellman-Ford find shortest paths. Floyd-Warshall finds all-pairs shortest paths.

### Q34. Kruskal's algorithm uses which data structure?
> [!example]- **Answer**
> **Union-Find (Disjoint Set Union / DSU)** — to detect cycles when adding edges.
> Sort edges by weight, greedily add smallest edge if it doesn't create a cycle.

### Q35. BFS finds shortest path in:
> [!example]- **Answer**
> **Unweighted graphs** (or graphs where all edges have equal weight).
> For weighted graphs, use Dijkstra or Bellman-Ford.

### Q36. What graph representation is better for sparse graphs?
> [!example]- **Answer**
> **Adjacency List** — O(V + E) space.
> Adjacency Matrix uses O(V²) which wastes space when E << V².

### Q37. DFS can be used to detect:
> [!example]- **Answer**
> **Cycles** (using back edges / visited coloring).
> Also: connected components, topological ordering, bridges, articulation points.

### Q38. Floyd-Warshall algorithm paradigm is:
> [!example]- **Answer**
> **Dynamic Programming.**
> `dp[i][j] = min(dp[i][j], dp[i][k] + dp[k][j])` for all intermediate vertices k.

### Q39. What is the time complexity of checking if a graph is bipartite?
> [!example]- **Answer**
> **O(V + E)** — using BFS/DFS coloring.
> Try 2-coloring the graph. If any adjacent nodes share a color, not bipartite.

### Q40. Greedy algorithm for Activity Selection sorts by:
> [!example]- **Answer**
> **Finish time (end time).**
> Always pick the activity that finishes earliest → leaves maximum room for future activities.

---

## 📈 Score Yourself

| Score | Assessment |
|-------|-----------|
| 35-40 / 40 | 🟢 You'll ace the MCQs |
| 28-34 / 40 | 🟡 Good, review missed topics |
| 20-27 / 40 | 🟠 Re-read [[00-Complexity-and-DS-Theory]] |
| < 20 / 40 | 🔴 Spend 30 more min on theory |

---

> [!success] **MCQs practiced. Now →** [[../CS-Fundamentals-MCQ/00-OOPs-Concepts]]

#mcq #practice #dsa-theory #optmyzr
