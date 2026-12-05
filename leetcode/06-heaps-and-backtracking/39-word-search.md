# 39. Word Search

**Difficulty:** Medium  
**Pattern:** Backtracking on a 2D Grid (In-Place Visited Marking)

---

## Problem Statement

Given an `m x n` grid of characters `board` and a string `word`, return `true` if `word` exists in the grid. The word can be constructed from sequentially adjacent cells (horizontally or vertically), and the same cell may not be used more than once.

### Example
```text
board = [
  ['A','B','C','E'],
  ['S','F','C','S'],
  ['A','D','E','E']
]
word = "ABCCED" -> Output: true
```

---

## Intuition: Grid DFS + Backtrack

1. Try starting a search from every cell `(r, c)` where `board[r][c] == word[0]`.
2. In `Dfs(r, c, wordIndex)`:
   - If `wordIndex == word.Length`: we matched all characters -> return `true`!
   - If `(r, c)` is out of bounds or `board[r][c] != word[wordIndex]`: return `false`.
   - **Mark cell visited** temporarily (e.g., save `char saved = board[r][c]; board[r][c] = '#';`) so we don't reuse it in the same path.
   - Explore all 4 directions (`up, down, left, right`) for `wordIndex + 1`.
   - **Restore cell** (`board[r][c] = saved`) when backtracking so other paths can still use it!

---

## Step-by-Step Dry Run

Searching `"ABCCED"`:
- `(0,0)='A'` matches `word[0]` -> mark `'#'`
  - right `(0,1)='B'` matches `word[1]` -> mark `'#'`
    - right `(0,2)='C'` matches `word[2]` -> mark `'#'`
      - down `(1,2)='C'` matches `word[3]` -> mark `'#'`
        - down `(2,2)='E'` matches `word[4]` -> mark `'#'`
          - left `(2,1)='D'` matches `word[5]` -> `wordIndex == 6` -> **return `true`!**

---

## C# Solution

```csharp
public class Solution
{
    public bool Exist(char[][] board, string word)
    {
        int rows = board.Length;
        int cols = board[0].Length;

        for (int r = 0; r < rows; r++)
        {
            for (int c = 0; c < cols; c++)
            {
                if (Dfs(board, word, r, c, 0))
                {
                    return true;
                }
            }
        }

        return false;
    }

    private bool Dfs(char[][] board, string word, int r, int c, int index)
    {
        if (index == word.Length)
        {
            return true;
        }

        if (r < 0 || r >= board.Length || c < 0 || c >= board[0].Length || board[r][c] != word[index])
        {
            return false;
        }

        char saved = board[r][c];
        board[r][c] = '#'; // Mark visited in-place

        bool found = Dfs(board, word, r + 1, c, index + 1)
                  || Dfs(board, word, r - 1, c, index + 1)
                  || Dfs(board, word, r, c + 1, index + 1)
                  || Dfs(board, word, r, c - 1, index + 1);

        board[r][c] = saved; // Restore on backtrack
        return found;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(m \cdot n \cdot 3^L)$ where $L = \text{word.Length}$ (from each cell, after entering, at most 3 unvisited neighbors are explored).
- **Space Complexity:** $O(L)$ recursion stack depth (in-place marking avoids a separate `visited` matrix!).

---

## Edge Cases & Interview Tips
- **Always restore `board[r][c] = saved`!** Even if `found` is `false`, restoring the character is essential so later starting cells see the original board.
