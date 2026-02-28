# 🔗 Matrix Chain Multiplication — Learning Journey

> [!quote] 💡 MCM isn't about multiplying matrices. It's about learning the **"where do I split?"** pattern — *range DP* — which solves a whole family of problems.

---

## Chapter 1: The Problem — Order Matters!

You need to multiply matrices A₁ × A₂ × A₃ × ... × Aₙ. Matrix multiplication is **associative** — the result is the same regardless of parenthesization. But the NUMBER of operations changes dramatically.

> [!example] **Why order matters**
> 
> Three matrices: A(10×30), B(30×5), C(5×60)
> 
> **Option 1:** (A × B) × C
> - A × B = 10×30 × 30×5 = **1500** scalar multiplications → result is 10×5
> - (AB) × C = 10×5 × 5×60 = **3000** scalar multiplications
> - Total: **4500**
> 
> **Option 2:** A × (B × C)
> - B × C = 30×5 × 5×60 = **9000** scalar multiplications → result is 30×60
> - A × (BC) = 10×30 × 30×60 = **18000** scalar multiplications
> - Total: **27000**
> 
> **Same matrices, 6× cost difference!** Option 1 is 6 times cheaper.

> [!question]- 🤔 **Why can't we try all orderings?**
> The number of ways to parenthesize n matrices is the **(n-1)th Catalan number**:
> - 3 matrices → 2 ways
> - 4 matrices → 5 ways
> - 10 matrices → 4862 ways
> - 20 matrices → ~1.77 billion ways
> 
> It grows exponentially. Brute force is impossible.

---

## Chapter 2: The "Where Do I Split?" Insight

The core idea is beautiful in its simplicity:

> **To compute M[i..j] (product of matrices i through j), you MUST split it at some point k:**
> 
> M[i..j] = M[i..k] × M[k+1..j]
> 
> The question is: **which k gives minimum cost?**

```mermaid
graph TD
    Full["M[1..4]<br>A₁ × A₂ × A₃ × A₄"] --> S1["Split at k=1<br>(A₁) × (A₂A₃A₄)"]
    Full --> S2["Split at k=2<br>(A₁A₂) × (A₃A₄)"]
    Full --> S3["Split at k=3<br>(A₁A₂A₃) × (A₄)"]
    
    S1 --> R1["cost = M[1..1] + M[2..4] + merge"]
    S2 --> R2["cost = M[1..2] + M[2..4] + merge"]
    S3 --> R3["cost = M[1..3] + M[2..4] + merge"]
    
    R1 --> Best["dp[1][4] = min of all splits"]
    R2 --> Best
    R3 --> Best
    
    style Full fill:#ff6b6b,color:#fff
    style Best fill:#4ecdc4,color:#000
```

### The merge cost

When you multiply a `p × q` matrix by a `q × r` matrix, it costs `p × q × r` scalar multiplications.

If we represent matrix dimensions as an array `dims[]` where matrix `i` has dimensions `dims[i-1] × dims[i]`:

> **Cost of merging M[i..k] and M[k+1..j] = `dims[i-1] × dims[k] × dims[j]`**

---

## Chapter 3: The Recurrence

> `dp[i][j]` = minimum cost to multiply matrices i through j

$$dp[i][j] = \min_{k=i}^{j-1} \Big( dp[i][k] + dp[k+1][j] + dims[i\text{-}1] \times dims[k] \times dims[j] \Big)$$

Base case: `dp[i][i] = 0` (a single matrix costs nothing to "multiply")

### Fill order matters!

> [!warning] We must fill by **chain length** (small ranges first). `dp[i][j]` depends on `dp[i][k]` and `dp[k+1][j]`, which are SHORTER chains. So we build from length 2 up to length n.

```mermaid
graph LR
    L2["Length 2<br>dp[1][2], dp[2][3], ..."] --> L3["Length 3<br>dp[1][3], dp[2][4], ..."] --> L4["..."] --> LN["Length n<br>dp[1][n]"]
    
    style L2 fill:#ffe66d,color:#000
    style LN fill:#4ecdc4,color:#000
```

---

## Chapter 4: Trace-Through

> [!example]- 🎬 **Full trace: dims = [10, 30, 5, 60]** (3 matrices)
> 
> Matrices: A₁(10×30), A₂(30×5), A₃(5×60)
> 
> **Length 1 (base cases):**
> - dp[1][1] = 0, dp[2][2] = 0, dp[3][3] = 0
> 
> **Length 2:**
> - dp[1][2]: only k=1 → dp[1][1] + dp[2][2] + dims[0]×dims[1]×dims[2] = 0 + 0 + 10×30×5 = **1500**
> - dp[2][3]: only k=2 → dp[2][2] + dp[3][3] + dims[1]×dims[2]×dims[3] = 0 + 0 + 30×5×60 = **9000**
> 
> **Length 3:**
> - dp[1][3]: try k=1 and k=2
>   - k=1: dp[1][1] + dp[2][3] + dims[0]×dims[1]×dims[3] = 0 + 9000 + 10×30×60 = **27000**
>   - k=2: dp[1][2] + dp[3][3] + dims[0]×dims[2]×dims[3] = 1500 + 0 + 10×5×60 = **4500**
>   - dp[1][3] = min(27000, 4500) = **4500** ✅
> 
> Optimal parenthesization: (A₁ × A₂) × A₃

