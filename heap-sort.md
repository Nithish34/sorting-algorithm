# Heap Sort

Heap sort builds a max-heap and repeatedly extracts the maximum to produce a sorted array.

## How it works
1. Heapify the array into a max-heap.
2. Repeatedly swap the max element (root) with the end and reduce heap size.
3. Sift down to restore heap property.

## Pseudocode
```text
heap_sort(A):
  build_max_heap(A)
  for end from n-1 down to 1:
    swap(A[0], A[end])
    sift_down(A, 0, end)
```

## Complexity and properties
- Time: build O(n) + n·O(log n) = O(n log n).
- Space: O(1) in-place.
- Stability: Unstable.
- Use when: strong worst-case guarantee with constant extra space.

## Reference (Python)
```python
def heap_sort(a):
    n = len(a)

    def sift_down(start, end):
        root = start
        while True:
            child = 2 * root + 1
            if child >= end:
                break
            if child + 1 < end and a[child] < a[child + 1]:
                child += 1
            if a[root] < a[child]:
                a[root], a[child] = a[child], a[root]
                root = child
            else:
                break

    # build heap
    for start in range(n // 2 - 1, -1, -1):
        sift_down(start, n)

    # sort down
    for end in range(n - 1, 0, -1):
        a[0], a[end] = a[end], a[0]
        sift_down(0, end)
```