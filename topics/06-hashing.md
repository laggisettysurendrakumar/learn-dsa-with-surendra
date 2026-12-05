# Topic 6: Hashing (`Dictionary<K, V>` & `HashSet<T>`)

## 1. Plain-English Intuition ("Coat Check Ticket")
Searching an unsorted array of 1 million items takes 1,000,000 steps (`O(n)`).  
**Hashing** runs a fast math formula (Hash Function) on a key (like `"alice@co.com"`) to jump **straight to its memory slot in `O(1)` average time**!
- **`HashSet<T>`:** Stores unique keys (`Contains`, `Add`, `Remove` in `O(1)`).
- **`Dictionary<K, V>`:** Stores key-value pairs (counts, indexes, caches) in `O(1)`.

---

## 2. C# Example: Two Sum (`O(n²)` → `O(n)`)
Instead of checking every pair `(i, j)` in `O(n²)`, remember each number's index in a `Dictionary` and ask: *"Have I already seen `target - num`?"*
```csharp
using System;
using System.Collections.Generic;

class HashingDemo {
    static int[] TwoSum(int[] nums, int target) {
        var seen = new Dictionary<int, int>(); // value -> index
        for (int i = 0; i < nums.Length; i++) {
            int need = target - nums[i];
            if (seen.TryGetValue(need, out int j)) {
                return new[] { j, i };
            }
            seen[nums[i]] = i;
        }
        return Array.Empty<int>();
    }
}
```

---

## 3. Practice Problems
1. **Easy:** Check if two strings are **Valid Anagrams** using a frequency array/dictionary.
2. **Medium:** Group Anagrams together (`["eat","tea","tan","ate","nat","bat"]`).
   <details><summary><strong>Hint</strong></summary>Sort each word's characters as the <code>Dictionary&lt;string, List&lt;string&gt;&gt;</code> key.</details>
3. **Hard:** Longest Consecutive Sequence in an unsorted array in `O(n)` time (`HashSet<int>`, only start counting when `!set.Contains(num - 1)`).
