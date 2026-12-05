# 22. Subarray Sum Equals K

**Asked at:** Meta (top 3 most asked!), Amazon, Google  
**Difficulty:** Medium  
**Pattern:** Prefix Sum + HashMap

---

## Problem Statement

Given an array of integers `nums` (which **can include negative numbers**) and an integer `k`, return the **total number of contiguous subarrays** whose sum equals `k`.

### Example
```text
Input:  nums = [1, 1, 1], k = 2
Output: 2
```

---

## Explanation While Solving

### Why Sliding Window Fails Here!
Because `nums` can contain **negative numbers and zeroes**, expanding the window doesn't guarantee the sum increases!

### Optimal: Prefix Sum + `Dictionary<int, int>`
Let `prefixSum` be the running sum from index `0` to `i`.  
If there was an earlier prefix with sum **`prefixSum - k`**, then the subarray between that earlier index and `i` sums to `k`!
- Initialize `counts[0] = 1` (crucial: represents an empty prefix before index `0`, so a subarray starting at index `0` with sum `k` is counted!).
- For each `num`:
  - `prefixSum += num;`
  - If `counts.TryGetValue(prefixSum - k, out int freq)`, add `freq` to `total`.
  - Increment `counts[prefixSum]`.

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public int SubarraySum(int[] nums, int k)
    {
        Dictionary<int, int> prefixCounts = new Dictionary<int, int> { [0] = 1 };
        int prefixSum = 0;
        int total = 0;

        foreach (int num in nums)
        {
            prefixSum += num;

            if (prefixCounts.TryGetValue(prefixSum - k, out int count))
            {
                total += count;
            }

            prefixCounts[prefixSum] = prefixCounts.GetValueOrDefault(prefixSum, 0) + 1;
        }

        return total;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(n)$
