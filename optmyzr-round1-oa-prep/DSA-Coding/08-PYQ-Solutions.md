# 📝 Past Year Questions — Optmyzr OA Confirmed Solutions

> [!danger] 🔴 **These questions have appeared in actual Optmyzr OAs.** Study them like your life depends on it.

---

## 📋 PYQ Index — Confirmed Feb 2024 OA

| # | Problem | Difficulty | Pattern | Status |
|---|---------|-----------|---------|--------|
| 1 | LC 713 — Subarray Product Less Than K | Medium | Sliding Window | - [ ] |
| 2 | LC 2366 — Min Replacements to Sort Array | Hard | Greedy | - [ ] |
| 3 | LC 761 — Special Binary String | Hard | Recursion + Sort | - [ ] |
| 4 | LC 2972* — Min Deletions Almost Sorted | Hard | Greedy/DP | - [ ] |

---

## 🔴 PYQ #1 — Subarray Product Less Than K (LC 713)

> Full solution and intuition in [[01-Sliding-Window#⭐ Problem 1 Subarray Product Less Than K LC 713 — CONFIRMED PYQ]]

### Quick Recap

```cpp
int numSubarrayProductLessThanK(vector<int>& nums, int k) {
    if (k <= 1) return 0;
    int left = 0, count = 0;
    long long product = 1;
    
    for (int right = 0; right < nums.size(); right++) {
        product *= nums[right];
        while (product >= k) product /= nums[left++];
        count += right - left + 1;
    }
    return count;
}
```

**Pattern:** Sliding Window | **Key:** `count += right - left + 1`

---

## 🔴 PYQ #2 — Minimum Replacements to Sort Array (LC 2366)

> Full solution and deep intuition in [[04-Greedy#⭐ Problem 1 Minimum Replacements to Sort Array LC 2366 — CONFIRMED PYQ]]

### Quick Recap

```cpp
long long minimumReplacement(vector<int>& nums) {
    int n = nums.size();
    long long ops = 0;
    
    for (int i = n - 2; i >= 0; i--) {
        if (nums[i] <= nums[i + 1]) continue;
        
        long long parts = ((long long)nums[i] + nums[i + 1] - 1) / nums[i + 1];
        ops += parts - 1;
        nums[i] = nums[i] / parts;
    }
    return ops;
}
```

**Pattern:** Greedy from back | **Key:** `parts = ceil(a/b)`, update `nums[i] = a/parts`

---

## 🔴 PYQ #3 — Special Binary String (LC 761)

### Problem
A "special" binary string has:
- Equal number of 0s and 1s
- Every prefix has ≥ as many 1s as 0s (like balanced parentheses where 1='(' and 0=')')

Rearrange to get **lexicographically largest** special string.

### 🧠 Intuition

> [!example]- **Deep breakdown (click)**
> 
> Think of `1` as `(` and `0` as `)`. The string is **balanced parentheses**.
> 
> **Key insight:** A special string can be split into **sub-special strings** at points where prefix count of 1s equals count of 0s. Each sub-special string looks like `1 + (inner special) + 0`.
> 
> **Algorithm:**
> 1. Walk through string, track balance (+1 for '1', -1 for '0')
> 2. When balance = 0, we found a sub-special string
> 3. Recursively process the inner part (strip outer '1' and '0')
> 4. Sort sub-special strings in reverse order (largest first)
> 5. Concatenate
> 
> ```
> "11011000"
> Balance: 1,2,2,1,2,1,0 → found sub-special at balance=0 → "11011000"
> Inner: "101100"
> Balance of inner: 1,0,1,2,1,0 → sub-specials: "10", "1100"
> "1100" > "10" → sorted: ["1100", "10"] → inner = "110010"
> Result: "1" + "110010" + "0" = "11100100"
> ```

### ✅ Solution (C++)

```cpp
class Solution {
public:
    string makeLargestSpecial(string s) {
        int count = 0, start = 0;
        vector<string> specials;
        
        for (int i = 0; i < s.size(); i++) {
            count += (s[i] == '1') ? 1 : -1;
            
            if (count == 0) {
                // Found sub-special: s[start..i]
                // Inner part: s[start+1..i-1]
                string inner = makeLargestSpecial(s.substr(start + 1, i - start - 1));
                specials.push_back("1" + inner + "0");
                start = i + 1;
            }
        }
        
        // Sort in reverse (descending) for largest string
        sort(specials.rbegin(), specials.rend());
        
        string result = "";
        for (auto& sp : specials) result += sp;
        return result;
    }
};
```

**Pattern:** Divide & Conquer + Sort | **Key:** Balance tracking, recursion on inner parts

---

## 🔮 High Probability Predicted Questions

### Based on Optmyzr OA patterns, these are most likely to appear:

| # | Problem | Why Predicted | Pattern |
|---|---------|--------------|---------|
| P1 | LC 560 — Subarray Sum Equals K | Prefix Sum variant of PYQ#1 | Prefix Sum |
| P2 | LC 200 — Number of Islands | Most common grid OA question | DFS |
| P3 | LC 15 — 3Sum | Classic easy OA staple | Two Pointers |
| P4 | LC 300 — LIS | Glassdoor mentions DP | DP + Binary Search |
| P5 | LC 56 — Merge Intervals | Common OA intervals question | Sort + Merge |
| P6 | LC 322 — Coin Change | Classic DP | DP |
| P7 | LC 42 — Trapping Rain Water | Common Hard | Two Pointers |
| P8 | LC 45 — Jump Game II | Common Greedy medium | Greedy |

> [!tip] All predicted questions have full solutions in their respective pattern files!

---

## ⚡ Last-Minute Pattern Match Guide

> [!warning] **If you see a problem tomorrow that doesn't match any above:**

```
Is it about subarrays + constraint?
  → Sliding Window (if all positive) or Prefix Sum (if negatives possible)

Is it about sorting or ordering?
  → Greedy (process in some order)

Is it about counting ways / min-max optimization?
  → DP

Is it about a grid?
  → DFS or BFS

Is it about strings + rearrangement?
  → Usually Greedy or Stack

None of above?
  → Brute force it. Partial marks > 0 marks.
```

---

#pyq #optmyzr #past-year-questions
