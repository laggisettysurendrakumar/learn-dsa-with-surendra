# Topic 12: Matrix / 2D Grid

## 1. Plain-English Intuition
A 2D Matrix `int[,] grid` or `int[][] grid` is a table of rows (`r`) and columns (`c`). Direction arrays (`dr = {-1, 1, 0, 0}`, `dc = {0, 0, -1, 1}`) make moving Up/Down/Left/Right super clean!

---

## 2. C# Example: Spiral Matrix Traversal (`O(m * n)`)
```csharp
static IList<int> SpiralOrder(int[][] matrix) {
    var res = new List<int>();
    int top = 0, bottom = matrix.Length - 1, left = 0, right = matrix[0].Length - 1;
    while (top <= bottom && left <= right) {
        for (int c = left; c <= right; c++) res.Add(matrix[top][c]);
        top++;
        for (int r = top; r <= bottom; r++) res.Add(matrix[r][right]);
        right--;
        if (top <= bottom) { for (int c = right; c >= left; c--) res.Add(matrix[bottom][c]); bottom--; }
        if (left <= right) { for (int r = bottom; r >= top; r--) res.Add(matrix[r][left]); left++; }
    }
    return res;
}
```

---

## 3. Practice Problems
1. **Easy:** Search a 2D sorted matrix in `O(m + n)` (start top-right!).
2. **Medium:** Rotate an `n x n` matrix 90° clockwise in-place (Transpose + Reverse each row).
3. **Hard:** Set Matrix Zeroes in `O(1)` extra space using row 0 & col 0 as markers.
