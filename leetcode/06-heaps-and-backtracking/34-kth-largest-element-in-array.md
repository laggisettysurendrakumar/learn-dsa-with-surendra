# 34. Kth Largest Element in an Array

**Difficulty:** Medium  
**Pattern:** Heaps / Priority Queue (Min-Heap of Size K)

---

## Problem Statement

Given an integer array `nums` and an integer `k`, return the `k`-th largest element in the array (in sorted order, not the `k`-th distinct element).

### Example
```text
Input:  nums = [3, 2, 1, 5, 6, 4], k = 2
Output: 5
```

---

## Intuition: Brute Force to Optimal

### 1. Brute Force (Sort the Array)
Sort `nums` descending and return `nums[k - 1]`.
- **Time:** $O(n \log n)$
- **Space:** $O(1)$ or $O(\log n)$

### 2. Optimal: Min-Heap of Size `k`
Instead of sorting **all** $n$ elements, we only care about the **top `k` largest** elements!
Maintain a **Min-Heap** (`PriorityQueue<int, int>` in .NET 6+) whose size never exceeds `k`:
- Push each number into the min-heap.
- Whenever `heap.Count > k`, pop the **smallest** element (`Dequeue()`).
- Why? Because if an element is smaller than `k` other elements already in the heap, it can **never** be in the top `k` largest!
- At the end, the heap holds the `k` largest elements, and its root (`Peek()`) is the smallest among them — which is the **`k`-th largest**!

*(Alternative: Quickselect gives $O(n)$ average time, $O(n^2)$ worst case, and mutates the input array. The Min-Heap approach is clean, non-mutating, and works on streaming data!)*

---

## Step-by-Step Dry Run

`nums = [3, 2, 1, 5, 6, 4]`, `k = 2`

| Number | Min-Heap after push & trim (size <= 2) |
| :--- | :--- |
| `3` | `[3]` |
| `2` | `[2, 3]` |
| `1` | `[1, 2, 3]` -> pop `1` -> `[2, 3]` |
| `5` | `[2, 3, 5]` -> pop `2` -> `[3, 5]` |
| `6` | `[3, 5, 6]` -> pop `3` -> `[5, 6]` |
| `4` | `[4, 5, 6]` -> pop `4` -> `[5, 6]` |

`Peek()` = `5`!

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public int FindKthLargest(int[] nums, int k)
    {
        // PriorityQueue<Element, Priority> in .NET is a Min-Heap by default
        PriorityQueue<int, int> minHeap = new PriorityQueue<int, int>();

        foreach (int num in nums)
        {
            minHeap.Enqueue(num, num);
            if (minHeap.Count > k)
            {
                minHeap.Dequeue();
            }
        }

        return minHeap.Peek();
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n \log k)$ — each of the $n$ elements takes $O(\log k)$ heap operations.
- **Space Complexity:** $O(k)$ — the heap never holds more than `k + 1` elements.

---

## Edge Cases & Interview Tips
- **Why Min-Heap for Kth Largest (not Max-Heap)?** A Max-Heap of size $n$ takes $O(n)$ space and $O(n + k \log n)$ time; a Min-Heap of size $k$ keeps space at $O(k)$ and works even for an infinite data stream!
- **Duplicates:** `k`-th largest counts duplicates, and our heap naturally keeps them.
