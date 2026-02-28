# 🗜️ Space Optimization — Carry Only What You Need

> *"Luffy doesn't carry a warehouse on the Sunny. Just enough meat for the next island."* 🍖  
> *Your DP table doesn't need ALL previous values — just the last few.*

---

## 💡 The Core Idea

> [!tip] After writing tabulation, always ask:
> **"How far back does `dp[i]` look?"**
> 
> If it only looks at the last 1-2 values... **you don't need the whole table!**

```mermaid
graph LR
    FULL["📊 Full Table<br/>dp[0] dp[1] dp[2] ... dp[n]<br/>O(n) space"]
    -->|"dp[i] only needs dp[i-1], dp[i-2]"|
    OPT["⭐ Optimized<br/>prev2, prev1<br/>O(1) space!"]
    
    style FULL fill:#ff6b6b,color:#fff
    style OPT fill:#51cf66,color:#fff
```

---

## 📦 Case 1: Keep 2 Variables (1D → O(1))

> *Like a sliding window — only remember the last 2 floors of the dungeon*

### Before — Full Table:
```c
// O(n) space — wasteful! 
int dp[n + 1];
dp[0] = 0;
dp[1] = 1;

for (int i = 2; i <= n; i++) {
    dp[i] = dp[i-1] + dp[i-2];   // only uses i-1 and i-2
}                                  // dp[0]..dp[i-3] are DEAD WEIGHT!
return dp[n];
```

### After — Two Variables:
```c
// O(1) space — perfect! ⚡
int prev2 = 0;   // was dp[i-2], starts as dp[0]
int prev1 = 1;   // was dp[i-1], starts as dp[1]

for (int i = 2; i <= n; i++) {
    int curr = prev1 + prev2;   // dp[i] = dp[i-1] + dp[i-2]
    prev2 = prev1;              // 🔄 slide the window forward
    prev1 = curr;               // 🔄 slide the window forward
}
return prev1;   // 🎯 prev1 = dp[n] at the end
```

> [!info]- 🎬 Watch the shift happen step by step
> ```
> Start:     prev2=0(dp[0])   prev1=1(dp[1])
> 
> i=2: curr = 1+0 = 1
>      prev2=1(dp[1])   prev1=1(dp[2])    ← window slid →
> 
> i=3: curr = 1+1 = 2
>      prev2=1(dp[2])   prev1=2(dp[3])    ← window slid →
> 
> i=4: curr = 2+1 = 3
>      prev2=2(dp[3])   prev1=3(dp[4])    ← window slid →
> 
> i=5: curr = 3+2 = 5
>      prev2=3(dp[4])   prev1=5(dp[5])    ← window slid →
> 
> Answer: prev1 = 5 = dp[5] ✅
> ```

---

## 📦 Case 2: Keep 2 Rows (2D → O(n))

> *Instead of keeping the entire dungeon map, just keep the current floor and the floor above*

### Before — Full 2D Table:
```c
// O(m × n) space
int dp[m][n];
for (int j = 0; j < n; j++) dp[0][j] = 1;  // first row
for (int i = 0; i < m; i++) dp[i][0] = 1;  // first col

for (int i = 1; i < m; i++) {
    for (int j = 1; j < n; j++) {
        dp[i][j] = dp[i-1][j] + dp[i][j-1];
        //         ^^^^^^^^^^^   ^^^^^^^^^^^
        //         prev row      same row (left cell)
    }
}
return dp[m-1][n-1];
```

### After — Two Rows:
```c
// O(n) space!
int prev[n], curr[n];

for (int j = 0; j < n; j++) prev[j] = 1;  // first row = base case

for (int i = 1; i < m; i++) {
    curr[0] = 1;    // first column base case (each row)
    for (int j = 1; j < n; j++) {
        curr[j] = prev[j] + curr[j-1];
        //        ^^^^^^^   ^^^^^^^^^
        //        above      left (already computed this row)
    }
    // 🔄 Swap: current row becomes previous for next iteration
    for (int j = 0; j < n; j++) prev[j] = curr[j];
}
return prev[n-1];
```

