# 11. Trapping Rain Water

**Asked at:** Google, Amazon, Meta, Apple  
**Difficulty:** Hard  
**Pattern:** Two Pointers ($O(1)$ Space)

---

## Problem Statement

Given `n` non-negative integers representing an elevation map where the width of each bar is `1`, compute how much water it can trap after raining.

### Example
```text
Input:  height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
```

---

## Explanation While Solving

### 1. Core Water Formula
At any bar `i`, the water trapped directly above it is:
$$\text{water}[i] = \max(0, \min(\text{maxLeft}[i], \text{maxRight}[i]) - \text{height}[i])$$
Precomputing `maxLeft[]` and `maxRight[]` takes $O(n)$ time and $O(n)$ space.

### 2. Optimal $O(1)$ Space: Two Pointers!
Keep `left = 0`, `right = n - 1`, `leftMax = 0`, `rightMax = 0`:
- Compare `height[left]` vs `height[right]`:
  - If `height[left] < height[right]`, we **know for sure** `leftMax < rightMax` (or at least `right` has a taller wall on the right!), so the water at `left` is limited **only** by `leftMax`!
    - Update `leftMax = max(leftMax, height[left])` and add `leftMax - height[left]` to `water`, then `left++`.
  - Otherwise, the water at `right` is limited only by `rightMax`:
    - Update `rightMax = max(rightMax, height[right])` and add `rightMax - height[right]` to `water`, then `right--`.

---

## C# Solution

```csharp
using System;

public class Solution
{
    public int Trap(int[] height)
    {
        int left = 0, right = height.Length - 1;
        int leftMax = 0, rightMax = 0;
        int water = 0;

        while (left < right)
        {
            if (height[left] < height[right])
            {
                leftMax = Math.Max(leftMax, height[left]);
                water += leftMax - height[left];
                left++;
            }
            else
            {
                rightMax = Math.Max(rightMax, height[right]);
                water += rightMax - height[right];
                right--;
            }
        }

        return water;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(1)$
