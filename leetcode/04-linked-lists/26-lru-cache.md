# 26. LRU Cache

**Difficulty:** Medium  
**Pattern:** Linked Lists + Hashing (Doubly Linked List + Dictionary)

---

## Problem Statement

Design a data structure that follows the **Least Recently Used (LRU)** cache constraints:
- `LRUCache(int capacity)`: Initialize with positive size `capacity`.
- `int Get(int key)`: Return the value of `key` if it exists, otherwise `-1`. Marks `key` as most recently used.
- `void Put(int key, int value)`: Update `key`'s value if it exists, or insert it. If inserting exceeds `capacity`, evict the **least recently used** key.

Both `Get` and `Put` must run in **$O(1)$ average time**.

---

## Intuition: Why Two Data Structures?

- A **`Dictionary<int, Node>`** gives us $O(1)$ lookup by `key`, **but** a dictionary has no concept of "most recently used" vs "least recently used" order.
- A **Doubly Linked List** gives us $O(1)$ insertion and deletion anywhere (if we already have a reference to the node), **but** searching by key would be $O(n)$.

**Combine them!**
- The `Dictionary` maps `key -> Node` for $O(1)$ access.
- The **Doubly Linked List** maintains usage order:
  - **Head (MRU side):** Most recently used items sit right after `head` dummy.
  - **Tail (LRU side):** Least recently used item sits right before `tail` dummy.
- Dummy `head` and `tail` sentinel nodes eliminate all null checks when adding or removing!

---

## Step-by-Step Dry Run

`capacity = 2`
1. `Put(1, 10)` -> List: `[head <-> (1,10) <-> tail]`
2. `Put(2, 20)` -> List: `[head <-> (2,20) <-> (1,10) <-> tail]`
3. `Get(1)` -> returns `10`, moves `(1,10)` to front -> `[head <-> (1,10) <-> (2,20) <-> tail]`
4. `Put(3, 30)` -> capacity full! Evict `tail.prev` which is `(2,20)`, insert `(3,30)` at front -> `[head <-> (3,30) <-> (1,10) <-> tail]`
5. `Get(2)` -> returns `-1`.

---

## C# Solution

```csharp
using System.Collections.Generic;

public class LRUCache
{
    private class Node
    {
        public int Key;
        public int Value;
        public Node? Prev;
        public Node? Next;

        public Node(int key = 0, int value = 0)
        {
            Key = key;
            Value = value;
        }
    }

    private readonly int _capacity;
    private readonly Dictionary<int, Node> _cache;
    private readonly Node _head; // Most Recently Used sentinel
    private readonly Node _tail; // Least Recently Used sentinel

    public LRUCache(int capacity)
    {
        _capacity = capacity;
        _cache = new Dictionary<int, Node>(capacity);
        _head = new Node();
        _tail = new Node();
        _head.Next = _tail;
        _tail.Prev = _head;
    }

    public int Get(int key)
    {
        if (!_cache.TryGetValue(key, out Node? node))
        {
            return -1;
        }

        Remove(node);
        InsertAtFront(node);
        return node.Value;
    }

    public void Put(int key, int value)
    {
        if (_cache.TryGetValue(key, out Node? existing))
        {
            existing.Value = value;
            Remove(existing);
            InsertAtFront(existing);
            return;
        }

        if (_cache.Count == _capacity)
        {
            Node lru = _tail.Prev!;
            Remove(lru);
            _cache.Remove(lru.Key);
        }

        Node newNode = new Node(key, value);
        _cache[key] = newNode;
        InsertAtFront(newNode);
    }

    private void Remove(Node node)
    {
        node.Prev!.Next = node.Next;
        node.Next!.Prev = node.Prev;
    }

    private void InsertAtFront(Node node)
    {
        node.Next = _head.Next;
        node.Prev = _head;
        _head.Next!.Prev = node;
        _head.Next = node;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(1)$ for both `Get` and `Put`.
- **Space Complexity:** $O(\text{capacity})$ for the dictionary and doubly linked list nodes.

---

## Edge Cases & Interview Tips
- **Store `Key` inside `Node`:** Notice we need `lru.Key` when evicting from `_tail.Prev` so we can also remove it from `_cache` in $O(1)$.
- **Never use `LinkedList<T>.Remove(value)` in C#** unless you pass the `LinkedListNode<T>` directly — `Remove(node)` is $O(1)$, whereas `Remove(value)` is $O(n)$! Writing our own tiny `Node` class makes the pointer logic crystal clear in interviews.
