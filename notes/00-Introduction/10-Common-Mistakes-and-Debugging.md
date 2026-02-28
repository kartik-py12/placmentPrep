# 🐛 Common Mistakes & Debugging — The Hunter's Survival Guide

> *"A hunter who doesn't learn from failed dungeons… doesn't survive the next one."*
> — Solo Leveling vibes

---

## 🗺️ Navigation

> [!abstract] Series Links
> ← [[09-Space-Optimization-Guide]] | [[00-DP-Master-Index]] | Next: 1D DP Arc →

---

You've learned the theory. You've seen the jutsu. But every shinobi gets hit in their first real battle. This note is your **field medic kit** — the 10 deadliest traps in DP, how to spot them, and how to fix them *fast*.

```mermaid
pie title Where Beginners Lose Marks
    "Wrong Base Case" : 25
    "Off-by-One / Loop Direction" : 20
    "Wrong Recurrence" : 15
    "INT_MAX Overflow" : 10
    "Wrong Return Cell" : 10
    "Memo Init Mistake" : 8
    "Pick/Not-Pick Confusion" : 7
    "Post-fill Table Mutation" : 5
```

---

## ☠️ Mistake #1 — Wrong Base Case

> [!danger] The Silent Killer
> **Frequency:** ⭐⭐⭐⭐⭐ (Most common mistake in DP)
> 
> Your base case is the **foundation of Konoha**. If it cracks, *everything* collapses.

### 🔴 The Trap

```c
// ❌ WRONG: Forgot what happens when NO coins are needed
int coinChange(int coins[], int n, int amount) {
    if (amount < 0) return INT_MAX;  // ← What about amount == 0 ??
    // ...
}
```

### 🟢 The Fix

```c
// ✅ CORRECT
int coinChange(int coins[], int n, int amount) {
    if (amount == 0) return 0;       // Need 0 coins for amount 0
    if (amount < 0) return INT_MAX;  // Impossible
    // ...
}
```

> [!tip] Base Case Checklist
> Ask yourself THREE questions:
> 1. **What's the smallest valid input?** (usually `n == 0` or `amount == 0`)
> 2. **What's the answer for that input?** (0? 1? true? false?)
> 3. **What makes the problem IMPOSSIBLE?** (return `INT_MAX`, `-1`, `false`)

---

## ☠️ Mistake #2 — Off-by-One Errors

> [!danger] The Boundary Demon
> **Frequency:** ⭐⭐⭐⭐⭐
> 
> Like Luffy punching *just past* the enemy — close but completely wrong.

### 🔴 The Trap

```c
// ❌ dp has n+1 slots but loop only fills n
int dp[n + 1];
for (int i = 1; i < n; i++) {   // ← Should be i <= n
    dp[i] = dp[i-1] + dp[i-2];
}
return dp[n];  // 💀 dp[n] was never filled!
```

### 🟢 The Fix

```c
// ✅ Loop goes up to AND INCLUDING n
int dp[n + 1];
dp[0] = 0; dp[1] = 1;
for (int i = 2; i <= n; i++) {   // ← i <= n
    dp[i] = dp[i-1] + dp[i-2];
}
return dp[n];  // ✅ Correct
```

> [!warning] Golden Rule
> **If you return `dp[n]`, your loop MUST reach `i = n`.**
> **If you return `dp[n-1]`, your loop MUST reach `i = n-1`.**
> 
> Always trace the LAST iteration manually!

---

## ☠️ Mistake #3 — Wrong Loop Direction

> [!danger] The Reverse Curse
> **Frequency:** ⭐⭐⭐⭐
> 
> Naruto running *towards* the Hidden Leaf when the mission is in the Sand Village.

### The Rule (Burn This Into Memory)

```mermaid
flowchart LR
    A["Recursion goes<br>TOP → DOWN<br>f(n) → f(0)"] -->|"Flip it!"| B["Tabulation goes<br>BOTTOM → UP<br>i=0 → i=n"]
    
    C["Recursion goes<br>f(i,j) → f(i+1,j)"] -->|"Flip it!"| D["Tabulation goes<br>i = n-1 down to 0"]
```

