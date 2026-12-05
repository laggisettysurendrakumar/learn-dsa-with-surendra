# Topic 2: Complexity Analysis (Time & Space — Big-O Made Simple)

## 1. Plain-English Intuition (Before Any Math)
Imagine looking up `"Surendra"` in a 1,000-page phone book:
- **Method A (Page by Page — `O(n)`):** You check page 1, page 2, page 3... worst case: 1,000 checks.
- **Method B (Open in the Middle — `O(log n)`):** You open page 500, see `"M"`, throw away the first half, open page 750... you find it in **~10 checks**!

**Big-O Notation** doesn't measure seconds (which depend on your CPU); it measures **how fast the number of steps grows as input size `n` grows**!

| Big-O | Name | 1,000 Items | Real Example |
|---|---|---|---|
| `O(1)` | Constant | 1 step | Array index `arr[5]`, HashSet lookup |
| `O(log n)` | Logarithmic | ~10 steps | Binary Search |
| `O(n)` | Linear | 1,000 steps | Single `for` loop |
| `O(n log n)` | Linearithmic | ~10,000 steps | Merge Sort / `Array.Sort()` |
| `O(n²)` | Quadratic | 1,000,000 steps | Nested `for` inside `for` |

---

## 2. C# Example: `O(n)` Loop vs. `O(1)` Formula
```csharp
using System;

class ComplexityDemo {
    // O(n) Time, O(1) Space
    static int SumLoop(int n) {
        int sum = 0;
        for (int i = 1; i <= n; i++) sum += i;
        return sum;
    }

    // O(1) Time, O(1) Space (Instant even for n = 1,000,000!)
    static long SumFormula(long n) => n * (n + 1) / 2;

    static void Main() {
        Console.WriteLine(SumLoop(100));
        Console.WriteLine(SumFormula(100));
    }
}
```

---

## 3. Practice Problems
1. **Easy:** What is the Time & Space complexity of finding the maximum element in an array of size `n`?
   <details><summary><strong>Answer</strong></summary>Time: <code>O(n)</code> (one pass), Space: <code>O(1)</code> (one <code>max</code> variable).</details>
2. **Medium:** What is the Time complexity of a loop where `i` doubles each step (`for (int i = 1; i < n; i *= 2)`)?
   <details><summary><strong>Answer</strong></summary><code>O(log n)</code> — doubling reaches <code>n</code> in log₂(n) steps.</details>
3. **Challenge:** Write a C# method to check if an array has duplicates in `O(n)` time instead of `O(n²)` nested loops.
   <details><summary><strong>Solution Hint</strong></summary>Use a <code>HashSet&lt;int&gt;</code>: if <code>!seen.Add(x)</code> return <code>true</code>.</details>
