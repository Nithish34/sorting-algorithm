# Insertion Sort

Insertion sort builds the sorted array one element at a time by inserting each element into its correct position among the previous elements.

## How it works
1. Treat the first element as sorted.
2. For each `i` from 1..n-1, insert `A[i]` into the sorted subarray `A[0..i-1]` by shifting larger elements right.

## Pseudocode
```text
for i from 1 to n-1:
  key = A[i]
  j = i - 1
  while j >= 0 and A[j] > key:
    A[j+1] = A[j]
    j = j - 1
  A[j+1] = key
```

## Complexity and properties
- Time: average/worst O(n^2); best O(n) on already sorted data.
- Space: O(1) in-place.
- Stability: Stable.
- Use when: small arrays or nearly sorted data; as a base case in hybrids.

## Reference (Python)
```python
def insertion_sort(a):
    for i in range(1, len(a)):
        key = a[i]
        j = i - 1
        while j >= 0 and a[j] > key:
            a[j + 1] = a[j]
            j -= 1
        a[j + 1] = key
```