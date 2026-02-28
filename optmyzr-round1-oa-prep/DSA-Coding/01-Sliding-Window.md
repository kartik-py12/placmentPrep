# 🪟 Sliding Window — The Pattern That Wins Easy Questions

> [!quote] "The window slides. You score."

> [!danger] 🔴 **CRITICAL FOR TOMORROW** — LC 713 (Subarray Product < K) was a **confirmed PYQ** from Optmyzr OA. This exact pattern will appear.

---

## 🧠 Core Intuition — Why Does Sliding Window Work?

> [!abstract] **The Big Idea**
> Instead of checking **every** subarray (O(n²)), we maintain a **window** `[left...right]` and:
> - **Expand** `right` to include more elements
> - **Shrink** `left` when the window **violates** our condition
> 
> This works because: **if a window is invalid, any larger window containing it is ALSO invalid.**

### Visual Mental Model

```
Array: [10, 5, 2, 6, 8]    K = 100 (product must be < K)

Step 1: [10] → product=10 < 100 ✅ → count += 1
         ^
         L,R

Step 2: [10, 5] → product=50 < 100 ✅ → count += 2
         ^   ^
         L   R

Step 3: [10, 5, 2] → product=100 ≥ 100 ❌ → shrink!
         ^      ^
         L      R
        
        [5, 2] → product=10 < 100 ✅ → count += 2
            ^  ^
            L  R

Step 4: [5, 2, 6] → product=60 < 100 ✅ → count += 3
            ^     ^
            L     R
```

> [!tip] **Why `count += right - left + 1`?**
> When window is `[5, 2, 6]`, the **new** valid subarrays ending at `6` are:
> - `[6]`, `[2,6]`, `[5,2,6]` → that's 3 = `right - left + 1`
> 
> We don't recount `[5]`, `[2]`, `[5,2]` — those were already counted when `right` was at earlier positions!

---

## 📐 The Universal Sliding Window Template

```cpp
// VARIABLE SIZE SLIDING WINDOW — memorize this skeleton
int slidingWindow(vector<int>& nums, int target) {
    int left = 0;
    int windowState = 0; // could be sum, product, count, etc.
    int answer = 0;      // could be count, max length, min length
    
    for (int right = 0; right < nums.size(); right++) {
        // 1️⃣ EXPAND: Add nums[right] to window
        windowState = UPDATE(windowState, nums[right]);
        
        // 2️⃣ SHRINK: While window is invalid, remove from left
        while (WINDOW_IS_INVALID(windowState, target)) {
            windowState = REMOVE(windowState, nums[left]);
            left++;
        }
        
        // 3️⃣ RECORD: Update answer with current valid window
        answer = RECORD(answer, right, left);
    }
    return answer;
}
```

> [!info] **What changes between problems?**
> Only 3 things change: `UPDATE`, `WINDOW_IS_INVALID`, and `RECORD`. The skeleton stays identical!

---

## ⭐ Problem 1: Subarray Product Less Than K (LC 713) — ==CONFIRMED PYQ==

> [!danger] This exact problem appeared in Optmyzr OA Feb 2024

### Problem
Given array of positive integers `nums` and integer `k`, return the **count** of contiguous subarrays where the product of all elements is **strictly less than** `k`.

### 🧠 Intuition Builder

> [!example]- **Step-by-step thought process (click to expand)**
> 
> **Q: What's the brute force?**
> Check every subarray → O(n²). Too slow for n = 10⁵.
> 
> **Q: What's the key observation?**
> All numbers are **positive**. So as we add more elements, product only **increases**.
> If product ≥ k, adding more elements won't help → we need to shrink from left.
> 
> **Q: Why sliding window?**
> - Expanding right → product increases (monotonic)
> - Shrinking left → product decreases (monotonic)
> - This monotonic property = sliding window works!
> 
> **Q: How to count subarrays?**
> When window `[left...right]` is valid, all subarrays **ending at right** within this window are valid.
> Count = `right - left + 1`

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int numSubarrayProductLessThanK(vector<int>& nums, int k) {
        if (k <= 1) return 0; // product of positive nums is always >= 1
        
        int left = 0;
        long long product = 1;
        int count = 0;
        
        for (int right = 0; right < nums.size(); right++) {
            product *= nums[right];          // 1️⃣ EXPAND
            
            while (product >= k) {           // 2️⃣ SHRINK
                product /= nums[left++];
            }
            
            count += right - left + 1;       // 3️⃣ RECORD
        }
        return count;
    }
};
```

### 🔍 Dry Run

```
nums = [10, 5, 2, 6], k = 100

right=0: product=10,  window=[10]       → count += 1 → count=1
right=1: product=50,  window=[10,5]     → count += 2 → count=3
right=2: product=100, SHRINK! product/=10 → product=10
         window=[5,2]                   → count += 2 → count=5
right=3: product=60,  window=[5,2,6]    → count += 3 → count=8

