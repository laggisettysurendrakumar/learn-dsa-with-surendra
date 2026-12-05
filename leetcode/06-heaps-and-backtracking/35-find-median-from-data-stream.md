# 35. Find Median from Data Stream

**Difficulty:** Hard  
**Pattern:** Two Heaps (Max-Heap + Min-Heap)

---

## Problem Statement

Design a data structure `MedianFinder` that supports:
- `void AddNum(int num)`: Adds an integer from the data stream.
- `double FindMedian()`: Returns the median of all elements so far (average of the two middle values if total count is even).

### Example
```text
AddNum(1) -> AddNum(2) -> FindMedian() => 1.5
AddNum(3) -> FindMedian() => 2.0
```

---

## Intuition: Brute Force to Optimal

### 1. Brute Force
Keep a `List<int>`, sort it (or binary-insert it in $O(n)$) whenever `AddNum` or `FindMedian` is called.
- **Time:** $O(n)$ or $O(n \log n)$ per operation.

### 2. Optimal: Split the Stream in Half with Two Heaps!
Imagine keeping the sorted numbers split into two halves:
- **Left Half (`smallHalf` — Max-Heap):** Holds the smaller half of numbers. Its top (`Peek()`) is the **largest** of the small half.
- **Right Half (`largeHalf` — Min-Heap):** Holds the larger half of numbers. Its top (`Peek()`) is the **smallest** of the large half.

If we keep two invariants after every `AddNum`:
1. Every number in `smallHalf` <= every number in `largeHalf`.
2. Sizes differ by at most 1 (let's say `smallHalf.Count == largeHalf.Count` or `smallHalf.Count == largeHalf.Count + 1`).

Then `FindMedian()` is **$O(1)$**:
- If odd total (`smallHalf.Count > largeHalf.Count`): return `smallHalf.Peek()`.
- If even total: return `(smallHalf.Peek() + largeHalf.Peek()) / 2.0`.

*(In .NET's `PriorityQueue<TElement, TPriority>`, invert priority `-num` or use `Comparer<int>.Create((a, b) => b.CompareTo(a))` for a Max-Heap — using a custom comparer avoids `int.MinValue` negation overflow!)*

---

## Step-by-Step Dry Run

1. `AddNum(1)`: push to `smallHalf` -> `small=[1]`, `large=[]`.
2. `AddNum(2)`: push to `smallHalf` -> `[2, 1]`, move max (`2`) to `largeHalf` -> `small=[1]`, `large=[2]`. Sizes equal -> `FindMedian() = (1 + 2) / 2.0 = 1.5`.
3. `AddNum(3)`: push to `smallHalf` -> `[3, 1]`, move max (`3`) to `largeHalf` -> `small=[1]`, `large=[2, 3]`. Now `large.Count > small.Count`, so rebalance: move min (`2`) back to `smallHalf` -> `small=[2, 1]`, `large=[3]`. `FindMedian() = 2.0`.

---

## C# Solution

```csharp
using System.Collections.Generic;

public class MedianFinder
{
    private readonly PriorityQueue<int, int> _smallHalf; // Max-Heap
    private readonly PriorityQueue<int, int> _largeHalf; // Min-Heap

    public MedianFinder()
    {
        _smallHalf = new PriorityQueue<int, int>(Comparer<int>.Create((a, b) => b.CompareTo(a)));
        _largeHalf = new PriorityQueue<int, int>();
    }

    public void AddNum(int num)
    {
        // Step 1: Push to smallHalf, then move its largest to largeHalf to preserve ordering
        _smallHalf.Enqueue(num, num);
        int moved = _smallHalf.Dequeue();
        _largeHalf.Enqueue(moved, moved);

        // Step 2: Keep smallHalf.Count >= largeHalf.Count (at most 1 extra element)
        if (_largeHalf.Count > _smallHalf.Count)
        {
            int balanced = _largeHalf.Dequeue();
            _smallHalf.Enqueue(balanced, balanced);
        }
    }

    public double FindMedian()
    {
        if (_smallHalf.Count > _largeHalf.Count)
        {
            return _smallHalf.Peek();
        }

        return (_smallHalf.Peek() + _largeHalf.Peek()) / 2.0;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:**
  - `AddNum`: $O(\log n)$ — constant number of heap push/pop operations.
  - `FindMedian`: $O(1)$ — just peeking the tops.
- **Space Complexity:** $O(n)$ — stores all elements seen so far across the two heaps.

---

## Edge Cases & Interview Tips
- **Avoid `-num` priority trick for Max-Heap:** Negating `int.MinValue` overflows in C#! Passing `Comparer<int>.Create((a, b) => b.CompareTo(a))` is completely safe for all 32-bit integers.
- **Integer division:** Always divide by `2.0` (not `2`) so `FindMedian` returns a `double`.
