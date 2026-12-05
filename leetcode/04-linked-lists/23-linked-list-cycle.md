# 23. Linked List Cycle

**Difficulty:** Easy  
**Pattern:** Linked Lists (Fast & Slow Pointers / Floyd's Tortoise and Hare)

---

## Problem Statement

Given `head`, the head of a linked list, determine if the linked list has a cycle in it. Return `true` if there is a cycle; otherwise, return `false`.

### Example
```text
Input:  3 -> 2 -> 0 -> -4 (where -4 points back to 2)
Output: true
```

---

## Intuition: Brute Force to Optimal

### 1. Brute Force (HashSet)
Walk through the list and store each `ListNode` reference in a `HashSet<ListNode>`. If we ever see a node that is already in the set, there is a cycle.
- **Time:** $O(n)$
- **Space:** $O(n)$

### 2. Optimal: Floyd's Tortoise and Hare
Imagine two runners on a track:
- **Slow pointer** moves **1 step** at a time.
- **Fast pointer** moves **2 steps** at a time.

If the track is a straight line (no cycle), the fast runner reaches the finish line (`null`).  
If the track is a loop (has a cycle), the fast runner is gaining 1 step on the slow runner every turn, so **they are guaranteed to collide** inside the loop!

---

## Step-by-Step Dry Run

List: `3 -> 2 -> 0 -> -4 -> (back to 2)`

| Step | `slow` | `fast` |
| :--- | :--- | :--- |
| Init | `3` | `3` |
| 1 | `2` | `0` |
| 2 | `0` | `2` (`-4 -> 2`) |
| 3 | `-4` | `-4` (`0 -> -4`, then wait: `2 -> 0 -> -4`) |

`slow == fast` at `-4` -> Return `true`!

---

## C# Solution

```csharp
public class Solution
{
    public bool HasCycle(ListNode? head)
    {
        ListNode? slow = head;
        ListNode? fast = head;

        while (fast != null && fast.next != null)
        {
            slow = slow!.next;
            fast = fast.next.next;

            if (slow == fast)
            {
                return true;
            }
        }

        return false;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n)$ — once `slow` enters the cycle, `fast` catches up within at most `cycle_length` steps.
- **Space Complexity:** $O(1)$ — only two pointer references.

---

## Edge Cases & Interview Tips
- **Loop guard:** Always check `fast != null && fast.next != null` before calling `fast.next.next` to avoid `NullReferenceException`.
- **Single node pointing to itself:** `slow` moves to `head`, `fast` moves to `head`, they match on step 1 -> returns `true`.
