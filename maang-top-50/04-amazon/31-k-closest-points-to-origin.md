# 31. K Closest Points to Origin

**Asked at:** Amazon (top 5 most asked!), Meta, Apple  
**Difficulty:** Medium  
**Pattern:** Max-Heap of Size K

---

## Problem Statement

Given an array of `points` where `points[i] = [xi, yi]` and an integer `k`, return the `k` closest points to the origin `(0, 0)`.

---

## Explanation While Solving

1. **Skip `Math.Sqrt`!** Distance $\sqrt{x^2 + y^2}$ increases monotonically with $x^2 + y^2$, so comparing squared distance `x * x + y * y` is faster and avoids floating-point precision issues.
2. **Use a Max-Heap of size `k`:**
   - Push `(point, distSq)` into a Max-Heap.
   - Whenever `heap.Count > k`, evict the **farthest** point!
   - The `k` points left in the heap are the `k` closest.

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public int[][] KClosest(int[][] points, int k)
    {
        PriorityQueue<int[], long> maxHeap = new PriorityQueue<int[], long>(
            Comparer<long>.Create((a, b) => b.CompareTo(a))
        );

        foreach (int[] p in points)
        {
            long distSq = (long)p[0] * p[0] + (long)p[1] * p[1];
            maxHeap.Enqueue(p, distSq);

            if (maxHeap.Count > k)
            {
                maxHeap.Dequeue();
            }
        }

        int[][] result = new int[k][];
        for (int i = 0; i < k; i++)
        {
            result[i] = maxHeap.Dequeue();
        }
        return result;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n \log k)$
- **Space Complexity:** $O(k)$
