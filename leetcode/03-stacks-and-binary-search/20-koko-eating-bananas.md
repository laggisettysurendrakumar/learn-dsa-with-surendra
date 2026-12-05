# 20. Koko Eating Bananas (Medium)

## Problem Summary
Given banana piles `piles[i]` and `h` hours, find the **minimum** integer eating speed `k` (bananas/hour) to finish all piles within `h` hours.

## Intuition: Binary Search on Answer
Speed `k` lies between `1` and `max(piles)`. If speed `mid` finishes within `h` hours, try slower (`r = mid - 1`); otherwise eat faster (`l = mid + 1`).

## C# Solution
```csharp
public class Solution {
    public int MinEatingSpeed(int[] piles, int h) {
        int l = 1, r = piles.Max(), ans = r;
        while (l <= r) {
            int mid = l + (r - l) / 2;
            long hours = 0;
            foreach (int p in piles) hours += (p + mid - 1) / mid; // ceiling division
            if (hours <= h) { ans = mid; r = mid - 1; }
            else l = mid + 1;
        }
        return ans;
    }
}
```
- **Time:** `O(n log(max(piles)))` · **Space:** `O(1)`
