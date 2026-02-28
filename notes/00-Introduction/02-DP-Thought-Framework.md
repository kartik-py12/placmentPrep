# 🧩 The DP Thought Framework — Your 6-Step Jutsu

> *"There's no shortcut to becoming Hokage."* — Naruto  
> But there IS a 6-step framework that works on EVERY DP problem. Learn it once, use it forever.

---

## 📜 The Sacred Scroll — 6 Steps to Solve ANY DP Problem

> [!important] The 6 Steps (Memorize These!)
> 
> | Step | Name | One-Line Summary |
> |:---:|------|-----------------|
> | 1️⃣ | **Think Recursively** | "What choices do I have at this state?" |
> | 2️⃣ | **Identify the State** | "What changes between calls? → That's `dp[i]`" |
> | 3️⃣ | **Write the Recurrence** | "English first, formula second" |
> | 4️⃣ | **Memoization** | "Add a cache to your recursion" |
> | 5️⃣ | **Tabulation** | "Flip it — fill a table with loops" |
> | 6️⃣ | **Space Optimize** | "Do I need the whole table? Or just prev values?" |

```mermaid
graph LR
    S1["1️⃣<br/>RECURSE"] --> S2["2️⃣<br/>STATE"]
    S2 --> S3["3️⃣<br/>RECURRENCE"]
    S3 --> S4["4️⃣<br/>MEMO<br/>(Top-Down)"]
    S4 --> S5["5️⃣<br/>TABULATE<br/>(Bottom-Up)"]
    S5 --> S6["6️⃣<br/>OPTIMIZE<br/>SPACE"]
    
    style S1 fill:#ff6b6b,color:#fff
    style S2 fill:#ff922b,color:#fff
    style S3 fill:#ffd43b,color:#333
    style S4 fill:#51cf66,color:#fff
    style S5 fill:#339af0,color:#fff
    style S6 fill:#7950f2,color:#fff
```

---

## 1️⃣ Step 1: Think Recursively

> *Before learning Sage Mode, Naruto had to learn basic chakra control.  
> Before DP — learn to think recursively.*

> [!tip] The Only Question You Need
> **"I have a BIG problem. Can I make it SMALLER?"**

**Example — Climbing Stairs to step `n`:**

Scenario: You're Sung Jin-Woo at floor `n` of a dungeon. You could have arrived from:
- Floor `n-1` (climbed 1 floor) 
- Floor `n-2` (climbed 2 floors)

So: `ways(n) = ways(n-1) + ways(n-2)` 

> [!warning] Golden Rule
> **Always start with brute-force recursion.** DP is just recursion wearing better armor.
> You never start with tabulation. NEVER. Recursion first, optimize later.

---

## 2️⃣ Step 2: Identify the State

> *Your state = your coordinates in the dungeon. If someone teleported you here, what info do you need to continue?*

> [!abstract] Definition
> **State** = the minimum information to describe WHERE you are in the problem.
> 
> Ask: **"What variables CHANGE between recursive calls?"**  
> Those changing variables → dimensions of your DP table.

| Problem | What changes? | State | Dimensions |
|---------|:------------:|-------|:----------:|
| Climbing stairs | Step number | `dp[i]` | 1D |
| Grid paths | Row, Column | `dp[i][j]` | 2D |
| Knapsack | Item index, Remaining capacity | `dp[i][W]` | 2D |
| Stocks | Day, Holding state | `dp[i][state]` | 2D |
| Cherry Pickup | Row, Robot1 col, Robot2 col | `dp[i][j1][j2]` | 3D |

> [!tip] Quick Rule
> **# of changing variables = # of dimensions in your dp table**
> - 1 variable changes → 1D array `dp[i]`
> - 2 variables change → 2D array `dp[i][j]`
> - 3 variables change → 3D array `dp[i][j][k]`

---

## 3️⃣ Step 3: Write the Recurrence

> *Before Naruto performs a jutsu, he makes hand signs. Before you write code — write the recurrence in ENGLISH.*

> [!danger] DO NOT skip this step!
> Writing code without the recurrence is like trying the Rasengan without knowing how chakra works. It WILL blow up.

### The Recipe

```
Step A:  Write what dp[i] MEANS in English
Step B:  List the CHOICES at position i
Step C:  Write the formula combining those choices
Step D:  Identify BASE CASES (when does recursion stop?)
```

> [!example] Example: House Robber
> 
> **Step A:** `dp[i]` = maximum money I can rob considering houses 0 to i
> 
> **Step B:** At house `i`, I have 2 choices:
> - 🔴 **ROB it:** Take `money[i]`, but skip house `i-1` → `money[i] + dp[i-2]`
> - 🟢 **SKIP it:** Don't rob, keep whatever I had up to house `i-1` → `dp[i-1]`
> 
> **Step C:** `dp[i] = max(money[i] + dp[i-2], dp[i-1])`
> 
> **Step D:** Base cases: `dp[0] = money[0]`, `dp[1] = max(money[0], money[1])`

