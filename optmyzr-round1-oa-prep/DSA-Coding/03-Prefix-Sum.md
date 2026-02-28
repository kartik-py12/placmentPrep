# ➕ Prefix Sum — The "Aha!" Pattern for Subarray Sum Problems

> [!quote] "When you hear 'subarray sum equals K', your hand should already be typing `unordered_map`."

---

## 🧠 Core Intuition — What IS Prefix Sum?

> [!abstract] **The Big Idea**
> **Prefix Sum** at index `i` = sum of all elements from index `0` to `i`.
> 
> ```
> nums:       [1, 2, 3, 4, 5]
> prefix:  [0, 1, 3, 6, 10, 15]
>              ↑  ↑  ↑   ↑   ↑
>              1  1+2 ...    1+2+3+4+5
> ```
> 
> **The magic formula:**
> ==Sum of subarray `[i...j]` = `prefix[j+1] - prefix[i]`==
> 
> No need to recalculate sums from scratch every time!

### Why is this powerful?

```
Without prefix sum: "What's sum of elements from index 2 to 4?"
  → Loop through: 3 + 4 + 5 = 12  → O(n)

With prefix sum: prefix[5] - prefix[2] = 15 - 3 = 12  → O(1) !!
```

---

## 📐 Template: Prefix Sum + HashMap (The Killer Combo)

> [!danger] This combo solves "count subarrays with sum = K" type problems instantly

```cpp
// Count subarrays with EXACT sum/property
int prefixSumTemplate(vector<int>& nums, int k) {
    unordered_map<int, int> prefixCount;
    prefixCount[0] = 1;  // Empty subarray has sum 0
    
    int currSum = 0, count = 0;
    
    for (int num : nums) {
        currSum += num;                         // Running prefix sum
        
        if (prefixCount.count(currSum - k)) {   // Found complement!
            count += prefixCount[currSum - k];
        }
        
        prefixCount[currSum]++;                 // Record this prefix
    }
    return count;
}
```

> [!tip] **Why does this work?**
> If `prefix[j] - prefix[i] = k`, then subarray `[i+1...j]` sums to `k`.
> So at each position `j`, we ask: "Is there a previous prefix sum equal to `currSum - k`?"
> That's a hash map lookup → O(1)!

```mermaid
flowchart LR
    A["currSum at j"] -->|"minus k"| B["currSum - k"]
    B -->|"exists in map?"| C["YES → subarray [i+1..j] sums to k!"]
    B -->|"not in map"| D["NO → no valid subarray ending here"]
    
    style C fill:#22c55e,color:#000
    style D fill:#ef4444,color:#fff
```

---

## ⭐ Problem 1: Subarray Sum Equals K (LC 560) — ==HIGH PROBABILITY==

### Problem
Given array `nums` and integer `k`, return the **count** of subarrays that sum to `k`.

### 🧠 Intuition

> [!example]- **Why can't we use sliding window here? (critical insight, click)**
> 
> **Sliding window FAILS because nums can have NEGATIVE numbers!**
> - In LC 713 (product < K), all elements were positive → product only increases
> - Here, negative numbers mean sum can increase AND decrease → monotonic property broken
> - So we need prefix sum + hash map instead
> 
> **Example:** `[1, -1, 1, -1, 1]`, k=0
> - Subarray `[1,-1]` sums to 0 ✅
> - Subarray `[-1,1]` sums to 0 ✅
> - Sliding window can't handle this — window might need to "skip" elements

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int subarraySum(vector<int>& nums, int k) {
        unordered_map<int, int> prefixCount;
        prefixCount[0] = 1;  // 🔑 Critical: empty prefix has sum 0
        
        int currSum = 0, count = 0;
        
        for (int num : nums) {
            currSum += num;
            
            // How many prefixes had sum = currSum - k?
            // Each such prefix defines a valid subarray ending here
            if (prefixCount.count(currSum - k)) {
                count += prefixCount[currSum - k];
            }
            
            prefixCount[currSum]++;
        }
        return count;
    }
};
```

### 🔍 Dry Run

```
nums = [1, 1, 1], k = 2

