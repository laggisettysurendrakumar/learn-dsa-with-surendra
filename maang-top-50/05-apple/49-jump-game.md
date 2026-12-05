# 49. Jump Game

**Asked at:** Apple, Amazon, Microsoft  
**Difficulty:** Medium  
**Pattern:** Greedy Reachability

---

## Problem Statement

Given an integer array `nums` where `nums[i]` is your **maximum jump length** from index `i`, return `true` if you can reach the last index starting from index `0`.

### Example
```text
Input:  nums = [2, 3, 1, 1, 4] -> Output: true
Input:  nums = [3, 2, 1, 0, 4] -> Output: false
```

---

## Explanation While Solving

Track `farthest = 0` (the farthest index reachable so far):
- Loop `i` from `0` to `nums.Length - 1`:
  - If `i > farthest`, we are **stuck** before index `i` -> return `false`!
  - Update `farthest = Math.Max(farthest, i + nums[i])`.
  - If `farthest >= nums.Length - 1`, return `true` early!

---

## C# Solution

```csharp
using System;

public class Solution
{
    public bool CanJump(int[] nums)
    {
        int farthest = 0;

        for (int i = 0; i < nums.Length; i++)
        {
            if (i > farthest) return false;

            farthest = Math.Max(farthest, i + nums[i]);
            if (farthest >= nums.Length - 1) return true;
        }

        return true;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(1)$
