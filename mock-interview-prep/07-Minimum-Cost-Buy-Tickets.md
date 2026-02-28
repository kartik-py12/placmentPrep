# 🎫 Minimum Cost For Tickets — Learning Journey

> [!quote] 💡 On each travel day, you face a simple question: "Should I buy a 1-day, 7-day, or 30-day pass?" That's it. DP explores all three.

---

## Chapter 1: The Problem — Road Trip on a Budget

You have a list of days you'll be traveling (e.g., `[1, 4, 6, 7, 8, 20]`). You can buy three types of passes:

| Pass Type | Duration | Cost (example) |
|-----------|----------|----------------|
| 1-Day | Covers 1 day | $2 |
| 7-Day | Covers 7 consecutive days | $7 |
| 30-Day | Covers 30 consecutive days | $15 |

Find the minimum total cost to cover ALL travel days.

> [!example] **Example**
> - Travel days: `[1, 4, 6, 7, 8, 20]`
> - Costs: [2, 7, 15]
> 
> Strategy: Buy 7-day pass on day 1 (covers days 1-7, costs $7), then 1-day passes for day 8 ($2) and day 20 ($2). Total = **$11**.
> 
> Better than six 1-day passes ($12) or one 30-day pass ($15)!

---

## Chapter 2: Why It's a DP Problem

> [!question]- 🤔 **Stop & Think: Why can't we just use greedy?**
> Greedy would say: "On each travel day, buy the cheapest per-day-rate pass." 
> 
> 30-day is $15/30 = $0.50/day (best rate!). But if you only travel 2 days, spending $15 is wasteful vs $4 for two 1-day passes.
> 
> The optimal choice depends on **future travel days** — you can't decide without looking ahead. That's DP territory!

The key insight: **The problem has optimal substructure.** If you decide what to buy on day 1, the remaining problem (covering the rest of your travel days) is a smaller version of the same problem.

---

## Chapter 3: The DP Strategy

### Approach: Day-by-Day, Forward DP

> `dp[i]` = Minimum cost to cover all travel from day `i` to the last day.

We process days **from the last travel day backward** to day 1.

```mermaid
graph LR
    D1["Day 20<br>Last travel day"] --> D2["Day 8"] --> D3["Day 7"] --> D4["Day 6"] --> D5["Day 4"] --> D6["Day 1"]
    
    style D1 fill:#4ecdc4,color:#000
    style D6 fill:#ff6b6b,color:#fff
```

### On each travel day, three choices:

```mermaid
graph TD
    Today["On travel day i"] --> C1["Buy 1-day pass<br>cost[0] + dp[i + 1]"]
    Today --> C2["Buy 7-day pass<br>cost[1] + dp[i + 7]"]
    Today --> C3["Buy 30-day pass<br>cost[2] + dp[i + 30]"]
    
    C1 --> Min["dp[i] = min of all three"]
    C2 --> Min
    C3 --> Min
    
    style Today fill:#ff6b6b,color:#fff
    style Min fill:#4ecdc4,color:#000
```

### On a non-travel day:

No cost needed! `dp[i] = dp[i + 1]` (just skip to tomorrow)

---

## Chapter 4: Simplest Implementation — Array Spanning All Days

Instead of tracking just travel days, create a dp array from day 1 to `lastDay`:

> [!example]- 🎬 **Trace: days=[1,4,6,7,8,20], costs=[2,7,15]**
> 
> Array: dp[0..20], fill from day 20 backward.
> 
> Travel day set: {1, 4, 6, 7, 8, 20}
> 
> | Day | Travel day? | Calculation | dp[day] |
> |-----|-------------|-------------|---------|
> | 20 | ✅ | min(2 + dp[21], 7 + dp[27], 15 + dp[50]) = min(2,7,15) | **2** |
> | 19 | ❌ | dp[20] | 2 |
> | 18 | ❌ | dp[19] | 2 |
> | ... | ❌ | ... | 2 |
> | 9 | ❌ | dp[10] | 2 |
> | 8 | ✅ | min(2 + dp[9], 7 + dp[15], 15 + dp[38]) = min(2+2, 7+2, 15+0) = min(4, 9, 15) | **4** |
> | 7 | ✅ | min(2 + dp[8], 7 + dp[14], 15 + dp[37]) = min(2+4, 7+2, 15+0) = min(6, 9, 15) | **6** |
> | 6 | ✅ | min(2 + dp[7], 7 + dp[13], 15 + dp[36]) = min(2+6, 7+2, 15+0) = min(8, 9, 15) | **8** |
> | 5 | ❌ | dp[6] | 8 |
> | 4 | ✅ | min(2 + dp[5], 7 + dp[11], 15 + dp[34]) = min(2+8, 7+2, 15+0) = min(10, 9, 15) | **9** |
> | 3 | ❌ | dp[4] | 9 |
> | 2 | ❌ | dp[3] | 9 |
> | 1 | ✅ | min(2 + dp[2], 7 + dp[8], 15 + dp[31]) = min(2+9, 7+4, 15+0) = min(11, 11, 15) | **11** |
> 
> Answer: **dp[1] = 11** ✅