### 🔴 The Trap

```c
// Recursion: f(i) depends on f(i+1) and f(i+2)
// ❌ Tabulation going LEFT to RIGHT — dp[i+1] isn't filled yet!
for (int i = 0; i <= n; i++) {
    dp[i] = dp[i+1] + dp[i+2];  // 💀 Reading garbage values
}
```

### 🟢 The Fix

```c
// ✅ Since f(i) needs f(i+1), fill RIGHT to LEFT
for (int i = n - 2; i >= 0; i--) {
    dp[i] = dp[i+1] + dp[i+2];  // ✅ Both already filled
}
```

> [!tip] Quick Check
> Before writing the loop, ask:
> **"Does `dp[i]` need values AHEAD of it or BEHIND it?"**
> - Needs values **behind** (dp[i-1], dp[i-2]) → loop **forward** (i = 0 → n)
> - Needs values **ahead** (dp[i+1], dp[i+2]) → loop **backward** (i = n → 0)

---

## ☠️ Mistake #4 — INT_MAX Overflow

> [!danger] The Chakra Overflow 💥
> **Frequency:** ⭐⭐⭐⭐
> 
> When Naruto puts too much chakra into Rasengan and it EXPLODES in his hand.

### 🔴 The Trap

```c
// Minimization problem: "minimum coins to make amount"
int res = INT_MAX;
for (int i = 0; i < n; i++) {
    int sub = coinChange(coins, n, amount - coins[i]);
    res = min(res, sub + 1);  // 💀 sub is INT_MAX → INT_MAX + 1 = NEGATIVE!
}
```

**INT_MAX + 1 = −2147483648** in C. Your "minimum" becomes a massive *negative* number. GG.

### 🟢 The Fix

```c
// ✅ ALWAYS guard before adding to INT_MAX
for (int i = 0; i < n; i++) {
    int sub = coinChange(coins, n, amount - coins[i]);
    if (sub != INT_MAX) {           // ← Guard clause!
        res = min(res, sub + 1);
    }
}
```

> [!warning] Rule
> **NEVER do `INT_MAX + anything` without checking first.**
> 
> This applies to ANY minimization DP that uses `INT_MAX` as "impossible":
> - Coin Change
> - Minimum Path Sum
> - Min Cost Climbing Stairs
> - Rod Cutting (min cost version)

---

## ☠️ Mistake #5 — Returning the Wrong Cell

> [!danger] The Wrong Treasure Chest
> **Frequency:** ⭐⭐⭐
> 
> Luffy finds One Piece but opens the wrong chest. The answer was RIGHT THERE.

### 🔴 The Trap

```c
// 0/1 Knapsack — which cell has the answer?
// ❌ Returning dp[0][0] when answer is at dp[n][W]
return dp[0][0];  // 💀 This is the BASE CASE, not the answer!
```

### 🟢 The Rule

| Approach | You Return |
|----------|-----------|
| Recursion starts at `f(n, W)` going DOWN | Tabulation answer at `dp[n][W]` |
| Recursion starts at `f(0, 0)` going UP | Tabulation answer at `dp[n-1][target]` |
| Grid: top-left to bottom-right | `dp[m-1][n-1]` |
| Subsequence: strings of len m, n | Usually `dp[m][n]` |

> [!tip] Quick Trick
> **The return cell in tabulation = the STARTING call in recursion.**
> 
> If recursion starts as `solve(0, 0)` and fills toward `(n, W)`:
> - Tabulation loop: `i=0→n`, `j=0→W`
> - Answer: `dp[n][W]`
> 
> If recursion starts as `solve(n-1, W)` and fills toward `(0, 0)`:
> - Tabulation loop: `i=0→n-1`, `j=0→W` (or reversed)
> - Answer: `dp[n-1][W]` or `dp[0][W]` depending on direction

---

## ☠️ Mistake #6 — Wrong Memo Initialization

> [!danger] The False Memory
> **Frequency:** ⭐⭐⭐
> 
> Like Itachi's Genjutsu — your memo table *thinks* it has an answer, but it's fake.

