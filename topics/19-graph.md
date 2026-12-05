# Topic 19: Graphs (Adjacency List, BFS, DFS, Topological Sort & Dijkstra)

## 1. Plain-English Intuition ("Google Maps / LinkedIn Connections")
A **Graph** models connections (`Edges`) between nodes (`Vertices`)—directed or undirected, weighted or unweighted. Almost always store graphs as an **Adjacency List** (`Dictionary<int, List<int>>` or `List<int>[]`).

---

## 2. C# Example: Number of Islands (Grid DFS — `O(m * n)`)
```csharp
static int NumIslands(char[][] grid) {
    int count = 0;
    void Dfs(int r, int c) {
        if (r < 0 || c < 0 || r >= grid.Length || c >= grid[0].Length || grid[r][c] != '1') return;
        grid[r][c] = '0'; // Mark visited
        Dfs(r + 1, c); Dfs(r - 1, c); Dfs(r, c + 1); Dfs(r, c - 1);
    }
    for (int r = 0; r < grid.Length; r++)
        for (int c = 0; c < grid[0].Length; c++)
            if (grid[r][c] == '1') { count++; Dfs(r, c); }
    return count;
}
```

---

## 3. Practice Problems
1. **Easy:** Find if Path Exists in Graph (BFS/DFS + `HashSet<int> visited`).
2. **Medium:** Course Schedule (Cycle detection / **Topological Sort — Kahn's BFS**).
3. **Hard:** Network Delay Time (**Dijkstra's Shortest Path** using `PriorityQueue`); Union-Find (Disjoint Set).
