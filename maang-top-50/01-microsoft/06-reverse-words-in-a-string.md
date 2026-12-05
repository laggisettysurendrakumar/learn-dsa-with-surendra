# 06. Reverse Words in a String

**Asked at:** Microsoft, Amazon, Apple  
**Difficulty:** Medium  
**Pattern:** String Scanning / Two Pointers

---

## Problem Statement

Given an input string `s`, reverse the order of the **words**. A word is a sequence of non-space characters. Return a single string with words separated by a **single space** (no leading, trailing, or extra middle spaces).

### Example
```text
Input:  s = "  hello   world  "
Output: "world hello"
```

---

## Explanation While Solving

Using `s.Split(' ', StringSplitOptions.RemoveEmptyEntries)` is quick, **but interviewers often ask you to do it manually** without `Split` to test pointer manipulation.

### Optimal Manual Scan (Backward Pass)
Walk backward from `i = s.Length - 1`:
1. Skip any trailing/extra spaces (`while (i >= 0 && s[i] == ' ') i--;`).
2. Mark `end = i`.
3. Walk backward over the word (`while (i >= 0 && s[i] != ' ') i--;`).
4. Now `s[(i + 1) .. (end + 1)]` is the exact word! Append it to `StringBuilder` (with a `' '` separator if `sb.Length > 0`).

---

## C# Solution

```csharp
using System.Text;

public class Solution
{
    public string ReverseWords(string s)
    {
        StringBuilder sb = new StringBuilder();
        int i = s.Length - 1;

        while (i >= 0)
        {
            while (i >= 0 && s[i] == ' ') i--;
            if (i < 0) break;

            int end = i;
            while (i >= 0 && s[i] != ' ') i--;

            if (sb.Length > 0) sb.Append(' ');
            sb.Append(s, i + 1, end - i);
        }

        return sb.ToString();
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(n)$ for the `StringBuilder` (strings are immutable in C#).
