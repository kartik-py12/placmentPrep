# 🎯 Regular Expression Matching — Learning Journey

> [!quote] 💡 This problem looks terrifying but has ONE core idea: **the `*` character gives you a choice — "use me again" or "I'm done."** That's it. That's the entire DP.

---

## Chapter 1: What Does Regex Matching Even Mean?

Given a string `s` and a pattern `p`, check if the ENTIRE string matches the pattern. The pattern can contain:

- **`.`** → matches ANY single character (wildcard card)
- **`*`** → means "zero or more of the PREVIOUS character"

> [!warning] ⚠️ The `*` NEVER appears alone! It always follows a character. `a*` means "zero or more a's". `.*` means "zero or more of ANY character."

### Examples to build intuition:

| String | Pattern | Match? | Why |
|--------|---------|--------|-----|
| `aa` | `a` | ❌ | Pattern only covers one 'a' |
| `aa` | `a*` | ✅ | `a*` = zero or more 'a's → two 'a's works |
| `ab` | `.*` | ✅ | `.*` = zero or more of any char → matches everything |
| `aab` | `c*a*b` | ✅ | `c*` = zero c's, `a*` = two a's, `b` = b → "aab" |
| `mississippi` | `mis*is*p*.` | ❌ | No unit between `s*` and `p*` to eat the `i` at position 7 |

> [!question]- 🤯 Wait, that last one is tricky. Walk me through it?
> Pattern units: `m`, `i`, `s*`, `i`, `s*`, `p*`, `.`
> String: `m-i-s-s-i-s-s-i-p-p-i` (11 chars)
> 
> - `m` matches `m` ✅ (pos 0)
> - `i` matches `i` ✅ (pos 1)
> - `s*` matches `ss` ✅ (pos 2-3)
> - `i` matches `i` ✅ (pos 4)
> - `s*` matches `ss` ✅ (pos 5-6)
> - Now we're at pos 7 → `i`. Next pattern unit is `p*`.
> - `p*` needs p's, but sees `i` → matches **zero** p's.
> - `.` matches `i` ✅ (pos 7)
> - **Remaining string: `ppi` (pos 8-10) — but pattern is exhausted!** ❌
> 
> No matter how you distribute the `s*` matches, the `i` at position 7 is the killer. The pattern jumps straight from `s*` to `p*` with no unit to consume that `i`. The `.` at the end can only cover 1 character, leaving 3 leftover. **The answer is NO.**

---

## Chapter 2: Why Greedy Fails

Your first thought might be: "Just scan left to right, match characters, and when you see `*`, be greedy or lazy."

> [!danger] **Greedy doesn't work because `*` creates branching futures.**

Consider: `s = "aab"`, `p = "c*a*b"`
- Greedy on `c*`: matches zero c's (good)
- Greedy on `a*`: matches both a's → `"aa"` consumed
- `b` matches `b` ✅

But what about: `s = "aaa"`, `p = "a*a"`?
- Greedy on `a*`: consumes ALL three a's → nothing left for the final `a` → ❌
- Correct: `a*` should only consume TWO a's → final `a` matches → ✅

**The `*` doesn't know how many to consume without seeing the future.** → This is a DP signal!

---

## Chapter 3: Building the DP — Two Characters at a Time

### The State

> `dp[i][j]` = Does `s[0..i-1]` match `p[0..j-1]`?

We use 1-indexed thinking (0 = empty string) so we can handle "empty matches empty."

### The Three Cases

When matching `s[i-1]` against `p[j-1]`:

