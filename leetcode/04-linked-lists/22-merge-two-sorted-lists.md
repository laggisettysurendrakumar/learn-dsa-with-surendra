# 22. Merge Two Sorted Lists

**Difficulty:** Easy  
**Pattern:** Linked Lists (Dummy Head + Two Pointers)

---

## Problem Statement

You are given the heads of two sorted singly linked lists `list1` and `list2`. Merge the two lists into one sorted list by splicing together the nodes of the first two lists. Return the head of the merged linked list.

### Example
```text
Input:  list1 = 1 -> 2 -> 4, list2 = 1 -> 3 -> 4
Output: 1 -> 1 -> 2 -> 3 -> 4 -> 4
```

---

## Intuition: Brute Force to Optimal

### 1. Brute Force
Collect all values from both lists into an array, sort the array, and create a brand-new linked list.
- **Time:** $O((n + m) \log(n + m))$
- **Space:** $O(n + m)$

### 2. Optimal: Dummy Head + Stitching Pointers
Both lists are already sorted! Just like merging two sorted halves in Merge Sort:
1. Create a **`dummy` node** (e.g., `new ListNode(0)`). Why? It eliminates messy `if (head == null)` checks when attaching the very first node.
2. Maintain a `tail` pointer starting at `dummy`.
3. Compare `list1.val` and `list2.val`:
   - Attach the smaller node to `tail.next`.
   - Advance that list's pointer and `tail`.
4. Once one list runs out, attach the remaining non-empty list directly to `tail.next` (no loop needed!).
5. Return `dummy.next`.

---

## Step-by-Step Dry Run

`list1 = 1 -> 4`, `list2 = 2 -> 3`

1. `dummy -> null`, `tail = dummy`.
2. `1 <= 2`: attach `1`. `tail = 1`, `list1 = 4`.
3. `4 > 2`: attach `2`. `tail = 2`, `list2 = 3`.
4. `4 > 3`: attach `3`. `tail = 3`, `list2 = null`.
5. `list2` is `null` -> attach remaining `list1` (`4`) to `tail.next`.
6. Return `dummy.next`: `1 -> 2 -> 3 -> 4`.

---

## C# Solution

```csharp
public class Solution
{
    public ListNode? MergeTwoLists(ListNode? list1, ListNode? list2)
    {
        ListNode dummy = new ListNode(0);
        ListNode tail = dummy;

        while (list1 != null && list2 != null)
        {
            if (list1.val <= list2.val)
            {
                tail.next = list1;
                list1 = list1.next;
            }
            else
            {
                tail.next = list2;
                list2 = list2.next;
            }
            tail = tail.next;
        }

        // Attach whichever list still has remaining nodes
        tail.next = list1 ?? list2;

        return dummy.next;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n + m)$ where $n$ and $m$ are the lengths of the two lists.
- **Space Complexity:** $O(1)$ — we only rewire existing node pointers and allocate one dummy node.

---

## Edge Cases & Interview Tips
- **One or both lists empty:** `tail.next = list1 ?? list2` handles this cleanly.
- **The Dummy Node Trick:** Whenever a linked list problem asks you to build or modify a list where the head might change, always reach for a `dummy` node!
