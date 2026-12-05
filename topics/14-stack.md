# Topic 14: Stack (`LIFO` — Last In, First Out)

## 1. Plain-English Intuition ("Stack of Plates")
You can only add (`Push`) or remove (`Pop`) from the **top** of a stack (`O(1)`). Used everywhere: Browser **Back** button, **Undo/Redo**, **Recursion Call Stack**, and **Monotonic Stack** interview problems!

---

## 2. C# Example: Valid Parentheses (`O(n)`)
```csharp
static bool IsValid(string s) {
    var stack = new Stack<char>();
    foreach (char c in s) {
        if (c == '(') stack.Push(')');
        else if (c == '{') stack.Push('}');
        else if (c == '[') stack.Push(']');
        else if (stack.Count == 0 || stack.Pop() != c) return false;
    }
    return stack.Count == 0;
}
```

---

## 3. Practice Problems
1. **Easy:** Min Stack (get `Min()` in `O(1)` using a second min-tracking stack).
2. **Medium:** Daily Temperatures / Next Greater Element (Monotonic Decreasing Stack).
3. **Hard:** Largest Rectangle in Histogram in `O(n)` using Monotonic Stack.
