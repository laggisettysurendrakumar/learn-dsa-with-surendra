# Topic 20: Greedy Algorithms

## 1. Plain-English Intuition ("Grab the Best Choice Right Now")
A **Greedy** algorithm picks the locally optimal choice at each step without looking back—and for problems with the *Greedy Choice Property* (like Interval Scheduling or Jump Game), that local choice produces the global optimum in `O(n)` or `O(n log n)`!

---

## 2. C# Example: Jump Game (`O(n)` Time, `O(1)` Space)
```csharp
static bool CanJump(int[] nums) {
    int maxReach = 0;
    for (int i = 0; i < nums.Length; i++) {
        if (i > maxReach) return false;
        maxReach = Math.Max(maxReach, i + nums[i]);
    }
    return true;
}
```

---

## 3. Practice Problems
1. **Easy:** Assign Cookies; Lemonade Change.
2. **Medium:** Non-overlapping Intervals (sort by **end time**!); Gas Station.
3. **Hard:** Candy Distribution (two passes: left-to-right + right-to-left).
