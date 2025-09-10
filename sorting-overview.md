# Sorting Overview

Sorting arranges items (numbers, strings, objects) into a defined order (ascending/descending) by one or more keys. It’s foundational for searching, grouping, deduplication, and efficient data processing.

## How to choose an algorithm

- Nearly sorted or small arrays:
  - Use Insertion Sort or TimSort.
- Need stability (equal keys preserve order):
  - Merge Sort, TimSort, Counting/Radix (when applicable).
- Minimal extra memory and solid worst-case:
  - Heap Sort or IntroSort.
- Very fast general-purpose:
  - Quick Sort/IntroSort (randomized/median-of-three pivot).
- Integer keys in a limited range:
  - Counting or Radix Sort.
- External (disk) data:
  - External Merge Sort.

## Classification

- Comparison-based vs non-comparison-based:
  - Comparison-based: Quick, Merge, Heap, Insertion, Selection, Shell, Tim, Intro.
  - Non-comparison-based: Counting, Radix, (Bucket hybrid).
- In-place vs not in-place:
  - In-place: Quick, Heap, Insertion, Selection, Shell, Intro.
  - Not in-place: Merge (array), Counting/Radix (aux arrays), TimSort (buffers).
- Stable vs unstable:
  - Stable: Merge (typical), Insertion, Counting, Radix (with stable pass), TimSort.
  - Unstable: Quick, Heap, Selection, Shell, Intro (usually).
- Adaptive vs non-adaptive:
  - Adaptive: Insertion, TimSort (leverages runs).
  - Non-adaptive: Selection, Heap.

## Cheat sheet (typical)
- O(n^2): Bubble, Selection, Insertion (avg/worst)
- O(n log n): Merge, Quick (avg), Heap, Tim, Intro
- Linear under constraints: Counting O(n+k), Radix O(d(n+k)), Bucket O(n) average