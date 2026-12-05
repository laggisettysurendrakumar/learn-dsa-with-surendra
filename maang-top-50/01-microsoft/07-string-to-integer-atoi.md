# 07. String to Integer (atoi)

**Asked at:** Microsoft, Meta, Amazon  
**Difficulty:** Medium  
**Pattern:** State Parsing + Integer Overflow Guard

---

## Problem Statement

Implement `MyAtoi(string s)` to convert a string to a 32-bit signed integer:
1. Ignore leading whitespace (`' '`).
2. Check optional `'+'` or `'-'` sign.
3. Read consecutive digits until a non-digit or end of string.
4. Clamp to `[int.MinValue, int.MaxValue]` (`[-2^31, 2^31 - 1]`) on overflow.

### Example
```text
Input:  s = "   -042abc"
Output: -42
```

---

## Explanation While Solving

Microsoft loves `atoi` because it tests **careful edge-case discipline**:
- **Overflow check BEFORE multiplying by 10:**
  - `int.MaxValue` is `2147483647`, `int.MinValue` is `-2147483648`.
  - If `result > int.MaxValue / 10` OR (`result == int.MaxValue / 10 && digit > 7`), then `result * 10 + digit` will overflow!
  - Immediately return `sign == 1 ? int.MaxValue : int.MinValue`.
  - Notice we don't even need `long` — pure 32-bit `int` math handles both `+2147483647` and `-2147483648` cleanly!

---

## C# Solution

```csharp
public class Solution
{
    public int MyAtoi(string s)
    {
        int i = 0;
        int n = s.Length;

        // 1. Skip leading spaces
        while (i < n && s[i] == ' ') i++;
        if (i == n) return 0;

        // 2. Optional sign
        int sign = 1;
        if (s[i] == '-' || s[i] == '+')
        {
            sign = s[i] == '-' ? -1 : 1;
            i++;
        }

        // 3. Parse digits with overflow guard
        int result = 0;
        while (i < n && char.IsDigit(s[i]))
        {
            int digit = s[i] - '0';

            if (result > int.MaxValue / 10 || (result == int.MaxValue / 10 && digit > 7))
            {
                return sign == 1 ? int.MaxValue : int.MinValue;
            }

            result = result * 10 + digit;
            i++;
        }

        return result * sign;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(1)$
