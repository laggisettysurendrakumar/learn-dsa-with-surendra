# Topic 28: Circular Queue & Monotonic Queue

---

## 1. Circular Queue (Ring Buffer)

### Why It Exists
In a regular fixed-size array queue, once elements are dequeued from the front, that empty space at the front is wasted unless you shift everything left ($O(n)$).
A **Circular Queue (Ring Buffer)** wraps indices around using **modulo `% capacity`**:
$$\text{nextIndex} = (\text{index} + 1) \bmod \text{capacity}$$
Used everywhere in OS schedulers, audio/video streaming buffers, and network packets!

### C# Implementation (`MyCircularQueue`)
```csharp
public class MyCircularQueue
{
    private readonly int[] _buffer;
    private int _head;
    private int _count;
    private readonly int _capacity;

    public MyCircularQueue(int k)
    {
        _capacity = k;
        _buffer = new int[k];
        _head = 0;
        _count = 0;
    }

    public bool EnQueue(int value)
    {
        if (IsFull()) return false;
        int tail = (_head + _count) % _capacity;
        _buffer[tail] = value;
        _count++;
        return true;
    }

    public bool DeQueue()
    {
        if (IsEmpty()) return false;
        _head = (_head + 1) % _capacity;
        _count--;
        return true;
    }

    public int Front() => IsEmpty() ? -1 : _buffer[_head];

    public int Rear() => IsEmpty() ? -1 : _buffer[(_head + _count - 1) % _capacity];

    public bool IsEmpty() => _count == 0;

    public bool IsFull() => _count == _capacity;
}
```
- **Time:** $O(1)$ for every operation.
- **Space:** $O(k)$ fixed array.

---

## 2. Monotonic Queue (Deque)

### Intuition
Just like a **Monotonic Stack** keeps elements sorted in one direction, a **Monotonic Queue** (implemented with `LinkedList<int>` in C#) keeps elements **increasing or decreasing** inside a **sliding window**:
- **Back of deque:** Pop elements that are dominated by the new incoming element (they can never win while the new element is in the window).
- **Front of deque:** Pop elements whose index has slid out of the window (`<= i - k`).
- **Front of deque** is always the **current window's min or max** in **$O(1)$**!

### Example: Sliding Window Minimum ($O(n)$)
```csharp
using System.Collections.Generic;

public static class SlidingWindowMin
{
    public static int[] MinSlidingWindow(int[] nums, int k)
    {
        int[] result = new int[nums.Length - k + 1];
        LinkedList<int> deque = new LinkedList<int>(); // Stores indices in increasing value order

        for (int i = 0; i < nums.Length; i++)
        {
            if (deque.Count > 0 && deque.First!.Value <= i - k)
                deque.RemoveFirst();

            while (deque.Count > 0 && nums[deque.Last!.Value] >= nums[i])
                deque.RemoveLast();

            deque.AddLast(i);

            if (i >= k - 1)
                result[i - k + 1] = nums[deque.First!.Value];
        }

        return result;
    }
}
```

---

## 3. Practice Problems
1. **Medium:** Design Circular Queue (`MyCircularQueue`).
2. **Medium:** Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit (two monotonic deques: max + min).
3. **Hard:** [Sliding Window Maximum](../maang-top-50/04-amazon/36-sliding-window-maximum.md).
