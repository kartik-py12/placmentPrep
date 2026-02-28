# 🍒 Cherry Pickup — Learning Journey

> [!quote] 💡 The trick is NOT "go right-down, then go left-up." It's **"send two people simultaneously going right-down."** This changes everything.

---

## Chapter 1: The Problem — Two Trips Through a Grid

You have an `n × n` grid:
- `0` = empty path
- `1` = cherry 🍒
- `-1` = thorn (blocked)

Start at `(0,0)`, go to `(n-1,n-1)` (only right/down), then come back to `(0,0)` (only left/up). Collect maximum cherries. **Once a cherry is picked, it becomes 0.**

> [!danger] **The trap everyone falls into:**
> "Just find the best path going → then the best path coming back ←"
> 
> **This greedy approach FAILS!**

> [!question]- 🤔 **Why does two-separate-paths fail?**
> 
> ```
> Grid:
> 1 1 1 0 0
> 0 0 1 0 1
> 1 0 1 0 0
> 0 0 1 0 0
> 0 0 1 1 1
> ```
> 
> Best single path: Hugs the diagonal of 1s → collects many cherries.
> After removing those cherries, the second-best path has almost nothing left.
> 
> But if BOTH paths coordinate, they can split up and collectively cover more cherries!
> 
> **The optimal first path may NOT be individually best — it might sacrifice cherries to leave better ones for the second path.**

---

## Chapter 2: The Genius Reframe — Two People Walking Together

> [!tip] **Key Insight: The return trip (going left/up) is the SAME as another person going right/down!**
> 
> Going from (n-1,n-1) back to (0,0) using left/up moves is equivalent to going from (0,0) to (n-1,n-1) using right/down moves (just reversed).

So the problem becomes:

> **Two people start at (0,0). Both walk to (n-1,n-1) using only right/down moves. If both step on the same cherry, count it only once. Maximize total cherries.**

```mermaid
graph LR
    A["Original Problem:<br>One person, two trips<br>(go ➡⬇ then ⬅⬆)"] -->|"Equivalent!"| B["Reframed Problem:<br>Two people, one trip<br>(both go ➡⬇ simultaneously)"]
    
    style B fill:#4ecdc4,color:#000
```

---

## Chapter 3: Building the DP

### Naive 4D State

Person 1 at `(r1, c1)`, Person 2 at `(r2, c2)`.

State: `dp[r1][c1][r2][c2]` = max cherries when person 1 is at (r1,c1) and person 2 is at (r2,c2).

> That's O(n⁴) states. Can we do better?

### The n³ Optimization — They Walk at the Same Speed!

> [!tip] **Since both move one step at a time (right or down), after `t` steps:**
> - `r1 + c1 = t`
> - `r2 + c2 = t`
> 
> So `c1 = t - r1` and `c2 = t - r2`. We don't need to store c1 and c2 separately!

New state: `dp[t][r1][r2]` where:
- `t` = number of steps taken (0 to 2n-2)
- `c1 = t - r1`, `c2 = t - r2`

```mermaid
graph TD
    S["Step t"] --> A["Person 1 at (r1, t-r1)"]
    S --> B["Person 2 at (r2, t-r2)"]
    
    A --> M1["Move: Down (r1+1, c1)<br>or Right (r1, c1+1)"]
    B --> M2["Move: Down (r2+1, c2)<br>or Right (r2, c2+1)"]
    
    M1 --> Combo["4 combinations per step:<br>DD, DR, RD, RR"]
    M2 --> Combo
    
    style S fill:#ff6b6b,color:#fff
```

### Transitions

At each step, both move simultaneously. Four combos:

| Person 1 | Person 2 | Next state |
|----------|----------|------------|
| Down ↓ | Down ↓ | dp[t+1][r1+1][r2+1] |
| Down ↓ | Right → | dp[t+1][r1+1][r2] |
| Right → | Down ↓ | dp[t+1][r1][r2+1] |
| Right → | Right → | dp[t+1][r1][r2] |

### Cherry counting at (t, r1, r2):

```
cherries = grid[r1][c1] + grid[r2][c2]
if (r1 == r2)  // same cell!
    cherries = grid[r1][c1]  // count only once
```

---

## Chapter 4: Handling Thorns

If either person is on a thorn (-1), that state is invalid → `dp = -infinity`.

> [!warning] We use `-1` (or `-infinity`) to mark "unreachable" states. At the end, if `dp[0][0][0]` is negative, no valid path exists → return 0.

---

## Chapter 5: The Code

