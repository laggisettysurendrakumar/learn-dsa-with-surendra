# Topic 16: Deque (Double-Ended Queue)

## 1. Plain-English Intuition
A **Deque** (`LinkedList<T>` in C#) lets you add and remove from **BOTH** the front and the back in `O(1)`. It is the secret weapon behind **Sliding Window Maximum** (`O(n)`)!

---

## 2. C# Example: Sliding Window Maximum (`O(n)` Monotonic Deque)
```csharp
static int[] MaxSlidingWindow(int[] nums, int k) {
    var dq = new LinkedList<int>(); // stores indices in decreasing value order
    int[] res = new int[nums.Length - k + 1];
    for (int i = 0; i < nums.Length; i++) {
        if (dq.Count > 0 && dq.First!.Value <= i - k) dq.RemoveFirst();
        while (dq.Count > 0 && nums[dq.Last!.Value] <= nums[i]) dq.RemoveLast();
        dq.AddLast(i);
        if (i >= k - 1) res[i - k + 1] = nums[dq.First!.Value];
    }
    return res;
}
```

---

## 3. Practice Problems
1. **Easy:** Palindrome Checker using a Deque.
2. **Medium:** Design a Browser History / Front-Middle-Back Queue.
3. **Hard:** Shortest Subarray with Sum ≥ `K` with negative numbers (Prefix Sum + Monotonic Deque).
