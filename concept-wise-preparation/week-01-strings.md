# Week 1: Strings

**Difficulty:** Easy  
**Key Concepts:** Palindrome, Substrings  
**Practice Problems:** Valid Palindrome, Reverse Words  
**Focus Notes:** ASCII tricks (`'a' - 'A'`, `c - '0'`, `char.IsLetterOrDigit`)

---

## 1. Key Concepts Explained

### A. Strings & ASCII Tricks in C#
In C#, `string` is **immutable** — never concatenate with `+=` inside a loop ($O(n^2)$); use `StringBuilder` ($O(n)$).  
Characters are 16-bit UTF-16 values where `'a'..'z'` (`97..122`), `'A'..'Z'` (`65..90`), and `'0'..'9'` (`48..57`) are contiguous:
- `int index = c - 'a';` maps `'a'..'z'` to `0..25` (great for frequency arrays `int[26]`).
- `int digit = c - '0';` converts `'7'` to integer `7`.
- `char.IsLetterOrDigit(c)` and `char.ToLowerInvariant(c)` safely clean alphanumeric strings.

### B. Palindromes & Substrings
- A **palindrome** reads the same forward and backward (`"racecar"`). Check it in $O(n)$ time and $O(1)$ space using **Two Pointers** from both ends inward.
- A **substring** is a *contiguous* slice (`s.Substring(start, length)`).

---

## 2. Practice Problems (Detailed Step-by-Step Solutions)

### Problem 1: Valid Palindrome
**Goal:** Return `true` if `s` is a palindrome after converting uppercase to lowercase and ignoring all non-alphanumeric characters.

#### Explanation While Solving
- **Naive:** Filter `s` into a new cleaned string, reverse it, and compare ($O(n)$ extra space).
- **Optimal ($O(1)$ Space):** Use `left = 0` and `right = s.Length - 1`.
  - Skip any non-alphanumeric characters on the left (`!char.IsLetterOrDigit(s[left])`) and on the right.
  - Compare `char.ToLowerInvariant(s[left]) != char.ToLowerInvariant(s[right])`. If different, return `false` immediately!

```csharp
public class ValidPalindromeSolution
{
    public bool IsPalindrome(string s)
    {
        int left = 0, right = s.Length - 1;

        while (left < right)
        {
            while (left < right && !char.IsLetterOrDigit(s[left])) left++;
            while (left < right && !char.IsLetterOrDigit(s[right])) right--;

            if (char.ToLowerInvariant(s[left]) != char.ToLowerInvariant(s[right]))
            {
                return false;
            }

            left++;
            right--;
        }

        return true;
    }
}
```
- **Complexity:** $O(n)$ Time, $O(1)$ Space.

---

### Problem 2: Reverse Words in a String
**Goal:** Reverse the order of words in `"  the sky   is blue  "` $\rightarrow$ `"blue is sky the"`.

#### Explanation While Solving
- Walk **backward** from the end of `s`:
  1. Skip spaces (`' '`).
  2. Mark `end = i`, then walk backward until the next space (or `-1`) to find the start of the word (`i + 1`).
  3. Append that slice `s.Substring(i + 1, end - i)` to a `StringBuilder` (inserting `' '` before each subsequent word).

```csharp
using System.Text;

public class ReverseWordsSolution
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
- **Complexity:** $O(n)$ Time, $O(n)$ Space.

---

## 3. Tips for Remembering the Pattern
- **"Palindrome with spaces/punctuation"** $\rightarrow$ Two pointers from both ends + `while (left < right && !char.IsLetterOrDigit(...))` skip loops.
- **"Building a string in a loop"** $\rightarrow$ Always reach for `StringBuilder`.
- **"Lowercase letters only"** $\rightarrow$ `int[26]` indexed by `c - 'a'` beats a `Dictionary<char, int>` in speed and memory!
