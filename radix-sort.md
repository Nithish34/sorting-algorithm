# Radix Sort

Radix sort sorts integers (or strings) by processing digits from least significant to most (LSD) or vice versa (MSD), using a stable sub-sort (often counting sort).

## How it works (LSD)
1. For each digit position d (units, tens, ...):
2. Stable-sort by that digit only (e.g., counting sort on 0..9).
3. After last digit, array is fully sorted.

## Complexity and properties
- Time: O(d(n + k)), d = number of digits, k = base (e.g., 10 or 256).
- Space: depends on stable sub-sort.
- Stability: Stable if sub-sort is stable.
- Use when: fixed-width integers or strings; keys not too large.

## Reference (Python, base 10, non-negative)
```python
def radix_sort(a):
    if not a:
        return a
    exp = 1
    maxv = max(a)
    while maxv // exp > 0:
        a[:] = counting_by_digit(a, exp)
        exp *= 10

def counting_by_digit(a, exp):
    count = [0] * 10
    out = [0] * len(a)
    for x in a:
        d = (x // exp) % 10
        count[d] += 1
    for i in range(1, 10):
        count[i] += count[i - 1]
    for i in range(len(a) - 1, -1, -1):  # stable
        d = (a[i] // exp) % 10
        count[d] -= 1
        out[count[d]] = a[i]
    return out
```