# 10. Design Tic-Tac-Toe

**Asked at:** Microsoft, Amazon, Apple  
**Difficulty:** Medium  
**Pattern:** $O(1)$ State Tracking / Design

---

## Problem Statement

Design a Tic-Tac-Toe game played on an `n x n` board with `Move(int row, int col, int player)` (`player` is `1` or `2`). Return `0` if no one wins yet, or `1` / `2` if that player wins on this move.

---

## Explanation While Solving

### 1. Brute Force ($O(n)$ per move)
Store the `n x n` grid and scan the entire row, column, and diagonals after every move.

### 2. Optimal: $O(1)$ Per Move with Counters!
Instead of scanning the board, assign:
- Player 1 adds **`+1`**
- Player 2 adds **`-1`**

Maintain:
- `int[] rows = new int[n]`
- `int[] cols = new int[n]`
- `int diagonal = 0` (when `row == col`)
- `int antiDiagonal = 0` (when `row + col == n - 1`)

A player wins immediately if `Math.Abs(counter) == n`!

---

## C# Solution

```csharp
using System;

public class TicTacToe
{
    private readonly int[] _rows;
    private readonly int[] _cols;
    private int _diagonal;
    private int _antiDiagonal;
    private readonly int _n;

    public TicTacToe(int n)
    {
        _n = n;
        _rows = new int[n];
        _cols = new int[n];
    }

    public int Move(int row, int col, int player)
    {
        int delta = player == 1 ? 1 : -1;

        _rows[row] += delta;
        _cols[col] += delta;

        if (row == col) _diagonal += delta;
        if (row + col == _n - 1) _antiDiagonal += delta;

        if (Math.Abs(_rows[row]) == _n ||
            Math.Abs(_cols[col]) == _n ||
            Math.Abs(_diagonal) == _n ||
            Math.Abs(_antiDiagonal) == _n)
        {
            return player;
        }

        return 0;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(1)$ per `Move`.
- **Space Complexity:** $O(n)$ (much smaller than $O(n^2)$!).