---

## Chapter 5: The Code

```cpp
class Solution {
public:
    int matrixChainOrder(vector<int>& dims) {
        int n = dims.size() - 1;  // number of matrices
        
        // dp[i][j] = min cost to multiply matrices i..j (1-indexed)
        vector<vector<int>> dp(n + 1, vector<int>(n + 1, 0));
        
        // Fill by chain length
        for (int len = 2; len <= n; len++) {
            for (int i = 1; i <= n - len + 1; i++) {
                int j = i + len - 1;
                dp[i][j] = INT_MAX;
                
                // Try every split point
                for (int k = i; k < j; k++) {
                    int cost = dp[i][k]                  // left part
                             + dp[k+1][j]                // right part
                             + dims[i-1] * dims[k] * dims[j];  // merge cost
                    
                    dp[i][j] = min(dp[i][j], cost);
                }
            }
        }
        
        return dp[1][n];
    }
};
```

---

## Chapter 6: The MCM Family — It's a PATTERN!

> [!tip] **MCM isn't just one problem. It's a TEMPLATE for any problem that says "split a range and combine."**

Here's the family:

| Problem | What's the range? | What's the split? | Merge cost |
|---------|-------------------|-------------------|------------|
| **MCM** | Matrices i..j | Split at k | dims product |
| **Burst Balloons** | Balloons i..j | Which balloon to burst LAST | `nums[i-1] × nums[k] × nums[j+1]` |
| **Palindrome Partitioning** | String s[i..j] | Where to cut | 1 (if s[i..k] is palindrome) |
| **Scramble String** | Two strings | Where to split + swap/no-swap | Recursive check |
| **Optimal BST** | Keys i..j | Which key is root | Frequency × depth |

> [!question]- 🤔 **How do I recognize an MCM-style problem?**
> Look for these signals:
> 1. You're working with a **contiguous range** (subarray, substring)
> 2. You need to find an **optimal way to partition/split** it
> 3. The cost depends on **both halves AND how you combine** them
> 4. Subproblems are **shorter ranges** within the original
> 
> If you see these four traits → think MCM / Range DP!

---

## Chapter 7: Recursive (Top-Down) Version

Sometimes the recursive version is clearer, especially for variants:

```cpp
class Solution {
    vector<vector<int>> memo;
    vector<int> dims;
    
    int solve(int i, int j) {
        if (i == j) return 0;
        if (memo[i][j] != -1) return memo[i][j];
        
        int ans = INT_MAX;
        for (int k = i; k < j; k++) {
            ans = min(ans, solve(i, k) + solve(k+1, j) + dims[i-1] * dims[k] * dims[j]);
        }
        
        return memo[i][j] = ans;
    }
    
public:
    int matrixChainOrder(vector<int>& d) {
        dims = d;
        int n = d.size() - 1;
        memo.assign(n + 1, vector<int>(n + 1, -1));
        return solve(1, n);
    }
};
```

---

## Chapter 8: Complexity

| Metric | Value | Why |
|--------|-------|-----|
| Time | **O(n³)** | n² subproblems × O(n) to find best split |
| Space | **O(n²)** | The 2D DP table |

---

## 🎤 Your Board Script

> [!abstract]- 📋 Presentation script (4 min)
> *"Matrix Chain Multiplication: find optimal parenthesization to minimize scalar multiplications.*
> 
> *The key insight: to multiply matrices i through j, you MUST split at some k. The cost is: solve left + solve right + merge cost (dims[i-1] × dims[k] × dims[j]).*
> 
> *dp[i][j] = min over all k of (dp[i][k] + dp[k+1][j] + merge). Base case: dp[i][i] = 0.*
> 
> *Fill by chain length (small to large). Time O(n³), Space O(n²).*
> 
> *This is actually a PATTERN called Range DP — same template solves Burst Balloons, Palindrome Partitioning, Scramble String, Optimal BST."*

---

> [!success] **Memory Anchor 🧠**
> **"Where do I split? Try every k, keep the cheapest."**
> 
> Template:
> ```
> for k = i to j-1:
>     cost = solve(i,k) + solve(k+1,j) + merge(i,k,j)
>     answer = min(answer, cost)
> ```
