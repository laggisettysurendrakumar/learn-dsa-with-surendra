# Week 8: Segment Trees

**Difficulty:** Hard  
**Key Concepts:** Range Queries, Point/Range Updates, Lazy Propagation  
**Practice Problems:** Range Sum Query - Mutable  
**Focus Notes:** Lazy Propagation for range updates

---

## 1. Key Concepts Explained

### A. Why Segment Trees?
- A **Prefix Sum** array answers `SumRange(L, R)` in $O(1)$, **but** updating `nums[i]` takes $O(n)$!
- A **Segment Tree** supports **both** `Update` and `Query(L, R)` in **$O(\log n)$** time!
- Each node `tree[node]` stores the sum (or min/max) of a segment `[start, end]`:
  - Left child (`2 * node`): `[start, mid]`
  - Right child (`2 * node + 1`): `[mid + 1, end]`

### B. Lazy Propagation (Range Updates in $O(\log n)$)
When asked to **add `val` to an entire range `[L, R]`**, updating every leaf would take $O(n)$.  
With **Lazy Propagation**, we store pending updates in `lazy[node]` and only push them down to children (`PushDown`) when a future query/update actually needs to visit those children!

---

## 2. Practice Problem (Detailed Step-by-Step Solution)

### Problem: Range Sum Query - Mutable (with Lazy Propagation Support)
**Goal:** Support `Update(index, val)` / `RangeAdd(L, R, delta)` and `SumRange(left, right)` in $O(\log n)$ time.

```csharp
public class SegmentTree
{
    private readonly int _n;
    private readonly long[] _tree;
    private readonly long[] _lazy;

    public SegmentTree(int[] nums)
    {
        _n = nums.Length;
        _tree = new long[4 * _n];
        _lazy = new long[4 * _n];
        if (_n > 0) Build(nums, 1, 0, _n - 1);
    }

    private void Build(int[] nums, int node, int start, int end)
    {
        if (start == end)
        {
            _tree[node] = nums[start];
            return;
        }
        int mid = start + (end - start) / 2;
        Build(nums, 2 * node, start, mid);
        Build(nums, 2 * node + 1, mid + 1, end);
        _tree[node] = _tree[2 * node] + _tree[2 * node + 1];
    }

    private void PushDown(int node, int start, int end)
    {
        if (_lazy[node] != 0)
        {
            int mid = start + (end - start) / 2;
            _tree[2 * node] += _lazy[node] * (mid - start + 1);
            _tree[2 * node + 1] += _lazy[node] * (end - mid);
            _lazy[2 * node] += _lazy[node];
            _lazy[2 * node + 1] += _lazy[node];
            _lazy[node] = 0;
        }
    }

    public void RangeAdd(int left, int right, long delta) => RangeAdd(1, 0, _n - 1, left, right, delta);

    private void RangeAdd(int node, int start, int end, int l, int r, long delta)
    {
        if (r < start || end < l) return; // No overlap
        if (l <= start && end <= r)       // Total overlap
        {
            _tree[node] += delta * (end - start + 1);
            _lazy[node] += delta;
            return;
        }

        PushDown(node, start, end);
        int mid = start + (end - start) / 2;
        RangeAdd(2 * node, start, mid, l, r, delta);
        RangeAdd(2 * node + 1, mid + 1, end, l, r, delta);
        _tree[node] = _tree[2 * node] + _tree[2 * node + 1];
    }

    public long SumRange(int left, int right) => Query(1, 0, _n - 1, left, right);

    private long Query(int node, int start, int end, int l, int r)
    {
        if (r < start || end < l) return 0;
        if (l <= start && end <= r) return _tree[node];

        PushDown(node, start, end);
        int mid = start + (end - start) / 2;
        return Query(2 * node, start, mid, l, r) + Query(2 * node + 1, mid + 1, end, l, r);
    }
}
```
- **Complexity:** $O(n)$ Build, $O(\log n)$ Update & Query, $O(4n)$ Space.

---

## 3. Tips for Remembering the Pattern
- **"Static array + range sum"** $\rightarrow$ Prefix Sum ($O(1)$ query).
- **"Frequent updates + range sum/min/max"** $\rightarrow$ **Segment Tree** (`4 * n` array!).
- **Three cases in every Segment Tree query/update:**
  1. **No overlap** $\rightarrow$ return neutral value (`0` for sum, `+inf` for min).
  2. **Total overlap** $\rightarrow$ return `_tree[node]` directly!
  3. **Partial overlap** $\rightarrow$ `PushDown` (if lazy), split at `mid`, combine left + right!
