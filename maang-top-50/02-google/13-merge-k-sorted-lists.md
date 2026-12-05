# 13. Merge k Sorted Lists

**Asked at:** Google, Amazon, Meta, Microsoft  
**Difficulty:** Hard  
**Pattern:** Min-Heap (`PriorityQueue`) / Divide & Conquer

---

## Problem Statement

You are given an array of `k` linked lists `lists`, each sorted in ascending order. Merge all linked lists into one sorted linked list and return it.

---

## Explanation While Solving

Comparing the heads of all `k` lists linearly on every step takes $O(N \cdot k)$ time (where $N$ is total nodes).

### Optimal: Min-Heap of Size `k`
1. Push the **head** of each non-null list into a `PriorityQueue<ListNode, int>` ordered by `node.val`.
2. While the heap is not empty:
   - Pop the smallest `node`.
   - Attach it to `tail.next` and advance `tail`.
   - If `node.next != null`, push `node.next` into the heap!

Every node enters and leaves the heap once, and heap size never exceeds `k`.

---

## C# Solution

```csharp
using System.Collections.Generic;

public class ListNode
{
    public int val;
    public ListNode? next;
    public ListNode(int val = 0, ListNode? next = null)
    {
        this.val = val;
        this.next = next;
    }
}

public class Solution
{
    public ListNode? MergeKLists(ListNode?[] lists)
    {
        PriorityQueue<ListNode, int> minHeap = new PriorityQueue<ListNode, int>();

        foreach (ListNode? head in lists)
        {
            if (head != null)
            {
                minHeap.Enqueue(head, head.val);
            }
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

---

## Complexity Analysis
- **Time Complexity:** $O(N \log k)$ where $N$ is total nodes across all $k$ lists.
- **Space Complexity:** $O(k)$ for the heap (or $O(1)$ if using iterative Divide & Conquer pair-merging).
