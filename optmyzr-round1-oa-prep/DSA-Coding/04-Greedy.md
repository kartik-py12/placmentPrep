# 🤑 Greedy — The Pattern Behind Most Hard OA Questions

> [!quote] "Greedy = make the best local choice NOW, and trust that it leads to the best global answer."

> [!danger] 🔴 **CRITICAL** — LC 2366 (Minimum Replacements to Sort Array) was a **confirmed PYQ**. LC 761 (Special Binary String) was also asked. Both are Greedy patterns.

---

## 🧠 Core Intuition — When Can You Be Greedy?

> [!abstract] **The Big Idea**
> **Greedy works when:** Making the locally optimal choice at each step leads to the globally optimal solution.
> 
> **How to verify:** Ask yourself — "If I make the best choice right now, can it EVER hurt me later?"
> - **NO** → Greedy works ✅
> - **YES** → Need DP instead ❌
> 
> **The secret:** Most greedy problems have a **hidden ordering** — process elements in a specific order (sorted, from back, etc.) and the greedy choice becomes obvious.

### Greedy vs DP — Quick Mental Test

```mermaid
flowchart TD
    A["Optimization Problem?"] --> B{"Can local choice hurt future?"}
    B -->|"No — safe to commit"| C["✅ GREEDY"]
    B -->|"Yes — need to explore"| D["📈 DP"]
    B -->|"Not sure"| E["Try Greedy first<br/>If wrong, switch to DP"]
    
    style C fill:#22c55e,color:#000
    style D fill:#f97316,color:#000
    style E fill:#eab308,color:#000
```

---

## ⭐ Problem 1: Minimum Replacements to Sort Array (LC 2366) — ==CONFIRMED PYQ==

> [!danger] This appeared in Optmyzr OA Feb 2024. Understand it deeply!

### Problem
Given array `nums`, in one operation you can replace any element with any two elements that sum to it. Return **minimum** operations to make array non-decreasing.

### 🧠 Deep Intuition Builder

> [!example]- **How I would derive this from scratch (MUST READ, click)**
> 
> **Observation 1: Last element is fixed**
> The rightmost element has no constraint after it → never needs splitting.
> So we process **right to left**.
> 
> **Observation 2: Why process from right?**
> ```
> [3, 9, 3]
>          ^ this 3 is fixed
>       ^ this 9 must become ≤ 3 → needs splitting
>    ^ this 3 must become ≤ (smallest piece of split 9)
> ```
> Each element's constraint depends on the element to its RIGHT → process right to left.
> 
> **Observation 3: Bad vs Good splits (THE KEY INSIGHT)**
> ```
> [3, 5, 4]
> 
> ❌ BAD:  split 5 → [1, 4]  → ops=1, but now left neighbor sees 1
>          [3, 1, 4, 4] → 3 > 1, need to split 3 → [1, 2, 1, 4, 4] → more ops!
>          Total: 3 operations
> 
> ✅ GOOD: split 5 → [2, 3]  → ops=1, left neighbor sees 2
>          [3, 2, 3, 4] → 3 > 2, split 3 → [1, 2, 2, 3, 4]
>          Total: 2 operations
> ```
> 
> **The greedy rule: Make the leftmost piece as LARGE as possible!**
> Why? A larger leftmost piece gives more flexibility to the element before it.
> 
> **Observation 4: How many parts?**
> If `nums[i] = 5` and constraint is `nums[i+1] = 4`:
> - `parts = ceil(5/4) = 2` → split into 2 pieces
> - Operations = `parts - 1 = 1`
> - Leftmost piece = `5 / 2 = 2` (integer division = floor = largest equal piece)
> 
> **Observation 5: Why floor division gives largest leftmost piece**
> Splitting 10 into 3 parts: ideal = `[3, 3, 4]` not `[1, 1, 8]`
> Leftmost piece = `10 / 3 = 3` (floor division distributes evenly)
> 
> **General formula:**
> ```
> parts = ceil(nums[i] / nums[i+1])
>       = (nums[i] + nums[i+1] - 1) / nums[i+1]  // integer ceiling
> operations += parts - 1
> nums[i] = nums[i] / parts  // update constraint for i-1
> ```

### ✅ Solution (C++)

```cpp
class Solution {
public:
    long long minimumReplacement(vector<int>& nums) {
        int n = nums.size();
        long long ops = 0;
        
        // Process right to left — rightmost element is always fixed
        for (int i = n - 2; i >= 0; i--) {
            if (nums[i] <= nums[i + 1]) continue; // Already valid ✅
            
            // How many parts do we need?
            long long parts = ((long long)nums[i] + nums[i + 1] - 1) / nums[i + 1];
            
            ops += parts - 1;  // Each split = 1 operation
            
            // Update: leftmost piece becomes new constraint
            // Floor division = largest possible leftmost piece
            nums[i] = nums[i] / parts;
        }
        return ops;
    }
};
```

### 🔍 Detailed Dry Run

```
nums = [3, 9, 3]

i=1: nums[1]=9, nums[2]=3
  9 > 3 → need to split
  parts = ceil(9/3) = 3
  ops += 3-1 = 2
  nums[1] = 9/3 = 3  → constraint for i=0 is 3
  Array conceptually: [3, 3, 3, 3]

i=0: nums[0]=3, nums[1]=3
  3 <= 3 → already valid ✅

Total ops = 2 ✅
```