### 🔴 The Trap

```c
int memo[1001];
memset(memo, 0, sizeof(memo));  // 💀 0 could be a VALID answer!

int solve(int n) {
    if (memo[n] != 0) return memo[n];  // ← Skips states where answer IS 0!
    // ...
}
```

### 🟢 The Fix

```c
int memo[1001];
memset(memo, -1, sizeof(memo));  // ✅ -1 means "not computed"

int solve(int n) {
    if (memo[n] != -1) return memo[n];  // ✅ Only skips actually-computed states
    // ...
}
```

> [!warning] When −1 Doesn't Work
> If your answer CAN be −1 (e.g., "find max profit, could be negative"), use a **separate visited array**:
> ```c
> int memo[1001];
> int visited[1001];  // 0 = not computed, 1 = computed
> memset(visited, 0, sizeof(visited));
> 
> int solve(int n) {
>     if (visited[n]) return memo[n];
>     visited[n] = 1;
>     memo[n] = /* ... */;
>     return memo[n];
> }
> ```

---

## ☠️ Mistake #7 — Pick/Not-Pick Confusion

> [!danger] The Choice Paralysis
> **Frequency:** ⭐⭐⭐
> 
> Like choosing between Gear 4 forms — pick the wrong one and you're toast.

### 🔴 The Trap — Knapsack

```c
// ❌ When you PICK item i, you move to i+1 but ALSO reduce capacity
// But this code doesn't reduce capacity!
int pick = val[i] + solve(i + 1, W);       // 💀 W should be W - wt[i]
int notPick = solve(i + 1, W);
```

### 🟢 The Fix

```c
// ✅ Pick: use item i → add value, reduce capacity, move to next
int pick = val[i] + solve(i + 1, W - wt[i]);  // ✅ Capacity reduced
int notPick = solve(i + 1, W);                 // ✅ Skip item, keep capacity
return max(pick, notPick);
```

### 🔴 The Trap — Unbounded Knapsack

```c
// ❌ UNBOUNDED means you CAN reuse item i, but this moves to i+1
int pick = val[i] + solve(i + 1, W - wt[i]);  // 💀 Should stay at i!
```

### 🟢 The Fix

```c
// ✅ UNBOUNDED: stay at i (can pick same item again)
int pick = val[i] + solve(i, W - wt[i]);   // ✅ Stay at index i
int notPick = solve(i + 1, W);              // ✅ Move to next
```

> [!abstract] Pick/Not-Pick Cheat Sheet
> | Problem Type | Pick | Not-Pick |
> |---|---|---|
> | 0/1 Knapsack | `val[i] + f(i+1, W-wt[i])` | `f(i+1, W)` |
> | Unbounded Knapsack | `val[i] + f(i, W-wt[i])` | `f(i+1, W)` |
> | Subset Sum | `f(i+1, target-arr[i])` | `f(i+1, target)` |
> | Coin Change (unbounded) | `1 + f(i, amount-coin[i])` | `f(i+1, amount)` |

---

## ☠️ Mistake #8 — Modifying Table After Filling

> [!danger] The Forbidden Edit
> **Frequency:** ⭐⭐
> 
> Like rewriting the ninja scroll AFTER the mission — it corrupts everything.

### 🔴 The Trap

```c
// Fill the table
for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= W; j++) {
        dp[i][j] = max(dp[i-1][j], val[i-1] + dp[i-1][j-wt[i-1]]);
    }
}

// ❌ "Let me just adjust this one cell..."
dp[0][0] = 1;       // 💀 Other cells already used dp[0][0] = 0!
dp[n][W] += bonus;  // 💀 This wasn't part of the recurrence!
```

> [!success] Rule
> **Once the DP table is filled, it is READ-ONLY.**
> 
> The only thing you do after filling is READ the answer cell. Period.
> 
> If you need post-processing, store the result in a SEPARATE variable:
> ```c
> int answer = dp[n][W];
> answer += bonus;  // ✅ Separate variable, table untouched
> ```

