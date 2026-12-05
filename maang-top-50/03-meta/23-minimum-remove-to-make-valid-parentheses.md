# 23. Minimum Remove to Make Valid Parentheses

**Asked at:** Meta (top 5 most asked!), Amazon  
**Difficulty:** Medium  
**Pattern:** Stack / Two-Pass Balance

---

## Problem Statement

Given a string `s` of `'('`, `')'`, and lowercase English letters, remove the **minimum number** of parentheses so that the resulting string is valid.

### Example
```text
Input:  s = "lee(t(c)o)de)"
Output: "lee(t(c)o)de"
```

---

## Explanation While Solving

Use a `Stack<int>` storing the **indices** of unmatched `'('`:
1. Scan `s`:
   - On `'('`: push index `i` onto `stack`.
   - On `')'`:
     - If `stack.Count > 0`, pop (matched pair!).
     - Else, this `')'` is **unmatched** -> mark `removeIndices.Add(i)`.
2. After the scan, any indices still left in `stack` are **unmatched `'('`** -> mark them for removal too!
3. Build the final string skipping marked indices.

---

## C# Solution

```csharp
using System.Collections.Generic;
using System.Text;

public class Solution
{
    public string MinRemoveToMakeValid(string s)
    {
        Stack<int> openIndices = new Stack<int>();
        HashSet<int> toRemove = new HashSet<int>();

        for (int i = 0; i < s.Length; i++)
        {
            if (s[i] == '(')
            {
                openIndices.Push(i);
            }
            else if (s[i] == ')')
            {
                if (openIndices.Count > 0)
                {
                    openIndices.Pop();
                }
                else
                {
                    toRemove.Add(i);
                }
            }
        }

        while (openIndices.Count > 0)
        {
            toRemove.Add(openIndices.Pop());
        }

        StringBuilder sb = new StringBuilder(s.Length);
        for (int i = 0; i < s.Length; i++)
        {
            if (!toRemove.Contains(i))
            {
                sb.Append(s[i]);
            }
        }

        return sb.ToString();
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(n)$
