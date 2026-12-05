# 04. Add Two Numbers

**Asked at:** Microsoft, Amazon, Google, Meta  
**Difficulty:** Medium  
**Pattern:** Linked Lists (Elementary Math + Carry)

---

## Problem Statement

You are given two non-empty linked lists representing two non-negative integers. The digits are stored in **reverse order**, and each node contains a single digit. Add the two numbers and return the sum as a linked list.

### Example
```text
Input:  l1 = 2 -> 4 -> 3  (342)
        l2 = 5 -> 6 -> 4  (465)
Output: 7 -> 0 -> 8       (807)
```

---

## Explanation While Solving

Why are the digits stored in **reverse order**? Because when you add numbers on paper, you start from the **ones place** (least significant digit) and propagate the **carry** to the right!

We simulate grade-school addition using a `dummy` head and `carry = 0`:
- Loop while `l1 != null || l2 != null || carry > 0`:
  - Read `x = l1?.val ?? 0` and `y = l2?.val ?? 0`.
  - `int sum = x + y + carry;`
  - `carry = sum / 10;`
  - Append `new ListNode(sum % 10)` to `tail.next`.
  - Advance `l1`, `l2`, and `tail`.

**Key insight:** Including `|| carry > 0` in the `while` condition automatically handles a final carry like `99 + 1 = 100` without a separate `if (carry > 0)` block at the end!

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
    public ListNode? AddTwoNumbers(ListNode? l1, ListNode? l2)
    {
        ListNode dummy = new ListNode(0);
        ListNode tail = dummy;
        int carry = 0;

        while (l1 != null || l2 != null || carry > 0)
        {
            int x = l1?.val ?? 0;
            int y = l2?.val ?? 0;
            int sum = x + y + carry;

            carry = sum / 10;
            tail.next = new ListNode(sum % 10);
            tail = tail.next;

            l1 = l1?.next;
            l2 = l2?.next;
        }

        return dummy.next;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(\max(m, n))$
- **Space Complexity:** $O(\max(m, n))$ for the new list.

## Interviewer Follow-Ups
- **Add Two Numbers II (digits in forward order, e.g., `7 -> 2 -> 4 -> 3`):** Push both lists onto two `Stack<int>`s (or reverse both lists) so you can add from least significant digit to most significant!
