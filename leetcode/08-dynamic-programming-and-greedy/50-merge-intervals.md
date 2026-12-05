# 50. Merge Intervals

**Difficulty:** Medium  
**Pattern:** Intervals / Sorting + Greedy

---

## Problem Statement

Given an array of `intervals` where `intervals[i] = [start_i, end_i]`, merge all overlapping intervals and return an array of the non-overlapping intervals that cover all the intervals in the input.

### Example
```text
Input:  intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]
```

---

## Intuition: Sort by Start Time First!

If intervals are scattered in random order, checking overlaps takes $O(n^2)$.  
Once we **sort `intervals` by `start` ascending**:
- Any overlapping intervals are guaranteed to sit **side by side**!
- Keep a `merged` list starting with `intervals[0]`.
- For each next `interval`:
  - Let `last = merged[^1]`.
  - **Overlap condition:** `interval[0] <= last[1]` (the next interval starts before or when the previous one ends).
  - If they overlap -> merge by extending `last[1] = Math.Max(last[1], interval[1])`.
  - Otherwise -> no overlap, simply add `interval` to `merged`.

---

## Step-by-Step Dry Run

Sorted: `[[1,3], [2,6], [8,10], [15,18]]`
1. `merged = [[1,3]]`
2. `[2,6]`: `2 <= 3` -> overlap! Extend `[1,3]` to `[1, max(3,6)] = [1,6]`.
3. `[8,10]`: `8 > 6` -> no overlap -> `merged = [[1,6], [8,10]]`.
4. `[15,18]`: `15 > 10` -> no overlap -> `merged = [[1,6], [8,10], [15,18]]`.

---

## C# Solution

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int[][] Merge(int[][] intervals)
    {
        Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));

        List<int[]> merged = new List<int[]> { intervals[0] };

        for (int i = 1; i < intervals.Length; i++)
        {
            int[] last = merged[^1];
            int[] current = intervals[i];

            if (current[0] <= last[1])
            {
                last[1] = Math.Max(last[1], current[1]);
            }
            else
            {
                merged.Add(current);
            }
        }

        return merged.ToArray();
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n \log n)$ dominated by sorting; the merge scan is $O(n)$.
- **Space Complexity:** $O(n)$ for the output list (plus $O(\log n)$ for `Array.Sort` stack).

---

## Edge Cases & Interview Tips
- **One interval completely inside another** (e.g., `[1, 10]` and `[2, 5]`): `Math.Max(10, 5)` keeps `10` instead of shrinking it to `5`!
- **Touching endpoints** (e.g., `[1, 4]` and `[4, 5]`): `<=` merges them into `[1, 5]` as required.
