# 📈 Dynamic Programming — Crack the DP Code for OA

> [!quote] "DP is just recursion that remembers."

> [!info] Glassdoor confirms DP was asked in Optmyzr OA. Focus on **1D DP** and **classic patterns** — they won't give super hard DP.

---

## 🧠 The DP Mindset in 30 Seconds

```mermaid
flowchart LR
    A["Can I break into<br/>smaller subproblems?"] --> B{"Do subproblems<br/>OVERLAP?"}
    B -->|"Yes"| C["✅ DP! Store results"]
    B -->|"No"| D["Just Recursion<br/>(Divide & Conquer)"]
    
    style C fill:#22c55e,color:#000
    style D fill:#ef4444,color:#fff
```

> [!abstract] **3-Step DP Formula (works EVERY time):**
> 1. **Define state:** What does `dp[i]` represent?
> 2. **Find transition:** How does `dp[i]` relate to smaller `dp[j]`?
> 3. **Base case:** What's `dp[0]` (or smallest subproblem)?

---

## ⭐ Problem 1: Coin Change (LC 322) — ==Classic DP, High Probability==

### Problem
Given coins of different denominations and total `amount`, find **minimum number of coins** to make that amount.

### 🧠 Intuition Builder

> [!example]- **Building DP step by step (click)**
> 
> **State:** `dp[i]` = minimum coins needed to make amount `i`
> 
> **Transition:** For each coin `c`, if `c <= i`:
> `dp[i] = min(dp[i], dp[i - c] + 1)`
> 
> *"If I use coin `c`, I need `dp[i-c]` coins for the remaining amount, plus this 1 coin."*
> 
> **Base case:** `dp[0] = 0` (need 0 coins for amount 0)
> 
> **Example:** coins = [1, 3, 4], amount = 6
> ```
> dp[0] = 0
> dp[1] = dp[1-1] + 1 = dp[0] + 1 = 1         → use coin 1
> dp[2] = dp[2-1] + 1 = dp[1] + 1 = 2         → use coin 1
> dp[3] = min(dp[3-1]+1, dp[3-3]+1) = min(3,1) = 1  → use coin 3
> dp[4] = min(dp[4-1]+1, dp[4-3]+1, dp[4-4]+1) = min(2,2,1) = 1 → use coin 4
> dp[5] = min(dp[4]+1, dp[2]+1) = min(2,3) = 2 → use coins 1+4
> dp[6] = min(dp[5]+1, dp[3]+1, dp[2]+1) = min(3,2,3) = 2 → use coins 3+3
> ```

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int coinChange(vector<int>& coins, int amount) {
        // dp[i] = min coins for amount i
        vector<int> dp(amount + 1, INT_MAX);
        dp[0] = 0;
        
        for (int i = 1; i <= amount; i++) {
            for (int coin : coins) {
                if (coin <= i && dp[i - coin] != INT_MAX) {
                    dp[i] = min(dp[i], dp[i - coin] + 1);
                }
            }
        }
        return dp[amount] == INT_MAX ? -1 : dp[amount];
    }
};
```

**Complexity:** O(amount × coins) time, O(amount) space

---

## ⭐ Problem 2: Longest Increasing Subsequence — LIS (LC 300) — ==HIGH PROBABILITY==

### Problem
Return the length of the longest strictly increasing subsequence.

### 🧠 Intuition Builder

> [!example]- **Two approaches — O(n²) DP and O(n log n) binary search (click)**
> 
> **Approach 1: Classic DP — O(n²)**
> - `dp[i]` = length of LIS ending at index `i`
> - For each `j < i`: if `nums[j] < nums[i]`, then `dp[i] = max(dp[i], dp[j] + 1)`
> - *"If I can extend the LIS ending at `j` with `nums[i]`, do it."*
> 
> **Approach 2: Binary Search — O(n log n)** (==use this in OA==)
> - Maintain a `tails` array where `tails[k]` = smallest possible tail element for LIS of length `k+1`
> - For each number:
>   - If it's bigger than all tails → extend LIS (append)
>   - Else → replace the first tail that's ≥ it (binary search)
> 
> **Why does replacement work?** By keeping tails as small as possible, we maximize future extension potential.

### ✅ Solution — O(n log n) (Optimal)

```cpp
class Solution {
public:
    int lengthOfLIS(vector<int>& nums) {
        vector<int> tails; // tails[i] = smallest tail of LIS with length i+1
        
        for (int num : nums) {
            // Find first element in tails >= num
            auto it = lower_bound(tails.begin(), tails.end(), num);
            
            if (it == tails.end()) {
                tails.push_back(num); // Extend LIS
            } else {
                *it = num; // Replace with smaller value (keeps option open)
            }
        }
        return tails.size();
    }
};
```

### 🔍 Dry Run

```
nums = [10, 9, 2, 5, 3, 7, 101, 18]

num=10:  tails=[10]           (start LIS)
num=9:   tails=[9]            (replace 10→9, smaller tail is better)
num=2:   tails=[2]            (replace 9→2)
num=5:   tails=[2,5]          (5 > 2, extend)
num=3:   tails=[2,3]          (replace 5→3, LIS of len 2 now ends at 3)
num=7:   tails=[2,3,7]        (7 > 3, extend)
num=101: tails=[2,3,7,101]    (extend)
num=18:  tails=[2,3,7,18]     (replace 101→18)

