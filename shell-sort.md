# Shell Sort

Shell sort generalizes insertion sort by allowing exchanges of elements far apart using a decreasing gap sequence.

## How it works
1. Choose a gap sequence (e.g., Knuth: 1, 4, 13, 40, ...).
2. Perform gapped insertion sorts for each gap, reducing the gap to 1.

## Pseudocode
```text
gaps = decreasing_sequence(...)
for gap in gaps:
  for i from gap to n-1:
    temp = A[i]
    j = i
    while j >= gap and A[j - gap] > temp:
      A[j] = A[j - gap]
      j -= gap
    A[j] = temp
```

## Complexity and properties
- Time: depends on gap; typical ~O(n^(3/2)) to O(n log^2 n); best O(n log n); worst up to O(n^2).
- Space: O(1) in-place.
- Stability: Unstable.
- Use when: faster than insertion for medium sizes; simple and in-place.

## Reference (Python)
```python
def shell_sort(a):
    n = len(a)
    gap = 1
    while gap < n // 3:
        gap = 3 * gap + 1  # Knuth sequence
    while gap >= 1:
        for i in range(gap, n):
            temp = a[i]
            j = i
            while j >= gap and a[j - gap] > temp:
                a[j] = a[j - gap]
                j -= gap
            a[j] = temp
        gap //= 3
```