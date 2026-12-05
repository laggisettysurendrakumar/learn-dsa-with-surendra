# C# DSA & Pattern Cheat Sheet

A quick one-page reference for choosing the right **C# collection** and **algorithmic pattern** during coding interviews and daily practice.

---

## 1. C# Collections Big-O Complexity

| C# Collection (`System.Collections.Generic`) | Access / Peek | Search | Insert | Delete | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `T[]` (Array) | $O(1)$ | $O(n)$ (unsorted)<br>$O(\log n)$ (`Array.BinarySearch` if sorted) | Fixed size | Fixed size | Contiguous memory; fastest iteration |
| `List<T>` | $O(1)$ | $O(n)$ | $O(1)$ amortized at end<br>$O(n)$ at index | $O(1)$ at end<br>$O(n)$ at index | Dynamic array; `Add` doubles capacity when full |
| `Dictionary<TKey, TValue>` | $O(1)$ avg | $O(1)$ avg | $O(1)$ avg | $O(1)$ avg | Hash table; worst-case $O(n)$ on collisions |
| `HashSet<T>` | — | $O(1)$ avg | $O(1)$ avg | $O(1)$ avg | Unique elements; great for $O(1)$ membership checks |
| `Stack<T>` | $O(1)$ (`Peek`) | $O(n)$ | $O(1)$ (`Push`) | $O(1)$ (`Pop`) | LIFO; monotonic stack, DFS, parentheses |
| `Queue<T>` | $O(1)$ (`Peek`) | $O(n)$ | $O(1)$ (`Enqueue`) | $O(1)$ (`Dequeue`) | FIFO; BFS, level-order traversal, Kahn's topo sort |
| `PriorityQueue<TElement, TPriority>` (.NET 6+) | $O(1)$ (`Peek`) | $O(n)$ | $O(\log n)$ (`Enqueue`) | $O(\log n)$ (`Dequeue`) | **Min-Heap** by default; pass custom `Comparer` for Max-Heap |
| `SortedSet<T>` / `SortedDictionary<K, V>` | $O(\log n)$ (`Min`/`Max`) | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | Red-Black Tree; keeps elements sorted |
| `LinkedList<T>` | $O(1)$ (head/tail) | $O(n)$ | $O(1)$ with node ref | $O(1)$ with node ref | Doubly linked list |
| `StringBuilder` (`System.Text`) | $O(1)$ | $O(n)$ | $O(1)$ amortized (`Append`) | $O(n)$ | Always use instead of `+=` in loops on strings |

---

## 2. "Which Pattern Should I Use?" Decision Table