Step 0: prefixCount = {0:1}, currSum=0, count=0

Step 1: num=1, currSum=1
  Check: 1-2 = -1 → not in map
  Map: {0:1, 1:1}, count=0

Step 2: num=1, currSum=2
  Check: 2-2 = 0 → found! count += 1  (subarray [1,1])
  Map: {0:1, 1:1, 2:1}, count=1

Step 3: num=1, currSum=3
  Check: 3-2 = 1 → found! count += 1  (subarray [1,1] ending here)
  Map: {0:1, 1:1, 2:1, 3:1}, count=2

Answer: 2 ✅ → subarrays [1,1] at positions [0,1] and [1,2]
```

### ⚠️ Common Mistake

> [!warning] **Forgetting `prefixCount[0] = 1`**
> Without this, you miss subarrays starting from index 0!
> Example: `[2]`, k=2 → currSum=2, check 2-2=0, need {0:1} in map to find it

---

## ⭐ Problem 2: Contiguous Array — Equal 0s and 1s (LC 525)

### Problem
Given binary array, find **longest** subarray with equal number of 0s and 1s.

### 🧠 Intuition

> [!example]- **The trick (click)**
> Replace all 0s with -1. Now "equal 0s and 1s" = "sum equals 0"!
> 
> If `prefix[j] == prefix[i]`, then subarray `[i+1...j]` sums to 0 → equal 0s and 1s.
> 
> We want the **longest** such subarray → store **first occurrence** of each prefix sum.

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int findMaxLength(vector<int>& nums) {
        unordered_map<int, int> firstSeen;
        firstSeen[0] = -1;  // prefix sum 0 "seen" before array starts
        
        int currSum = 0, maxLen = 0;
        
        for (int i = 0; i < nums.size(); i++) {
            currSum += (nums[i] == 0) ? -1 : 1;  // Treat 0 as -1
            
            if (firstSeen.count(currSum)) {
                maxLen = max(maxLen, i - firstSeen[currSum]);
            } else {
                firstSeen[currSum] = i;  // Only store FIRST occurrence
            }
        }
        return maxLen;
    }
};
```

---

## ⭐ Problem 3: Range Sum Query (LC 303) — Quick Application

```cpp
class NumArray {
    vector<int> prefix;
public:
    NumArray(vector<int>& nums) {
        prefix.resize(nums.size() + 1, 0);
        for (int i = 0; i < nums.size(); i++) {
            prefix[i + 1] = prefix[i] + nums[i];
        }
    }
    
    int sumRange(int left, int right) {
        return prefix[right + 1] - prefix[left];
    }
};
```

---

## 🧩 When Prefix Sum vs Sliding Window?

> [!important] **THE Decision Rule:**

| Condition | Technique | Why |
|-----------|-----------|------|
| All positive + variable window | **Sliding Window** | Sum is monotonic |
| Negatives possible + exact sum | **Prefix Sum + HashMap** | Non-monotonic |
| Count subarrays = K | **Prefix Sum** | Need to count complements |
| Min/Max length subarray ≥ K | **Sliding Window** | Shrink optimization |
| 2D grid sum queries | **2D Prefix Sum** | Extension of 1D |

---

## 🏋️ Practice Checklist

- [ ] LC 560 — Subarray Sum Equals K ⭐ ==HIGH PRIORITY==
- [ ] LC 525 — Contiguous Array
- [ ] LC 303 — Range Sum Query
- [ ] LC 974 — Subarray Sums Divisible by K
- [ ] LC 523 — Continuous Subarray Sum

---

> [!success] **Prefix Sum locked in. Next →** [[04-Greedy]]

#prefix-sum #hashmap #subarray #optmyzr
