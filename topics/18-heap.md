# Topic 18: Heap (`PriorityQueue<TElement, TPriority>`)

## 1. Plain-English Intuition ("Hospital ER Triage")
A **Heap (Priority Queue)** always gives you the **smallest (Min-Heap)** or **largest (Max-Heap)** item in `O(1)` peek / `O(log n)` insert/pop—without sorting the entire list!
In **.NET 6+**, C# has a built-in **`PriorityQueue<TElement, TPriority>`** (Min-Heap by default!).

---

## 2. C# Example: K-th Largest Element (`O(n log k)`)
Keep a Min-Heap of size `k`: whenever size exceeds `k`, pop the smallest—what's left at the top is the **K-th largest**!
```csharp
static int FindKthLargest(int[] nums, int k) {
    var pq = new PriorityQueue<int, int>();
    foreach (int x in nums) {
        pq.Enqueue(x, x);
        if (pq.Count > k) pq.Dequeue();
    }
    return pq.Peek();
}
```

---

## 3. Practice Problems
1. **Easy:** Last Stone Weight (Max-Heap: negate priorities `-x` in C# `PriorityQueue`!).
2. **Medium:** Top `K` Frequent Elements; K Closest Points to Origin.
3. **Hard:** Merge `K` Sorted Lists; Find Median from Data Stream (Two Heaps: Max-Heap + Min-Heap).
