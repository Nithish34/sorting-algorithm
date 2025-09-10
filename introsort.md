# IntroSort

IntroSort is a hybrid algorithm that begins with Quick Sort, switches to Heap Sort when recursion depth exceeds a threshold, and uses Insertion Sort for small partitions. It provides Quick Sort speed with Heap Sort worst-case guarantees. Used by C++ `std::sort`.

## How it works (high level)
1. Set depth limit = `2 * floor(log2(n))`.
2. Quick Sort with median-of-three/random pivots.
3. If depth limit hits 0, switch to Heap Sort for that partition.
4. Use Insertion Sort for small subarrays.

## Complexity and properties
- Time: worst-case O(n log n); average O(n log n) with small constants.
- Space: O(log n) stack (partition recursion).
- Stability: Unstable (typical implementations).
- Use when: general-purpose in-place sort with worst-case guarantees.

## Reference
- Use C++ `std::sort` or languages/libs that expose IntroSort; implementing fully is beyond a short example.