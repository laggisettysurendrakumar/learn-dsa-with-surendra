# 36. Sliding Window Maximum

**Asked at:** Amazon, Google, Microsoft  
**Difficulty:** Hard  
**Pattern:** Monotonic Decreasing Deque (`LinkedList<int>`)

---

## Problem Statement

Given an array `nums` and a window size `k`, return the **maximum** value in each sliding window as it moves one step at a time from left to right.

### Example
```text
Input:  nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3, 3, 5, 5, 6, 7]
```

---

## Explanation While Solving

Scanning the window takes $O(n \cdot k)$. Using a Heap takes $O(n \log n)$.  
To achieve **$O(n)$**, maintain a **Monotonic Decreasing Deque** (using `LinkedList<int>` in C#) storing **indices**:
1. **Evict out-of-window front:** If `deque.First.Value <= i - k`, `RemoveFirst()`.
2. **Maintain decreasing order:** While `deque.Count > 0 && nums[deque.Last.Value] <= nums[i]`, `RemoveLast()` (smaller older elements can NEVER be the max while `nums[i]` is in the window!).
3. **Add `i` to back:** `AddLast(i)`.
4. **Record window max:** Once `i >= k - 1`, `nums[deque.First.Value]` is the window's maximum!

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public int[] MaxSlidingWindow(int[] nums, int k)
    {
        int n = nums.Length;
        int[] result = new int[n - k + 1];
        LinkedList<int> deque = new LinkedList<int>();

        for (int i = 0; i < n; i++)
        {
            if (deque.Count > 0 && deque.First!.Value <= i - k)
            {
                deque.RemoveFirst();
            }

            while (deque.Count > 0 && nums[deque.Last!.Value] <= nums[i])
            {
                deque.RemoveLast();
            }

            deque.AddLast(i);

            if (i >= k - 1)
            {
                result[i - k + 1] = nums[deque.First!.Value];
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$ — each index is added and removed at most once.
- **Space Complexity:** $O(k)$ for the deque.
