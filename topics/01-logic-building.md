# Topic 01: Logic Building in C# (Beginner → Expert)

## 1. What is Logic Building?
**Logic building** is the skill of turning a problem statement in plain English into clear, step-by-step instructions (an algorithm) that a computer can execute reliably—including all edge cases.

Before touching advanced trees or dynamic programming, strong engineers master **loops, conditionals, integer math, and pattern tracing**.

---

## 2. The 4-Step Problem-Solving Framework

1. **Understand & Clarify:** Identify inputs, outputs, and constraints (e.g., negative numbers, `0`, large `n`).
2. **Trace Small Examples by Hand:** Solve `n = 0, 1, 2, 5` on paper first.
3. **Spot the Pattern / Formula:** Notice what repeats (a loop) and what changes each step (state variables).
4. **Code & Test Edge Cases:** Check `0`, `1`, negatives, and overflow (`long` vs `int`).

---

## 3. Core Building Blocks in C#

### A. Digit Extraction & Number Reversal (`% 10` and `/ 10`)
- `n % 10` gives the **last digit**.
- `n / 10` removes the **last digit**.

```csharp
using System;

public static class DigitOperations
{
    public static int ReverseNumber(int n)
    {
        bool isNegative = n < 0;
        long value = Math.Abs((long)n);
        long reversed = 0;

        while (value > 0)
        {
            int digit = (int)(value % 10);
            reversed = reversed * 10 + digit;
            value /= 10;
        }

        if (isNegative) reversed = -reversed;

        // Guard against 32-bit signed integer overflow
        if (reversed < int.MinValue || reversed > int.MaxValue) return 0;
        return (int)reversed;
    }
}
```

### B. Efficient Prime Check ($O(\sqrt{n})$)
Instead of checking every divisor from `2` to `n - 1`, notice that divisors come in pairs `(a, b)` where `a * b = n`. At least one factor is always $\le \sqrt{n}$!

```csharp
public static bool IsPrime(int n)
{
    if (n <= 1) return false;
    if (n <= 3) return true;
    if (n % 2 == 0 || n % 3 == 0) return false;

    for (int i = 5; (long)i * i <= n; i += 6)
    {
        if (n % i == 0 || n % (i + 2) == 0)
        {
            return false;
        }
    }

    return true;
}
```

### C. Greatest Common Divisor (Euclidean Algorithm)
$$\gcd(a, b) = \gcd(b, a \bmod b)$$
Runs in $O(\log(\min(a, b)))$ time, and gives **LCM** via `lcm(a, b) = (a / gcd(a, b)) * b` (divide before multiplying to avoid overflow!).

```csharp
public static long Gcd(long a, long b)
{
    a = Math.Abs(a);
    b = Math.Abs(b);
    while (b != 0)
    {
        long temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}
```

### D. Nested Loops & Pattern Thinking
When printing a triangle of `n` rows, separate **outer loop (row `r`)** from **inner loop (columns in row `r`)**:

```csharp
public static void PrintPyramid(int n)
{
    for (int row = 1; row <= n; row++)
    {
        string spaces = new string(' ', n - row);
        string stars = new string('*', 2 * row - 1);
        Console.WriteLine(spaces + stars);
    }
}
```

---

## 4. Practice Problems (Beginner → Expert)

- **Easy:**
  1. Count the number of digits in an integer (handle `n = 0` returning `1`).
  2. Check if an integer is a **Palindrome** (without converting to a string).
  3. Find the sum of even digits in a number.
- **Medium:**
  4. Check if a number is an **Armstrong Number** (e.g., $153 = 1^3 + 5^3 + 3^3$).
  5. Print all prime numbers up to $N$ using the **Sieve of Eratosthenes** ($O(N \log \log N)$).
  6. Compute $a^b \bmod m$ using **Binary Exponentiation** ($O(\log b)$).
- **Hard:**
  7. Count trailing zeroes in $N!$ in $O(\log_5 N)$ time (without computing $N!$).
  8. Find the $n$-th Fibonacci number in $O(\log n)$ time using Matrix Exponentiation.

---

> **Original Notes:** See also the starter notes in [1. Logic Building](../1.%20Logic%20Building/1.%20Short%20info%20on%20Logic%20Building%20in%20Programming) and [2. Basic Problems](../1.%20Logic%20Building/2.%20basic%20problems).  
> **Next Topic:** [Topic 02: Complexity Analysis](./02-complexity-analysis.md)