### Even Better — Single Row (In-Place):
```c
// O(n) space — even cleaner!
int dp[n];
for (int j = 0; j < n; j++) dp[j] = 1;  // first row

for (int i = 1; i < m; i++) {
    // dp[0] stays 1 (first column)
    for (int j = 1; j < n; j++) {
        dp[j] = dp[j] + dp[j-1];
        //      ^^^^^   ^^^^^^^^
        //      OLD dp[j] = value from prev row (not yet overwritten!)
        //               dp[j-1] = already updated = current row's left
    }
}
return dp[n-1];
```

> [!question]- 🤔 Why does in-place work?
> When we process `dp[j]` left-to-right:
> - `dp[j]` still has the **old value** (from previous row — hasn't been touched yet)
> - `dp[j-1]` has the **new value** (current row — just computed one step ago)
> - So `dp[j] = dp[j](above) + dp[j-1](left)` ✅
> 
> It's like a wave updating left-to-right!

---

## 🧭 Decision Flowchart

```mermaid
graph TD
    Q1{"What does dp[i]<br/>depend on?"}
    
    A1["Only dp[i-1]"] --> R1["✅ 1 variable<br/>O(1) space"]
    A2["dp[i-1] and dp[i-2]"] --> R2["✅ 2 variables<br/>O(1) space"]
    A3["Only prev row<br/>same column"] --> R3["✅ 1D array in-place<br/>O(n) space"]
    A4["Prev row +<br/>left in same row"] --> R4["✅ 1D array left→right<br/>O(n) space"]
    A5["3+ cells from<br/>prev row"] --> R5["⚠️ 2 rows needed<br/>O(n) space"]
    A6["All previous<br/>states"] --> R6["❌ Can't optimize<br/>O(n²) space"]
    
    Q1 --> A1
    Q1 --> A2
    Q1 --> A3
    Q1 --> A4
    Q1 --> A5
    Q1 --> A6
    
    style R1 fill:#51cf66,color:#fff
    style R2 fill:#51cf66,color:#fff
    style R3 fill:#69db7c,color:#333
    style R4 fill:#69db7c,color:#333
    style R5 fill:#ffd43b,color:#333
    style R6 fill:#ff6b6b,color:#fff
```

---

## ☠️ Common Space Optimization Traps

> [!danger] Trap 1: Wrong Shift Order
> ```c
> // ❌ WRONG — you lost prev1 before saving it!
> prev1 = curr;     // prev1 is now curr
> prev2 = prev1;    // prev2 is now ALSO curr! 💀
> 
> // ✅ CORRECT — save prev1 into prev2 FIRST
> prev2 = prev1;    // save old prev1
> prev1 = curr;     // then overwrite prev1
> ```

> [!danger] Trap 2: Forgetting to Reset curr Row
> ```c
> // ❌ WRONG — curr[0] has garbage from last iteration!
> for (int i = 1; i < m; i++) {
>     for (int j = 1; j < n; j++) {
>         curr[j] = prev[j] + curr[j-1];  // curr[0] = ??? 💀
>     }
> }
> 
> // ✅ CORRECT — set curr[0] base case EVERY iteration
> for (int i = 1; i < m; i++) {
>     curr[0] = 1;  // 🏁 reset base case!
>     for (int j = 1; j < n; j++) { ... }
> }
> ```

> [!danger] Trap 3: Returning Wrong Variable
> ```c
> // After the loop ends:
> return prev1;   // ✅ This holds dp[n] (the last computed value)
> return curr;    // ❌ curr was overwritten during the shift!
> ```

---

**← [[08-Array-Sizing-Initialization-BaseCases]] | Next: [[10-Common-Mistakes-and-Debugging]] →**

---
#dp #space-optimization #optimization #technique #critical
