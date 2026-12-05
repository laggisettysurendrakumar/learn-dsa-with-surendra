# Topic 25: Minimum Spanning Tree (Kruskal's & Prim's)

## 1. What is a Minimum Spanning Tree (MST)?
Given a connected, undirected, **weighted** graph with $V$ vertices, a **Spanning Tree** connects all $V$ vertices using exactly **$V - 1$ edges** with **no cycles**.
A **Minimum Spanning Tree (MST)** is a spanning tree whose **sum of edge weights is as small as possible** (think: connecting cities with fiber-optic cable at minimum total cost).

---

## 2. Kruskal's Algorithm (Edge-Centric + Union-Find)

### Intuition
Be greedy with edges!
1. **Sort** all edges by weight ascending.
2. Walk through edges `(u, v, weight)`:
   - If `u` and `v` are **not** already connected (`dsu.Union(u, v)` returns `true`), add `weight` to `mstCost`!
   - If `u` and `v` **are** already connected, adding this edge would form a **cycle** — skip it!
3. Stop early once you have added `V - 1` edges.

- **Time:** $O(E \log E)$ (dominated by sorting edges).
- **Best for:** **Sparse graphs** ($E \approx V$).

### C# Implementation (Kruskal's)
```csharp
using System;

public static class KruskalMst
{
    public static int MinimumCost(int n, int[][] edges)
    {
        // edges[i] = [u, v, weight]
        Array.Sort(edges, (a, b) => a[2].CompareTo(b[2]));

        DisjointSet dsu = new DisjointSet(n);
        int totalCost = 0;
        int edgesUsed = 0;

        foreach (int[] e in edges)
        {
            if (dsu.Union(e[0], e[1]))
            {
                totalCost += e[2];
                edgesUsed++;
                if (edgesUsed == n - 1) break;
            }
        }

        return edgesUsed == n - 1 ? totalCost : -1;
    }
}
```

---

## 3. Prim's Algorithm (Vertex-Centric + Min-Heap)

### Intuition
Grow the tree starting from **one vertex** (like node `0`):
1. Mark `0` visited and push all edges from `0` into a Min-Heap `PriorityQueue<(int node, int weight), int>`.
2. Pop the **cheapest** edge `(u, weight)`:
   - If `u` is already visited, skip it.
   - Mark `u` visited, add `weight` to `mstCost`, and push all edges from `u` to unvisited neighbors.
3. Repeat until `visitedCount == n`.

- **Time:** $O((V + E) \log V)$ with a binary heap.
- **Best for:** **Dense graphs** ($E \approx V^2$).

### C# Implementation (Prim's)
```csharp
using System.Collections.Generic;

public static class PrimMst
{
    public static int MinimumCost(int n, List<(int to, int weight)>[] graph)
    {
        bool[] visited = new bool[n];
        PriorityQueue<(int node, int weight), int> minHeap = new();
        minHeap.Enqueue((0, 0), 0);

        int totalCost = 0;
        int visitedCount = 0;

        while (minHeap.Count > 0 && visitedCount < n)
        {
            (int u, int weight) = minHeap.Dequeue();
            if (visited[u]) continue;

            visited[u] = true;
            totalCost += weight;
            visitedCount++;

            foreach ((int v, int w) in graph[u])
            {
                if (!visited[v])
                {
                    minHeap.Enqueue((v, w), w);
                }
            }
        }

        return visitedCount == n ? totalCost : -1;
    }
}
```

---

## 4. Practice Problems (Beginner → Expert)
1. **Medium:** Min Cost to Connect All Points (Manhattan distance MST — great with Prim's or Kruskal's).
2. **Medium:** Connecting Cities With Minimum Cost.
3. **Hard:** Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree.
