# 📏 Intervals & Sorting — Merge, Overlap, and Arrange

> [!quote] "Sort by start time. Then walk through. That's literally it."

---

## 🧠 Core Insight

> [!abstract] **Any time you see "intervals", "ranges", "meetings", "overlapping":**
> 1. **Sort** by start time (or end time depending on problem)
> 2. **Walk through** sorted intervals
> 3. **Compare** current interval with previous (overlap check)

---

## ⭐ Problem 1: Merge Intervals (LC 56) — ==COMMON OA QUESTION==

### Problem
Given array of intervals, merge all overlapping intervals.

### 🧠 Intuition

> [!example]- **Visualization (click)**
> ```
> Input:  [[1,3], [2,6], [8,10], [15,18]]
> Sorted: [[1,3], [2,6], [8,10], [15,18]]  (already sorted)
> 
> [1,3] and [2,6]: 2 ≤ 3 → OVERLAP! Merge → [1,6]
> [1,6] and [8,10]: 8 > 6 → NO overlap. Keep [8,10]
> [8,10] and [15,18]: 15 > 10 → NO overlap. Keep [15,18]
> 
> Result: [[1,6], [8,10], [15,18]]
> ```
> 
> **Overlap condition:** `current.start ≤ previous.end`

### ✅ Solution (C++)

```cpp
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end()); // Sort by start
        vector<vector<int>> result;
        
        for (auto& interval : intervals) {
            // No overlap: gap between last result and current
            if (result.empty() || result.back()[1] < interval[0]) {
                result.push_back(interval);
            } else {
                // Overlap: extend the end
                result.back()[1] = max(result.back()[1], interval[1]);
            }
        }
        return result;
    }
};
```

---

## ⭐ Problem 2: Non-overlapping Intervals (LC 435)

### Problem
Return **minimum** number of intervals to remove to make the rest non-overlapping.

### 🧠 Intuition
> Sort by **end time**. Greedily keep intervals that end earliest (they leave most room).

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int eraseOverlapIntervals(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end(), 
             [](auto& a, auto& b) { return a[1] < b[1]; }); // Sort by END
        
        int removed = 0;
        int prevEnd = intervals[0][1];
        
        for (int i = 1; i < intervals.size(); i++) {
            if (intervals[i][0] < prevEnd) {
                removed++;  // Overlap → remove current (it ends later)
            } else {
                prevEnd = intervals[i][1]; // No overlap → update end
            }
        }
        return removed;
    }
};
```

---

## ⭐ Problem 3: Insert Interval (LC 57)

```cpp
class Solution {
public:
    vector<vector<int>> insert(vector<vector<int>>& intervals, vector<int>& newInterval) {
        vector<vector<int>> result;
        int i = 0, n = intervals.size();
        
        // Add all intervals that come before newInterval
        while (i < n && intervals[i][1] < newInterval[0]) {
            result.push_back(intervals[i++]);
        }
        
        // Merge overlapping intervals with newInterval
        while (i < n && intervals[i][0] <= newInterval[1]) {
            newInterval[0] = min(newInterval[0], intervals[i][0]);
            newInterval[1] = max(newInterval[1], intervals[i][1]);
            i++;
        }
        result.push_back(newInterval);
        
        // Add remaining intervals
        while (i < n) {
            result.push_back(intervals[i++]);
        }
        return result;
    }
};
```

---

## ⭐ Problem 4: Meeting Rooms II (LC 253) — Min meeting rooms needed

### 🧠 Intuition
> Sort by start. Use min-heap of end times. If earliest ending meeting ends before current starts, reuse that room.

```cpp
int minMeetingRooms(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end());
    priority_queue<int, vector<int>, greater<int>> minHeap; // end times
    
    for (auto& i : intervals) {
        if (!minHeap.empty() && minHeap.top() <= i[0]) {
            minHeap.pop(); // Reuse room
        }
        minHeap.push(i[1]); // Assign room
    }
    return minHeap.size();
}
```

---

## 🏋️ Practice Checklist

- [ ] LC 56 — Merge Intervals ⭐ ==HIGH PRIORITY==
- [ ] LC 435 — Non-overlapping Intervals
- [ ] LC 57 — Insert Interval
- [ ] LC 253 — Meeting Rooms II

---

> [!success] **Intervals done. Now check →** [[08-PYQ-Solutions]] for all confirmed past questions.

#intervals #sorting #merge #optmyzr
