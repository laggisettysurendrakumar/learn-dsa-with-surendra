# 09. Two Sum II — Sorted Array (Medium)

## Problem Summary
Given a **1-indexed sorted** integer array `numbers` and `target`, find two indices `[i, j]` (`i < j`) whose values sum to `target` using `O(1)` extra space.

## Intuition
Because `numbers` is sorted, place `l` at start and `r` at end:
- If `sum < target`, move `l++` to increase sum.
- If `sum > target`, move `r--` to decrease sum.

## C# Solution
```csharp
public class Solution {
    public int[] TwoSum(int[] numbers, int target) {
        int l = 0, r = numbers.Length - 1;
        while (l < r) {
            int sum = numbers[l] + numbers[r];
            if (sum == target) return new[] { l + 1, r + 1 };
            if (sum < target) l++;
            else r--;
        }
        return Array.Empty<int>();
    }
}
```
- **Time:** `O(n)` · **Space:** `O(1)`
