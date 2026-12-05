# 37. Word Break

**Asked at:** Amazon, Google, Meta, Apple  
**Difficulty:** Medium  
**Pattern:** 1D Dynamic Programming + HashSet

---

## Problem Statement

Given a string `s` and a dictionary `wordDict`, return `true` if `s` can be segmented into a space-separated sequence of one or more dictionary words.

### Example
```text
Input:  s = "leetcode", wordDict = ["leet", "code"]
Output: true
```

---

## Explanation While Solving

Define `dp[i]` = *"Can the prefix `s[0..i-1]` be segmented using `wordDict`?"*
- `dp[0] = true` (empty prefix is valid).
- For `i = 1..s.Length`:
  - Check split points `j = 0..i-1`:
    - If `dp[j]` is `true` **AND** `wordSet.Contains(s[j..i])`:
      - Set `dp[i] = true` and `break`!

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public bool WordBreak(string s, IList<string> wordDict)
    {
        HashSet<string> words = new HashSet<string>(wordDict);
        bool[] dp = new bool[s.Length + 1];
        dp[0] = true;

        for (int i = 1; i <= s.Length; i++)
        {
            for (int j = 0; j < i; j++)
            {
                if (dp[j] && words.Contains(s.Substring(j, i - j)))
                {
                    dp[i] = true;
                    break;
                }
            }
        }

        return dp[s.Length];
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n^3)$ in the worst case (`n^2` pairs times `Substring`/hash of length up to `n`).
- **Space Complexity:** $O(n + W)$ where $W$ is total dictionary size.
