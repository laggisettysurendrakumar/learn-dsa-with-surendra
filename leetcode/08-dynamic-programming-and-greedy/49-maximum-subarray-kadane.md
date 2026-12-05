# 49. Maximum Subarray (Kadane's Algorithm)

**Difficulty:** Medium  
**Pattern:** Greedy / 1D DP (Kadane's Algorithm)

---

## Problem Statement

Given an integer array `nums`, find the **contiguous subarray** (containing at least one number) which has the largest sum and return its sum.

### Example
```text
Input:  nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
Output: 6  ([4, -1, 2, 1])
```

---

## Intuition: Brute Force to Optimal

### 1. Brute Force ($O(n^2)$)
Check every `(start, end)` subarray pair and compute its sum. Too slow!

### 2. Optimal: Kadane's Algorithm ($O(n)$)
Walk through the array keeping `currentSum` (the best subarray sum **ending at the current index**).  
At each number `num`, ask:
> *"Is it better to **extend** the previous subarray (`currentSum + num`), or **start fresh** at `num`?"*

If `currentSum` ever became negative, dragging it along only hurts `num` — so we drop it and restart at `num`!
$$\text{currentSum} = \max(\text{num}, \text{currentSum} + \text{num})$$
$$\text{bestSum} = \max(\text{bestSum}, \text{currentSum})$$

---

## Step-by-Step Dry Run

`nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`
- Start: `currentSum = -2`, `bestSum = -2`
- `1`: `max(1, -2+1) = 1`, `best = 1`
- `-3`: `max(-3, 1-3) = -2`, `best = 1`
- `4`: `max(4, -2+4) = 4`, `best = 4`
- `-1`: `max(-1, 4-1) = 3`, `best = 4`
- `2`: `max(2, 3+2) = 5`, `best = 5`
- `1`: `max(1, 5+1) = 6`, `best = 6`
- `-5`: `max(-5, 6-5) = 1`, `best = 6`
- `4`: `max(4, 1+4) = 5`, `best = 6`

Return `6`!

---

## C# Solution

```csharp
using System;

public class Solution
{
    public int MaxSubArray(int[] nums)
    {
        int currentSum = nums[0];
        int bestSum = nums[0];

        for (int i = 1; i < nums.Length; i++)
        {
            currentSum = Math.Max(nums[i], currentSum + nums[i]);
            bestSum = Math.Max(bestSum, currentSum);
        }

        return bestSum;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n)$ — single pass.
- **Space Complexity:** $O(1)$.

---

## Edge Cases & Interview Tips
- **All negative numbers (e.g., `[-5, -2, -9]`):** Initializing both `currentSum` and `bestSum` to `nums[0]` (instead of `0`!) ensures we return `-2` rather than `0`.
