# 🔄 Recursion Basics for DP — The Prerequisite

> *"Before you learn Sage Mode, you must master basic chakra control."* — Fukasaku  
> *Before you learn DP, you must be comfortable with recursion.*

---

## 🤔 What is Recursion?

A function that **calls itself** with a **smaller input** until it reaches a **base case**.

> [!abstract] The 3 Parts of Every Recursive Function
> 
> | Part | What it does | Analogy |
> |------|-------------|---------|
> | 🏁 **Base Case** | Stops the recursion | The bottom floor of the dungeon |
> | 📞 **Recursive Call** | Calls itself with smaller input | Going one floor deeper |
> | 🧩 **Combine** | Uses the returned results | Collecting loot on the way back up |

```c
int solve(problem) {
    if (problem is tiny)           // 🏁 BASE CASE — stop here
        return known_answer;
    
    return combine(                // 🧩 COMBINE the results
        solve(smaller_problem_1),  // 📞 RECURSIVE CALL (go deeper)
        solve(smaller_problem_2)   // 📞 RECURSIVE CALL (go deeper)
    );
}
```

---

## 🏁 Part 1: Base Cases — "When Do I Stop?"

> [!danger] Without a base case, recursion runs FOREVER → Stack Overflow → 💀

The base case is the **smallest input** where you **already know the answer**.

> [!example] Common Base Cases in DP
> 
> | Situation | Base Case | Why |
> |-----------|-----------|-----|
> | Reached index 0 | `if (i == 0) return arr[0]` | First element = known |
> | Reached end of array | `if (i == n) return 0` | Past the end = nothing left |
> | Empty string | `if (i == 0 \|\| j == 0) return 0` | Empty = 0 length |
> | Out of bounds | `if (i < 0) return 0` or `return INF` | Invalid → return "neutral" |
> | Capacity is 0 | `if (W == 0) return 0` | No room → can't take anything |

> [!warning] What to RETURN for out-of-bounds?
> 
> | Problem Type | Return | Why |
> |-------------|--------|-----|
> | **Count ways** | `0` | 0 ways from invalid state |
> | **Find minimum** | `INT_MAX` or `1e9` | So it never gets picked by `min()` |
> | **Find maximum** | `INT_MIN` or `-1e9` | So it never gets picked by `max()` |
> | **Is possible?** | `false` | Invalid = not possible |

---

## 📞 Part 2: The Recursive Call — "Make It Smaller"

You call the **same function** with a **smaller/simpler input**.

> [!example] Examples of "making it smaller"
> ```c
> solve(i - 1)               // Go to previous index
> solve(i + 1)               // Go to next index
> solve(i - 1, j - 1)       // Move diagonally in 2D
> solve(i - 1, W - wt[i])   // Reduce remaining capacity (knapsack)
> ```

---

## 🧭 Part 3: Two Directions of Recursion — THIS IS IMPORTANT!

> [!tip] There are exactly 2 ways to recurse, and they affect your tabulation loop direction!

### Direction A: Start at `n`, go toward `0` ⬅️ *(Most Common)*

> *"I'm at the dungeon boss (floor n). How did I get here?"*

```c
// "I'm at step n. Where did I come from?"
int solve(int n) {
    if (n == 0) return 1;  // 🏁 At step 0 → 1 way (don't move)
    if (n == 1) return 1;  // 🏁 At step 1 → 1 way
    
    // I came from step n-1 (took 1 step) or n-2 (took 2 steps)
    return solve(n - 1) + solve(n - 2);
}
// Call: solve(n)
```

### Direction B: Start at `0`, go toward `n` ➡️

> *"I'm at the dungeon entrance (floor 0). Where can I go?"*

```c
// "I'm at step 0. Where can I go from here?"
int solve(int i, int n) {
    if (i == n) return 1;   // 🏁 Reached step n → 1 way!
    if (i > n) return 0;    // 🏁 Overshot → 0 ways
    
    // I can go to step i+1 or step i+2
    return solve(i + 1, n) + solve(i + 2, n);
}
// Call: solve(0, n)
```

---

### ⚡ Which Direction to Choose? How Does It Affect Tabulation?

> [!danger] THE GOLDEN RULE
> 
> | Recursion Direction | Tabulation Loop | Why |
> |:---:|:---:|------|
> | `solve(n)` → calls `solve(n-1)` → toward 0 | `for(i = 0 → n)` left to right | Fill dependencies first! |
> | `solve(0)` → calls `solve(i+1)` → toward n | `for(i = n → 0)` right to left | Fill dependencies first! |
> 
> **Tabulation goes in the OPPOSITE direction of recursion!**
> 
> Because you must fill `dp[i-1]` BEFORE you compute `dp[i]`.

```
Recursion: n ──────────────────────► 0  (big → small)
           ◄── depends on ──

Tabulation: 0 ──────────────────────► n  (small → big)
            ── fills first ──►
```

---

## 🧠 The Recursive Leap of Faith

> *Sung Jin-Woo doesn't micromanage every shadow soldier. He trusts them to do their job.*
> *You should trust your recursive calls the same way.*

> [!tip] DON'T trace every recursive call in your head!
> 
> **❌ Don't think:**
> > "solve(4) calls solve(3) which calls solve(2) which calls solve(1) which returns 1, then solve(0) returns 1, so solve(2) = 2, then..."
> 
> **✅ DO think:**
> > "solve(n-1) will correctly give me the answer for n-1. I trust it.  
> > solve(n-2) will correctly give me the answer for n-2. I trust it.  
> > I just combine them: `solve(n) = solve(n-1) + solve(n-2)`. Done."

This is the **Leap of Faith** — focus ONLY on:
1. **What does my function return?** (in English!)
2. **What choices do I have at the current step?**
3. **When do I stop?** (base cases)

---

## 🌳 Drawing the Recursion Tree — Your Best Friend

> [!info] Always draw the tree for small inputs (n ≤ 5). It reveals:
> 1. What calls are being made
> 2. Which calls **repeat** (overlap → DP candidate!)
> 3. Where the base cases are

**Example:** `solve(4)` — Climbing stairs (1 or 2 steps)

```
                      solve(4)
                     /         \
               solve(3)        solve(2)
              /       \        /      \
         solve(2)   solve(1) solve(1) solve(0)
         /     \      |        |        |
    solve(1) solve(0) 1        1        1
       |        |
       1        1
```

> [!info] Reading this tree:
> - `solve(2)` called **2 times** → 🔴 overlap!
> - `solve(1)` called **3 times** → 🔴 overlap!
> - Base cases: `solve(0) = 1`, `solve(1) = 1`
> - **Verdict: DP it!** Add memoization to avoid repeat calls.

---

## 🎮 Dungeon Clear!

> [!success] Achievement Unlocked: "Recursion Mastery" 🏆
> - A recursive function has 3 parts: **Base Case + Recursive Call + Combine**
> - Two directions: **n→0** (most common) and **0→n**
> - Tabulation loop goes **OPPOSITE** to recursion
> - Use the **Leap of Faith** — don't trace, just trust
> - **Draw the tree** for small inputs to spot overlap

---

**← [[05-Memoization-vs-Tabulation]] | Next: [[07-Recursion-to-Tabulation-Conversion]] →**

---
#dp #recursion #basics #fundamentals #prerequisite
