# 19. Search in Rotated Sorted Array (Medium)

## Problem Summary
Search `target` in `O(log n)` inside a sorted array that was rotated at an unknown pivot (e.g., `[4,5,6,7,0,1,2]`).

## Intuition
When you split at `mid`, **at least one half (`[l..mid]` or `[mid..r]`) is guaranteed to be sorted**. Check if `target` sits inside the sorted half; if yes, search there—otherwise search the other half!

## C# Solution
```csharp
public class Solution {
    public int Search(int[] nums, int target) {
        int l = 0, r = nums.Length - 1;
        while (l <= r) {
            int mid = l + (r - l) / 2;
            if (nums[mid] == target) return mid;
            if (nums[l] <= nums[mid]) { // Left half is sorted
                if (target >= nums[l] && target < nums[mid]) r = mid - 1;
                else l = mid + 1;
            } else { // Right half is sorted
                if (target > nums[mid] && target <= nums[r]) l = mid + 1;
                else r = mid - 1;
            }
        }
        return -1;
    }
}
```
- **Time:** `O(log n)` · **Space:** `O(1)`
