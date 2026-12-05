# 05. Copy List with Random Pointer

**Asked at:** Microsoft, Amazon, Meta  
**Difficulty:** Medium  
**Pattern:** Linked List + HashMap (Two-Pass Clone)

---

## Problem Statement

A linked list of length `n` is given where each node has an additional `random` pointer that could point to **any** node in the list or `null`. Construct a **deep copy** of the list.

---

## Explanation While Solving

### Why One Pass Fails
When copying node `A`, its `A.random` might point to node `D` — which hasn't been created yet!

### Clean Solution: Two-Pass `Dictionary<Node, Node>`
1. **Pass 1 (Create clones):** Walk the original list and create a copy `new Node(curr.val)` for every node, storing `map[curr] = copy`.
2. **Pass 2 (Wire pointers):** Walk again; for each `curr`:
   - `map[curr].next = curr.next != null ? map[curr.next] : null;`
   - `map[curr].random = curr.random != null ? map[curr.random] : null;`

*(Bonus $O(1)$ space trick: Interleave cloned nodes right after each original node `A -> A' -> B -> B'`, set `A'.random = A.random.next`, then unweave! Mentioning both shows mastery.)*

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Node
{
    public int val;
    public Node? next;
    public Node? random;
    public Node(int _val) { val = _val; }
}

public class Solution
{
    public Node? CopyRandomList(Node? head)
    {
        if (head == null) return null;

        Dictionary<Node, Node> clones = new Dictionary<Node, Node>();

        // Pass 1: Clone every node without wiring pointers
        Node? curr = head;
        while (curr != null)
        {
            clones[curr] = new Node(curr.val);
            curr = curr.next;
        }

        // Pass 2: Wire next and random pointers using the map
        curr = head;
        while (curr != null)
        {
            Node copy = clones[curr];
            copy.next = curr.next != null ? clones[curr.next] : null;
            copy.random = curr.random != null ? clones[curr.random] : null;
            curr = curr.next;
        }

        return clones[head];
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(n)$ for the dictionary ($O(1)$ if using the node-interleaving approach).
