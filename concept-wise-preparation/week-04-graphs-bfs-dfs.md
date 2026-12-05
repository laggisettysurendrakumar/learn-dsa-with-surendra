# Week 4: Graphs (BFS / DFS)

**Difficulty:** Medium  
**Key Concepts:** Adjacency List, Traversal  
**Practice Problems:** Number of Islands, Clone Graph  

---

## 1. Key Concepts Explained

### A. Adjacency List vs. Matrix
- **Adjacency List (`List<int>[]` or `Dictionary<int, List<int>>`):** Stores only existing edges ($O(V + E)$ space) — preferred for almost all graph problems.
- **2D Grid:** Each cell `(r, c)` is a node with up to 4 neighbors `(r±1, c)` and `(r, c±1)`.

### B. BFS vs. DFS
- **DFS (Recursion / Stack):** Goes deep first; great for connected components, cycle detection, and backtracking.
- **BFS (`Queue`):** Explores level by level; guaranteed to find the **shortest path** in unweighted graphs.
- **Golden Rule:** Always mark nodes **visited** (using a `HashSet` or mutating the grid) so cycles don't cause infinite loops!

---

## 2. Practice Problems (Detailed Step-by-Step Solutions)

### Problem 1: Number of Islands
**Goal:** Count connected groups of `'1'` (land) in a 2D grid of `'1'`s and `'0'`s.

#### Explanation While Solving
- Scan every cell `(r, c)`.
- When you hit `'1'`, increment `islands++` and immediately run **DFS flood fill** to sink every connected `'1'` into `'0'` so it's never counted again!

```csharp
public class NumIslandsSolution
{
    public int NumIslands(char[][] grid)
    {
        int islands = 0;
        for (int r = 0; r < grid.Length; r++)
        {
            for (int c = 0; c < grid[0].Length; c++)
            {
                if (grid[r][c] == '1')
                {
                    islands++;
                    Sink(grid, r, c);
                }
            }
        }
        return islands;
    }

    private void Sink(char[][] grid, int r, int c)
    {
        if (r < 0 || r >= grid.Length || c < 0 || c >= grid[0].Length || grid[r][c] != '1')
            return;

        grid[r][c] = '0';
        Sink(grid, r + 1, c);
        Sink(grid, r - 1, c);
        Sink(grid, r, c + 1);
        Sink(grid, r, c - 1);
    }
}
```
- **Complexity:** $O(m \cdot n)$ Time, $O(m \cdot n)$ Space (worst-case recursion).

---

### Problem 2: Clone Graph
**Goal:** Deep-copy an undirected connected graph.

#### Explanation While Solving
- Keep `Dictionary<Node, Node> clones` mapping `original -> clone`.
- **Critical step:** Register `clones[original] = copy` **before** recursing on `original.neighbors` so cycles immediately find `copy` in the dictionary!

```csharp
using System.Collections.Generic;

public class Node
{
    public int val;
    public IList<Node> neighbors;
    public Node(int _val = 0) { val = _val; neighbors = new List<Node>(); }
}

public class CloneGraphSolution
{
    public Node? CloneGraph(Node? node)
    {
        if (node == null) return null;
        return Dfs(node, new Dictionary<Node, Node>());
    }

    private Node Dfs(Node original, Dictionary<Node, Node> clones)
    {
        if (clones.TryGetValue(original, out Node? existing)) return existing;

        Node copy = new Node(original.val);
        clones[original] = copy;

        foreach (Node neighbor in original.neighbors)
        {
            copy.neighbors.Add(Dfs(neighbor, clones));
        }

        return copy;
    }
}
```
- **Complexity:** $O(V + E)$ Time, $O(V)$ Space.

---

## 3. Tips for Remembering the Pattern
- **"Count groups / islands / flood fill"** $\rightarrow$ Loop over grid, increment counter on unvisited cell, then DFS/BFS to mark the whole group.
- **"Shortest path in unweighted grid"** $\rightarrow$ **BFS** (`Queue`).
- **"Cloning a graph with cycles"** $\rightarrow$ `Dictionary<Original, Clone>` populated **before** recursing!
