# 02. Contains Duplicate (Easy)

## Problem Summary
Return `true` if any integer appears at least twice in `nums`; otherwise return `false`.

## Intuition: Brute Force → Optimal
- **Brute Force (`O(n²)`):** Compare every pair.
- **Sorting (`O(n log n)`):** Sort and check adjacent neighbors.
- **Optimal (`O(n)`):** Insert elements into a `HashSet<int>`. `set.Add(x)` returns `false` the instant `x` is already present!

## Step-by-Step Dry Run
`nums = [1, 2, 3, 1]` → `Add(1)` true → `Add(2)` true → `Add(3)` true → `Add(1)` **false** → return `true`.

## C# Solution
```csharp
public class Solution {
    public bool ContainsDuplicate(int[] nums) {
        var seen = new HashSet<int>();
        foreach (int x in nums) {
            if (!seen.Add(x)) return true;
        }
        return false;
    }
}
```
- **Time:** `O(n)` · **Space:** `O(n)`