---

## ☠️ Mistake #9 — Wrong Recurrence for Problem Type

> [!danger] The Wrong Jutsu
> **Frequency:** ⭐⭐⭐
> 
> Using Fire Style when you need Water Style. The technique is real, but it's the WRONG one.

### Common Mix-ups

```c
// ❌ Using MAX when problem asks for COUNT
dp[i] = max(dp[i-1], dp[i-2] + val[i]);  // This finds MAX VALUE

// ✅ COUNT of ways: use ADDITION
dp[i] = dp[i-1] + dp[i-2];               // This counts WAYS
```

> [!abstract] Problem Type → Operation Map
> | Problem Asks For | Recurrence Uses |
> |---|---|
> | **Maximum** value/profit | `max(option1, option2)` |
> | **Minimum** cost/coins | `min(option1, option2)` |
> | **Count** of ways | `option1 + option2` |
> | **Is it possible?** (T/F) | `option1 \|\| option2` |
> | **Longest** subsequence | `max(...)` with conditions |
> 
> **NEVER** use `max` when counting ways, or `+` when finding minimum!

---

## ☠️ Mistake #10 — Not Handling Edge Cases

> [!danger] The Unguarded Gate
> **Frequency:** ⭐⭐⭐
> 
> Even the strongest hunter dies to a trap at the dungeon entrance.

### Edge Cases to ALWAYS Check

```c
// ❌ Jumping straight into DP without checking
int solve(int arr[], int n, int target) {
    int dp[n + 1][target + 1];
    // ... 💀 What if n == 0? What if target == 0?
}

// ✅ Handle edges FIRST
int solve(int arr[], int n, int target) {
    if (n == 0) return target == 0 ? 1 : 0;
    if (target == 0) return 1;  // Empty subset
    if (target < 0) return 0;
    // NOW do DP...
}
```

> [!warning] Edge Case Checklist
> Before coding, check:
> - [ ] `n == 0` (empty array/string)
> - [ ] `target == 0` or `amount == 0`
> - [ ] `n == 1` (single element)
> - [ ] Negative values in input
> - [ ] Target larger than sum of all elements
> - [ ] All elements are the same

---

## 🔧 Debugging Toolkit — When Your DP is Wrong

> *"When a dungeon seems impossible, a smart hunter maps the terrain."*

### 🛠️ Step 1: Print the DP Table

> [!tip] The Table Never Lies
> When your answer is wrong, **print the entire DP table**. 90% of bugs become obvious.

```c
// Utility: Print 2D DP table
void printDP(int rows, int cols, int dp[rows][cols]) {
    printf("\n=== DP TABLE ===\n");
    printf("     ");
    for (int j = 0; j < cols; j++) printf("%4d", j);
    printf("\n");
    
    for (int i = 0; i < rows; i++) {
        printf("[%2d] ", i);
        for (int j = 0; j < cols; j++) {
            if (dp[i][j] == INT_MAX)
                printf(" INF");
            else
                printf("%4d", dp[i][j]);
        }
        printf("\n");
    }
    printf("================\n");
}
```

### 🛠️ Step 2: Trace a Single Cell

> [!tip] Cell Autopsy
> Pick a cell with a wrong value. Manually compute what it SHOULD be using your recurrence.

```
Cell dp[2][3] = 7   ← What your code gives
Manual trace:
  dp[2][3] = max(dp[1][3], val[2] + dp[1][3-wt[2]])
           = max(dp[1][3], 4 + dp[1][1])
           = max(5, 4 + 3)
           = max(5, 7) = 7  ← If this matches, cell is correct
                              If not, find where the sub-values diverge
```

### 🛠️ Step 3: Compare Memo vs Tabulation

> [!tip] The Litmus Test
> If your memoization gives the right answer but tabulation doesn't (or vice versa), the bug is in the **conversion**, not the recurrence.
> 
> Common conversion bugs:
> - Loop direction flipped
> - Base cases not matching
> - Array indexing off by 1
> - `dp` dimensions wrong

### 🛠️ Step 4: Test with Trivial Input

