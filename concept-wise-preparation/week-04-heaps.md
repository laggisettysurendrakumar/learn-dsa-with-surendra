# Week 4: Heaps

**Difficulty:** Medium  
**Key Concepts:** Min/Max Heap, Priority Queue  
**Practice Problems:** Kth Largest Element, Merge K Sorted Lists  
**Focus Notes:** Heapify operation ($O(n)$ build vs $O(n \log n)$)

---

## 1. Key Concepts Explained

### A. Min-Heap, Max-Heap & Heapify
A **Binary Heap** is a complete binary tree stored inside an array:
- **Min-Heap:** Parent $\le$ Children (`Peek()` gives the minimum in $O(1)$).
- **Max-Heap:** Parent $\ge$ Children (`Peek()` gives the maximum in $O(1)$).
- **Heapify (`O(n)`):** Building a heap from an existing array bottom-up (sifting down from `n / 2 - 1` to `0`) takes **$O(n)$** time — faster than inserting $n$ items one by one ($O(n \log n)$)!
- In .NET 6+, `PriorityQueue<TElement, TPriority>` is a **Min-Heap** by default. Pass `Comparer<int>.Create((a, b) => b.CompareTo(a))` for a Max-Heap.

---

## 2. Practice Problems (Detailed Step-by-Step Solutions)

### Problem 1: Kth Largest Element in an Array
**Goal:** Return the `k`-th largest element in `nums`.

#### Explanation While Solving
- Maintain a **Min-Heap of size `k`**.
- Push every `num`; whenever `minHeap.Count > k`, pop the smallest element!
- Why? Anything smaller than `k` other numbers can never be the `k`-th largest. At the end, `minHeap.Peek()` is the `k`-th largest!

```csharp
using System.Collections.Generic;

public class KthLargestSolution
{
    public int FindKthLargest(int[] nums, int k)
    {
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
- **Complexity:** $O(n \log k)$ Time, $O(k)$ Space.

---

### Problem 2: Merge K Sorted Lists
**Goal:** Merge `k` sorted linked lists into one sorted list.

#### Explanation While Solving
- Push the head of each non-null list into a **Min-Heap** ordered by `node.val`.
- Repeatedly pop the smallest node, attach it to `tail.next`, and if `node.next != null`, push `node.next` into the heap!

```csharp
using System.Collections.Generic;

public class MergeKListsSolution
{
    public ListNode? MergeKLists(ListNode?[] lists)
    {
        PriorityQueue<ListNode, int> minHeap = new PriorityQueue<ListNode, int>();
        foreach (ListNode? head in lists)
        {
            if (head != null) minHeap.Enqueue(head, head.val);
        }

        ListNode dummy = new ListNode(0);
        ListNode tail = dummy;

        while (minHeap.Count > 0)
        {
            ListNode smallest = minHeap.Dequeue();
            tail.next = smallest;
            tail = tail.next;

            if (smallest.next != null)
            {
                minHeap.Enqueue(smallest.next, smallest.next.val);
            }
        }

        return dummy.next;
    }
}
```
- **Complexity:** $O(N \log k)$ Time ($N$ = total nodes), $O(k)$ Space.

---

## 3. Tips for Remembering the Pattern
- **Want `K` Largest?** $\rightarrow$ Use a **Min-Heap** of size `K` (evicts the smallest!).
- **Want `K` Smallest?** $\rightarrow$ Use a **Max-Heap** of size `K` (evicts the largest!).
- **"Merge `K` sorted streams"** $\rightarrow$ Put `K` heads in a Min-Heap; pop one, push its `.next`.
