# 43. Generate Parentheses

**Asked at:** Apple, Amazon, Microsoft  
**Difficulty:** Medium  
**Pattern:** Backtracking with Validity Pruning

---

## Problem Statement

Given `n` pairs of parentheses, generate **all combinations of well-formed parentheses**.

### Example
```text
Input:  n = 3
Output: ["((()))","(()())","(())()","()(())","()()()"]
```

---

## Explanation While Solving

Instead of generating all $2^{2n}$ strings and filtering, **only add valid characters as we build**:
1. We can add `'('` whenever `openCount < n`.
2. We can add `')'` whenever `closeCount < openCount` (so we never close an unmatched bracket!).
3. When `sb.Length == 2 * n`, save `sb.ToString()`.

---

## C# Solution

```csharp
using System.Collections.Generic;
using System.Text;

public class Solution
{
    public IList<string> GenerateParenthesis(int n)
    {
        List<string> result = new List<string>();
        Backtrack(n, 0, 0, new StringBuilder(), result);
        return result;
    }

    private void Backtrack(int n, int open, int close, StringBuilder current, List<string> result)
    {
        if (current.Length == 2 * n)
        {
            result.Add(current.ToString());
            return;
        }

        if (open < n)
        {
            current.Append('(');
            Backtrack(n, open + 1, close, current, result);
            current.Length--;
        }

        if (close < open)
        {
            current.Append(')');
            Backtrack(n, open, close + 1, current, result);
            current.Length--;
        }
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(\frac{4^n}{\sqrt{n}})$ (the $n$-th Catalan number).
- **Space Complexity:** $O(n)$ recursion stack.
