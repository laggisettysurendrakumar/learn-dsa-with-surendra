# 16. Min Stack (Medium)

## Problem Summary
Design a stack supporting `Push`, `Pop`, `Top`, and `GetMin`—all in `O(1)` time.

## Intuition
Store `(value, currentMinSoFar)` pairs on the stack! When pushing `x`, the new min is `Math.Min(x, prevMin)`.

## C# Solution
```csharp
public class MinStack {
    private readonly Stack<(int val, int min)> _stack = new();

    public void Push(int val) {
        int min = _stack.Count == 0 ? val : Math.Min(val, _stack.Peek().min);
        _stack.Push((val, min));
    }
    public void Pop() => _stack.Pop();
    public int Top() => _stack.Peek().val;
    public int GetMin() => _stack.Peek().min;
}
```
- **Time:** `O(1)` per operation · **Space:** `O(n)`
