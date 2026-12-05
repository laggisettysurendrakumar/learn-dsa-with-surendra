# 40. Min Cost Climbing Stairs

**Asked at:** Amazon, Apple  
**Difficulty:** Easy  
**Pattern:** 1D Dynamic Programming ($O(1)$ Space)

---

## Problem Statement

Given `cost[i]` (the cost to step on stair `i`), you can start at index `0` or `1`, and climb `1` or `2` steps at a time. Return the **minimum cost** to reach the top (past `cost.Length - 1`).

---

## Explanation While Solving

To reach step `i`, you came from either `i - 1` or `i - 2`:
$$\text{dp}[i] = \text{cost}[i] + \min(\text{dp}[i - 1], \text{dp}[i - 2])$$
At the end, you can reach the top from either `n - 1` or `n - 2`, so return `Math.Min(prev1, prev2)`.

---

## C# Solution

```csharp
using System;

public class Solution
{
    public int MinCostClimbingStairs(int[] cost)
    {
        int prev2 = cost[0];
        int prev1 = cost[1];

        for (int i = 2; i < cost.Length; i++)
        {
            int curr = cost[i] + Math.Min(prev1, prev2);
            prev2 = prev1;
            prev1 = curr;
        }

        return Math.Min(prev1, prev2);
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(1)$
