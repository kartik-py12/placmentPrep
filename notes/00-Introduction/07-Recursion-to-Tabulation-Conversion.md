# 🔧 Recursion → Memo → Tabulation — The Conversion Recipe

> *"First learn Rasengan. Then add wind nature to make Rasenshuriken."*  
> *First write recursion. Then add cache. Then flatten to loops.*

---

## 🏗️ The 3-Stage Evolution

```mermaid
graph LR
    S1["🔴 Stage 1:<br/>PLAIN RECURSION<br/>(brute force)"] 
    -->|"Add cache"| 
    S2["🟡 Stage 2:<br/>MEMOIZATION<br/>(top-down DP)"]
    -->|"Flip to loops"|
    S3["🟢 Stage 3:<br/>TABULATION<br/>(bottom-up DP)"]
    -->|"Shrink table"|
    S4["⭐ Stage 4:<br/>SPACE OPTIMIZED"]
    
    style S1 fill:#ff6b6b,color:#fff
    style S2 fill:#ffd43b,color:#333
    style S3 fill:#51cf66,color:#fff
    style S4 fill:#7950f2,color:#fff
```

> [!tip] This is a MECHANICAL process!
> You don't need to "think" differently at each stage. Follow the recipe, and the conversion happens automatically.

---

## 🔴 Stage 1: Pure Recursion — Brute Force

> *"Just fight the dungeon boss with your bare fists. Understand the problem first."*

```c
#include <stdio.h>

// What does fib(n) return? → The nth Fibonacci number
int fib(int n) {
    // 🏁 BASE CASE: we know these answers already
    if (n == 0) return 0;   // fib(0) = 0
    if (n == 1) return 1;   // fib(1) = 1
    
    // 📞 RECURSIVE CASE: break into smaller problems
    return fib(n - 1) + fib(n - 2);
}

int main() {
    printf("%d\n", fib(6));  // Output: 8
    return 0;
}
```

> [!danger] Time: O(2ⁿ) — exponential! Like fighting every enemy twice! 💀

---

## 🟡 Stage 2: Memoization — Add the Cache

> *Sung Jin-Woo stores defeated monarchs as shadow soldiers. Store solved subproblems as cache entries.*

> [!abstract] The Mechanical Steps
> 
> | Step | What to do | Why |
> |:---:|-----------|-----|
> | 2a | Look at **which parameters change** in recursive calls | These → dimensions of cache |
> | 2b | Create cache array, fill with `-1` | `-1` means "not solved yet" |
> | 2c | After base case: **check cache** | Already solved? Return instantly! |
> | 2d | Before returning: **store in cache** | Save for future use |

```c
#include <stdio.h>
#include <string.h>

int memo[1001];  // 📦 Cache (size = max n + 1)

int fib(int n) {
    // 🏁 BASE CASE — exactly the same as before
    if (n == 0) return 0;
    if (n == 1) return 1;
    
    // ⚡ Step 2c: CHECK CACHE — "Have I solved fib(n) before?"
    if (memo[n] != -1) return memo[n];
    
    // 💾 Step 2d: SOLVE → STORE → RETURN
    memo[n] = fib(n - 1) + fib(n - 2);
    return memo[n];
}

int main() {
    memset(memo, -1, sizeof(memo));  // Step 2b: init all to -1
    printf("%d\n", fib(6));          // Output: 8
    return 0;
}
```

> [!success] Time: O(n) — each state computed ONCE! ⚡
> Space: O(n) — cache array + recursion stack

---

## 🟢 Stage 3: Tabulation — Flip to Loops

> *Stop teleporting between dungeon floors. Walk from floor 0 upward, clearing each room systematically.*

> [!abstract] The Mechanical Steps
> 
> | Step | What to do |
> |:---:|-----------|
> | 3a | Create dp table — **same dimensions** as memo cache |
> | 3b | Fill **base cases** into the table |
> | 3c | Figure out **loop direction** (OPPOSITE of recursion!) |
> | 3d | Copy the **recurrence** — replace `solve()` calls with `dp[]` lookups |
> | 3e | **Answer** is at `dp[starting index of recursion]` |

```c
#include <stdio.h>

int main() {
    int n = 6;
    int dp[n + 1];   // Step 3a: same dimension as memo
    
    // Step 3b: 🏁 FILL BASE CASES
    dp[0] = 0;   // fib(0) = 0
    dp[1] = 1;   // fib(1) = 1
    
    // Step 3c: 🧭 LOOP DIRECTION
    // Recursion: fib(n) → fib(n-1) → fib(n-2) → ... → fib(0)
    //            Goes n → 0 (big to small)
    // Tabulation: OPPOSITE → Goes 0 → n (small to big) ✅
    
    for (int i = 2; i <= n; i++) {
        // Step 3d: Copy recurrence. Replace fib() → dp[]
        // Was: return fib(n-1) + fib(n-2)
        // Now: dp[i] = dp[i-1] + dp[i-2]
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    
    // Step 3e: 🎯 Answer at dp[n] (recursion started at solve(n))
    printf("%d\n", dp[n]);   // Output: 8
    return 0;
}
```

