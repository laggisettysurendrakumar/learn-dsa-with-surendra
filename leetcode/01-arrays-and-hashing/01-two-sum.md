# 01. Two Sum (Easy)

## Problem Summary
Given an integer array `nums` and an integer `target`, return the indices of two distinct elements whose sum equals `target`.

## Intuition: Brute Force → Optimal
- **Brute Force (`O(n²)`):** Check every pair `(i, j)` with two nested loops.
- **Optimal (`O(n)`):** As you walk through `nums` once, ask: *"What number do I need to pair with `nums[i]`?"* (`need = target - nums[i]`). Store each seen number and its index in a `Dictionary<int, int>` so checking `need` takes `O(1)`!

## Step-by-Step Dry Run
`nums = [2, 7, 11, 15]`, `target = 9`
1. `i = 0` (`2`): `need = 9 - 2 = 7`. Not in `seen`. Save `seen[2] = 0`.
2. `i = 1` (`7`): `need = 9 - 7 = 2`. Found `seen[2] = 0`! Return `[0, 1]`.

## C# Solution
```csharp
public class Solution {
    public int[] TwoSum(int[] nums, int target) {
        var seen = new Dictionary<int, int>();
        for (int i = 0; i < nums.Length; i++) {
            int need = target - nums[i];
            if (seen.TryGetValue(need, out int prevIdx)) {
                return new[] { prevIdx, i };
            }
            seen[nums[i]] = i;
        }
        return Array.Empty<int>();
    }
}
```
- **Time:** `O(n)` · **Space:** `O(n)`
