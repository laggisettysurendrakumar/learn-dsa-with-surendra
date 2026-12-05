# 50. Peeking Iterator

**Asked at:** Apple, Google, Meta  
**Difficulty:** Medium  
**Pattern:** Iterator Wrapper / Lookahead Caching

---

## Problem Statement

Design an iterator `PeekingIterator` that wraps an existing `IEnumerator<int>` and supports `Peek()` (returns the next element **without** advancing), `Next()`, and `HasNext()`.

---

## Explanation While Solving

Standard iterators only let you advance forward (`MoveNext()`). To support `Peek()` without losing elements, **always stay one element ahead** by caching `_nextVal` and `_hasNext`!
- In the constructor, advance the underlying `IEnumerator<int>` once and store `_hasNext` and `_nextVal`.
- `Peek()` simply returns `_nextVal`!
- `Next()` saves `_nextVal` to return, then advances the underlying iterator to refill the cache.
- `HasNext()` simply returns `_hasNext`!

---

## C# Solution

```csharp
using System.Collections.Generic;

public class PeekingIterator
{
    private readonly IEnumerator<int> _iterator;
    private bool _hasNext;
    private int _nextVal;

    public PeekingIterator(IEnumerator<int> iterator)
    {
        _iterator = iterator;
        Advance();
    }

    public int Peek()
    {
        return _nextVal;
    }

    public int Next()
    {
        int current = _nextVal;
        Advance();
        return current;
    }

    public bool HasNext()
    {
        return _hasNext;
    }

    private void Advance()
    {
        // Note: In LeetCode's C# stub, check whether the enumerator starts
        // positioned before the first element or on the first element.
        if (_iterator.MoveNext())
        {
            _hasNext = true;
            _nextVal = _iterator.Current;
        }
        else
        {
            _hasNext = false;
        }
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(1)$ for `Peek`, `Next`, and `HasNext`.
- **Space Complexity:** $O(1)$