Answer: tails.size() = 4 ✅
LIS = [2, 3, 7, 18] or [2, 5, 7, 101] etc. (multiple valid)
```

---

## ⭐ Problem 3: House Robber (LC 198)

### Problem
Can't rob two adjacent houses. Find maximum money.

### 🧠 Intuition
> For each house: **rob it** (skip previous, take `dp[i-2] + nums[i]`) OR **skip it** (`dp[i-1]`)

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int rob(vector<int>& nums) {
        int n = nums.size();
        if (n == 1) return nums[0];
        
        int prev2 = 0, prev1 = 0; // Space optimized
        
        for (int num : nums) {
            int curr = max(prev1, prev2 + num);
            prev2 = prev1;
            prev1 = curr;
        }
        return prev1;
    }
};
```

---

## ⭐ Problem 4: Climbing Stairs (LC 70) — Quick Warmup

```cpp
class Solution {
public:
    int climbStairs(int n) {
        if (n <= 2) return n;
        int prev2 = 1, prev1 = 2;
        for (int i = 3; i <= n; i++) {
            int curr = prev1 + prev2;
            prev2 = prev1;
            prev1 = curr;
        }
        return prev1;
    }
};
```

---

## ⭐ Problem 5: 0/1 Knapsack (Classic — MCQ favorite)

### 🧠 State: `dp[i][w]` = max value using first `i` items with capacity `w`
### Transition: `dp[i][w] = max(dp[i-1][w], dp[i-1][w-wt[i]] + val[i])`

```cpp
int knapsack(vector<int>& wt, vector<int>& val, int W) {
    int n = wt.size();
    vector<vector<int>> dp(n + 1, vector<int>(W + 1, 0));
    
    for (int i = 1; i <= n; i++) {
        for (int w = 0; w <= W; w++) {
            dp[i][w] = dp[i - 1][w]; // Don't take item i
            if (wt[i - 1] <= w) {
                dp[i][w] = max(dp[i][w], dp[i - 1][w - wt[i - 1]] + val[i - 1]);
            }
        }
    }
    return dp[n][W];
}
```

### Space Optimized (1D):

```cpp
int knapsack(vector<int>& wt, vector<int>& val, int W) {
    int n = wt.size();
    vector<int> dp(W + 1, 0);
    
    for (int i = 0; i < n; i++) {
        for (int w = W; w >= wt[i]; w--) { // 🔑 Reverse order!
            dp[w] = max(dp[w], dp[w - wt[i]] + val[i]);
        }
    }
    return dp[W];
}
```

> [!warning] **Why reverse in 1D?** Forward order would use the current item multiple times (unbounded knapsack). Reverse ensures each item used at most once.

---

## ⭐ Problem 6: Longest Common Subsequence — LCS (LC 1143)

```cpp
class Solution {
public:
    int longestCommonSubsequence(string text1, string text2) {
        int m = text1.size(), n = text2.size();
        vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
        
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (text1[i - 1] == text2[j - 1]) {
                    dp[i][j] = dp[i - 1][j - 1] + 1;
                } else {
                    dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
                }
            }
        }
        return dp[m][n];
    }
};
```

---

## ⭐ Problem 7: Unique Paths (LC 62) — Grid DP

```cpp
class Solution {
public:
    int uniquePaths(int m, int n) {
        vector<vector<int>> dp(m, vector<int>(n, 1));
        
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
            }
        }
        return dp[m - 1][n - 1];
    }
};
```

---

## 🧩 DP Pattern Quick Reference

| Problem Type | State | Transition |
|-------------|-------|------------|
| **Min coins** | `dp[i]` = min coins for amount `i` | `dp[i] = min(dp[i-c] + 1)` |
| **LIS** | `dp[i]` = LIS length ending at `i` | `dp[i] = max(dp[j] + 1)` for `j<i, nums[j]<nums[i]` |
| **Knapsack** | `dp[i][w]` = max value with `i` items, capacity `w` | Include or exclude item |
| **LCS** | `dp[i][j]` = LCS of first `i` and `j` chars | Match → diagonal+1, else max(up, left) |
| **Grid paths** | `dp[i][j]` = ways to reach (i,j) | `dp[i-1][j] + dp[i][j-1]` |
| **House Robber** | `dp[i]` = max robbery up to house `i` | `max(dp[i-1], dp[i-2] + nums[i])` |

---

## 🏋️ Practice Checklist

- [ ] LC 322 — Coin Change ⭐ ==HIGH PRIORITY==
- [ ] LC 300 — Longest Increasing Subsequence ⭐ ==HIGH PRIORITY==
- [ ] LC 198 — House Robber
- [ ] LC 70 — Climbing Stairs
- [ ] LC 1143 — Longest Common Subsequence
- [ ] LC 62 — Unique Paths
- [ ] LC 416 — Partition Equal Subset Sum (Knapsack variant)

---

> [!success] **DP fundamentals solid. Next →** [[06-Graph-BFS-DFS]]

#dynamic-programming #dp #knapsack #lis #optmyzr
