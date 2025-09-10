# Quick Sort

Quick sort is a divide-and-conquer algorithm that partitions the array around a pivot so elements less than the pivot come before it, and greater elements after. It then recursively sorts the partitions.

## How it works
1. Choose a pivot (e.g., random or median-of-three).
2. Partition array into < pivot, = pivot, > pivot.
3. Recursively sort partitions.

## Pseudocode (Lomuto partition)
```text
quicksort(A, lo, hi):
  if lo >= hi: return
  p = partition(A, lo, hi)
  quicksort(A, lo, p-1)
  quicksort(A, p+1, hi)
```

## Complexity and properties
- Time: average O(n log n); worst O(n^2) (bad pivots).
- Space: O(log n) expected stack (in-place partition).
- Stability: Unstable.
- Use when: very fast in practice; use good pivot and tail-recursion elimination.

## Reference (Python)
```python
import random

def quick_sort(a):
    def partition(lo, hi):
        pivot = a[hi]
        i = lo
        for j in range(lo, hi):
            if a[j] <= pivot:
                a[i], a[j] = a[j], a[i]
                i += 1
        a[i], a[hi] = a[hi], a[i]
        return i

    def _qs(lo, hi):
        if lo >= hi: return
        # randomized pivot
        r = random.randint(lo, hi)
        a[r], a[hi] = a[hi], a[r]
        p = partition(lo, hi)
        _qs(lo, p - 1)
        _qs(p + 1, hi)

    _qs(0, len(a) - 1)
```