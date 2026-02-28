# ⏱️ Complexity Analysis & Data Structure Theory

> [!quote] "They won't ask you to code a Red-Black Tree. They'll ask you its complexity. Know the difference."

> [!danger] **6 DSA MCQs in OA.** This file + the MCQ Practice Bank = your 6/6 guarantee.

---

## 📊 The Master Complexity Table

> [!abstract] ==MEMORIZE THIS TABLE.== At least 2-3 MCQs will be directly from here.

### Sorting Algorithms

| Algorithm | Best | Average | Worst | Space | Stable? |
|-----------|------|---------|-------|-------|---------|
| **Bubble Sort** | O(n) | O(n²) | O(n²) | O(1) | ✅ Yes |
| **Selection Sort** | O(n²) | O(n²) | O(n²) | O(1) | ❌ No |
| **Insertion Sort** | ==O(n)== | O(n²) | O(n²) | O(1) | ✅ Yes |
| **Merge Sort** | O(n log n) | O(n log n) | ==O(n log n)== | ==O(n)== | ✅ Yes |
| **Quick Sort** | O(n log n) | O(n log n) | ==O(n²)== | O(log n) | ❌ No |
| **Heap Sort** | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ No |
| **Counting Sort** | O(n + k) | O(n + k) | O(n + k) | O(k) | ✅ Yes |
| **Radix Sort** | O(nk) | O(nk) | O(nk) | O(n + k) | ✅ Yes |

> [!tip] **Memory tricks:**
> - **Merge sort** = ==ONLY O(n log n) sort that's also STABLE== (MCQ favorite!)
> - **Quick sort** = ==worst case O(n²)== when pivot is always min/max (sorted input!)
> - **Insertion sort best = O(n)** when array is already sorted
> - **Heap sort** = O(1) space + O(n log n) guaranteed but not stable

### Data Structure Operations

| Data Structure | Access | Search | Insert | Delete | Space |
|----------------|--------|--------|--------|--------|-------|
| **Array** | ==O(1)== | O(n) | O(n) | O(n) | O(n) |
| **Linked List** | O(n) | O(n) | ==O(1)== | ==O(1)== | O(n) |
| **Stack** | O(n) | O(n) | O(1) | O(1) | O(n) |
| **Queue** | O(n) | O(n) | O(1) | O(1) | O(n) |
| **Hash Table** | - | ==O(1) avg== | ==O(1) avg== | ==O(1) avg== | O(n) |
| **BST** | O(log n) | O(log n) | O(log n) | O(log n) | O(n) |
| **BST (worst)** | O(n) | ==O(n)== | O(n) | O(n) | O(n) |
| **Heap** | O(1) top | O(n) | ==O(log n)== | ==O(log n)== | O(n) |

### Graph Algorithms

| Algorithm | Time | Space | Use Case |
|-----------|------|-------|----------|
| **BFS** | O(V + E) | O(V) | Shortest path (unweighted) |
| **DFS** | O(V + E) | O(V) | Connected components, cycle detection |
| **Dijkstra** | O((V+E) log V) | O(V) | Shortest path (weighted, non-negative) |
| **Bellman-Ford** | O(V × E) | O(V) | Shortest path (can handle negative) |
| **Floyd-Warshall** | O(V³) | O(V²) | All-pairs shortest path |
| **Kruskal** | O(E log E) | O(V) | MST |
| **Prim** | O((V+E) log V) | O(V) | MST |
| **Topological Sort** | O(V + E) | O(V) | Task ordering (DAG) |

### Binary Search Family

| Variant | Time |
|---------|------|
| Binary Search | O(log n) |
| Lower Bound | O(log n) |
| Upper Bound | O(log n) |
| Search in Rotated Array | O(log n) |

---

## 🏗️ Data Structure Properties — Theory MCQ Gold

### Stack (LIFO — Last In First Out)

> [!info] **Applications:** Function call stack, Undo/Redo, Balanced parentheses, Expression evaluation
> 
> **Key facts:**
> - Push, Pop, Peek = O(1)
> - Implemented using Array or Linked List
> - ==DFS uses stack== (explicitly or via recursion)

### Queue (FIFO — First In First Out)

> [!info] **Applications:** BFS, CPU scheduling, Printer queue, Buffering
> 
> **Key facts:**
> - Enqueue, Dequeue, Front = O(1) 
> - ==BFS uses queue==
> - **Deque** = double-ended queue (insert/delete both ends)
> - **Priority Queue** = not FIFO, but by priority (implemented via Heap)

