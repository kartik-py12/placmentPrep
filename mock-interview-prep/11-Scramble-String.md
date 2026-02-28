# 🧩 Scramble String — Learning Journey

> [!quote] 💡 This is MCM (range DP) in disguise: **"split the string at every possible point, then check: does swapping or not-swapping the halves eventually produce the target?"**

---

## Chapter 1: What Is a Scramble String?

You start with a string. You can recursively:
1. Pick any split point → divide into two halves
2. **Optionally swap** the two halves
3. Repeat on the halves

If, after any sequence of such operations, you can produce string `t` from string `s`, then `t` is a "scramble" of `s`.

```mermaid
graph TD
    S["great"] --> Split["Split: gr | eat"]
    Split --> NoSwap["No swap: gr | eat"]
    Split --> Swap["Swap: eat | gr"]
    
    NoSwap --> Split2["Split 'eat': e | at"]
    Split2 --> Swap2["Swap: at | e → 'ate'"]
    
    Swap --> Result["eat + gr → 'eatgr'"]
    
    NoSwap --> Split3["'gr' + 'ate' → 'grate'"]
    
    Swap2 --> Split3
    
    style S fill:#ff6b6b,color:#fff
    style Split3 fill:#4ecdc4,color:#000
```

> [!example] **"great" → "rgeat"**
>
> ```
>     great
>    /    \
>  gr     eat
> / \    / \
>g   r  e  at
>        / \
>       a   t
> ```
> Swap g,r → rg. Keep eat. → **"rgeat"** ✅

> [!question]- 🤔 **Stop & Think: Is "abcde" a scramble of "caebd"?**
> Yes! Split "abcde" at 3: "abc" | "de". Swap → "de" | "abc". Then recursively scramble "abc" → "cab" (split at 1, swap) and "de" → "ed" (swap). Result: "de" + "cab" → carefully applying swaps produces "caebd". (The actual tree of operations is more involved, but it works!)

---

## Chapter 2: Why This Is MCM-Style

Remember the MCM pattern:

> **"Try every split point. For each split, solve the two halves and combine."**

Here, for strings s1 and s2 of equal length:

> **Try split at position `k` (1 to len-1). For each split, TWO possibilities:**
> 1. **No swap:** First k chars of s1 match first k chars of s2, AND last chars match last chars
> 2. **Swap:** First k chars of s1 match LAST k chars of s2, AND last chars match FIRST chars

```mermaid
graph TD
    Check["isScramble(s1, s2)<br>len = n"] --> Split["Try every split k = 1..n-1"]
    
    Split --> NoSwap["NO SWAP:<br>isScramble(s1[0..k], s2[0..k])<br>AND isScramble(s1[k..n], s2[k..n])"]
    
    Split --> YesSwap["SWAP:<br>isScramble(s1[0..k], s2[n-k..n])<br>AND isScramble(s1[k..n], s2[0..n-k])"]
    
    NoSwap --> OR["If ANY split+choice works → TRUE"]
    YesSwap --> OR
    
    style Check fill:#ff6b6b,color:#fff
    style OR fill:#4ecdc4,color:#000
```

---

## Chapter 3: Pruning — The Secret to Passing

Without pruning, the recursion explores too many states. Two critical prunings:

> [!tip] **Pruning 1: Character frequency check**
> Before recursing, verify both substrings have the same character frequencies. If not, no amount of scrambling can make them match. This is O(26) and eliminates huge branches.

> [!tip] **Pruning 2: Direct equality check**
> If `s1 == s2`, immediately return true. No need to recurse.

Without these prunings: TLE. With them: passes easily.

---

## Chapter 4: Top-Down with Memoization

### State: Three integers

Since s1 and s2 are substrings of the original strings, we can represent them by:
- `i` = start index in s1
- `j` = start index in s2
- `len` = length of the substring

State: `dp[i][j][len]` = is s1[i..i+len-1] a scramble of s2[j..j+len-1]?

```cpp
class Solution {
    unordered_map<string, bool> memo;
    
    bool solve(string s1, string s2) {
        if (s1 == s2) return true;
        if (s1.size() != s2.size()) return false;
        
        string key = s1 + "#" + s2;
        if (memo.count(key)) return memo[key];
        
        int n = s1.size();
        
        // Character frequency pruning
        vector<int> freq(26, 0);
        for (int i = 0; i < n; i++) {
            freq[s1[i] - 'a']++;
            freq[s2[i] - 'a']--;
        }
        for (int f : freq) {
            if (f != 0) return memo[key] = false;
        }
        
        // Try every split point
        for (int k = 1; k < n; k++) {
            // No swap: s1[0..k) matches s2[0..k)
            if (solve(s1.substr(0, k), s2.substr(0, k)) &&
                solve(s1.substr(k), s2.substr(k))) {
                return memo[key] = true;
            }
            
            // Swap: s1[0..k) matches s2[n-k..n)
            if (solve(s1.substr(0, k), s2.substr(n - k)) &&
                solve(s1.substr(k), s2.substr(0, n - k))) {
                return memo[key] = true;
            }
        }
        
        return memo[key] = false;
    }
    
public:
    bool isScramble(string s1, string s2) {
        return solve(s1, s2);
    }
};
```

