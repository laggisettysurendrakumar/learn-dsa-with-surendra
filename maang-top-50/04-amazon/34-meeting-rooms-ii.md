# 34. Meeting Rooms II

**Asked at:** Amazon, Meta, Google, Microsoft  
**Difficulty:** Medium  
**Pattern:** Intervals + Min-Heap (Earliest End Time)

---

## Problem Statement

Given an array of meeting time intervals `intervals[i] = [start_i, end_i]`, return the **minimum number of conference rooms** required.

### Example
```text
Input:  intervals = [[0,30],[5,10],[15,20]]
Output: 2
```

---

## Explanation While Solving

1. **Sort meetings by `start` time.**
2. Keep a **Min-Heap** storing the **`end` times** of all currently active meetings.
3. For each new meeting `[start, end]`:
   - Check the earliest-ending meeting (`minHeap.Peek()`):
     - If `minHeap.Count > 0 && minHeap.Peek() <= start`, that room is **free now**! Pop it (`Dequeue()`) and reuse that room!
   - Push `end` onto the Min-Heap.
4. `minHeap.Count` at the end is the **peak** number of simultaneous rooms needed!

---

## C# Solution

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int MinMeetingRooms(int[][] intervals)
    {
        if (intervals.Length == 0) return 0;

        Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));
        PriorityQueue<int, int> endTimes = new PriorityQueue<int, int>();

        foreach (int[] meeting in intervals)
        {
            if (endTimes.Count > 0 && endTimes.Peek() <= meeting[0])
            {
                endTimes.Dequeue();
            }

            endTimes.Enqueue(meeting[1], meeting[1]);
        }

        return endTimes.Count;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n \log n)$
- **Space Complexity:** $O(n)$