> [!success] Time: O(n) | Space: O(n) — no recursion stack!

---

## ⭐ Stage 4: Space Optimization

> *Luffy doesn't carry a library. Just the Vivre Card he needs.*

```c
#include <stdio.h>

int main() {
    int n = 6;
    
    // dp[i] only uses dp[i-1] and dp[i-2]
    // So keep only 2 variables!
    int prev2 = 0;   // dp[i-2], starts as dp[0]
    int prev1 = 1;   // dp[i-1], starts as dp[1]
    
    for (int i = 2; i <= n; i++) {
        int curr = prev1 + prev2;  // dp[i] = dp[i-1] + dp[i-2]
        prev2 = prev1;             // shift window →
        prev1 = curr;              // shift window →
    }
    
    printf("%d\n", prev1);   // Output: 8
    return 0;
}
```

> [!success] Time: O(n) | Space: O(1) — MAXIMUM OPTIMIZATION! 🏆

---

## 🧭 The Loop Direction — Detailed Rules

> [!danger] This is where 90% of tabulation bugs come from. Memorize this!

> [!abstract] THE GOLDEN RULE
> **Tabulation loop = OPPOSITE direction of recursion**
> 
> | Recursion Pattern | Loop Direction | Why |
> |:---:|:---:|------|
> | `solve(i)` calls `solve(i-1)` | `for(i = 0 → n)` ➡️ | dp[i-1] must be filled before dp[i] |
> | `solve(i)` calls `solve(i+1)` | `for(i = n → 0)` ⬅️ | dp[i+1] must be filled before dp[i] |
> | `solve(i,j)` calls `solve(i-1,j)` & `solve(i,j-1)` | `i: 0→m`, `j: 0→n` | Fill top-left → bottom-right |
> | `solve(i,j)` calls `solve(i+1,j)` & `solve(i,j+1)` | `i: m→0`, `j: n→0` | Fill bottom-right → top-left |

> [!example]- 🔍 Visual: Why direction matters (click to expand)
> 
> If `dp[5]` needs `dp[4]` and `dp[3]`:
> ```
> ✅ Correct: Fill LEFT → RIGHT
>    dp[0] → dp[1] → dp[2] → dp[3] → dp[4] → dp[5]
>    When we compute dp[5], dp[4] and dp[3] are ALREADY FILLED ✓
> 
> ❌ WRONG: Fill RIGHT → LEFT
>    dp[5] → dp[4] → dp[3] → dp[2] → dp[1] → dp[0]
>    When we compute dp[5], dp[4] and dp[3] are EMPTY! ✗ 💥
> ```

---

## 🎯 Where Is the Answer?

> [!tip] The answer in tabulation = `dp[wherever recursion STARTED]`
> 
> | Recursion call | Answer in tabulation |
> |:---:|:---:|
> | `solve(n)` | `dp[n]` |
> | `solve(n-1)` | `dp[n-1]` |
> | `solve(0)` | `dp[0]` |
> | `solve(0, 0)` | `dp[0][0]` |
> | `solve(m-1, n-1)` | `dp[m-1][n-1]` |

---

## 🗺️ 2D Example: Grid Paths

> [!example]- Full 2D conversion example (click to expand)
> 
> ### Recursion:
> ```c
> int solve(int i, int j) {
>     if (i == 0 && j == 0) return 1;   // base: start cell
>     if (i < 0 || j < 0) return 0;     // base: out of bounds
>     return solve(i-1, j) + solve(i, j-1);  // came from up or left
> }
> // Call: solve(m-1, n-1)
> ```
> 
> ### Tabulation:
> ```c
> int dp[m][n];
> dp[0][0] = 1;   // base case
> 
> // Recursion calls solve(i-1, j) and solve(i, j-1)
> // Goes toward smaller → Tabulation: loop from 0 → big
> for (int i = 0; i < m; i++) {
>     for (int j = 0; j < n; j++) {
>         if (i == 0 && j == 0) continue;
>         int up   = (i > 0) ? dp[i-1][j] : 0;
>         int left = (j > 0) ? dp[i][j-1] : 0;
>         dp[i][j] = up + left;
>     }
> }
> return dp[m-1][n-1];   // recursion started at solve(m-1, n-1)
> ```

---

## ✅ Quick Conversion Checklist

> [!tip] Print this and stick it on your wall
> ```
> □ 1. Write PURE RECURSION first (no optimization)
> □ 2. What parameters change? → dimensions of dp table
> □ 3. Add memo cache → MEMOIZATION done! ✅
> □ 4. Create dp table (same dimensions)
> □ 5. Fill BASE CASES in the table
> □ 6. Loop in OPPOSITE direction of recursion
> □ 7. Replace solve() calls → dp[] lookups
> □ 8. Answer = dp[recursion starting index]
> □ 9. (Optional) Space optimize → keep only needed prev values
> ```

---

**← [[06-Recursion-Basics-for-DP]] | Next: [[08-Array-Sizing-Initialization-BaseCases]] →**

---
#dp #conversion #recursion-to-dp #tabulation #memoization #methodology #critical
