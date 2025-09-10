# TimSort

TimSort is a hybrid stable sorting algorithm (used by Python's `sorted()` and Java's `Arrays.sort` for objects) that merges natural runs and uses galloping and optimizations.

## How it works (high level)
1. Detect natural ascending/descending runs (short descending runs are reversed).
2. Extend short runs with insertion sort up to a minimum run size.
3. Merge runs using a stack with invariants and galloping mode for efficiency.

## Complexity and properties
- Time: best O(n) on already nearly-sorted data; avg/worst O(n log n).
- Space: O(n) in the worst case (temporary buffers).
- Stability: Stable.
- Use when: general-purpose stable sort; prefer built-ins.

## Reference
- Python: use the built-in `sorted(iterable)` or `list.sort()` which implement TimSort.
- Implementing full TimSort is lengthy; see CPython's `list_sort` for details.