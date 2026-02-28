# ⚡ Quick Templates — Copy-Paste Ready C++ Snippets

> [!tip] Keep this open during practice. These are your ==weapons for tomorrow==.

---

## 🪟 Sliding Window (Variable Size)

```cpp
int slidingWindow(vector<int>& nums, int k) {
    int left = 0, ans = 0;
    long long windowState = 0; // sum, product, etc.
    
    for (int right = 0; right < nums.size(); right++) {
        windowState += nums[right]; // or *= nums[right]
        
        while (/* window invalid */) {
            windowState -= nums[left]; // or /= nums[left]
            left++;
        }
        ans = max(ans, right - left + 1); // or ans += right - left + 1
    }
    return ans;
}
```

---

## 👆 Two Pointers (Sorted Array)

```cpp
void twoPointers(vector<int>& nums, int target) {
    sort(nums.begin(), nums.end());
    int left = 0, right = nums.size() - 1;
    
    while (left < right) {
        int sum = nums[left] + nums[right];
        if (sum == target) { /* found */ left++; right--; }
        else if (sum < target) left++;
        else right--;
    }
}
```

---

## ➕ Prefix Sum + HashMap

```cpp
int subarraySum(vector<int>& nums, int k) {
    unordered_map<int, int> prefix;
    prefix[0] = 1; // 🔑 Don't forget!
    int currSum = 0, count = 0;
    
    for (int num : nums) {
        currSum += num;
        if (prefix.count(currSum - k))
            count += prefix[currSum - k];
        prefix[currSum]++;
    }
    return count;
}
```

---

## 🏝️ Grid DFS

```cpp
int dx[] = {0, 0, 1, -1};
int dy[] = {1, -1, 0, 0};

void dfs(vector<vector<int>>& grid, int r, int c) {
    if (r < 0 || r >= grid.size() || c < 0 || c >= grid[0].size()
        || grid[r][c] == 0) return;
    
    grid[r][c] = 0; // mark visited
    for (int d = 0; d < 4; d++)
        dfs(grid, r + dx[d], c + dy[d]);
}
```

---

## 📏 Grid BFS (Shortest Path / Level-by-Level)

```cpp
int bfs(vector<vector<int>>& grid, int sr, int sc) {
    int rows = grid.size(), cols = grid[0].size();
    queue<pair<int,int>> q;
    q.push({sr, sc});
    grid[sr][sc] = -1; // visited
    int level = 0;
    int dx[] = {0,0,1,-1}, dy[] = {1,-1,0,0};
    
    while (!q.empty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            auto [r, c] = q.front(); q.pop();
            // if (r == target...) return level;
            for (int d = 0; d < 4; d++) {
                int nr = r + dx[d], nc = c + dy[d];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] != -1) {
                    grid[nr][nc] = -1;
                    q.push({nr, nc});
                }
            }
        }
        level++;
    }
    return -1;
}
```

---

## 📊 Topological Sort (Kahn's BFS)

```cpp
vector<int> topoSort(int n, vector<vector<int>>& edges) {
    vector<vector<int>> graph(n);
    vector<int> inDeg(n, 0);
    
    for (auto& e : edges) {
        graph[e[0]].push_back(e[1]);
        inDeg[e[1]]++;
    }
    
    queue<int> q;
    for (int i = 0; i < n; i++)
        if (inDeg[i] == 0) q.push(i);
    
    vector<int> order;
    while (!q.empty()) {
        int node = q.front(); q.pop();
        order.push_back(node);
        for (int next : graph[node])
            if (--inDeg[next] == 0) q.push(next);
    }
    return order; // if order.size() != n → cycle exists
}
```

---

## 📈 DP — Coin Change Template

```cpp
int coinChange(vector<int>& coins, int amount) {
    vector<int> dp(amount + 1, INT_MAX);
    dp[0] = 0;
    for (int i = 1; i <= amount; i++)
        for (int c : coins)
            if (c <= i && dp[i - c] != INT_MAX)
                dp[i] = min(dp[i], dp[i - c] + 1);
    return dp[amount] == INT_MAX ? -1 : dp[amount];
}
```

---

## 📈 LIS — O(n log n)

```cpp
int lengthOfLIS(vector<int>& nums) {
    vector<int> tails;
    for (int num : nums) {
        auto it = lower_bound(tails.begin(), tails.end(), num);
        if (it == tails.end()) tails.push_back(num);
        else *it = num;
    }
    return tails.size();
}
```

---

## 📏 Merge Intervals

```cpp
vector<vector<int>> merge(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end());
    vector<vector<int>> res;
    for (auto& i : intervals) {
        if (res.empty() || res.back()[1] < i[0]) res.push_back(i);
        else res.back()[1] = max(res.back()[1], i[1]);
    }
    return res;
}
```

---

## 🔢 Binary Search

```cpp
int binarySearch(vector<int>& nums, int target) {
    int lo = 0, hi = nums.size() - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1; // or lo for insertion point
}
```

---

## 🎯 Common C++ STL Quick Reference

| Operation | Code | Time |
|-----------|------|------|
| Sort | `sort(v.begin(), v.end())` | O(n log n) |
| Reverse | `reverse(v.begin(), v.end())` | O(n) |
| Max element | `*max_element(v.begin(), v.end())` | O(n) |
| Binary search | `lower_bound(v.begin(), v.end(), x)` | O(log n) |
| Remove duplicates | `sort → unique → erase` | O(n log n) |
| Priority queue (min) | `priority_queue<int, vector<int>, greater<int>>` | - |
| HashMap | `unordered_map<int, int>` | O(1) avg |
| HashSet | `unordered_set<int>` | O(1) avg |

---

#templates #quick-reference #cpp #optmyzr
