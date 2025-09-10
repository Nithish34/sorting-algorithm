# Bubble Sort

Bubble sort is a simple comparison-based sorting algorithm. It repeatedly scans the list, comparing adjacent elements and swapping them if they are out of order. After each pass, the largest remaining element “bubbles up” to its final position at the end.

## How it works
1. Start at the beginning of the array.
2. Compare `A[j]` and `A[j+1]`; if `A[j] > A[j+1]` (for ascending order), swap them.
3. Continue to the end; the last element is now correct.
4. Repeat passes, each time ignoring the last sorted part.
5. Optimization: if a pass makes no swaps, the array is already sorted—stop early.

## Pseudocode
Basic:
```text
for i from 0 to n-2:
  for j from 0 to n-2-i:
    if A[j] > A[j+1]:
      swap(A[j], A[j+1])
```

With early exit:
```text
for i from 0 to n-2:
  swapped = false
  for j from 0 to n-2-i:
    if A[j] > A[j+1]:
      swap(A[j], A[j+1])
      swapped = true
  if not swapped:
    break
```

## Complexity and properties
- Time: average/worst O(n^2); best O(n) with early exit.
- Space: O(1) extra (in-place).
- Stability: Stable.
- Use when: educational purposes or very small arrays; otherwise prefer Insertion/Tim/Intro/Quick/Merge.

## Reference (Python)
```python
def bubble_sort(a):
    n = len(a)
    for i in range(n - 1):
        for j in range(n - 1 - i):
            if a[j] > a[j + 1]:
                a[j], a[j + 1] = a[j + 1], a[j]
```