```
nums = [3, 5, 4]

i=1: nums[1]=5, nums[2]=4
  5 > 4 → split
  parts = ceil(5/4) = 2
  ops += 2-1 = 1
  nums[1] = 5/2 = 2  → constraint for i=0 is 2

i=0: nums[0]=3, nums[1]=2
  3 > 2 → split
  parts = ceil(3/2) = 2
  ops += 2-1 = 1
  nums[0] = 3/2 = 1

Total ops = 2 ✅ (the GOOD way from your dry run!)
```

---

## ⭐ Problem 2: Jump Game II (LC 45) — ==HIGH PROBABILITY==

### Problem
Given array where `nums[i]` = max jump from position `i`. Find **minimum jumps** to reach end.

### 🧠 Intuition

> [!example]- **The greedy idea (click)**
> Think of it as **BFS by layers**:
> - Jump 1 covers positions `[1...nums[0]]`
> - Jump 2 covers all positions reachable from jump 1
> - Each "jump" = BFS level → minimum jumps = BFS levels
> 
> **Track:** `curEnd` (farthest reachable with current jumps) and `farthest` (farthest reachable with one more jump)
> 
> When `i` reaches `curEnd`, we MUST jump → `jumps++`, `curEnd = farthest`

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int jump(vector<int>& nums) {
        int jumps = 0;
        int curEnd = 0;    // Farthest reachable with current jumps
        int farthest = 0;  // Farthest reachable with one more jump
        
        for (int i = 0; i < (int)nums.size() - 1; i++) {
            farthest = max(farthest, i + nums[i]);
            
            if (i == curEnd) {     // Must jump now!
                jumps++;
                curEnd = farthest;
                
                if (curEnd >= nums.size() - 1) break; // Reached end
            }
        }
        return jumps;
    }
};
```

### 🔍 Dry Run

```
nums = [2, 3, 1, 1, 4]

i=0: farthest = max(0, 0+2) = 2
     i==curEnd(0) → jump! jumps=1, curEnd=2
     
i=1: farthest = max(2, 1+3) = 4
i=2: farthest = max(4, 2+1) = 4
     i==curEnd(2) → jump! jumps=2, curEnd=4
     curEnd >= 4 → reached end! break

Answer: 2 ✅
```

---

## ⭐ Problem 3: Jump Game I (LC 55) — Can we reach the end?

### ✅ Solution (C++)

```cpp
class Solution {
public:
    bool canJump(vector<int>& nums) {
        int farthest = 0;
        
        for (int i = 0; i < nums.size(); i++) {
            if (i > farthest) return false; // Can't reach position i
            farthest = max(farthest, i + nums[i]);
            if (farthest >= nums.size() - 1) return true;
        }
        return true;
    }
};
```

---

## ⭐ Problem 4: Gas Station (LC 134)

### Problem
Circular gas stations with `gas[i]` fuel and `cost[i]` to reach next. Find starting station to complete the circuit.

### 🧠 Intuition

> [!example]- **Key insights (click)**
> 1. If `total gas >= total cost`, a solution EXISTS (guaranteed).
> 2. If we run out of fuel at station `j` starting from station `i`, then NO station between `i` and `j` can be the start either.
> 3. So: reset start to `j+1` and try again.

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
        int totalTank = 0, currTank = 0, start = 0;
        
        for (int i = 0; i < gas.size(); i++) {
            int diff = gas[i] - cost[i];
            totalTank += diff;
            currTank += diff;
            
            if (currTank < 0) {
                start = i + 1;  // Reset start
                currTank = 0;
            }
        }
        return totalTank >= 0 ? start : -1;
    }
};
```

---

## ⭐ Problem 5: Task Scheduler (LC 621)

### Problem
Given tasks with cooldown `n`, find minimum intervals to complete all tasks.

### 🧠 Intuition
> The most frequent task creates "slots". Other tasks fill the gaps.
> `answer = max(total_tasks, (maxFreq - 1) * (n + 1) + countOfMaxFreqTasks)`

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int leastInterval(vector<char>& tasks, int n) {
        vector<int> freq(26, 0);
        for (char t : tasks) freq[t - 'A']++;
        
        int maxFreq = *max_element(freq.begin(), freq.end());
        int maxCount = count(freq.begin(), freq.end(), maxFreq);
        
        int answer = (maxFreq - 1) * (n + 1) + maxCount;
        return max(answer, (int)tasks.size());
    }
};
```

---

## 🧩 Greedy Strategy Checklist

> [!tip] When you suspect a greedy approach, verify with these:

1. **Can I sort/order elements cleverly?** (intervals by end time, etc.)
2. **Is there a direction to process?** (right-to-left for sorting guarantees)
3. **Does the local best choice ever contradict the global best?** If NO → greedy works
4. **Can I prove by exchange argument?** (swapping any greedy choice for another only makes answer worse)

---

## 🏋️ Practice Checklist

- [ ] LC 2366 — Minimum Replacements to Sort ⭐ ==PYQ==
- [ ] LC 45 — Jump Game II ⭐ ==HIGH PRIORITY==
- [ ] LC 55 — Jump Game I
- [ ] LC 134 — Gas Station
- [ ] LC 621 — Task Scheduler
- [ ] LC 763 — Partition Labels
- [ ] LC 435 — Non-overlapping Intervals

---

> [!success] **Greedy intuition built. Next →** [[05-Dynamic-Programming]]

#greedy #optimization #optmyzr
