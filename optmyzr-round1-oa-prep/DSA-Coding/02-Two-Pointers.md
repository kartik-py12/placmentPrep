# 👆 Two Pointers — The Pattern Behind Most "Sorted Array" Problems

> [!quote] "Two pointers walk into a sorted array... they meet in O(n)."

---

## 🧠 Core Intuition — When & Why Two Pointers?

> [!abstract] **The Big Idea**
> When you have a **sorted array** (or can sort it) and need to find **pairs/triplets** satisfying a condition:
> - Place one pointer at **start**, one at **end**
> - Move the pointer that **improves** your answer
> - Skip duplicates to avoid repeated work
> 
> **Why it works:** Sorting creates **monotonic** structure. If `sum < target`, moving left pointer right **increases** sum. If `sum > target`, moving right pointer left **decreases** sum.

---

## 📐 Universal Two Pointer Template

```cpp
// TWO POINTER ON SORTED ARRAY
void twoPointerTemplate(vector<int>& nums) {
    sort(nums.begin(), nums.end()); // if not already sorted
    
    int left = 0, right = nums.size() - 1;
    
    while (left < right) {
        int current = COMPUTE(nums[left], nums[right]);
        
        if (current == TARGET) {
            RECORD_ANSWER();
            left++;   // or right-- or both
            right--;
        } 
        else if (current < TARGET) {
            left++;   // need bigger value → move left forward
        } 
        else {
            right--;  // need smaller value → move right backward
        }
    }
}
```

---

## ⭐ Problem 1: Two Sum II — Sorted Array (LC 167)

### 🧠 Intuition

> [!example]- **Why two pointers? (click)**
> - Array is **sorted** ✅
> - Need **two elements** summing to target ✅
> - Instead of hash map (O(n) space), use the sorted property (O(1) space)
> 
> **Logic:**
> - `sum < target` → we need a bigger number → move `left` right
> - `sum > target` → we need a smaller number → move `right` left
> - `sum == target` → found it!

### ✅ Solution (C++)

```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        int left = 0, right = numbers.size() - 1;
        
        while (left < right) {
            int sum = numbers[left] + numbers[right];
            
            if (sum == target) return {left + 1, right + 1}; // 1-indexed
            else if (sum < target) left++;
            else right--;
        }
        return {}; // guaranteed to have solution
    }
};
```

**Complexity:** O(n) time, O(1) space

---

## ⭐ Problem 2: 3Sum (LC 15) — ==HIGH PROBABILITY FOR TOMORROW==

> [!danger] 3Sum is one of the most commonly asked OA questions across ALL companies

### Problem
Find all unique triplets `[a, b, c]` where `a + b + c = 0`.

### 🧠 Intuition Builder

> [!example]- **Step-by-step thinking (click)**
> 
> **Brute force?** Three nested loops → O(n³). Too slow.
> 
> **Key insight:** Fix one element `nums[i]`, then the problem becomes **Two Sum** on the remaining array!
> - Target for two sum = `-nums[i]`
> - Array is sorted → use two pointers
> 
> **Handling duplicates:**
> - Skip `nums[i]` if same as `nums[i-1]` (duplicate outer element)
> - After finding a triplet, skip duplicate left and right pointers
> 
> ```
> nums = [-1, 0, 1, 2, -1, -4]
> sorted = [-4, -1, -1, 0, 1, 2]
> 
> i=0: fix -4, target=4, search [−1,−1,0,1,2] → no pair sums to 4
> i=1: fix -1, target=1, search [−1,0,1,2]
>   L=−1, R=2 → sum=1 ✅ → triplet: [-1,-1,2]
>   L=0, R=1 → sum=1 ✅ → triplet: [-1,0,1]
> i=2: fix -1 → SKIP (same as i=1)
> i=3: fix 0, target=0, search [1,2] → no pair sums to 0
> 
> Answer: [[-1,-1,2], [-1,0,1]]
> ```

### ✅ Solution (C++)

```cpp
class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        vector<vector<int>> result;
        
        for (int i = 0; i < (int)nums.size() - 2; i++) {
            // Skip duplicate for outer element
            if (i > 0 && nums[i] == nums[i - 1]) continue;
            
            // Early termination: if smallest triple > 0, no solution
            if (nums[i] > 0) break;
            
            int left = i + 1, right = nums.size() - 1;
            int target = -nums[i];
            
            while (left < right) {
                int sum = nums[left] + nums[right];
                
                if (sum == target) {
                    result.push_back({nums[i], nums[left], nums[right]});
                    // Skip duplicates for inner elements
                    while (left < right && nums[left] == nums[left + 1]) left++;
                    while (left < right && nums[right] == nums[right - 1]) right--;
                    left++;
                    right--;
                }
                else if (sum < target) left++;
                else right--;
            }
        }
        return result;
    }
};
```

### 🔍 Complexity
- **Time:** O(n²) — one loop O(n) × two pointer O(n)
- **Space:** O(1) excluding output (sort is in-place)

