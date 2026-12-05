# Topic 15: Queue (`FIFO` — First In, First Out)

## 1. Plain-English Intuition ("Ticket Line")
First person in line is served first (`Enqueue` at back, `Dequeue` from front in `O(1)`). Essential for **BFS (Breadth-First Search)**, print/task queues, and rate limiters!

---

## 2. C# Example: Recent Counter / BFS Level Order Skeleton
```csharp
var q = new Queue<int>();
q.Enqueue(10);
q.Enqueue(20);
while (q.Count > 0) {
    int item = q.Dequeue();
    Console.WriteLine(item);
}
```

---

## 3. Practice Problems
1. **Easy:** Implement a Queue using Two Stacks (amortized `O(1)`).
2. **Medium:** Rotting Oranges (Multi-source BFS using a `Queue<(int r, int c)>`).
3. **Hard:** Design Circular Queue (`MyCircularQueue`) using a fixed array.
