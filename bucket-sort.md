# Bucket Sort

Bucket sort distributes elements into a fixed number of buckets, sorts each bucket (often with insertion sort), then concatenates.

## How it works
1. Create B buckets covering the value range.
2. Distribute elements into buckets by a hash/index function.
3. Sort each bucket individually.
4. Concatenate buckets.

## Complexity and properties
- Time: average O(n) assuming uniform distribution; worst O(n^2).
- Space: O(n + B).
- Stability: Stable if bucket sorts are stable and concatenation preserves order.
- Use when: inputs are uniformly distributed over a range (e.g., floats in [0,1)).

## Reference (Python example for floats in [0,1))
```python
def bucket_sort(a, B=10):
    buckets = [[] for _ in range(B)]
    for x in a:
        idx = min(B - 1, int(B * x))
        buckets[idx].append(x)
    for b in buckets:
        insertion_sort(b)  # reuse insertion sort
    out = []
    for b in buckets:
        out.extend(b)
    return out

def insertion_sort(a):
    for i in range(1, len(a)):
        key = a[i]
        j = i - 1
        while j >= 0 and a[j] > key:
            a[j + 1] = a[j]
            j -= 1
        a[j + 1] = key
```