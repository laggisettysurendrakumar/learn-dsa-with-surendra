# Week 2: Linked Lists

**Difficulty:** Easy  
**Key Concepts:** Insert/Delete, Dummy Nodes  
**Practice Problems:** Reverse Linked List, Detect Cycle  
**Focus Notes:** Pointer manipulation without losing references

---

## 1. Key Concepts Explained

### A. Insert / Delete & Why Order of Pointer Writes Matters
In a singly linked list, each node only knows `val` and `next`.  
**Golden Rule:** Before overwriting `current.next`, **save `current.next` in a temporary variable** — otherwise you lose the rest of the list forever!

### B. The Dummy Node Trick
Whenever the `head` of a linked list might change (deleting the first node, merging lists, adding numbers), create a sentinel:
```csharp
ListNode dummy = new ListNode(0, head);
```
You return `dummy.next` at the end — zero special-case `if (head == null)` bugs!

---

## 2. Practice Problems (Detailed Step-by-Step Solutions)

### Problem 1: Reverse Linked List
**Goal:** Reverse `1 -> 2 -> 3 -> null` into `3 -> 2 -> 1 -> null`.

#### Explanation While Solving
Keep three pointers: `prev = null`, `curr = head`, and `nextTemp`:
1. Save `nextTemp = curr.next`.
2. Flip the arrow backward: `curr.next = prev`.
3. Shift both pointers forward: `prev = curr; curr = nextTemp;`.
When `curr == null`, `prev` is the new head!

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

public class ReverseListSolution
{
    public ListNode? ReverseList(ListNode? head)
    {
        ListNode? prev = null;
        ListNode? curr = head;

        while (curr != null)
        {
            ListNode? nextTemp = curr.next;
            curr.next = prev;
            prev = curr;
            curr = nextTemp;
        }

        return prev;
    }
}
```
- **Complexity:** $O(n)$ Time, $O(1)$ Space.

---

### Problem 2: Detect Cycle (Linked List Cycle)
**Goal:** Return `true` if a linked list contains a loop.

#### Explanation While Solving
- **HashSet approach:** $O(n)$ space.
- **Optimal (Floyd's Tortoise & Hare):** Move `slow` by **1 step** and `fast` by **2 steps**.
  - If there is no cycle, `fast` hits `null`.
  - If there is a cycle, `fast` laps `slow` inside the loop and `slow == fast`!

```csharp
public class DetectCycleSolution
{
    public bool HasCycle(ListNode? head)
    {
        ListNode? slow = head;
        ListNode? fast = head;

        while (fast != null && fast.next != null)
        {
            slow = slow!.next;
            fast = fast.next.next;
            if (slow == fast) return true;
        }

        return false;
    }
}
```
- **Complexity:** $O(n)$ Time, $O(1)$ Space.

---

## 3. Tips for Remembering the Pattern
- **Reversing a list:** Always remember **"Save `next`, Flip `curr.next`, Advance `prev` & `curr`"** (4 lines inside `while (curr != null)`).
- **Middle node or Cycle:** Think **Fast (`2x`) & Slow (`1x`) pointers** with guard `fast != null && fast.next != null`.
- **Head might change:** Use a **`dummy` node** and return `dummy.next`.
