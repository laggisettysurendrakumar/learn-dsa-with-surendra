# Topic 26: Shortest Paths — Bellman-Ford & Floyd-Warshall

In [Topic 19](./19-graph.md) and [Network Delay Time](../leetcode/07-graphs/44-network-delay-time-dijkstra.md), we saw **Dijkstra's Algorithm** ($O((V + E) \log V)$).  
**Catch:** Dijkstra **breaks** if the graph has **negative edge weights**! That's where **Bellman-Ford** and **Floyd-Warshall** shine.

---

## 1. Bellman-Ford Algorithm (Single-Source, Allows Negative Weights)

### Intuition
A shortest simple path in a graph of $V$ vertices has at most **$V - 1$ edges**.
So if we **relax every edge** `V - 1` times:
$$\text{if } \text{dist}[u] + w < \text{dist}[v], \quad \text{dist}[v] = \text{dist}[u] + w$$
every shortest path is guaranteed to converge!

**Bonus Superpower — Negative Cycle Detection:**  
Run **one more** relaxation pass (the $V$-th pass). If any distance **still** decreases, there is a **negative-weight cycle** reachable from `src`!

### C# Implementation
```csharp
using System;

public static class BellmanFord
{
    public static (bool hasNegativeCycle, int[] dist) ShortestPaths(int n, int[][] edges, int src)
    {
        int[] dist = new int[n];
        Array.Fill(dist, int.MaxValue);
        dist[src] = 0;

        // Relax all edges V - 1 times
        for (int i = 0; i < n - 1; i++)
        {
            bool changed = false;
            foreach (int[] e in edges)
            {
                int u = e[0], v = e[1], w = e[2];
                if (dist[u] != int.MaxValue && dist[u] + w < dist[v])
                {
                    dist[v] = dist[u] + w;
                    changed = true;
                }
            }
            if (!changed) break; // Early exit optimization
        }

        // V-th pass: check for negative cycle
        foreach (int[] e in edges)
        {
            int u = e[0], v = e[1], w = e[2];
            if (dist[u] != int.MaxValue && dist[u] + w < dist[v])
            {
                return (true, dist);
            }
        }

        return (false, dist);
    }
}
```
- **Time:** $O(V \cdot E)$, **Space:** $O(V)$.

---

## 2. Floyd-Warshall Algorithm (All-Pairs Shortest Path)

### Intuition
Instead of shortest paths from **one** source, what if you need the shortest distance between **every pair `(i, j)`**?
Use 3 nested loops with an intermediate vertex `k` (`0 .. n-1`):
$$\text{dist}[i, j] = \min(\text{dist}[i, j], \text{dist}[i, k] + \text{dist}[k, j])$$
*(Important: `k` MUST be the **outermost** loop!)*

### C# Implementation
```csharp
using System;

public static class FloydWarshall
{
    public static void AllPairsShortestPath(int n, long[,] dist)
    {
        const long INF = long.MaxValue / 4;

        // Initialize non-edges to INF and dist[i, i] = 0 before calling
        for (int k = 0; k < n; k++)
        {
            for (int i = 0; i < n; i++)
            {
                if (dist[i, k] >= INF) continue;
                for (int j = 0; j < n; j++)
                {
                    if (dist[k, j] >= INF) continue;
                    dist[i, j] = Math.Min(dist[i, j], dist[i, k] + dist[k, j]);
                }
            }
        }
    }
}
```
- **Time:** $O(V^3)$, **Space:** $O(V^2)$.
- **Negative cycle check:** If `dist[i, i] < 0` for any `i`, there is a negative cycle!

---

## 3. Quick Comparison

| Algorithm | Scope | Negative Weights? | Time Complexity |
| :--- | :--- | :--- | :--- |
| **BFS** | Single-source (unweighted) | N/A | $O(V + E)$ |
| **Dijkstra** | Single-source | No | $O((V + E) \log V)$ |
| **Bellman-Ford** | Single-source | Yes (+ detects neg cycles) | $O(V \cdot E)$ |
| **Floyd-Warshall** | **All-pairs** | Yes (+ detects neg cycles) | $O(V^3)$ |

---

## 4. Practice Problems
1. **Medium:** Cheapest Flights Within K Stops (Bellman-Ford variant limited to `K + 1` relaxations).
2. **Medium:** Find the City With the Smallest Number of Neighbors at a Threshold Distance (Floyd-Warshall).
