# Counting Sort

Counting sort is a non-comparison sort for integers in a small known range. It counts occurrences and computes positions.

## How it works
1. Count frequency of each key value.
2. Prefix-sum counts to get positions.
3. Place elements into output using positions (stable).

## Pseudocode
```text
count = array(0..k) of zeros
for x in A: count[x] += 1
for i from 1..k: count[i] += count[i-1]
for i from n-1..0:
  out[count[A[i]] - 1] = A[i]
  count[A[i]] -= 1
```

## Complexity and properties
- Time: O(n + k), where k is range size.
- Space: O(n + k).
- Stability: Stable (with reverse traversal in placement).
- Use when: integer keys with small range relative to n.

## Reference (Python)
```python
def counting_sort(a, k):
    # assumes 0 <= a[i] <= k
    count = [0] * (k + 1)
    for x in a:
        count[x] += 1
    for i in range(1, k + 1):
        count[i] += count[i - 1]
    out = [0] * len(a)
    for i in range(len(a) - 1, -1, -1):  # stable
        x = a[i]
        count[x] -= 1
        out[count[x]] = x
    return out
```