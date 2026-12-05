# 38. Number of Connected Components in an Undirected Graph

**Asked at:** Amazon, Google, Meta  
**Difficulty:** Medium  
**Pattern:** Union-Find (Disjoint Set Union)

---

## Problem Statement

You have a graph of `n` nodes (`0` to `n - 1`) and undirected `edges`. Return the **number of connected components** in the graph.

---

## Explanation While Solving

Start with `components = n` (every node is its own isolated component).
For each edge `[u, v]`:
- Find `rootU = Find(u)` and `rootV = Find(v)`.
- If `rootU != rootV`, merge them (`parent[rootU] = rootV`) and **decrement `components--`**!

---

## C# Solution

```csharp
public class Solution
{
    public int CountComponents(int n, int[][] edges)
    {
        int[] parent = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;

        int Find(int x)
        {
            while (parent[x] != x)
            {
                parent[x] = parent[parent[x]]; // Path compression
                x = parent[x];
            }
            return x;
        }

        int components = n;
        foreach (int[] edge in edges)
        {
            int rootA = Find(edge[0]);
            int rootB = Find(edge[1]);
            if (rootA != rootB)
            {
                parent[rootA] = rootB;
                components--;
            }
        }

        return components;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(V + E \cdot \alpha(V))$ (nearly linear).
- **Space Complexity:** $O(V)$
