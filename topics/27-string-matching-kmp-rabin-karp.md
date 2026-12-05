# Topic 27: String Matching — KMP & Rabin-Karp

Naive substring search (`text` of length $n$, `pattern` of length $m$) takes **$O(n \cdot m)$** time because on a mismatch, it resets both pointers and restarts from the next character. **KMP** and **Rabin-Karp** solve substring matching much faster!

---

## 1. KMP (Knuth-Morris-Pratt) Algorithm — $O(n + m)$ Worst-Case

### Intuition
When a mismatch happens after matching part of `pattern`, **we already know what characters were in `text`!**  
Instead of moving `i` backward in `text`, KMP precomputes an **LPS (Longest Proper Prefix which is also Suffix)** array for `pattern`:
- `lps[k]` = length of the longest proper prefix of `pattern[0..k]` that is also a suffix of `pattern[0..k]`.
- On mismatch at `j`, jump `j = lps[j - 1]` instead of `0` — `i` **never** moves backward!

### C# Implementation (KMP)
```csharp
public static class KmpSearch
{
    public static int StrStr(string text, string pattern)
    {
        if (pattern.Length == 0) return 0;

        int[] lps = BuildLps(pattern);
        int i = 0, j = 0;

        while (i < text.Length)
        {
            if (text[i] == pattern[j])
            {
                i++;
                j++;
                if (j == pattern.Length) return i - j;
            }
            else if (j > 0)
            {
                j = lps[j - 1];
            }
            else
            {
                i++;
            }
        }

        return -1;
    }

    private static int[] BuildLps(string pattern)
    {
        int[] lps = new int[pattern.Length];
        int len = 0;
        int i = 1;

        while (i < pattern.Length)
        {
            if (pattern[i] == pattern[len])
            {
                len++;
                lps[i] = len;
                i++;
            }
            else if (len > 0)
            {
                len = lps[len - 1];
            }
            else
            {
                lps[i] = 0;
                i++;
            }
        }

        return lps;
    }
}
```
- **Time:** $O(n + m)$, **Space:** $O(m)$.

---

## 2. Rabin-Karp Algorithm (Rolling Hash) — $O(n + m)$ Average

### Intuition
Instead of comparing characters one by one, treat each window of length $m$ as a **base-$B$ number mod $M$** (a **Rolling Hash**):
1. Compute `patternHash` and the hash of the first window `text[0..m-1]`.
2. Slide the window 1 character right in **$O(1)$**:
   - Subtract the outgoing left character (`text[i] * B^(m-1)`), multiply by `B`, and add the incoming right character `text[i + m]`, all modulo a large prime $M$.
3. **Only when `windowHash == patternHash`**, verify character-by-character to guard against hash collisions!

### C# Implementation (Rabin-Karp)
```csharp
public static class RabinKarpSearch
{
    public static int Search(string text, string pattern)
    {
        int n = text.Length, m = pattern.Length;
        if (m == 0) return 0;
        if (m > n) return -1;

        const long Base = 256;
        const long Mod = 1_000_000_007;

        long highPow = 1;
        for (int i = 0; i < m - 1; i++)
        {
            highPow = (highPow * Base) % Mod;
        }

        long patternHash = 0;
        long windowHash = 0;
        for (int i = 0; i < m; i++)
        {
            patternHash = (patternHash * Base + pattern[i]) % Mod;
            windowHash = (windowHash * Base + text[i]) % Mod;
        }

        for (int i = 0; i <= n - m; i++)
        {
            if (windowHash == patternHash && text.AsSpan(i, m).SequenceEqual(pattern))
            {
                return i;
            }

            if (i < n - m)
            {
                windowHash = (windowHash - text[i] * highPow % Mod + Mod) % Mod;
                windowHash = (windowHash * Base + text[i + m]) % Mod;
            }
        }

        return -1;
    }
}
```
- **Time:** $O(n + m)$ average, $O(n \cdot m)$ worst-case if many collisions occur.
- **Why Rabin-Karp shines:** Searching for **multiple patterns** of the same length simultaneously (e.g., plagiarism detection, DNA motifs) or **Longest Duplicate Substring**!

---

## 3. Practice Problems
1. **Easy:** Find the Index of the First Occurrence in a String (`StrStr`).
2. **Medium:** Repeated String Match (Rabin-Karp or KMP).
3. **Hard:** Shortest Palindrome (KMP LPS trick on `s + "#" + reverse(s)`).
4. **Hard:** Longest Duplicate Substring (Binary Search + Rabin-Karp).
