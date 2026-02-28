# 🎯 Is This DP? — The S-Rank Assessment

> *"Every gate in the dungeon has a sign. Learn to read it, and you'll never walk into the wrong room."*
> — Solo Leveling (probably)

---

## 🔍 The DP Detection Jutsu

> [!tip] Before solving ANY problem, run this 4-point scan:
> 
> ```
> ☐ Does it ask for MIN / MAX / COUNT / POSSIBLE?
> ☐ Can I break it into SMALLER versions of itself?
> ☐ Do the smaller versions REPEAT (overlap)?
> ☐ Does the best big answer use the best small answers?
> ```
> 
> **All YES?** → 🎯 It's DP. Start writing recursion.

---

## ⚔️ The Dungeon Gate Exam — 8 Problems, You Decide!

> *The system has given you 8 problems. Classify them before reading the answer.  
> Each one is a dungeon gate — is it DP, or something else?*

---

### 🚪 Gate 1: The Maximum Element

> *"Given an array, find the maximum element."*

> [!question]- 🤔 Is this DP? (Think first, then click!)
> 
> ### ❌ NOT DP — This is an E-Rank problem
> 
> **Why not?**
> - No "min/max path" or "count ways" — just find an element
> - No choices to make at each step
> - No subproblems that overlap
> - Just scan the array once: O(n) linear scan
> 
> **What is it?** Simple iteration. One loop. Done.
> ```c
> int max = arr[0];
> for (int i = 1; i < n; i++)
>     if (arr[i] > max) max = arr[i];
> ```

---

### 🚪 Gate 2: The Fibonacci Dungeon

> *"Find the nth Fibonacci number: `fib(n) = fib(n-1) + fib(n-2)`"*

> [!question]- 🤔 Is this DP? (Think first, then click!)
> 
> ### ✅ YES — Classic DP! 
> 
> **The Proof — look at the recursion tree:**
> ```
>               fib(5)
>              /      \
>          fib(4)     fib(3)     ← 🔴 Repeated!
>         /     \      /   \
>     fib(3)  fib(2) fib(2) fib(1)  ← 🔴 fib(2) THREE times!
>     /   \
> fib(2) fib(1)
> ```
> 
> ✅ **Overlapping subproblems:** `fib(3)`, `fib(2)` computed multiple times  
> ✅ **Optimal substructure:** `fib(n)` built directly from `fib(n-1)` + `fib(n-2)`  
> 
> **Category:** 1D Linear DP

---

### 🚪 Gate 3: The Sorting Cathedral

> *"Sort an array of n integers in ascending order."*

> [!question]- 🤔 Is this DP? (Think first, then click!)
> 
> ### ❌ NOT DP — It's Divide & Conquer (or comparison-based)
> 
> **Why not?**
> - Doesn't ask for min/max/count → just "rearrange"
> - MergeSort splits the array, solves each half **independently**
> - Subproblems **don't overlap** (left half ≠ right half)
> 
> **What is it?** Sorting algorithm (Merge Sort, Quick Sort, etc.)

---

### 🚪 Gate 4: The Staircase of Minimum Cost

> *"Given an array of costs, from index i you can jump to i+1 or i+2.*  
> *Find the minimum cost to reach the end."*

> [!question]- 🤔 Is this DP? (Think first, then click!)
> 
> ### ✅ YES — 1D Linear DP!
> 
> Let's run the detection jutsu:
> - 🔥 Asks for **minimum** → DP smell!
> - 🔥 At each position, you have **choices** (jump 1 or jump 2)
> - 🔥 Cost to reach step 3 is needed by BOTH step 4 AND step 5 → **overlap**!
> - 🔥 Min cost to step i depends on min cost to step i-1 and i-2 → **optimal substructure**!
> 
> **Category:** 1D Linear DP (Climbing Stairs variant)  
> **Recurrence:** `dp[i] = cost[i] + min(dp[i-1], dp[i-2])`

---

### 🚪 Gate 5: The Binary Search Gate

> *"Find if a target exists in a sorted array."*

> [!question]- 🤔 Is this DP? (Think first, then click!)
> 
> ### ❌ NOT DP — It's Search / Divide & Conquer
> 
> **Why not?**
> - Doesn't ask for best/count/possible → asks "does it exist?"
> - Each step eliminates half the array → go left **OR** right, never both
> - Subproblems are **independent** — the left half and right half don't interact
> - **No overlap** at all
> 
> **What is it?** Binary Search — O(log n)

---

### 🚪 Gate 6: The Coin Change Vault

> *"Given coins [1, 2, 5], how many ways can you make change for amount 11?"*

> [!question]- 🤔 Is this DP? (Think first, then click!)
> 
> ### ✅ YES — Unbounded Knapsack DP!
> 
> - 🔥 **"Count ways"** → DP smell is OFF THE CHARTS
> - 🔥 Choices at each step: use coin 1, coin 2, or coin 5
> - 🔥 Making change for amount 5 is a subproblem needed by amounts 6, 7, 10... → **overlap**!
> - 🔥 `ways(11) = ways(10) + ways(9) + ways(6)` → **optimal substructure**!
> 
> **Category:** Knapsack DP (Unbounded)  
> **Why unbounded?** Because each coin can be used **unlimited** times!

---

### 🚪 Gate 7: The Shadow Monarch's Shortest Path

> *"Find the shortest path from source to all vertices in a weighted graph."*

> [!question]- 🤔 Is this DP? (Think first, then click!)
> 
> ### ✅ YES — Graph DP!
> 
> **Surprise!** Bellman-Ford and Floyd-Warshall are DP algorithms!
> 
> - **Bellman-Ford:** Relaxes edges iteratively — `dist[v] = min(dist[v], dist[u] + weight(u,v))`
> - That's a recurrence with overlapping subproblems!
> 
> **Note:** Dijkstra's is more Greedy than DP, but the shortest path concept has optimal substructure.

---

### 🚪 Gate 8: Finding Duplicates

> *"Given an array, find all duplicate elements."*

> [!question]- 🤔 Is this DP? (Think first, then click!)
> 
> ### ❌ NOT DP — Just use a Hash Set
> 
> **Why not?**
> - No optimization question (not asking for best/count of anything complex)
> - No subproblems
> - Just track what you've seen → HashSet or sorting
> 
> **What is it?** Hashing problem — O(n) with a hash set.

---

## 📊 Score Card

> [!success] How did you do?
> 
> | Gate | Answer | Category |
> |:---:|:------:|----------|
> | 1 | ❌ Not DP | Linear scan |
> | 2 | ✅ DP | 1D Linear |
> | 3 | ❌ Not DP | Divide & Conquer |
> | 4 | ✅ DP | 1D Linear |
> | 5 | ❌ Not DP | Binary Search |
> | 6 | ✅ DP | Knapsack (Unbounded) |
> | 7 | ✅ DP | Graph DP |
> | 8 | ❌ Not DP | Hashing |
> 
> **8/8?** → You've awakened! 🌟  
> **6-7?** → Re-read the smell test.  
> **< 6?** → Go back to [[01-What-is-DP]] and [[02-DP-Thought-Framework]].

---

**← [[03-Types-of-DP-Mental-Map]] | Next: [[05-Memoization-vs-Tabulation]] →**

---
#dp #identification #practice #intuition #quiz
