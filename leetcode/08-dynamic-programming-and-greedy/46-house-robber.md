# 46. House Robber

**Difficulty:** Medium  
**Pattern:** Dynamic Programming (1D Rob / Skip Recurrence)

---

## Problem Statement

You are a robber planning to rob houses along a street. Each house has `nums[i]` money, **but adjacent houses have connected security systems** — robbing two adjacent houses triggers an alarm. Return the maximum money you can rob without alerting the police.

### Example
```text
Input:  nums = [2, 7, 9, 3, 1]
Output: 12  (rob 2 + 9 + 1)
```

---

## Intuition: Two Choices at Every House

At house `i`, you have two options:
1. **Rob house `i`:** You get `nums[i]` + the best total from `i - 2` (`rob2`).
2. **Skip house `i`:** You keep the best total from `i - 1` (`rob1`).

Recurrence:
$$\text{dp}[i] = \max(\text{dp}[i - 1], \text{nums}[i] + \text{dp}[i - 2])$$

Just like Climbing Stairs, we only need two rolling variables (`rob2`, `rob1`)!

---

## Step-by-Step Dry Run

`nums = [2, 7, 9, 3, 1]`, `rob2 = 0`, `rob1 = 0`:

| `num` | `current = max(rob1, num + rob2)` | `rob2` | `rob1` |
| :--- | :--- | :--- | :--- |
| `2` | `max(0, 2 + 0) = 2` | `0` | `2` |
| `7` | `max(2, 7 + 0) = 7` | `2` | `7` |
| `9` | `max(7, 9 + 2) = 11` | `7` | `11` |
| `3` | `max(11, 3 + 7) = 11` | `11` | `11` |
| `1` | `max(11, 1 + 11) = 12` | `11` | `12` |

Return `12`!

---

## C# Solution

```csharp
using System;

public class Solution
{
    public int Rob(int[] nums)
    {
        int rob2 = 0; // Best up to i - 2
        int rob1 = 0; // Best up to i - 1

        foreach (int money in nums)
        {
            int current = Math.Max(rob1, money + rob2);
            rob2 = rob1;
            rob1 = current;
        }

        return rob1;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n)$ — single pass.
- **Space Complexity:** $O(1)$.

---

## Edge Cases & Interview Tips
- **Empty or single-house array:** Loop returns `0` or `nums[0]` cleanly.
- **Follow-up (`House Robber II` — circular street):** Run this exact helper twice: once on `nums[0..n-2]` and once on `nums[1..n-1]`, and take the max!