| If the problem mentions... | Think of this Pattern | Classic Examples |
| :--- | :--- | :--- |
| **Pairs, frequencies, duplicates, fast lookup** | **Hashing (`Dictionary` / `HashSet`)** | [Two Sum](./leetcode/01-arrays-and-hashing/01-two-sum.md), [Group Anagrams](./leetcode/01-arrays-and-hashing/04-group-anagrams.md) |
| **Sorted array + pair/triplet sum, or palindrome** | **Two Pointers** | [Two Sum II](./leetcode/02-two-pointers-and-sliding-window/09-two-sum-ii-sorted.md), [3Sum](./leetcode/02-two-pointers-and-sliding-window/10-three-sum.md) |
| **Longest / shortest contiguous subarray or substring** | **Sliding Window** | [Longest Substring Without Repeating](./leetcode/02-two-pointers-and-sliding-window/13-longest-substring-without-repeating-characters.md), [Minimum Window Substring](./leetcode/02-two-pointers-and-sliding-window/14-minimum-window-substring.md) |
| **Next greater/smaller element, matching brackets** | **Stack / Monotonic Stack** | [Valid Parentheses](./leetcode/03-stacks-and-binary-search/15-valid-parentheses.md), [Daily Temperatures](./leetcode/03-stacks-and-binary-search/17-daily-temperatures.md) |
| **Sorted input, rotated array, or "minimum feasible speed/capacity"** | **Binary Search (on Index or Answer)** | [Search in Rotated Sorted Array](./leetcode/03-stacks-and-binary-search/19-search-in-rotated-sorted-array.md), [Koko Eating Bananas](./leetcode/03-stacks-and-binary-search/20-koko-eating-bananas.md) |
| **Cycle detection, middle node, or in-place reversal** | **Fast & Slow Pointers / Dummy Head** | [Linked List Cycle](./leetcode/04-linked-lists/23-linked-list-cycle.md), [LRU Cache](./leetcode/04-linked-lists/26-lru-cache.md) |
| **Tree depth, mirroring, BST bounds, or level-by-level** | **DFS Recursion / BFS Queue** | [Level Order Traversal](./leetcode/05-trees-and-tries/30-binary-tree-level-order-traversal.md), [Validate BST](./leetcode/05-trees-and-tries/31-validate-binary-search-tree.md) |
| **Autocomplete / prefix matching** | **Trie (Prefix Tree)** | [Implement Trie](./leetcode/05-trees-and-tries/33-implement-trie-prefix-tree.md) |
| **Top K, Kth largest/smallest, running median** | **Heap (`PriorityQueue`)** | [Kth Largest Element](./leetcode/06-heaps-and-backtracking/34-kth-largest-element-in-array.md), [Find Median](./leetcode/06-heaps-and-backtracking/35-find-median-from-data-stream.md) |
| **All subsets, combinations, permutations, board paths** | **Backtracking** | [Subsets](./leetcode/06-heaps-and-backtracking/36-subsets.md), [Word Search](./leetcode/06-heaps-and-backtracking/39-word-search.md) |
| **Connected components or grid islands** | **Graph DFS / BFS** | [Number of Islands](./leetcode/07-graphs/40-number-of-islands.md), [Clone Graph](./leetcode/07-graphs/41-clone-graph.md) |
| **Shortest path in unweighted grid/graph** | **BFS / Multi-Source BFS** | [Rotting Oranges](./leetcode/07-graphs/42-rotting-oranges.md) |
| **Task dependencies / prerequisite ordering** | **Topological Sort (Kahn's)** | [Course Schedule](./leetcode/07-graphs/43-course-schedule.md) |
| **Shortest path with non-negative edge weights** | **Dijkstra's Algorithm** | [Network Delay Time](./leetcode/07-graphs/44-network-delay-time-dijkstra.md) |
| **Overlapping subproblems, count ways, min/max cost** | **Dynamic Programming** | [Coin Change](./leetcode/08-dynamic-programming-and-greedy/47-coin-change.md), [House Robber](./leetcode/08-dynamic-programming-and-greedy/46-house-robber.md) |
| **Overlapping time ranges / scheduling** | **Sort + Greedy Merge** | [Merge Intervals](./leetcode/08-dynamic-programming-and-greedy/50-merge-intervals.md) |

---

## 3. Input Size ($n$) → Expected Time Complexity

Use the problem constraints to guess the required Big-O before coding:

| Max Constraint ($n$) | Target Complexity | Typical Algorithms |
| :--- | :--- | :--- |
| $n \le 12$ | $O(n!)$ or $O(2^n)$ | Permutations, Backtracking |
| $n \le 25$ | $O(2^n)$ | Subsets, Bitmask DP |
| $n \le 1{,}000$ | $O(n^2)$ | Nested loops, 2D DP |
| $n \le 10^5$ | $O(n \log n)$ or $O(n)$ | Sorting, Binary Search, Heap, Sliding Window, Hashing, 1D DP |
| $n \ge 10^7$ | $O(\log n)$ or $O(1)$ | Binary Search, Math formulas |

---

## 4. Common C# Gotchas in Interviews

1. **Integer Overflow:** `int mid = (left + right) / 2;` can overflow -> always write `int mid = left + (right - left) / 2;`.
2. **Negating `int.MinValue` for Max-Heap:** `-int.MinValue` overflows -> use `Comparer<int>.Create((a, b) => b.CompareTo(a))`.
3. **String Concatenation in Loops:** `s += ch;` is $O(n^2)$ because C# strings are immutable -> use `StringBuilder`.
4. **Copying Backtracking Lists:** `result.Add(current)` adds a reference -> always use `result.Add(new List<int>(current))`.
5. **Modulo on Negative Numbers:** In C#, `-3 % 5 == -3` (not `2`) -> normalize with `((x % m) + m) % m`.
