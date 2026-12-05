# 15. Valid Parentheses (Easy)

## Problem Summary
Return `true` if a string of `()`, `{}`, `[]` brackets is properly closed in the right order.

## Intuition
When you see an opening bracket, push its **expected closing bracket** onto a `Stack<char>`. On a closing bracket, pop and verify it matches!

## C# Solution
```csharp
public class Solution {
    public bool IsValid(string s) {
        var stack = new Stack<char>();
        foreach (char c in s) {
            if (c == '(') stack.Push(')');
            else if (c == '{') stack.Push('}');
            else if (c == '[') stack.Push(']');
            else if (stack.Count == 0 || stack.Pop() != c) return false;
        }
        return stack.Count == 0;
    }
}
```
- **Time:** `O(n)` · **Space:** `O(n)`
