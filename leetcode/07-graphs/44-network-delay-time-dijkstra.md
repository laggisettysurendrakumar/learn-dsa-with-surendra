# 44. Network Delay Time

**Difficulty:** Medium  
**Pattern:** Graphs (Dijkstra's Shortest Path Algorithm)

---

## Problem Statement

You are given a network of `n` nodes labeled `1` to `n`, and directed weighted edges `times[i] = (u, v, w)` meaning a signal takes `w` time to travel from `u` to `v`. Given a starting node `k`, return the minimum time for **all** `n` nodes to receive the signal, or `-1` if some node is unreachable.

### Example
```text
Input:  times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2
Output: 2 (node 2 -> 3 -> 4 takes 1 + 1 = 2)
```

---

## Intuition: Dijkstra's Algorithm (Min-Heap)

BFS finds shortest paths when every edge costs `1`. When edges have **non-negative weights**, we use **Dijkstra's Algorithm**:
1. Build an adjacency list `graph[u] -> List<(int v, int weight)>`.
2. Maintain `int[] dist` initialized to `int.MaxValue`, with `dist[k] = 0`.
3. Use a Min-Heap `PriorityQueue<(int node, int time), int>` ordered by `time`. Push `(k, 0)`.
4. Pop the closest unfinalized node `(u, currentTime)`:
   - **Stale entry check:** If `currentTime > dist[u]`, skip it (we already found a faster path to `u`).
   - For each neighbor `(v, weight)`:
     - If `currentTime + weight < dist[v]`, update `dist[v] = currentTime + weight` and push `(v, dist[v])`.
5. After the heap empties, take the **maximum** of `dist[1..n]`. If any node still has `int.MaxValue`, return `-1`.

---

## Step-by-Step Dry Run

`n = 4, k = 2`:
- `dist = [_, inf, 0, inf, inf]`, heap `[(2, 0)]`
- Pop `(2, 0)` -> relaxes `1` (`dist[1]=1`) and `3` (`dist[3]=1`). Heap: `[(1,1), (3,1)]`.
- Pop `(1, 1)` -> no outgoing edges.
- Pop `(3, 1)` -> relaxes `4` (`dist[4]=2`). Heap: `[(4,2)]`.
- Pop `(4, 2)` -> done.
- Max of `dist[1..4]` = `max(1, 0, 1, 2) = 2`.

---

## C# Solution

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int NetworkDelayTime(int[][] times, int n, int k)
    {
        List<(int to, int weight)>[] graph = new List<(int to, int weight)>[n + 1];
        for (int i = 1; i <= n; i++)
        {
            graph[i] = new List<(int to, int weight)>();
        }

        foreach (int[] edge in times)
        {
            graph[edge[0]].Add((edge[1], edge[2]));
        }

        int[] dist = new int[n + 1];
        Array.Fill(dist, int.MaxValue);
        dist[k] = 0;

        PriorityQueue<(int node, int time), int> minHeap = new PriorityQueue<(int node, int time), int>();
        minHeap.Enqueue((k, 0), 0);

        while (minHeap.Count > 0)
        {
            (int u, int currentTime) = minHeap.Dequeue();

            // Skip outdated entries in the heap
            if (currentTime > dist[u])
            {
                continue;
            }

            foreach ((int v, int weight) in graph[u])
            {
                int nextTime = currentTime + weight;
                if (nextTime < dist[v])
                {
                    dist[v] = nextTime;
                    minHeap.Enqueue((v, nextTime), nextTime);
                }
            }
        }

        int maxDelay = 0;
        for (int i = 1; i <= n; i++)
        {
            if (dist[i] == int.MaxValue)
            {
                return -1;
            }
            maxDelay = Math.Max(maxDelay, dist[i]);
        }

        return maxDelay;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O((V + E) \log V)$ using a binary min-heap.
- **Space Complexity:** $O(V + E)$ for the graph, `dist` array, and heap.

---

## Edge Cases & Interview Tips
- **Why Dijkstra fails with negative weights:** Once a node is popped with minimum distance, Dijkstra assumes no future path can reduce it — negative edges break that assumption (use Bellman-Ford instead).
