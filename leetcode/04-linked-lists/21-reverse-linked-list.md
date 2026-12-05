# 21. Reverse Linked List

**Difficulty:** Easy  
**Pattern:** Linked Lists (In-Place Pointer Reversal)

---

## Problem Statement

Given the `head` of a singly linked list, reverse the list and return the new head.

### Example
```text
Input:  1 -> 2 -> 3 -> 4 -> 5 -> null
Output: 5 -> 4 -> 3 -> 2 -> 1 -> null
```

---

## Intuition: Brute Force to Optimal

### 1. Brute Force (Extra Memory)
Walk through the linked list and store all node values in a `List<int>` or `Stack<int>`. Then walk the list again (or build new nodes) in reverse order.
- **Time:** $O(n)$
- **Space:** $O(n)$ — wastes memory when we can simply rewire the `next` pointers.

### 2. Optimal: Three-Pointer Iterative Reversal
Imagine a train of cars where every car points to the car behind it. To reverse the direction, you just unhook each car and point it to the car in front of it!

We keep three pointers:
- `previous` (starts at `null`)
- `current` (starts at `head`)
- `nextTemp` (saves `current.next` before we overwrite it so we don't lose the rest of the list)

At each step:
1. Save `nextTemp = current.next`.
2. Reverse the link: `current.next = previous`.
3. Shift `previous` forward to `current`.
4. Shift `current` forward to `nextTemp`.

When `current` becomes `null`, `previous` is sitting on the new head!

---

## Step-by-Step Dry Run

List: `1 -> 2 -> 3 -> null`

| Step | `previous` | `current` | `nextTemp` | List State |
| :--- | :--- | :--- | :--- | :--- |
| Init | `null` | `1` | - | `1 -> 2 -> 3 -> null` |
| 1 | `1` | `2` | `2` | `null <- 1   2 -> 3 -> null` |
| 2 | `2` | `3` | `3` | `null <- 1 <- 2   3 -> null` |
| 3 | `3` | `null` | `null` | `null <- 1 <- 2 <- 3` |

Return `previous` (`3`).

---

## C# Solution

```csharp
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
    public ListNode? ReverseList(ListNode? head)
    {
        ListNode? previous = null;
        ListNode? current = head;

        while (current != null)
        {
            ListNode? nextTemp = current.next;
            current.next = previous;
            previous = current;
            current = nextTemp;
        }

        return previous;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n)$ — we visit every node once.
- **Space Complexity:** $O(1)$ — only three pointer variables are used.

---

## Edge Cases & Interview Tips
- **Empty list (`head == null`)** or **single node (`head.next == null`)**: The loop handles both naturally and returns `null` or the single node.
- **Follow-up:** Interviewers often ask for the **recursive** version too. Recursive reversal takes $O(n)$ call stack space, whereas the iterative version is $O(1)$ space. Always prefer iterative in production!