```mermaid
graph TD
    Start["What is p[j-1]?"] --> Case1["Regular char (a-z)"]
    Start --> Case2["Dot (.)"]
    Start --> Case3["Star (*)"]
    
    Case1 --> Check1["s[i-1] == p[j-1]?"]
    Check1 -->|Yes| R1["dp[i][j] = dp[i-1][j-1]"]
    Check1 -->|No| R2["dp[i][j] = false"]
    
    Case2 --> R3["dp[i][j] = dp[i-1][j-1]<br>(dot matches anything)"]
    
    Case3 --> Star["Two sub-choices..."]
    Star --> Zero["Use ZERO of prev char<br>dp[i][j] = dp[i][j-2]<br>(skip 'x*' entirely)"]
    Star --> OneMore["Use ONE MORE of prev char<br>dp[i][j] = dp[i-1][j]<br>(if s[i-1] matches p[j-2])"]
    
    style Case3 fill:#ff6b6b,color:#fff
    style Star fill:#ff6b6b,color:#fff
```

> [!tip] **The Star Logic Decoded:**
> 
> When `p[j-1] == '*'`, the pattern `p[j-2..j-1]` represents "zero or more of `p[j-2]`". Two choices:
> 
> 1. **Zero times**: Pretend the `x*` doesn't exist → `dp[i][j] = dp[i][j-2]`
> 2. **One more time**: If current char in s matches `x`, consume it and KEEP the star available → `dp[i][j] = dp[i-1][j]`
>    - Why `dp[i-1][j]` and not `dp[i-1][j-2]`? Because the star stays! We might want to consume more.

> [!question]- 🤔 **Why `dp[i-1][j]` instead of `dp[i-1][j-2]`?**
> This is the most confusing part. When `a*` matches the current character:
> - We consume one character from s: go from `i` to `i-1`
> - We **keep** the star pattern: stay at `j`, NOT `j-2`
> - Why? Because `a*` can match MORE characters. Next time we look at `dp[i-1][j]`, we'll face the same star and can again choose "use one more" or "done (zero more)."
> - It's like the star says: "I ate one. Want me to eat another? Or am I done?"

---

## Chapter 4: Base Cases & Initialization

> [!abstract] **Base Cases**
> 
> **`dp[0][0] = true`** — Empty string matches empty pattern.
> 
> **First row (`dp[0][j]`):** Can an empty string match pattern `p[0..j-1]`?
> - Only if the pattern is ALL stars eating zero chars: `a*`, `a*b*`, `a*b*c*`...
> - `dp[0][j] = true` if `p[j-1] == '*'` AND `dp[0][j-2] == true`
> 
> **First column (`dp[i][0]` for i > 0):** Can a non-empty string match empty pattern?
> - Never. All `false`.

---

## Chapter 5: Trace-Through — See It Work

