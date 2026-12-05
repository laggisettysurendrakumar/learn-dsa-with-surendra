# Week 3: Hash Maps

**Difficulty:** Easy  
**Key Concepts:** Collision Handling, $O(1)$ Lookups  
**Practice Problems:** First Unique Character in a String, Two Sum (HashMap version)  

---

## 1. Key Concepts Explained

### A. How Hash Maps Work & Collision Handling
A `Dictionary<TKey, TValue>` computes `key.GetHashCode()`, maps it to a bucket index (`hash % bucketCount`), and gives **$O(1)$ average** lookup, insert, and delete.

**What happens if two keys land in the same bucket (a Collision)?**
1. **Separate Chaining:** Each bucket holds a linked list (or bucket array in .NET `Dictionary`) of entries that hashed to the same slot.
2. **Open Addressing (Linear/Quadratic Probing):** If the slot is full, probe forward to the next open slot in the array.

---

## 2. Practice Problems (Detailed Step-by-Step Solutions)

### Problem 1: First Unique Character in a String
**Goal:** Return the index of the first non-repeating character in `s` (e.g., `"leetcode"` $\rightarrow$ `0`, `"loveleetcode"` $\rightarrow$ `2`), or `-1`.

#### Explanation While Solving
- **Pass 1:** Count the frequency of every character (`int[26]` for `'a'..'z'` or `Dictionary<char, int>`).
- **Pass 2:** Walk `s` from left to right (`0..s.Length-1`). The **very first** character with `count == 1` is our answer!

```csharp
public class FirstUniqueCharSolution
{
    public int FirstUniqChar(string s)
    {
        int[] freq = new int[26];
        foreach (char c in s)
        {
            freq[c - 'a']++;
        }

        for (int i = 0; i < s.Length; i++)
        {
            if (freq[s[i] - 'a'] == 1)
            {
                return i;
            }
        }

        return -1;
    }
}
```
- **Complexity:** $O(n)$ Time, $O(1)$ Space (26 letters).

---

### Problem 2: Two Sum (HashMap Version)
**Goal:** Find two indices whose values sum to `target` in a single pass.

#### Explanation While Solving
- Keep `Dictionary<int, int> seen` mapping `value -> index`.
- Before inserting `nums[i]`, check if `target - nums[i]` is already in `seen` — this also guarantees we never pair an element with itself!

```csharp
using System.Collections.Generic;

public class TwoSumHashSolution
{
    public int[] TwoSum(int[] nums, int target)
    {
        Dictionary<int, int> seen = new Dictionary<int, int>();

        for (int i = 0; i < nums.Length; i++)
        {
            int needed = target - nums[i];
            if (seen.TryGetValue(needed, out int index))
            {
                return new[] { index, i };
            }
            seen[nums[i]] = i;
        }

        return System.Array.Empty<int>();
    }
}
```
- **Complexity:** $O(n)$ Time, $O(n)$ Space.

---

## 3. Tips for Remembering the Pattern
- **"Count frequencies / find first unique / check if seen before"** $\rightarrow$ **Hash Map (`Dictionary`) or `int[26]`**.
- **Two-pass frequency pattern:** Pass 1 builds counts; Pass 2 preserves **original left-to-right order** while checking `count == 1`.
