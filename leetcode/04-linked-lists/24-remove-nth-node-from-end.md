# 24. Remove Nth Node From End of List

**Difficulty:** Medium  
**Pattern:** Linked Lists (Two Pointers with Fixed Gap)

---

## Problem Statement

Given the `head` of a linked list, remove the `n`-th node from the end of the list and return its head.

### Example
```text
Input:  head = 1 -> 2 -> 3 -> 4 -> 5, n = 2
Output: 1 -> 2 -> 3 -> 5
```

---

## Intuition: Brute Force to Optimal

### 1. Two-Pass Approach
1. First pass: count the total length `L` of the list.
2. Second pass: walk `L - n` steps from the start and skip the target node.
- **Time:** $O(n)$, **Space:** $O(1)$, requires **2 passes**.

### 2. Optimal: One-Pass with Fixed Gap (`n` steps apart)
Use a `dummy` node pointing to `head`, and two pointers (`left` and `right`) starting at `dummy`:
1. Move `right` forward `n` steps so there is an exact gap of `n` nodes between `left` and `right`.
2. Now move **both** `left` and `right` forward 1 step at a time until `right.next == null` (i.e., `right` is on the last node).
3. Because the gap is `n`, `left` is now sitting **right before** the node we want to delete!
4. Skip it: `left.next = left.next.next`.
5. Return `dummy.next`.

---

## Step-by-Step Dry Run

`head = 1 -> 2 -> 3 -> 4 -> 5`, `n = 2`

1. `dummy -> 1 -> 2 -> 3 -> 4 -> 5 -> null`, `left = dummy`, `right = dummy`.
2. Advance `right` by `n = 2` steps: `right` is at `2`.
3. Move both until `right.next == null`:
   - `left = 1, right = 3`
   - `left = 2, right = 4`
   - `left = 3, right = 5` (`right.next == null`, stop!)
4. `left.next = left.next.next` -> `3.next = 5` (node `4` removed).
5. Return `dummy.next`: `1 -> 2 -> 3 -> 5`.

---

## C# Solution

```csharp
public class Solution
{
    public ListNode? RemoveNthFromEnd(ListNode? head, int n)
    {
        ListNode dummy = new ListNode(0, head);
        ListNode left = dummy;
        ListNode right = dummy;

        // Create a gap of n nodes between left and right
        for (int i = 0; i < n; i++)
        {
            right = right.next!;
        }

        // Move both until right reaches the final node
        while (right.next != null)
        {
            left = left.next!;
            right = right.next;
        }

        // Remove the target node
        left.next = left.next!.next;

        return dummy.next;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(L)$ where $L$ is the number of nodes (single pass).
- **Space Complexity:** $O(1)$.

---

## Edge Cases & Interview Tips
- **Removing the head node** (e.g., list length 1, `n = 1`, or `n == L`): The `dummy` node handles this seamlessly because `left` stays at `dummy` and `dummy.next` becomes `head.next`.