> [!example]- 🎬 **Full trace: s = "aab", p = "c*a*b"**
> 
> Pattern characters: `c * a * b` (indices 1-5)
> String characters: `a a b` (indices 1-3)
> 
> **Initialize dp[0][0] = true**
> 
> **First row (empty string vs pattern):**
> - dp[0][1]: p[0]='c', regular char → false
> - dp[0][2]: p[1]='*', dp[0][0]=true → **true** (c* = zero c's)
> - dp[0][3]: p[2]='a', regular char → false
> - dp[0][4]: p[3]='*', dp[0][2]=true → **true** (c*a* = zero c's, zero a's)
> - dp[0][5]: p[4]='b', regular char → false
> 
> |  | ε | c | * | a | * | b |
> |--|---|---|---|---|---|---|
> | **ε** | T | F | T | F | T | F |
> | **a** | F | | | | | |
> | **a** | F | | | | | |
> | **b** | F | | | | | |
> 
> **Fill row by row:**
> 
> `dp[1][1]`: s[0]='a', p[0]='c' → a≠c → **false**
> `dp[1][2]`: p[1]='*' → zero: dp[1][0]=F. one more: 'a' vs p[0]='c' → no match → **false**
> `dp[1][3]`: s[0]='a', p[2]='a' → match! dp[0][2]=T → **true**
> `dp[1][4]`: p[3]='*' → zero: dp[1][2]=F. one more: 'a' vs p[2]='a' → match! dp[0][4]=T → **true**
> `dp[1][5]`: s[0]='a', p[4]='b' → a≠b → **false**
> 
> `dp[2][1]`: 'a' vs 'c' → **false**
> `dp[2][2]`: '*' → zero: dp[2][0]=F. one more: 'a' vs 'c' → no → **false**
> `dp[2][3]`: 'a' vs 'a' → match! dp[1][2]=F → **false**
> `dp[2][4]`: '*' → zero: dp[2][2]=F. one more: 'a' vs 'a' → match! dp[1][4]=T → **true**
> `dp[2][5]`: 'a' vs 'b' → **false**
> 
> `dp[3][1]`: 'b' vs 'c' → **false**
> `dp[3][2]`: '*' → zero: dp[3][0]=F. one more: 'b' vs 'c' → no → **false**
> `dp[3][3]`: 'b' vs 'a' → **false**
> `dp[3][4]`: '*' → zero: dp[3][2]=F. one more: 'b' vs 'a' → no → **false**
> `dp[3][5]`: 'b' vs 'b' → match! dp[2][4]=T → **true** ✅
> 
> Final table:
> |  | ε | c | * | a | * | b |
> |--|---|---|---|---|---|---|
> | **ε** | T | F | T | F | T | F |
> | **a** | F | F | F | T | T | F |
> | **a** | F | F | F | F | T | F |
> | **b** | F | F | F | F | F | **T** ✅ |

---

## Chapter 6: The Code

```cpp
class Solution {
public:
    bool isMatch(string s, string p) {
        int m = s.size(), n = p.size();
        
        // dp[i][j] = does s[0..i-1] match p[0..j-1]?
        vector<vector<bool>> dp(m + 1, vector<bool>(n + 1, false));
        dp[0][0] = true;  // empty matches empty
        
        // First row: empty string vs pattern
        // Only stars can match empty string (by consuming zero)
        for (int j = 2; j <= n; j++) {
            if (p[j-1] == '*') {
                dp[0][j] = dp[0][j-2];  // skip the "x*"
            }
        }
        
        // Fill the table
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                
                if (p[j-1] == '*') {
                    // Choice 1: Use zero of previous char
                    dp[i][j] = dp[i][j-2];
                    
                    // Choice 2: Use one more (if chars match)
                    if (p[j-2] == '.' || p[j-2] == s[i-1]) {
                        dp[i][j] = dp[i][j] || dp[i-1][j];
                    }
                }
                else if (p[j-1] == '.' || p[j-1] == s[i-1]) {
                    // Direct match (exact char or dot wildcard)
                    dp[i][j] = dp[i-1][j-1];
                }
                // else: mismatch, stays false
            }
        }
        
        return dp[m][n];
    }
};
```

---

## Chapter 7: Complexity & Patterns

| Metric | Value |
|--------|-------|
| Time | **O(m × n)** — fill m×n table, each cell O(1) |
| Space | **O(m × n)** — the DP table |

> [!tip] **Pattern Recognition 🧩**
> This is a **two-string DP** problem (string + pattern → 2D table). Same pattern appears in:
> - Edit Distance
> - Longest Common Subsequence
> - Wildcard Matching (simpler version with `?` and `*`)

---

## 🎤 Your Board Script

> [!abstract]- 📋 Presentation script (4 min)
> *"Regular expression matching with '.' and '*'. The key insight is that '*' gives a binary choice at each position.*
> 
> *dp[i][j] represents whether s[0..i-1] matches p[0..j-1]. Three cases:*
> 
> *1. Regular character or dot: direct match → dp[i-1][j-1]*
> *2. Star: either use zero of the previous char (dp[i][j-2]) or, if the char matches, use one more (dp[i-1][j]).*
> 
> *The `dp[i-1][j]` transition is crucial — we stay at j, keeping the star available for more matches.*
> 
> *Base case: empty string can match patterns like a*b*c* (all stars eating zero).*
> 
> *Time O(mn), Space O(mn)."*

---

> [!success] **Memory Anchor 🧠**
> **Star = "eat one more? or done?"**
> - Eat → `dp[i-1][j]` (consume char, keep star)
> - Done → `dp[i][j-2]` (skip entire `x*`)
> - That's the whole algorithm!