```cpp
class Solution {
public:
    int cherryPickup(vector<vector<int>>& grid) {
        int n = grid.size();
        int maxSteps = 2 * n - 2;
        
        // dp[r1][r2] = max cherries at current step when persons are at rows r1, r2
        // Columns derived: c1 = t - r1, c2 = t - r2
        vector<vector<int>> dp(n, vector<int>(n, -1));
        dp[0][0] = grid[0][0];  // Both start at (0,0)
        
        for (int t = 1; t <= maxSteps; t++) {
            // Process in reverse to avoid overwriting values we still need
            vector<vector<int>> ndp(n, vector<int>(n, -1));
            
            for (int r1 = min(t, n-1); r1 >= max(0, t-(n-1)); r1--) {
                for (int r2 = min(t, n-1); r2 >= max(0, t-(n-1)); r2--) {
                    int c1 = t - r1, c2 = t - r2;
                    
                    // Bounds check
                    if (c1 < 0 || c1 >= n || c2 < 0 || c2 >= n) continue;
                    
                    // Thorn check
                    if (grid[r1][c1] == -1 || grid[r2][c2] == -1) continue;
                    
                    // Cherries at current position
                    int cherries = grid[r1][c1];
                    if (r1 != r2) cherries += grid[r2][c2];  // Don't double count!
                    
                    // Best previous state (4 combos: both could have come from up or left)
                    int best = -1;
                    for (int pr1 : {r1, r1-1}) {       // Person 1 came from (pr1, t-1-pr1)
                        for (int pr2 : {r2, r2-1}) {   // Person 2 came from (pr2, t-1-pr2)
                            if (pr1 >= 0 && pr2 >= 0 && pr1 < n && pr2 < n) {
                                if (dp[pr1][pr2] >= 0) {
                                    best = max(best, dp[pr1][pr2]);
                                }
                            }
                        }
                    }
                    
                    if (best >= 0) {
                        ndp[r1][r2] = best + cherries;
                    }
                }
            }
            
            dp = ndp;
        }
        
        return max(0, dp[n-1][n-1]);
    }
};
```

---

## Chapter 6: Cherry Pickup II (741 → 1463)

> [!abstract] **Cherry Pickup II** is actually EASIER! Two robots start at top-left and top-right of an `m × n` grid. Both move DOWN one row per step, choosing left-diagonal, straight, or right-diagonal.

```mermaid
graph TD
    R1["Robot 1<br>starts (0, 0)"] --> D1["Can go to<br>(1,0) or (1,1)"]
    R2["Robot 2<br>starts (0, n-1)"] --> D2["Can go to<br>(1,n-2) or (1,n-1)"]
    
    style R1 fill:#4ecdc4,color:#000
    style R2 fill:#ff6b6b,color:#fff
```

State: `dp[row][c1][c2]` = max cherries from row `row` onward with robot 1 at column c1, robot 2 at column c2.

```cpp
class Solution {
public:
    int cherryPickup(vector<vector<int>>& grid) {
        int m = grid.size(), n = grid[0].size();
        
        // dp[c1][c2] at current row
        vector<vector<int>> dp(n, vector<int>(n, -1));
        dp[0][n-1] = grid[0][0] + grid[0][n-1];
        
        for (int row = 1; row < m; row++) {
            vector<vector<int>> ndp(n, vector<int>(n, -1));
            
            for (int c1 = 0; c1 < n; c1++) {
                for (int c2 = c1; c2 < n; c2++) {  // c2 >= c1 (symmetry optimization)
                    int cherries = (c1 == c2) ? grid[row][c1] : grid[row][c1] + grid[row][c2];
                    
                    int best = -1;
                    // Each robot could have come from c-1, c, or c+1 in prev row
                    for (int pc1 : {c1-1, c1, c1+1}) {
                        for (int pc2 : {c2-1, c2, c2+1}) {
                            if (pc1 >= 0 && pc1 < n && pc2 >= 0 && pc2 < n && dp[pc1][pc2] >= 0)
                                best = max(best, dp[pc1][pc2]);
                        }
                    }
                    
                    if (best >= 0)
                        ndp[c1][c2] = best + cherries;
                }
            }
            dp = ndp;
        }
        
        int ans = 0;
        for (int c1 = 0; c1 < n; c1++)
            for (int c2 = c1; c2 < n; c2++)
                ans = max(ans, dp[c1][c2]);
        return ans;
    }
};
```

---

## Chapter 7: Complexity

| Version | Time | Space |
|---------|------|-------|
| Cherry I | **O(n³)** — t×r1×r2 | **O(n²)** — sliding layer |
| Cherry II | **O(m × n²)** — row×c1×c2 | **O(n²)** — sliding layer |

---

## 🎤 Your Board Script

> [!abstract]- 📋 Presentation script (5 min)
> *"Cherry Pickup I: collect max cherries going (0,0)→(n-1,n-1) and back. The trick is that the return trip equals a SECOND person going forward. So: two people walking right/down simultaneously.*
> 
> *Naive 4D state → optimize to 3D using the insight that both take the same number of steps: r1+c1 = r2+c2 = t. State: dp[t][r1][r2], columns derived.*
> 
> *At each cell: add both cherries, but if same cell, count once. Transition: 4 combinations (DD, DR, RD, RR). Use -1 for unreachable states (thorns).*
> 
> *Cherry II: two robots from top corners moving down. Simpler because row is the shared variable directly. dp[row][c1][c2], 9 transitions per state (3×3).*
> 
> *Both O(n³) time, O(n²) space with layer optimization."*

---

> [!success] **Memory Anchors 🧠**
> 
> **Cherry I:** "Return trip = second person going forward. Same speed → drop a dimension."
> 
> **Cherry II:** "Two robots, row by row, 9 parent combos. Simpler version of the same idea."