---

## Chapter 5: Bottom-Up (3D DP Table)

> [!abstract] If you prefer tabulation: `dp[len][i][j]` = true if s1[i..i+len-1] is a scramble of s2[j..j+len-1].

```cpp
class Solution {
public:
    bool isScramble(string s1, string s2) {
        int n = s1.size();
        if (n != s2.size()) return false;
        
        // dp[len][i][j] = is s1[i..i+len-1] a scramble of s2[j..j+len-1]?
        vector<vector<vector<bool>>> dp(n + 1, 
            vector<vector<bool>>(n, vector<bool>(n, false)));
        
        // Base case: length 1
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++)
                dp[1][i][j] = (s1[i] == s2[j]);
        
        // Fill by increasing length
        for (int len = 2; len <= n; len++) {
            for (int i = 0; i <= n - len; i++) {
                for (int j = 0; j <= n - len; j++) {
                    dp[len][i][j] = false;
                    
                    for (int k = 1; k < len && !dp[len][i][j]; k++) {
                        // No swap
                        if (dp[k][i][j] && dp[len-k][i+k][j+k])
                            dp[len][i][j] = true;
                        
                        // Swap
                        if (dp[k][i][j+len-k] && dp[len-k][i+k][j])
                            dp[len][i][j] = true;
                    }
                }
            }
        }
        
        return dp[n][0][0];
    }
};
```

### Understanding the swap indices:

> [!question]- 🤔 **Walk me through the swap case indices**
> 
> When we swap at position k in a substring of length `len`:
> 
> **s1 split:** `s1[i..i+k-1]` and `s1[i+k..i+len-1]`
> 
> **s2 split (swapped):** `s2[j+len-k..j+len-1]` and `s2[j..j+len-k-1]`
> 
> So:
> - First half of s1 (length k, start i) matches LAST k chars of s2 (start j+len-k) → `dp[k][i][j+len-k]`
> - Second half of s1 (length len-k, start i+k) matches FIRST len-k chars of s2 (start j) → `dp[len-k][i+k][j]`
> 
> ```
> s1: [---k---][---len-k---]
>       ↕ (swap)
> s2: [---len-k---][---k---]
> ```

---

## Chapter 6: Complexity

| Approach | Time | Space |
|----------|------|-------|
| Top-down (memo) | **O(n⁴)** worst case | O(n³) memo entries |
| Bottom-up (3D) | **O(n⁴)** | **O(n³)** |

> Why n⁴? There are O(n³) states (len × i × j), and each state tries O(n) split points.
> 
> With pruning (character frequency check), average case is much better.

---

## Chapter 7: Pattern Recognition

> [!tip] **Scramble String is MCM with a twist:**
> 
> | MCM feature | Scramble String equivalent |
> |-------------|--------------------------|
> | Split range at k | Split string at k |
> | Solve left + right | Check if halves are scrambles |
> | Merge cost | Check both swap and no-swap alignments |
> | Range DP: dp[i][j] | 3D DP: dp[len][i][j] (two strings!) |
> 
> If you understand MCM's "try every split," Scramble String is just: "try every split AND for each split, try both orientations."

---

## 🎤 Your Board Script

> [!abstract]- 📋 Presentation script (4 min)
> *"Scramble String: can we produce s2 from s1 by recursively splitting and optionally swapping halves?*
> 
> *This is MCM-style range DP. For each split point k in a substring of length len:*
> *- No swap: first k chars of s1 match first k of s2, rest matches rest*
> *- Swap: first k chars of s1 match LAST k of s2, rest matches rest*
> 
> *State: dp[len][i][j] = is s1[i..i+len-1] a scramble of s2[j..j+len-1]. Fill by increasing length.*
> 
> *Critical pruning: check character frequencies match before recursing — O(26), eliminates huge branches.*
> 
> *Time O(n⁴), Space O(n³). The pruning makes it practical for n ≤ 30."*

---

> [!success] **Memory Anchors 🧠**
> 
> **Core logic:** "Split at k. No swap or swap. Check both halves recursively."
> 
> **Swap mapping:**
> ```
> s1: [---A---][---B---]
> s2: [---B'--][---A'--]  ← check A≅A' and B≅B'
> ```
> 
> **Must-have pruning:** Same character frequencies → else impossible.
