# 🪞 Manacher's Algorithm — Learning Journey

> [!quote] 💡 Manacher's finds ALL palindromic substrings in O(n) by exploiting one fact: **palindromes are mirrors, and mirrors inside mirrors give you free information.**

---

## Chapter 1: The Problem

Given a string, find the **longest palindromic substring**. 

Brute force is O(n³), expand-from-center is O(n²). Manacher's does it in **O(n)**. How?

> [!question]- 🤔 **Quick review: what's expand-from-center?**
> For each character (or gap between characters), expand outward while characters match:
> ```
> "abcba"
>    ↑ center
>   bcb → match! expand
>  abcba → match! That's the palindrome
> ```
> Works great but O(n²) worst case (e.g., "aaaaaaa").

---

## Chapter 2: The Key Insight — Reusing Previous Work

Imagine you've found a large palindrome centered at position C with right boundary R:

```
String: ....[=====C=====]....
              ↑              ↑
           left=L         right=R
```

Now you're processing position `i` which is inside this palindrome (i.e., `i < R`).

> [!tip] **The mirror trick:** Position `i` has a **mirror** position `i' = 2*C - i` on the other side of center C. Since everything between L and R is a palindrome, what we already know about `i'` applies to `i`!

```mermaid
graph LR
    L["L"] --- Mirror["i' (mirror)"] --- C["C (center)"] --- I["i"] --- R["R"]
    
    Mirror -.->|"mirror info<br>copies over!"| I
    
    style C fill:#ff6b6b,color:#fff
    style Mirror fill:#4ecdc4,color:#000
    style I fill:#4ecdc4,color:#000
```

### Three cases when processing position i:

```mermaid
graph TD
    Start["Processing i (where i < R)"] --> Check["Compare palindrome at mirror i'<br>with distance to R"]
    
    Check --> Case1["Case 1: Mirror palindrome<br>fits entirely inside L..R"]
    Check --> Case2["Case 2: Mirror palindrome<br>extends beyond L"]
    Check --> Case3["Case 3: Mirror palindrome<br>touches exactly L"]
    
    Case1 --> A1["p[i] = p[mirror]<br>FREE! No expansion needed"]
    Case2 --> A2["p[i] = R - i<br>Can't use info beyond R"]
    Case3 --> A3["p[i] ≥ p[mirror]<br>Start from p[mirror], try to expand"]
    
    style Case1 fill:#4ecdc4,color:#000
    style A1 fill:#4ecdc4,color:#000
```

> [!question]- 🤔 **Why does Case 2 cap at R-i?**
> If the palindrome at mirror position `i'` extends beyond the left boundary L, we can only guarantee the part that's inside the known palindrome. Beyond R is unknown territory — the characters might not match. So we know `p[i]` is AT LEAST `R - i`, but we'd need to try expanding to see if it's more.

---

## Chapter 3: Handling Even-Length Palindromes — The '#' Trick

"abba" is even-length. Its center is between 'b' and 'b'. Annoying.

> [!tip] **Fix: Insert '#' between every character (and at boundaries).**
> 
> `"abba"` → `"#a#b#b#a#"`
> 
> Now EVERY palindrome has an odd length with a real center!
> - `"abba"` → center is the '#' between the two b's
> - `"aba"` → center is 'b'
> 
> The '#' characters participate in the palindrome check naturally.

| Original | Transformed | Center | Radius |
|----------|-------------|--------|--------|
| `"a"` | `#a#` | 'a' at index 1 | 1 |
| `"aba"` | `#a#b#a#` | 'b' at index 3 | 3 |
| `"abba"` | `#a#b#b#a#` | '#' at index 4 | 4 |

> **Actual palindrome length = radius in transformed string.**

---

## Chapter 4: The Algorithm Step by Step

```
Initialize:
- Transform string: insert '#' between chars, add sentinels
- p[i] = palindrome radius at position i
- C = center of rightmost palindrome found, R = its right boundary

For each position i:
  1. Mirror: mirror = 2*C - i
  2. If i < R: p[i] = min(p[mirror], R - i)   ← free info!
     Else: p[i] = 0                           ← no info, start fresh
  3. Try to EXPAND: while chars at i±(p[i]+1) match, p[i]++
  4. If i + p[i] > R: update C = i, R = i + p[i]   ← new rightmost palindrome!
```

