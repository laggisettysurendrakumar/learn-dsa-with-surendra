# 06. Product of Array Except Self (Medium)

## Problem Summary
Return an array `ans` where `ans[i]` equals the product of all elements in `nums` except `nums[i]`, **without using division** and in `O(n)` time.

## Intuition
`ans[i] = (product of everything LEFT of i) * (product of everything RIGHT of i)`.
- **Pass 1 (Left → Right):** Store running prefix product directly into `ans[i]`.
- **Pass 2 (Right → Left):** Multiply `ans[i]` by a running `rightProduct` variable!

## C# Solution
```csharp
public class Solution {
    public int[] ProductExceptSelf(int[] nums) {
        int n = nums.Length;
        int[] ans = new int[n];
        int prefix = 1;
        for (int i = 0; i < n; i++) {
            ans[i] = prefix;
            prefix *= nums[i];
        }
        int suffix = 1;
        for (int i = n - 1; i >= 0; i--) {
            ans[i] *= suffix;
            suffix *= nums[i];
        }
        return ans;
    }
}
```
- **Time:** `O(n)` · **Space:** `O(1)` (excluding output array)