---

## 4️⃣ Step 4: Memoization (Top-Down DP)

> *Like Sung Jin-Woo's shadow army — once a soldier is created, it stays. No re-summoning needed.*

> [!success] It's absurdly simple
> **Memoization = Your recursion + a cache.** That's it.
> 
> ```
> WITHOUT MEMO:                    WITH MEMO:
> ───────────────                  ──────────────
> function solve(i):               cache = {empty}
>     if base: return X            function solve(i):
>     return recurrence(i)             if base: return X
>                                      if i in cache: return cache[i]  ✨
>                                      cache[i] = recurrence(i)       ✨
>                                      return cache[i]                ✨
> ```

> [!tip] Just 3 extra lines!
> 1. Create a cache (array initialized to -1)
> 2. **Check:** "Solved before?" → return cached
> 3. **Store:** New result → put in cache before returning

---

## 5️⃣ Step 5: Tabulation (Bottom-Up DP)

> *Instead of starting at the dungeon boss and working backward to find the path...  
> Start at the entrance and build your way UP floor by floor.* 🏰

> [!info] The Flip
> | Memoization | Tabulation |
> |------------|-----------|
> | Start from the BIG problem | Start from BASE CASES |
> | Recurse DOWN to small | Loop UP to big |
> | Uses recursion (stack) | Uses loops (no stack) |
> | Might skip states | Fills ALL states |
> | Hard to space-optimize | Easy to space-optimize ✨ |

### The conversion is mechanical:

```
1. Create dp table (same dimensions as memo cache)
2. Fill base cases into the table
3. Loop in the OPPOSITE direction of recursion
4. Replace recursive calls → dp[...] lookups
5. Answer = dp[starting index of recursion]
```

> [!warning] Loop Direction — THE GOLDEN RULE
> ```
> Recursion goes n → 0 (big → small)?
>     → Tabulation loops 0 → n (small → big)  ✅
> 
> Recursion goes 0 → n (small → big)?
>     → Tabulation loops n → 0 (big → small)  ✅
> 
> OPPOSITE DIRECTION. ALWAYS.
> ```
> **Why?** Because you must fill the dependencies BEFORE you need them!

---

## 6️⃣ Step 6: Space Optimization

> *Luffy doesn't carry a warehouse of meat on the Sunny — he just keeps enough for the next meal.  
> You don't need the entire dp table — just the last few values.*

> [!tip] The Key Question
> **"How far back does `dp[i]` look?"**
> 
> | dp[i] looks at... | Keep only... | Space |
> |------|------|:------:|
> | `dp[i-1]` only | 1 variable (`prev`) | O(1) |
> | `dp[i-1]` and `dp[i-2]` | 2 variables (`prev1`, `prev2`) | O(1) |
> | Entire previous row | 2 rows (`prev_row`, `curr_row`) | O(n) |
> | All previous states | Full table (can't optimize) | O(n²) |

---

## 🧭 Quick Decision Flowchart

```mermaid
graph TD
    Q1{"Does problem ask for<br/>BEST / COUNT / POSSIBLE?"}
    Q2{"Can you break it into<br/>SMALLER subproblems?"}
    Q3{"Do subproblems<br/>OVERLAP?"}
    YES["✅ IT'S DP!<br/>Use the 6 steps"]
    DC["🗡️ Divide & Conquer"]
    OTHER["🤔 Try Greedy / Other"]
    NO["❌ Not DP"]
    
    Q1 -->|YES| Q2
    Q1 -->|NO| NO
    Q2 -->|YES| Q3
    Q2 -->|NO| OTHER
    Q3 -->|YES| YES
    Q3 -->|NO| DC
    
    style YES fill:#51cf66,color:#fff
    style NO fill:#ff6b6b,color:#fff
    style DC fill:#ffd43b,color:#333
    style OTHER fill:#ff922b,color:#fff
```

---

## 🎮 Dungeon Clear!

> [!success] You've learned the 6-Step Jutsu
> This framework works on **every single DP problem** in your syllabus.
> 
> Starting next topic, we'll apply it to real problems. You'll see:
> *"Oh, it really is just these 6 steps every time!"*

> [!quote] Reminder
> *"Power comes in response to a need, not a desire."* — Goku
> 
> The framework becomes powerful only when you **practice it on real problems.** Let's go!

---

**← [[01-What-is-DP]] | Next: [[03-Types-of-DP-Mental-Map]] →**

---
#dp #framework #methodology #template #six-steps