> [!example]- 🎬 **Trace: s = "abacaba"**
> 
> Transformed: `^#a#b#a#c#a#b#a#$`
> (^ and $ are sentinels that never match anything)
> 
> | i | char | mirror | R-i | p[mirror] | initial p[i] | expand? | final p[i] | update C,R? |
> |---|------|--------|-----|-----------|-------------|---------|------------|-------------|
> | 1 | # | - | - | - | 0 | no | 0 | C=1,R=1 |
> | 2 | a | 0 | - | 0 | 0 | yes→1 | 1 | C=2,R=3 |
> | 3 | # | 1 | 0 | 0 | 0 | no | 0 | no |
> | 4 | b | 2 | - | 1 | 0 | yes→3 | 3 | C=4,R=7 |
> | 5 | # | 3 | 2 | 0 | 0 | no | 0 | no |
> | 6 | a | 2 | 1 | 1 | 1 | expand→7 | 7 | C=6,R=13 |
> | 7 | # | 5 | 6 | 0 | 0 | no | 0 | no |
> | 8 | c | 4 | 5 | 3 | 3 | expand? | 7 | C=8,R=15 |
> | ... | | | | | | | | |
> 
> The key moment is at i=8 ('c'): mirror=4 ('b') had p=3, but we're inside a larger palindrome, so we start at 3 and try to expand, discovering the full "abacaba" palindrome!
> 
> Maximum p[i] = 7, found at center of "abacaba". Length = 7.

---

## Chapter 5: Why It's O(n) — The Amortized Argument

> [!question]- 🤔 **There's a while loop inside a for loop — how is this O(n)?**
> 
> The key is **R only moves right, never left.**
> 
> Every time the while loop (expansion) does work, R increases by at least 1. Since R starts at 0 and can reach at most 2n, the total expansions across ALL iterations is at most 2n.
> 
> - The for loop runs n times → O(n)
> - Total expansion work across ALL iterations → O(n)
> - Everything else per iteration → O(1)
> 
> **Total: O(n) + O(n) = O(n)**
> 
> This is an **amortized** argument: individual iterations might do lots of work, but the total is bounded.

---

## Chapter 6: The Code

```cpp
class Solution {
public:
    string longestPalindrome(string s) {
        // Step 1: Transform
        string t = "^#";
        for (char c : s) {
            t += c;
            t += '#';
        }
        t += '$';
        
        int n = t.size();
        vector<int> p(n, 0);  // palindrome radius
        int C = 0, R = 0;     // center and right boundary of rightmost palindrome
        
        // Step 2: Manacher's
        for (int i = 1; i < n - 1; i++) {
            int mirror = 2 * C - i;
            
            if (i < R) {
                p[i] = min(p[mirror], R - i);  // Free info from mirror!
            }
            
            // Try to expand
            while (t[i + p[i] + 1] == t[i - p[i] - 1]) {
                p[i]++;
            }
            
            // Update center if we've gone past R
            if (i + p[i] > R) {
                C = i;
                R = i + p[i];
            }
        }
        
        // Step 3: Find the maximum
        int maxLen = 0, centerIdx = 0;
        for (int i = 1; i < n - 1; i++) {
            if (p[i] > maxLen) {
                maxLen = p[i];
                centerIdx = i;
            }
        }
        
        // Convert back to original string indices
        int start = (centerIdx - maxLen) / 2;
        return s.substr(start, maxLen);
    }
};
```

> [!tip] **Why sentinels (^ and $)?**
> They guarantee `t[i + p[i] + 1]` and `t[i - p[i] - 1]` never go out of bounds. The sentinels are different characters that never match each other or any real character, so expansion naturally stops.

---

## Chapter 7: Complexity

| Metric | Value |
|--------|-------|
| Time | **O(n)** — amortized, R only moves right |
| Space | **O(n)** — transformed string + radius array |

---

## Chapter 8: Comparison with Other Approaches

| Approach | Time | Space | Difficulty |
|----------|------|-------|-----------|
| Brute force (all substrings) | O(n³) | O(1) | Easy |
| Expand from center | O(n²) | O(1) | Medium |
| DP (isPalin table) | O(n²) | O(n²) | Medium |
| **Manacher's** | **O(n)** | O(n) | Hard |
| Suffix Array + LCP | O(n) | O(n) | Very Hard |

> [!warning] In interviews, expand-from-center O(n²) is usually sufficient. Manacher's is for when they specifically ask for O(n) or you want to show off!

---

## 🎤 Your Board Script

> [!abstract]- 📋 Presentation script (4 min)
> *"Manacher's finds all palindromic substrings in O(n).*
> 
> *First, insert '#' between characters to handle even-length palindromes. Add sentinels to avoid bounds checking.*
> 
> *Key idea: maintain the rightmost palindrome found (center C, right boundary R). For each new position i:*
> *1. If i is inside the current palindrome, copy info from mirror position (2C-i): p[i] = min(p[mirror], R-i).*
> *2. Try to expand beyond what we know.*
> *3. If we extend past R, update C and R.*
> 
> *Why O(n): R only moves right. Total expansion work across all positions is O(n) — amortized argument.*
> 
> *The radius in the transformed string equals the palindrome length in the original."*

---

> [!success] **Memory Anchors 🧠**
> 
> **Core trick:** "Mirrors inside palindromes give free information."
> 
> **O(n) proof:** "R only moves right → total work bounded."
> 
> **Formula:** `p[i] = min(p[2*C - i], R - i)` then try to expand.
