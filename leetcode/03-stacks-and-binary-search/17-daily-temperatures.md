# 17. Daily Temperatures (Medium)

## Problem Summary
For each day `i`, find how many days until a warmer temperature (`temperatures[j] > temperatures[i]`).

## Intuition: Monotonic Decreasing Stack
Keep indices of unresolved days on a stack. When a warmer day `i` arrives, pop all cooler days `prev` from the stack and record `ans[prev] = i - prev`!

## C# Solution
```csharp
public class Solution {
    public int[] DailyTemperatures(int[] temperatures) {
        int[] ans = new int[temperatures.Length];
        var stack = new Stack<int>();
        for (int i = 0; i < temperatures.Length; i++) {
            while (stack.Count > 0 && temperatures[i] > temperatures[stack.Peek()]) {
                int prev = stack.Pop();
                ans[prev] = i - prev;
            }
            stack.Push(i);
        }
        return ans;
    }
}
```
- **Time:** `O(n)` · **Space:** `O(n)`
