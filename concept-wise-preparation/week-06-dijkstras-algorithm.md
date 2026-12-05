# Week 6: Dijkstra's Algorithm

**Difficulty:** Medium  
**Key Concepts:** Greedy Shortest Path, Priority Queue  
**Practice Problems:** Network Delay Time  
**Focus Notes:** Priority Queue usage

---

## 1. Key Concepts Explained

### Greedy Shortest Path on Weighted Graphs
When edges have **non-negative weights**, BFS fails because a path with *more* hops might have a *smaller* total weight!
**Dijkstra's Algorithm** always expands the **closest unfinalized node** using a **Min-Heap (`PriorityQueue`)**:
1. Set `dist[source] = 0` and all other `dist[i] = int.MaxValue`.
2. Push `(source, 0)` into `minHeap`.
3. Pop `(u, d)`:
   - If `d > dist[u]`, skip (outdated entry).
   - Relax every neighbor `(v, w)`: if `d + w < dist[v]`, update `dist[v] = d + w` and push `(v, dist[v])`.

---

## 2. Practice Problem (Detailed Step-by-Step Solution)

### Problem: Network Delay Time
**Goal:** Given weighted directed edges `times[i] = [u, v, w]` and source `k` among `n` nodes (`1..n`), return the minimum time for all nodes to receive the signal (or `-1`).

#### Explanation While Solving
The time for **all** nodes to receive the signal equals the **maximum** shortest-path distance from `k` to any node `1..n`! If any node stays at `int.MaxValue`, it's unreachable (`-1`).

```csharp
using System;
using System.Collections.Generic;

public class NetworkDelaySolution
{
    public int NetworkDelayTime(int[][] times, int n, int k)
    {
        List<(int to, int w)>[] graph = new List<(int, int)>[n + 1];
        for (int i = 1; i <= n; i++) graph[i] = new List<(int, int)>();
        foreach (int[] e in times) graph[e[0]].Add((e[1], e[2]));

        int[] dist = new int[n + 1];
        Array.Fill(dist, int.MaxValue);
        dist[k] = 0;

        PriorityQueue<(int node, int time), int> minHeap = new();
        minHeap.Enqueue((k, 0), 0);

        while (minHeap.Count > 0)
        {
            (int u, int d) = minHeap.Dequeue();
            if (d > dist[u]) continue;

            foreach ((int v, int w) in graph[u])
            {
                if (d + w < dist[v])
                {
                    dist[v] = d + w;
                    minHeap.Enqueue((v, dist[v]), dist[v]);
                }
            }
        }

        int maxTime = 0;
        for (int i = 1; i <= n; i++)
        {
            if (dist[i] == int.MaxValue) return -1;
            maxTime = Math.Max(maxTime, dist[i]);
        }
        return maxTime;
    }
}
```
- **Complexity:** $O((V + E) \log V)$ Time, $O(V + E)$ Space.

---

## 3. Tips for Remembering the Pattern
- **Unweighted shortest path** $\rightarrow$ `Queue` (BFS).
- **Non-negative weighted shortest path** $\rightarrow$ `PriorityQueue` (Dijkstra) + `if (d > dist[u]) continue;` stale check!
- **Negative weights present** $\rightarrow$ Bellman-Ford!