Answer: 8 ✅
Subarrays: [10],[5],[10,5],[2],[5,2],[6],[2,6],[5,2,6]
```

### ⚠️ Edge Cases
- `k <= 1` → return 0 (all products ≥ 1)
- Single element ≥ k → window shrinks past it, contributes 0
- All elements = 1 → every subarray valid

---

## ⭐ Problem 2: Minimum Size Subarray Sum (LC 209)

### Problem
Given array of positive integers and target, find the **minimum length** subarray whose sum ≥ target. Return 0 if none.

### 🧠 Intuition

> [!example]- **Why is this sliding window? (click)**
> - We need a **subarray** (contiguous) → window candidate
> - Sum only **increases** when we expand → monotonic
> - We want **minimum** length → shrink as much as possible while valid

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int minSubArrayLen(int target, vector<int>& nums) {
        int left = 0;
        int sum = 0;
        int minLen = INT_MAX;
        
        for (int right = 0; right < nums.size(); right++) {
            sum += nums[right];              // 1️⃣ EXPAND
            
            while (sum >= target) {          // 2️⃣ SHRINK (window is VALID, try smaller)
                minLen = min(minLen, right - left + 1);  // 3️⃣ RECORD
                sum -= nums[left++];
            }
        }
        return minLen == INT_MAX ? 0 : minLen;
    }
};
```

> [!warning] **Notice the difference from LC 713!**
> - LC 713: Shrink when **invalid** (product ≥ k), record **after** shrink
> - LC 209: Shrink when **valid** (sum ≥ target), record **during** shrink
> 
> **Why?** LC 713 counts ALL valid windows. LC 209 finds the SMALLEST valid window.

---

## ⭐ Problem 3: Longest Substring Without Repeating Characters (LC 3)

### Problem
Given string `s`, find length of **longest substring** without repeating characters.

### 🧠 Intuition

> [!example]- **Thought process (click)**
> - "Substring" = contiguous = sliding window candidate
> - "No repeating" = our window condition
> - A character repeats? Shrink from left until it doesn't
> - Track characters with a **set** or **frequency map**

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        unordered_set<char> window;
        int left = 0, maxLen = 0;
        
        for (int right = 0; right < s.size(); right++) {
            while (window.count(s[right])) {  // 2️⃣ SHRINK if duplicate
                window.erase(s[left++]);
            }
            window.insert(s[right]);           // 1️⃣ EXPAND
            maxLen = max(maxLen, right - left + 1);  // 3️⃣ RECORD
        }
        return maxLen;
    }
};
```

---

## ⭐ Problem 4: Maximum Sum Subarray of Size K (Classic Fixed Window)

### Problem
Given array and integer `k`, find maximum sum of any contiguous subarray of size exactly `k`.

### ✅ Solution (C++)

```cpp
int maxSumSubarray(vector<int>& nums, int k) {
    int sum = 0, maxSum = INT_MIN;
    
    for (int i = 0; i < nums.size(); i++) {
        sum += nums[i];              // Add right element
        
        if (i >= k) {               // Window exceeds size k
            sum -= nums[i - k];     // Remove leftmost
        }
        
        if (i >= k - 1) {           // Window is exactly size k
            maxSum = max(maxSum, sum);
        }
    }
    return maxSum;
}
```

> [!tip] **Fixed vs Variable Window**
> - **Fixed**: Window size is given (size k) → no `while` loop, just check `i >= k`
> - **Variable**: Window size depends on condition → use `while` to shrink

---

## 🧩 Pattern Summary — Sliding Window Decision Tree

```mermaid
flowchart TD
    A["Subarray/Substring problem?"] -->|Yes| B{"Window size given?"}
    B -->|"Yes (size K)"| C["Fixed Sliding Window<br/>No while loop"]
    B -->|"No (condition-based)"| D{"What to find?"}
    D -->|"Count valid windows"| E["Shrink when INVALID<br/>Record AFTER shrink<br/>(LC 713 pattern)"]
    D -->|"Min length valid"| F["Shrink when VALID<br/>Record DURING shrink<br/>(LC 209 pattern)"]
    D -->|"Max length valid"| G["Shrink when INVALID<br/>Record AFTER shrink<br/>(LC 3 pattern)"]
    
    style C fill:#22c55e,color:#000
    style E fill:#3b82f6,color:#fff
    style F fill:#eab308,color:#000
    style G fill:#a855f7,color:#fff
```

---

## 🏋️ Quick Practice Checklist

- [ ] LC 713 — Subarray Product Less Than K ⭐ ==PYQ==
- [ ] LC 209 — Minimum Size Subarray Sum
- [ ] LC 3 — Longest Substring Without Repeating Characters
- [ ] LC 424 — Longest Repeating Character Replacement
- [ ] LC 76 — Minimum Window Substring (Hard — stretch goal)

---

> [!success] **You now own Sliding Window. Next →** [[02-Two-Pointers]]

#sliding-window #two-pointers #subarray #optmyzr
