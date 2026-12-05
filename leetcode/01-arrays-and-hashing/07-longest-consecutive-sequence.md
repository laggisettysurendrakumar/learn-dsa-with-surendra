# 07. Longest Consecutive Sequence (Medium)

## Problem Summary
Find the length of the longest consecutive integer sequence in an unsorted array in `O(n)` time.

## Intuition
Put all numbers in a `HashSet<int>`. Only start counting a streak from `x` if **`x - 1` is NOT in the set** (meaning `x` is the true start of a sequence!). Then count `x + 1, x + 2, ...` while present. Each number is visited at most twice → `O(n)`!

## C# Solution
```csharp
public class Solution {
    public int LongestConsecutive(int[] nums) {
        var set = new HashSet<int>(nums);
        int best = 0;
        foreach (int x in set) {
            if (set.Contains(x - 1)) continue; // Not a sequence start
            int len = 1;
            while (set.Contains(x + len)) len++;
            best = Math.Max(best, len);
        }
        return best;
    }
}
```
- **Time:** `O(n)` · **Space:** `O(n)`
