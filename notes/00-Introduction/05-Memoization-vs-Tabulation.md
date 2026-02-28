# ⚔️ Memoization vs Tabulation — Top-Down vs Bottom-Up

> *"Two paths to the same power. Choose based on the dungeon."*

---

## 🏔️ The One Piece Analogy

> [!info] Two ways to reach Laugh Tale (the final island):
> 
> **🔽 Memoization (Top-Down) = Starting from Laugh Tale on the map:**
> "I need to reach Laugh Tale. What island comes before it? And before that?..."  
> You trace backward to East Blue, solving islands as you encounter them.
> Like reading a map from **destination → start**.
> 
> **🔼 Tabulation (Bottom-Up) = Starting from East Blue:**  
> "I'm at East Blue. What's the next island? And the next?..."
> You sail forward, island by island, building the path to Laugh Tale.
> Like **actually sailing** the route.

---

## 🔽 Memoization (Top-Down)

```mermaid
graph TD
    BIG["🎯 BIG PROBLEM<br/>solve(n)"] --> M1["solve(n-1)"]
    BIG --> M2["solve(n-2)"]
    M1 --> M3["solve(n-2)"]
    M1 --> M4["solve(n-3)"]
    M3 -.->|"Already cached! ⚡"| CACHE["📦 CACHE"]
    
    style BIG fill:#ff6b6b,color:#fff
    style CACHE fill:#51cf66,color:#fff
```

> [!abstract] How it works
> 1. Start with the **big problem**: `solve(n)`
> 2. Recursively break down to smaller problems
> 3. When you hit a base case → return the known answer
> 4. **Cache** every result before returning
> 5. If you ever see the same problem again → **instantly return cached!**

### Template:
```c
int memo[1001];                    // 📦 The cache
memset(memo, -1, sizeof(memo));    // -1 = "haven't solved this yet"

int solve(int i) {
    if (i == 0) return base_value;          // 🏁 Base case
    if (memo[i] != -1) return memo[i];      // ⚡ Already solved? Return!
    
    memo[i] = /* recurrence formula */;     // 💾 Solve + Store
    return memo[i];                         // 📤 Return cached
}
```

> [!tip] Think of it as
> **"Hey cache, have I solved `solve(5)` before?"**
> - **YES →** Just return the stored answer ⚡
> - **NO →** Solve it, store it, THEN return 💾

---

## 🔼 Tabulation (Bottom-Up)

```mermaid
graph LR
    B0["dp[0]<br/>BASE"] --> B1["dp[1]<br/>BASE"]
    B1 --> B2["dp[2]<br/>✏️"]
    B2 --> B3["dp[3]<br/>✏️"]
    B3 --> B4["dp[4]<br/>✏️"]
    B4 --> B5["dp[5]<br/>🎯 ANS"]
    
    style B0 fill:#51cf66,color:#fff
    style B1 fill:#51cf66,color:#fff
    style B5 fill:#ff6b6b,color:#fff
```

> [!abstract] How it works
> 1. Create a table (array)
> 2. Fill **base cases** first
> 3. **Loop** from smallest → largest, using the recurrence
> 4. Final cell = your answer!

### Template:
```c
int dp[n + 1];                  // 📊 The table

dp[0] = base_value_0;          // 🏁 Base case 1
dp[1] = base_value_1;          // 🏁 Base case 2

for (int i = 2; i <= n; i++) { // 🔁 Fill small → big
    dp[i] = /* recurrence using dp[i-1], dp[i-2] */;
}

return dp[n];                   // 🎯 Answer!
```

---

## ⚖️ Head-to-Head Battle

> [!info] The Complete Comparison

| Feature | 🔽 Memoization | 🔼 Tabulation |
|---------|:-----------:|:-----------:|
| **Direction** | Big → Small → Big | Small → Big |
| **Recursion?** | ✅ Yes | ❌ No (loops) |
| **Stack overflow risk?** | ⚠️ Yes (deep recursion) | ✅ No risk |
| **Computes all states?** | Only what's needed | Everything |
| **Easier to write?** | ✅ Yes (just add cache) | Takes more thought |
| **Space optimizable?** | ❌ Hard (recursion stack) | ✅ Easy! |
| **Function call overhead?** | ⚠️ Yes | ✅ None |

---

## 🤔 When to Use Which?

> [!success] Use **Memoization** when:
> - The recursion is complex and iteration order is hard to figure out
> - Not all states will be visited (sparse problems)
> - You want to **quickly** convert recursion to DP (just add 3 lines!)
> - The problem has complex state transitions (MCM, some string DP)

> [!success] Use **Tabulation** when:
> - You need **space optimization** (this is the main reason!)
> - `n` is large and stack overflow is a concern (n > ~10,000)
> - The loop order is obvious (most 1D and 2D problems)
> - You want the **fastest** runtime (no function call overhead)

> [!warning] In competitive programming / interviews
> **Start with memoization** (faster to code, less error-prone).
> **Convert to tabulation** only if you need space optimization or the interviewer asks.

---

## 💀 The Classic Trap: Forgetting Base Cases

> *Like going into a dungeon without healing potions* ☠️

```c
// ❌ WRONG — WHERE'S THE BASE CASE?!
int solve(int i) {
    if (memo[i] != -1) return memo[i];
    memo[i] = solve(i-1) + solve(i-2);  // 💥 What about i=0? i=1?
    return memo[i];                      // 💥 INFINITE RECURSION → CRASH
}

// ✅ CORRECT — Always handle base cases FIRST  
int solve(int i) {
    if (i <= 1) return i;               // 🏁 Base case — the recursion stops here
    if (memo[i] != -1) return memo[i];  // ⚡ Cache check
    memo[i] = solve(i-1) + solve(i-2);  // 💾 Compute + store
    return memo[i];
}
```

> [!danger] Rule
> **Base case ALWAYS comes before the cache check.** Always. No exceptions.
> 
> Why? Because base cases are the "floor" — they stop recursion from going forever.

---

## 🎯 Cheat Sheet

> [!tip] Quick Decision
> ```
> ┌─ Can I write it iteratively easily?
> │   ├─ YES → Use TABULATION (can space-optimize later)
> │   └─ NO  → Use MEMOIZATION (complex recurrence? just cache it)
> │
> └─ Need space optimization?
>     ├─ YES → Tabulation + optimize
>     └─ NO  → Either works. Memo is often faster to write.
> ```

---

**← [[04-Is-This-DP-Practice]] | Next: [[06-Recursion-Basics-for-DP]] →**

---
#dp #memoization #tabulation #comparison #template