### ⚠️ Common Mistakes
> [!warning] 
> 1. **Forgetting to sort** — two pointers NEED sorted array
> 2. **Not skipping duplicates** — results in duplicate triplets
> 3. **Not moving BOTH pointers** after finding a match — infinite loop
> 4. **Using `nums.size() - 2` without cast** — `size()` is unsigned, `-2` underflows

---

## ⭐ Problem 3: Container With Most Water (LC 11)

### Problem
Given heights array, find two lines that together with x-axis form a container holding the most water.

### 🧠 Intuition

> [!example]- **Why two pointers? (click)**
> - Water area = `min(height[left], height[right]) × (right - left)`
> - Start with widest container (left=0, right=end)
> - **Which pointer to move?** Always move the **shorter** one!
> - Why? Moving the taller one can ONLY decrease width while min-height stays same → guaranteed worse
> - Moving the shorter one MIGHT find a taller bar → potential improvement

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int maxArea(vector<int>& height) {
        int left = 0, right = height.size() - 1;
        int maxWater = 0;
        
        while (left < right) {
            int water = min(height[left], height[right]) * (right - left);
            maxWater = max(maxWater, water);
            
            // Move the shorter side — it's the bottleneck
            if (height[left] < height[right]) left++;
            else right--;
        }
        return maxWater;
    }
};
```

---

## ⭐ Problem 4: Trapping Rain Water (LC 42) — ==HARD, HIGH PROBABILITY==

> [!danger] Classic hard problem. Even partial attempt = points.

### Problem
Given elevation map, compute how much water it can trap after raining.

### 🧠 Intuition Builder

> [!example]- **Deep intuition (click)**
> 
> **Key insight for each position `i`:**
> Water at position `i` = `min(maxLeft, maxRight) - height[i]`
> 
> Where `maxLeft` = tallest bar to the left, `maxRight` = tallest bar to the right.
> 
> ```
> height:    [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]
> maxLeft:   [0, 0, 1, 1, 2, 2, 2, 2, 3, 3, 3, 3]
> maxRight:  [3, 3, 3, 3, 3, 3, 3, 2, 2, 2, 1, 0]
> water[i]:  [0, 0, 1, 0, 1, 2, 1, 0, 0, 0, 0, 0] = 6 total
> ```
> 
> **Two pointer optimization:**
> - We don't need to precompute both arrays
> - If `leftMax < rightMax`, the water at left pointer is determined by `leftMax` (even if rightMax changes, it's still ≥ leftMax, so min is leftMax)
> - Vice versa for right side

### ✅ Solution (C++)

```cpp
class Solution {
public:
    int trap(vector<int>& height) {
        int left = 0, right = height.size() - 1;
        int leftMax = 0, rightMax = 0;
        int water = 0;
        
        while (left < right) {
            if (height[left] < height[right]) {
                // Left side is the bottleneck
                if (height[left] >= leftMax) {
                    leftMax = height[left]; // Update max, no water here
                } else {
                    water += leftMax - height[left]; // Trap water
                }
                left++;
            } else {
                // Right side is the bottleneck
                if (height[right] >= rightMax) {
                    rightMax = height[right];
                } else {
                    water += rightMax - height[right];
                }
                right--;
            }
        }
        return water;
    }
};
```

> [!tip] **Memory trick:** "The shorter side determines the water level. Process the shorter side first."

---

## ⭐ Problem 5: Sort Colors / Dutch National Flag (LC 75)

### Problem
Sort array containing only 0, 1, 2 **in-place** in one pass.

### 🧠 Intuition
> Three pointers: `low` (next position for 0), `mid` (current), `high` (next position for 2)

### ✅ Solution (C++)

```cpp
class Solution {
public:
    void sortColors(vector<int>& nums) {
        int low = 0, mid = 0, high = nums.size() - 1;
        
        while (mid <= high) {
            if (nums[mid] == 0) {
                swap(nums[low++], nums[mid++]);
            } else if (nums[mid] == 1) {
                mid++;
            } else { // nums[mid] == 2
                swap(nums[mid], nums[high--]);
                // DON'T increment mid — swapped value needs checking
            }
        }
    }
};
```

---

## 🧩 Two Pointer Variant Summary

| Variant | Setup | When to Use |
|---------|-------|-------------|
| **Opposite ends** | `left=0, right=n-1` | Sorted array, pair finding |
| **Same direction** | `slow=0, fast=0` | Remove duplicates, partition |
| **Three pointers** | `low, mid, high` | Partition into 3 groups |

---

## 🏋️ Practice Checklist

- [ ] LC 167 — Two Sum II (Sorted)
- [ ] LC 15 — 3Sum ⭐ ==HIGH PRIORITY==
- [ ] LC 11 — Container With Most Water
- [ ] LC 42 — Trapping Rain Water ⭐ ==HIGH PRIORITY==
- [ ] LC 75 — Sort Colors
- [ ] LC 283 — Move Zeroes

---

> [!success] **Two Pointers mastered. Next →** [[03-Prefix-Sum]]

#two-pointers #sorted-array #optmyzr
