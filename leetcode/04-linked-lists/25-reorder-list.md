# 25. Reorder List

**Difficulty:** Medium  
**Pattern:** Linked Lists (Middle + Reverse + Merge)

---

## Problem Statement

Given the head of a singly linked list `L0 -> L1 -> ... -> Ln-1 -> Ln`, reorder it in-place to:
`L0 -> Ln -> L1 -> Ln-1 -> L2 -> Ln-2 -> ...`

You may not modify the node values; only node pointers may be changed.

### Example
```text
Input:  1 -> 2 -> 3 -> 4 -> 5
Output: 1 -> 5 -> 2 -> 4 -> 3
```

---

## Intuition: Brute Force to Optimal

### 1. Brute Force (Array / List of Nodes)
Put all `ListNode` references into a `List<ListNode>`, then use two indices (`i = 0`, `j = count - 1`) to rewire them.
- **Time:** $O(n)$, **Space:** $O(n)$.

### 2. Optimal: Three Classic Sub-Problems Combined ($O(1)$ Space)
This problem is actually three easy linked list problems glued together:
1. **Find the middle** of the list using Fast & Slow pointers.
2. **Split & Reverse** the second half of the list.
3. **Interleave (merge)** the first half and the reversed second half node by node.

---

## Step-by-Step Dry Run

`1 -> 2 -> 3 -> 4 -> 5`

1. **Find middle:** `slow` lands on `3`, `fast` lands on `5`.
2. **Split:** First half = `1 -> 2 -> 3`, Second half = `4 -> 5`. Set `3.next = null`.
3. **Reverse second half:** `5 -> 4`.
4. **Merge alternating:**
   - `1 -> 5 -> 2 -> 4 -> 3`.

---

## C# Solution

```csharp
public class Solution
{
    public void ReorderList(ListNode? head)
    {
        if (head == null || head.next == null) return;

        // Step 1: Find the middle
        ListNode slow = head;
        ListNode fast = head.next;
        while (fast != null && fast.next != null)
        {
            slow = slow.next!;
            fast = fast.next.next!;
        }

        // Step 2: Split and reverse the second half
        ListNode? second = slow.next;
        slow.next = null;
        ListNode? prev = null;
        while (second != null)
        {
            ListNode? nextTemp = second.next;
            second.next = prev;
            prev = second;
            second = nextTemp;
        }

        // Step 3: Interleave first half (head) and reversed second half (prev)
        ListNode? first = head;
        second = prev;
        while (second != null)
        {
            ListNode? temp1 = first!.next;
            ListNode? temp2 = second.next;

            first.next = second;
            second.next = temp1;

            first = temp1;
            second = temp2;
        }
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n)$ — three linear passes.
- **Space Complexity:** $O(1)$ — all pointer rewiring happens in-place.

---

## Edge Cases & Interview Tips
- Notice `fast = head.next` in Step 1: this ensures for even-length lists (`1 -> 2 -> 3 -> 4`), `slow` stops at `2` so the split is balanced (`1 -> 2` and `3 -> 4`), and for odd-length lists, the first half has at most 1 extra node, so `while (second != null)` cleanly terminates.