### Linked List

> [!info] **Key facts for MCQ:**
> - Singly: each node → next
> - Doubly: each node ← → prev and next
> - Circular: last node → first node
> - ==No random access== (unlike arrays)
> - Insert/Delete at known position = O(1), but finding position = O(n)

### Binary Tree Properties

> [!abstract] **Must-know formulas (MCQ staples):**
> 
> | Property | Formula |
> |----------|---------|
> | Max nodes at level `h` | 2^h |
> | Max nodes in tree of height `h` | 2^(h+1) - 1 |
> | Height of complete binary tree with n nodes | ⌊log₂n⌋ |
> | Min height for n nodes | ⌈log₂(n+1)⌉ - 1 |
> | Number of leaf nodes | ⌈n/2⌉ (for complete BT) |
> | If leaf nodes = L, internal with 2 children = I | ==L = I + 1== |

### BST (Binary Search Tree)

> [!info] **Key facts:**
> - Left subtree < root < right subtree
> - ==Inorder traversal = SORTED order== (MCQ favorite!)
> - Worst case: skewed tree → O(n) operations
> - Balanced BST (AVL, Red-Black) → O(log n) guaranteed

### Tree Traversals

```
        1
       / \
      2   3
     / \
    4   5

Inorder  (Left→Root→Right):  4, 2, 5, 1, 3
Preorder (Root→Left→Right):  1, 2, 4, 5, 3
Postorder(Left→Right→Root):  4, 5, 2, 3, 1
Level Order (BFS):           1, 2, 3, 4, 5
```

> [!tip] **Memory trick:**
> - **In**order = Root is **in** the middle
> - **Pre**order = Root is **pre**fixed (first)
> - **Post**order = Root is **post**fixed (last)

### Heap

> [!info] **Key facts:**
> - **Min Heap:** parent ≤ children → root = minimum
> - **Max Heap:** parent ≥ children → root = maximum
> - ==Complete binary tree== (always filled left to right)
> - Insert: O(log n) — add at end, bubble up
> - Extract min/max: O(log n) — remove root, heapify down
> - ==Build heap from array: O(n)== (NOT O(n log n)!)
> - Stored as array: parent(i) = (i-1)/2, left(i) = 2i+1, right(i) = 2i+2

### Hash Table

> [!info] **Key facts:**
> - Average O(1) for search/insert/delete
> - ==Worst case O(n)== — all keys hash to same bucket
> - **Collision handling:**
>   1. **Chaining** — linked list at each bucket
>   2. **Open Addressing:**
>      - Linear Probing: check next slot
>      - Quadratic Probing: check i² away
>      - Double Hashing: use second hash function
> - **Load Factor** = n/m (items/buckets). Rehash when > 0.75 typically

---

## 🔤 Algorithm Classification (MCQ Topic)

| Type | Algorithms |
|------|-----------|
| **Divide & Conquer** | Merge Sort, Quick Sort, Binary Search |
| **Greedy** | Dijkstra, Kruskal, Prim, Huffman Coding, Activity Selection |
| **Dynamic Programming** | Floyd-Warshall, Knapsack, LCS, LIS, Bellman-Ford |
| **Backtracking** | N-Queens, Sudoku Solver, Subset Sum |

> [!warning] **Classic MCQ trap:**
> - Dijkstra is ==GREEDY==, NOT DP
> - Floyd-Warshall is ==DP==, NOT Greedy  
> - Bellman-Ford is ==DP==
> - Kruskal and Prim are both ==GREEDY== (MST)

---

## ⏰ Recurrence Relations

| Recurrence | Solution | Algorithm |
|-----------|----------|-----------|
| T(n) = T(n/2) + O(1) | O(log n) | Binary Search |
| T(n) = 2T(n/2) + O(n) | O(n log n) | Merge Sort |
| T(n) = T(n-1) + O(n) | O(n²) | Bubble/Selection Sort |
| T(n) = T(n-1) + O(1) | O(n) | Linear Scan |
| T(n) = 2T(n/2) + O(1) | O(n) | Tree Traversal |

---

> [!success] **Theory loaded. Test yourself →** [[01-MCQ-Practice-Bank]]

#complexity #data-structures #theory #optmyzr
