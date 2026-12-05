# Topic 22: Additional Algorithmic Approaches (Bit Manipulation, Backtracking, Divide & Conquer)

## 1. Key Techniques & When to Use Them
- **Bit Manipulation:** Ultra-fast `O(1)` math using `&`, `|`, `^` (XOR), `<<`, `>>`:
  - `x ^ x = 0`, `x ^ 0 = x` → Find the single non-duplicate number in `O(n)` time, `O(1)` space!
  - `(n & (n - 1)) == 0` → Check if `n` is a Power of 2!
- **Backtracking:** Explore all combinations/permutations: *Choose → Explore → Un-choose (Undo)*.
- **Divide & Conquer:** Split problem in half, solve recursively, combine (Merge Sort, Quick Sort).

---

## 2. C# Example: Backtracking Permutations (`O(n * n!)`)
```csharp
static IList<IList<int>> Permute(int[] nums) {
    var res = new List<IList<int>>();
    var curr = new List<int>();
    var used = new bool[nums.Length];
    void Backtrack() {
        if (curr.Count == nums.Length) { res.Add(new List<int>(curr)); return; }
        for (int i = 0; i < nums.Length; i++) {
            if (used[i]) continue;
            used[i] = true; curr.Add(nums[i]); // Choose
            Backtrack();                        // Explore
            used[i] = false; curr.RemoveAt(curr.Count - 1); // Undo!
        }
    }
    Backtrack();
    return res;
}
```

---

## 3. Practice Problems
1. **Easy:** Single Number (XOR all elements); Number of 1 Bits (`n & (n - 1)`).
2. **Medium:** Combination Sum; Word Search in 2D Grid (Backtracking).
3. **Hard:** N-Queens; Sudoku Solver.
