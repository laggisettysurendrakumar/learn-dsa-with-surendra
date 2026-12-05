# Week 6: Union-Find

**Difficulty:** Medium  
**Key Concepts:** Path Compression, Union by Rank  
**Practice Problems:** Redundant Connection  

---

## 1. Key Concepts Explained

### Path Compression & Union by Rank
**Union-Find (Disjoint Set Union)** tracks which elements belong to the same group:
- **`Find(x)` with Path Compression:** Flattens the tree by pointing `parent[x] = Find(parent[x])` so future lookups take $O(1)$.
- **`Union(a, b)` with Rank:** Attaches the shorter tree under the taller tree. If `Find(a) == Find(b)` *before* merging, `a` and `b` are already connected — meaning this new edge creates a **cycle**!

---

## 2. Practice Problem (Detailed Step-by-Step Solution)

### Problem: Redundant Connection
**Goal:** Given a tree of `n` nodes (`1..n`) with **one extra edge** added, return the edge that can be removed so the graph becomes a tree again (if multiple answers, return the last one in `edges`).

#### Explanation While Solving
Walk through `edges` in order, calling `Union(u, v)` on each edge:
- As long as `u` and `v` are in different sets, `Union` merges them and returns `true`.
- The **first (and only) edge** where `Find(u) == Find(v)` is the exact edge that completes the cycle — return it!

```csharp
public class RedundantConnectionSolution
{
    public int[] FindRedundantConnection(int[][] edges)
    {
        int n = edges.Length;
        int[] parent = new int[n + 1];
        int[] rank = new int[n + 1];
        for (int i = 1; i <= n; i++) parent[i] = i;

        int Find(int x)
        {
            if (parent[x] != x) parent[x] = Find(parent[x]);
            return parent[x];
        }

        foreach (int[] edge in edges)
        {
            int rootA = Find(edge[0]);
            int rootB = Find(edge[1]);

            if (rootA == rootB)
            {
                return edge; // Cycle found!
            }

            if (rank[rootA] < rank[rootB]) parent[rootA] = rootB;
            else if (rank[rootA] > rank[rootB]) parent[rootB] = rootA;
            else { parent[rootB] = rootA; rank[rootA]++; }
        }

        return System.Array.Empty<int>();
    }
}
```
- **Complexity:** $O(n \cdot \alpha(n)) \approx O(n)$ Time, $O(n)$ Space.

---

## 3. Tips for Remembering the Pattern
- **"Dynamic connectivity / merging groups / detect cycle in undirected edges"** $\rightarrow$ **Union-Find**!
- **`Find(a) == Find(b)` before `Union`** = **"Cycle detected!"**
