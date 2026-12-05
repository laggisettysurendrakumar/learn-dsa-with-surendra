# Topic 13: Linked List

## 1. Plain-English Intuition ("Treasure Hunt Clues")
Unlike Arrays (side-by-side lockers), a **Linked List** scatters nodes anywhere in memory—each `ListNode` holds a `val` and a `next` pointer to the next node!
- **Pros:** Insert/delete at the head (or known node) in **`O(1)`** without shifting elements.
- **Cons:** No random access (`O(n)` to reach node `#k`).

---

## 2. C# Example: Reverse a Linked List (`O(n)` Time, `O(1)` Space)
```csharp
class ListNode {
    public int Val;
    public ListNode? Next;
    public ListNode(int val = 0, ListNode? next = null) { Val = val; Next = next; }
}

static ListNode? ReverseList(ListNode? head) {
    ListNode? prev = null, curr = head;
    while (curr != null) {
        ListNode? nextTemp = curr.Next;
        curr.Next = prev;
        prev = curr;
        curr = nextTemp;
    }
    return prev;
}
```

---

## 3. Practice Problems
1. **Easy:** Detect a cycle in a Linked List using **Floyd's Slow & Fast Pointers**.
2. **Medium:** Merge Two Sorted Linked Lists; Remove N-th Node From End in 1 pass.
3. **Hard:** **LRU Cache** (`Dictionary<int, LinkedListNode>` + Doubly Linked List) in `O(1)` `Get` and `Put`!
