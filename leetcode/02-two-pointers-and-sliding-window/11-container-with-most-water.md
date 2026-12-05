# 11. Container With Most Water (Medium)

## Problem Summary
Given vertical wall heights `height[i]`, find two walls that hold the maximum water area (`(r - l) * min(height[l], height[r])`).

## Intuition
Start with the widest container (`l = 0`, `r = n - 1`). Moving the **taller** wall inward can never increase area (width shrinks and height is still capped by the shorter wall!), so **always move the shorter wall inward**!

## C# Solution
```csharp
public class Solution {
    public int MaxArea(int[] height) {
        int l = 0, r = height.Length - 1, best = 0;
        while (l < r) {
            int area = (r - l) * Math.Min(height[l], height[r]);
            best = Math.Max(best, area);
            if (height[l] < height[r]) l++;
            else r--;
        }
        return best;
    }
}
```
- **Time:** `O(n)` · **Space:** `O(1)`
