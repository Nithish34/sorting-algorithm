# Selection Sort

Selection sort repeatedly selects the smallest remaining element and places it at the current position.

## How it works
1. For each index `i`, find the minimum from `i..n-1`.
2. Swap it with element at `i`.
3. Repeat for `i = 0..n-2`.

## Pseudocode
```text
for i from 0 to n-2:
  min_idx = i
  for j from i+1 to n-1:
    if A[j] < A[min_idx]:
      min_idx = j
  swap(A[i], A[min_idx])
```

## Complexity and properties
- Time: best/avg/worst O(n^2).
- Space: O(1) in-place.
- Stability: Unstable (can be made stable with extra work).
- Use when: swaps are expensive but comparisons are cheap; simple implementation.

## Reference (Python)
```python
def selection_sort(a):
    n = len(a)
    for i in range(n - 1):
        min_idx = i
        for j in range(i + 1, n):
            if a[j] < a[min_idx]:
                min_idx = j
        a[i], a[min_idx] = a[min_idx], a[i]
```