---

## Chapter 5: The Code

```cpp
class Solution {
public:
    int mincostTickets(vector<int>& days, vector<int>& costs) {
        int lastDay = days.back();
        
        // Which days are travel days? (fast lookup)
        unordered_set<int> travelDays(days.begin(), days.end());
        
        // dp[i] = min cost to cover travel from day i onward
        vector<int> dp(lastDay + 31, 0);  // +30 for safety (30-day pass overflow)
        
        for (int i = lastDay; i >= 1; i--) {
            if (travelDays.find(i) == travelDays.end()) {
                dp[i] = dp[i + 1];  // Not a travel day, skip
            } else {
                dp[i] = min({
                    costs[0] + dp[i + 1],   // 1-day pass
                    costs[1] + dp[i + 7],   // 7-day pass
                    costs[2] + dp[i + 30]   // 30-day pass
                });
            }
        }
        
        return dp[1];
    }
};
```

> [!tip] **Why `lastDay + 31`?** 
> When we buy a 30-day pass on the last day, we access `dp[lastDay + 30]`. Making the array bigger avoids bounds checking. Those extra slots are 0 (no future cost), which is exactly right!

---

## Chapter 6: Alternative — Forward DP

You can also think forward: `dp[i]` = min cost to cover all travel days up to day `i`.

```cpp
class Solution {
public:
    int mincostTickets(vector<int>& days, vector<int>& costs) {
        int lastDay = days.back();
        unordered_set<int> travelDays(days.begin(), days.end());
        
        vector<int> dp(lastDay + 1, 0);
        
        for (int i = 1; i <= lastDay; i++) {
            if (travelDays.find(i) == travelDays.end()) {
                dp[i] = dp[i - 1];  // Not a travel day
            } else {
                dp[i] = min({
                    costs[0] + dp[i - 1],
                    costs[1] + dp[max(0, i - 7)],
                    costs[2] + dp[max(0, i - 30)]
                });
            }
        }
        
        return dp[lastDay];
    }
};
```

> [!question]- 🤔 **Which direction is better?**
> Both are equivalent in complexity. The forward version is slightly more intuitive ("cost so far") while the backward version directly answers "cost from here." Use whichever clicks for you. In interviews, forward DP is more commonly written.

---

## Chapter 7: Complexity

| Metric | Value | Why |
|--------|-------|-----|
| Time | **O(lastDay)** | One pass through all days |
| Space | **O(lastDay)** | The dp array |

> [!tip] Could also be O(n) where n = number of travel days using index-based DP, but the day-based approach is cleaner and lastDay ≤ 365.

---

## 🎤 Your Board Script

> [!abstract]- 📋 Presentation script (3 min)
> *"Minimum Cost For Tickets: given travel days and 3 pass types, find min cost to cover all travel.*
> 
> *DP by day: dp[i] = min cost from day i to end. On non-travel days, dp[i] = dp[i+1]. On travel days, try all 3 passes and take the min.*
> 
> *dp[i] = min(cost1 + dp[i+1], cost7 + dp[i+7], cost30 + dp[i+30])*
> 
> *The array is sized lastDay+30 so 30-day pass lookups don't go out of bounds. Those extra cells = 0, meaning no future cost.*
> 
> *Time O(lastDay), Space O(lastDay). Very clean, very fast."*

---

> [!success] **Memory Anchor 🧠**
> **"Every travel day: three doors — 1, 7, or 30. Pick the cheapest total."**
> 
> That's literally the entire algorithm. No tricks, no special cases.
