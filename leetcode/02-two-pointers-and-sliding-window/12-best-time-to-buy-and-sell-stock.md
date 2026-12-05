# 12. Best Time to Buy and Sell Stock (Easy)

## Problem Summary
Given daily stock prices `prices[i]`, maximize profit from 1 buy and 1 later sell.

## Intuition
Track the **lowest price seen so far** (`minPrice`). At each day, check `prices[i] - minPrice` and update `maxProfit`.

## C# Solution
```csharp
public class Solution {
    public int MaxProfit(int[] prices) {
        int minPrice = int.MaxValue, maxProfit = 0;
        foreach (int p in prices) {
            if (p < minPrice) minPrice = p;
            else maxProfit = Math.Max(maxProfit, p - minPrice);
        }
        return maxProfit;
    }
}
```
- **Time:** `O(n)` · **Space:** `O(1)`
