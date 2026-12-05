# Week 2: Stack / Queue

**Difficulty:** Easy  
**Key Concepts:** LIFO / FIFO, Applications  
**Practice Problems:** Valid Parentheses, Implement Queue with Stacks  

---

## 1. Key Concepts Explained

### A. Stack (LIFO — Last In, First Out)
Like a stack of plates: `Push()`, `Pop()`, `Peek()` are all **$O(1)$**.  
Used for: matching brackets, undo history, DFS, and monotonic stacks.

### B. Queue (FIFO — First In, First Out)
Like a ticket line: `Enqueue()`, `Dequeue()`, `Peek()` are all **$O(1)$**.  
Used for: BFS, level-order tree traversal, task scheduling.

---

## 2. Practice Problems (Detailed Step-by-Step Solutions)

### Problem 1: Valid Parentheses
**Goal:** Determine if `"({[]})"` has properly matched and nested brackets.

#### Explanation While Solving
- Every time you see an **opening** bracket (`(`, `{`, `[`), push its **expected closing** bracket (`)`, `}`, `]`) onto the `Stack<char>`.
- Every time you see a **closing** bracket, the stack must be non-empty **and** `stack.Pop()` must equal that exact closing bracket!
- At the end, `stack.Count == 0` means every opener was closed.

```csharp
using System.Collections.Generic;

public class ValidParenthesesSolution
{
    public bool IsValid(string s)
    {
        Stack<char> expected = new Stack<char>();

        foreach (char c in s)
        {
            if (c == '(') expected.Push(')');
            else if (c == '{') expected.Push('}');
            else if (c == '[') expected.Push(']');
            else if (expected.Count == 0 || expected.Pop() != c) return false;
        }

        return expected.Count == 0;
    }
}
```
- **Complexity:** $O(n)$ Time, $O(n)$ Space.

---

### Problem 2: Implement Queue using Stacks
**Goal:** Implement a FIFO queue (`Push`, `Pop`, `Peek`, `Empty`) using only two LIFO stacks!

#### Explanation While Solving
- Pouring from `inStack` into `outStack` **reverses** the order twice — turning LIFO into **FIFO**!
- **`Push(x)`:** Simply `inStack.Push(x)` in $O(1)$.
- **`Pop()` / `Peek()`:** Only pour from `inStack` to `outStack` when `outStack` is **empty**!
- Because each element is poured from `inStack` to `outStack` **at most once**, every operation is **$O(1)$ amortized**!

```csharp
using System.Collections.Generic;

public class MyQueue
{
    private readonly Stack<int> _inStack = new Stack<int>();
    private readonly Stack<int> _outStack = new Stack<int>();

    public void Push(int x) => _inStack.Push(x);

    public int Pop()
    {
        EnsureOutStack();
        return _outStack.Pop();
    }

    public int Peek()
    {
        EnsureOutStack();
        return _outStack.Peek();
    }

    public bool Empty() => _inStack.Count == 0 && _outStack.Count == 0;

    private void EnsureOutStack()
    {
        if (_outStack.Count == 0)
        {
            while (_inStack.Count > 0)
            {
                _outStack.Push(_inStack.Pop());
            }
        }
    }
}
```
- **Complexity:** $O(1)$ amortized per operation, $O(n)$ Space.

---

## 3. Tips for Remembering the Pattern
- **"Most recent unmatched item matters"** $\rightarrow$ **Stack (LIFO)**.
- **"Two stacks = one queue"** $\rightarrow$ Lazy pour (`if (outStack.Count == 0)`) gives $O(1)$ amortized time!
- **"Push the expected closing bracket"** makes `Valid Parentheses` half as long and bug-free.
