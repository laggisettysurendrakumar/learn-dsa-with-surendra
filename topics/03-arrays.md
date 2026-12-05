# Topic 3: Arrays (Contiguous Memory, Operations & Classic Patterns)

## 1. What is an Array? (Analogy)
Think of an **Array** like a row of numbered lockers right next to each other in a hallway. Because they sit side-by-side in memory, jumping directly to locker `#42` (`arr[42]`) takes **`O(1)` instant time**!
- **Trade-off:** Inserting or deleting at the *beginning* (`index 0`) takes **`O(n)`** because every locker after it must shift!

---

## 2. C# Examples (Beginner → Expert)

### Example 1 (Beginner): Find Largest & Second Largest in One Pass (`O(n)`)
```csharp
using System;

class ArrayBasics {
    static (int first, int second) TopTwo(int[] nums) {
        int first = int.MinValue, second = int.MinValue;
        foreach (int x in nums) {
            if (x > first) {
                second = first;
                first = x;
            } else if (x > second && x != first) {
                second = x;
            }
        }
        return (first, second);
    }

    static void Main() {
        var res = TopTwo(new[] { 12, 35, 1, 10, 34, 1 });
        Console.WriteLine($"Largest: {res.first}, Second: {res.second}"); // 35, 34
    }
}
```

### Example 2 (Expert — Kadane's Algorithm): Maximum Subarray Sum (`O(n)`)
Instead of checking all subarrays in `O(n²)`, track `currentSum`: if `currentSum` drops below `0`, reset it to `0` (starting fresh!).
```csharp
static int MaxSubArray(int[] nums) {
    int best = nums[0], curr = 0;
    foreach (int x in nums) {
        curr = Math.Max(x, curr + x);
        best = Math.Max(best, curr);
    }
    return best;
}
```

---

## 3. Practice Problems
1. **Easy:** Reverse an array in-place using `O(1)` extra space.
2. **Medium:** Move all `0`s to the end of an array while keeping the relative order of non-zero elements.
   <details><summary><strong>Hint</strong></summary>Keep a <code>writeIdx = 0</code> pointer; whenever <code>nums[i] != 0</code>, swap <code>nums[writeIdx++]</code> with <code>nums[i]</code>.</details>
3. **Hard (Interview Classic):** Rotate an array right by `k` steps in `O(n)` time and `O(1)` space.
   <details><summary><strong>Hint</strong></summary>Reverse the whole array, reverse first <code>k % n</code> elements, then reverse the remaining elements.</details>
