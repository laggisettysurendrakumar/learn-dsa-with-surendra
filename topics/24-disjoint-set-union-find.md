# Topic 24: Disjoint Set Union (Union-Find)

## 1. Plain-English Intuition
Imagine you have `n` people in a room, each initially in their own separate group of size 1. Over time, you get two types of commands:
1. **`Union(a, b)`**: Merge the group containing `a` with the group containing `b`.
2. **`Find(x)`**: Tell me which group leader represents `x` (so we can check `Find(a) == Find(b)` in nearly $O(1)$ time!).

**Disjoint Set Union (DSU)** — also called **Union-Find** — tracks dynamic connected components in **nearly $O(1)$ amortized time** ($O(\alpha(n))$, where $\alpha$ is the inverse Ackermann function, $\le 4$ for all practical inputs).

---

## 2. Two Optimizations That Make It Blazing Fast

1. **Path Compression (in `Find`):**
   When walking up `parent[x]` to find the root leader, point every visited node **directly** to the root! Future lookups become $O(1)$.
2. **Union by Rank / Size (in `Union`):**
   Always attach the **shorter/smaller** tree under the **taller/larger** tree's root so the tree never degenerates into a tall linked list.

---

## 3. Clean C# Implementation

```csharp
public class DisjointSet
{
    private readonly int[] _parent;
    private readonly int[] _rank;
    public int Components { get; private set; }

    public DisjointSet(int n)
    {
        _parent = new int[n];
        _rank = new int[n];
        Components = n;

        for (int i = 0; i < n; i++)
        {
            _parent[i] = i;
        }
    }

    public int Find(int x)
    {
        if (_parent[x] != x)
        {
            _parent[x] = Find(_parent[x]); // Path compression
        }
        return _parent[x];
    }

    public bool Union(int a, int b)
    {
        int rootA = Find(a);
        int rootB = Find(b);

        if (rootA == rootB)
        {
            return false; // Already in the same set (cycle detected!)
        }

        if (_rank[rootA] < _rank[rootB])
        {
            _parent[rootA] = rootB;
        }
        else if (_rank[rootA] > _rank[rootB])
        {
            _parent[rootB] = rootA;
        }
        else
        {
            _parent[rootB] = rootA;
            _rank[rootA]++;
        }

        Components--;
        return true;
    }
}
```

---

## 4. When to Use Union-Find vs. DFS/BFS
- Use **Union-Find** when edges arrive dynamically, you need **cycle detection in undirected graphs**, **Kruskal's MST**, or **connected component counts** (`Accounts Merge`, `Redundant Connection`).
- Use **DFS/BFS** when you need shortest paths or traversal order.

---

## 5. Practice Problems (Beginner → Expert)
1. **Easy:** Find if Path Exists in Graph (`Union` all edges, check `Find(src) == Find(dst)`).
2. **Medium:** [Number of Connected Components in an Undirected Graph](../maang-top-50/04-amazon/38-number-of-connected-components.md).
3. **Medium:** [Accounts Merge](../maang-top-50/03-meta/28-accounts-merge.md).
4. **Hard:** Number of Islands II (online land-addition queries).
