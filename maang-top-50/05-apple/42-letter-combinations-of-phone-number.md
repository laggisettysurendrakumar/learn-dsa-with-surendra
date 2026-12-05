# 42. Letter Combinations of a Phone Number

**Asked at:** Apple, Amazon, Meta  
**Difficulty:** Medium  
**Pattern:** Backtracking

---

## Problem Statement

Given a string containing digits `'2'`–`'9'`, return all possible letter combinations that the number could represent on a telephone keypad.

### Example
```text
Input:  digits = "23"
Output: ["ad","ae","af","bd","be","bf","cd","ce","cf"]
```

---

## Explanation While Solving

Use **Backtracking** with a `StringBuilder`:
- Map each digit `'2'`–`'9'` to its letters (`"abc"`, `"def"`, ...).
- At `index`, loop over every letter for `digits[index]`:
  - `sb.Append(letter)`
  - Recurse to `index + 1`
  - `sb.Length--` (backtrack in $O(1)$!)
- When `index == digits.Length`, add `sb.ToString()` to `result`.

---

## C# Solution

```csharp
using System.Collections.Generic;
using System.Text;

public class Solution
{
    private static readonly string[] Keypad =
    {
        "", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"
    };

    public IList<string> LetterCombinations(string digits)
    {
        List<string> result = new List<string>();
        if (string.IsNullOrEmpty(digits)) return result;

        Backtrack(digits, 0, new StringBuilder(), result);
        return result;
    }

    private void Backtrack(string digits, int index, StringBuilder current, List<string> result)
    {
        if (index == digits.Length)
        {
            result.Add(current.ToString());
            return;
        }

        string letters = Keypad[digits[index] - '0'];
        foreach (char c in letters)
        {
            current.Append(c);
            Backtrack(digits, index + 1, current, result);
            current.Length--;
        }
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(4^n \cdot n)$ where $n = \text{digits.Length}$.
- **Space Complexity:** $O(n)$ recursion stack.