```c
// Test with n=1, smallest possible input
// If even THIS is wrong, your base case is broken
int arr[] = {5};
printf("%d\n", solve(arr, 1, 5));   // Should be obvious (1? true? 5?)
printf("%d\n", solve(arr, 1, 0));   // Edge: target = 0
printf("%d\n", solve(arr, 1, 100)); // Edge: impossible target
```

---

## 🏥 The Emergency Flowchart

> When your DP is giving wrong answers, follow this:

```mermaid
flowchart TD
    A["🐛 Wrong Answer"] --> B{"Does recursion<br>give correct answer?"}
    B -->|"No"| C["Fix your RECURRENCE<br>or BASE CASE"]
    B -->|"Yes"| D{"Does memoization<br>give correct answer?"}
    D -->|"No"| E["Check memo INIT<br>(-1 not 0?)<br>Check memo KEY"]
    D -->|"Yes"| F{"Does tabulation<br>give correct answer?"}
    F -->|"No"| G["Check LOOP DIRECTION<br>Check ARRAY SIZE<br>Check BASE CASE placement<br>Check RETURN CELL"]
    F -->|"Yes"| H{"Does space-optimized<br>give correct answer?"}
    H -->|"No"| I["Check VARIABLE SWAP<br>Check INNER LOOP direction<br>Check lost dimensions"]
    H -->|"Yes"| J["✅ All good!"]
    
    C --> K["Print recursive calls<br>with parameters"]
    E --> L["Print memo table<br>after each update"]
    G --> M["Print full DP table"]
    I --> N["Print prev/curr<br>after each row"]

    style A fill:#ff4444,color:#fff
    style J fill:#00cc66,color:#fff
```

---

## ✅ Pre-Coding Checklist — The Hunter's Pre-Raid Protocol

> [!success] Run This EVERY TIME Before Coding DP
> 
> **🎯 Problem Understanding**
> - [ ] What am I optimizing? (max/min/count/boolean)
> - [ ] What are my choices at each step?
> - [ ] What are my constraints?
> 
> **📐 State Design**
> - [ ] What parameters uniquely define a subproblem?
> - [ ] What's the state space size? (will it fit in memory?)
> 
> **🔄 Recurrence**
> - [ ] Does my recurrence use the RIGHT operation? (max/min/+/||)
> - [ ] Pick/not-pick: do I advance index correctly?
> - [ ] Unbounded: do I stay at same index on pick?
> 
> **🏁 Base Cases**
> - [ ] Have I handled ALL base cases?
> - [ ] Is `amount == 0` / `n == 0` covered?
> - [ ] Is the "impossible" case returning the right sentinel?
> 
> **📊 Table Setup**
> - [ ] Array size: `n+1`? `target+1`? Both?
> - [ ] Init values: `0`? `INT_MAX`? `-1`? `false`?
> - [ ] Memo init: `-1` (not `0`)?
> 
> **🔁 Loop Direction**
> - [ ] Does my loop fill dependencies BEFORE they're needed?
> - [ ] Does my loop reach the answer cell?
> 
> **📍 Answer Location**
> - [ ] Am I returning the CORRECT cell?
> - [ ] Does it match my recursion's starting call?

---

## 🎮 Practice — Find the Bug!

> [!question]- Bug Hunt #1: Fibonacci
> ```c
> int fib(int n) {
>     int dp[n];        // 🤔 What's wrong?
>     dp[0] = 0;
>     dp[1] = 1;
>     for (int i = 2; i < n; i++)
>         dp[i] = dp[i-1] + dp[i-2];
>     return dp[n];
> }
> ```
> 
> > [!success]- Answer
> > **TWO bugs:**
> > 1. Array size should be `dp[n+1]` (need index `n`)
> > 2. Loop should be `i <= n`
> > 
> > ```c
> > int dp[n + 1];   // ← Fix 1
> > dp[0] = 0;
> > dp[1] = 1;
> > for (int i = 2; i <= n; i++)  // ← Fix 2
> >     dp[i] = dp[i-1] + dp[i-2];
> > return dp[n];    // ✅ Now valid
> > ```

