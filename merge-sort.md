# Merge Sort

Merge sort is a divide-and-conquer algorithm that splits the array, recursively sorts each half, and merges the sorted halves.

## How it works
1. Divide the array into two halves.
2. Recursively sort both halves.
3. Merge the two sorted halves into one sorted array.

## Pseudocode
```text
merge_sort(A):
  if len(A) <= 1: return A
  mid = len(A) // 2
  left  = merge_sort(A[:mid])
  right = merge_sort(A[mid:])
  return merge(left, right)
```

## Complexity and properties
- Time: best/avg/worst O(n log n).
- Space: O(n) extra (array version).
- Stability: Stable (typical array merge).
- Use when: predictable performance, stable sort needed, external sorting, or linked lists.

## Reference (Python)
```python
def merge_sort(a):
    if len(a) <= 1:
        return a
    mid = len(a) // 2
    left = merge_sort(a[:mid])
    right = merge_sort(a[mid:])
    return merge(left, right)

def merge(left, right):
    i = j = 0
    out = []
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            out.append(left[i]); i += 1
        else:
            out.append[right[j]]; j += 1
    out.extend(left[i:]); out.extend(right[j:])
    return out
```