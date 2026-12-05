# 18. Binary Search (Easy)

## Problem Summary
Find `target` in a sorted array `nums` in `O(log n)` time, or return `-1`.

## Intuition
Compare `nums[mid]` with `target` and discard half the search range every iteration.

## C# Solution
```csharp
public class Solution {
    public int Search(int[] nums, int target) {
        int l = 0, r = nums.Length - 1;
        while (l <= r) {
            int mid = l + (r - l) / 2;
            if (nums[mid] == target) return mid;
            if (nums[mid] < target) l = mid + 1;
            else r = mid - 1;
        }
        return -1;
    }
}
```
- **Time:** `O(log n)` · **Space:** `O(1)`
