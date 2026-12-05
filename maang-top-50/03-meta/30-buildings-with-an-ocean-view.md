# 30. Buildings With an Ocean View

**Asked at:** Meta (classic warm-up!)  
**Difficulty:** Medium  
**Pattern:** Right-to-Left Monotonic Max Scan

---

## Problem Statement

There are `n` buildings in a line (`heights[0..n-1]`). The ocean is to the **right** of the buildings. A building has an ocean view if **every** building to its right is strictly shorter. Return a sorted list of indices of buildings with an ocean view.

### Example
```text
Input:  heights = [4, 2, 3, 1]
Output: [0, 2, 3]
```

---

## Explanation While Solving

Walk from **right to left** (starting closest to the ocean!):
- Keep `maxRight = 0`.
- Whenever `heights[i] > maxRight`, building `i` can see the ocean! Record `i` and update `maxRight = heights[i]`.
- Reverse the collected indices at the end so they are in ascending order.

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public int[] FindBuildings(int[] heights)
    {
        List<int> visible = new List<int>();
        int maxRight = 0;

        for (int i = heights.Length - 1; i >= 0; i--)
        {
            if (heights[i] > maxRight)
            {
                visible.Add(i);
                maxRight = heights[i];
            }
        }

        visible.Reverse();
        return visible.ToArray();
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(1)$ auxiliary space (excluding output).
