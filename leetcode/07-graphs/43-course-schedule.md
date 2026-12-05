# 43. Course Schedule

**Difficulty:** Medium  
**Pattern:** Graphs (Topological Sort / Kahn's Algorithm — Cycle Detection)

---

## Problem Statement

There are `numCourses` courses labeled `0` to `numCourses - 1`. You are given `prerequisites` where `prerequisites[i] = [a, b]` means you must take course `b` **before** course `a` (`b -> a`). Return `true` if you can finish all courses, or `false` if there is a dependency cycle.

### Example
```text
Input:  numCourses = 2, prerequisites = [[1,0]]      -> Output: true  (take 0, then 1)
Input:  numCourses = 2, prerequisites = [[1,0],[0,1]] -> Output: false (cycle!)
```

---

## Intuition: Kahn's Algorithm (In-Degree BFS)

Think of **in-degree** as *"how many prerequisites does this course still have?"*:
1. Build an adjacency list `graph[prereq].Add(course)` and an `int[] inDegree` array.
2. Any course with `inDegree[c] == 0` has **no remaining prerequisites**, so you can take it right now -> push all `inDegree == 0` courses into a `Queue`.
3. Pop a course from the queue (`completed++`):
   - For each dependent `nextCourse`, decrement `inDegree[nextCourse]--`.
   - When `inDegree[nextCourse]` hits `0`, all its prerequisites are done -> push it to the queue!
4. If `completed == numCourses`, we finished every course (no cycle). Otherwise, a cycle blocked the remaining courses -> return `false`.

---

## Step-by-Step Dry Run

`numCourses = 4`, `prerequisites = [[1,0],[2,0],[3,1],[3,2]]`:
- `inDegree`: `[0, 1, 1, 2]`
- Queue starts with `[0]`.
- Pop `0` (`completed=1`): `inDegree[1]=0`, `inDegree[2]=0` -> Queue `[1, 2]`.
- Pop `1` (`completed=2`): `inDegree[3]=1`.
- Pop `2` (`completed=3`): `inDegree[3]=0` -> Queue `[3]`.
- Pop `3` (`completed=4`).
- `completed == 4 == numCourses` -> return `true`!

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public bool CanFinish(int numCourses, int[][] prerequisites)
    {
        List<int>[] graph = new List<int>[numCourses];
        for (int i = 0; i < numCourses; i++)
        {
            graph[i] = new List<int>();
        }

        int[] inDegree = new int[numCourses];
        foreach (int[] pair in prerequisites)
        {
            int course = pair[0];
            int prereq = pair[1];
            graph[prereq].Add(course);
            inDegree[course]++;
        }

        Queue<int> ready = new Queue<int>();
        for (int i = 0; i < numCourses; i++)
        {
            if (inDegree[i] == 0)
            {
                ready.Enqueue(i);
            }
        }

        int completed = 0;
        while (ready.Count > 0)
        {
            int current = ready.Dequeue();
            completed++;

            foreach (int next in graph[current])
            {
                inDegree[next]--;
                if (inDegree[next] == 0)
                {
                    ready.Enqueue(next);
                }
            }
        }

        return completed == numCourses;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(V + E)$ where $V = \text{numCourses}$ and $E = \text{prerequisites.Length}$.
- **Space Complexity:** $O(V + E)$ for the adjacency list, `inDegree`, and queue.

---

## Edge Cases & Interview Tips
- **Follow-up (`Course Schedule II`):** To return the actual valid order, just record `current` into a `List<int>` each time you dequeue it!