> [!question]- Bug Hunt #2: Coin Change
> ```c
> int coinChange(int coins[], int n, int amount) {
>     int dp[amount + 1];
>     memset(dp, 0, sizeof(dp));  // 🤔 What's wrong?
>     for (int i = 1; i <= amount; i++) {
>         dp[i] = INT_MAX;
>         for (int j = 0; j < n; j++) {
>             if (coins[j] <= i)
>                 dp[i] = min(dp[i], dp[i - coins[j]] + 1);
>         }
>     }
>     return dp[amount];
> }
> ```
> 
> > [!success]- Answer
> > **INT_MAX overflow!** When `dp[i - coins[j]]` is `INT_MAX`, adding `+1` wraps to negative.
> > 
> > ```c
> > if (coins[j] <= i && dp[i - coins[j]] != INT_MAX)  // ← Add guard
> >     dp[i] = min(dp[i], dp[i - coins[j]] + 1);
> > ```

> [!question]- Bug Hunt #3: 0/1 Knapsack
> ```c
> int knapsack(int wt[], int val[], int n, int W) {
>     int dp[n + 1][W + 1];
>     memset(dp, 0, sizeof(dp));
>     for (int i = 1; i <= n; i++) {
>         for (int j = 1; j <= W; j++) {
>             if (wt[i] <= j)  // 🤔 What's wrong?
>                 dp[i][j] = max(dp[i-1][j], val[i] + dp[i-1][j-wt[i]]);
>             else
>                 dp[i][j] = dp[i-1][j];
>         }
>     }
>     return dp[n][W];
> }
> ```
> 
> > [!success]- Answer
> > **Array indexing!** `wt[i]` and `val[i]` when `i` goes from `1` to `n` — but arrays are 0-indexed in C!
> > 
> > ```c
> > if (wt[i-1] <= j)  // ← Use i-1 for 0-indexed arrays
> >     dp[i][j] = max(dp[i-1][j], val[i-1] + dp[i-1][j-wt[i-1]]);
> > ```

---

## 🧬 TL;DR — The 10 Commandments of DP

> [!abstract] Tattoo These On Your Brain
> 
> | # | Commandment | Quick Fix |
> |---|---|---|
> | 1 | Handle ALL base cases | Check `n==0`, `target==0`, impossible |
> | 2 | Loop must reach answer cell | `i <= n` not `i < n` (if returning `dp[n]`) |
> | 3 | Loop direction matches dependencies | Needs dp[i-1]? Go forward. Needs dp[i+1]? Go backward. |
> | 4 | Never add to INT_MAX | Guard: `if (x != INT_MAX) x + 1` |
> | 5 | Return the RIGHT cell | Return cell = recursion's starting parameters |
> | 6 | Init memo with −1, not 0 | 0 could be a valid answer |
> | 7 | Pick/not-pick: get index right | 0/1: move to `i+1`. Unbounded: stay at `i`. |
> | 8 | Don't modify table after filling | Store answer in separate variable |
> | 9 | Use correct operation | max for maximize, min for minimize, + for count |
> | 10 | Test edge cases FIRST | n=0, n=1, target=0, impossible cases |

---

## 🏁 End of Introduction Arc!

> [!success] Achievement Unlocked: DP Foundations Complete! 🎉
> 
> You've completed all 10 introduction notes. You now know:
> - ✅ What DP is and when to use it
> - ✅ The 6-step framework for solving ANY DP problem
> - ✅ All 7 types of DP problems
> - ✅ Memoization vs Tabulation (and how to convert)
> - ✅ Recursion foundations for DP
> - ✅ Array sizing, initialization, and base cases
> - ✅ Space optimization techniques
> - ✅ The 10 deadliest DP mistakes and how to debug them
> 
> **Next up: Arc 1 — 1D DP** 🚀
> *Starting with Climbing Stairs, Frog Jump, and more!*

---

> *"The difference between a B-Rank and an S-Rank hunter isn't power — it's preparation."*
> — Your Inner Sung Jin-Woo
