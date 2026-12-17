# NeetCode 150

My solutions to the [NeetCode 150](https://neetcode.io/practice) in C++, written for interview
preparation. One folder per pattern, worked through in the order below — each pattern builds on
the ones before it, so going in order is the point.

No solutions are committed until I've actually solved the problem. Each file records whether I
got there on my own or needed help, so the progress table stays honest.

## Pattern order

1. `01_arrays_hashing`
2. `02_two_pointers`
3. `03_sliding_window`
4. `04_stack`
5. `05_binary_search`
6. `06_linked_list`
7. `07_trees`
8. `08_tries`
9. `09_heap_priority_queue`
10. `10_backtracking`
11. `11_graphs`
12. `12_advanced_graphs`
13. `13_1d_dp`
14. `14_2d_dp`
15. `15_greedy`
16. `16_intervals`
17. `17_math_geometry`
18. `18_bit_manipulation`

## Conventions

### File names

`NNNN_problem_name.cpp` — the LeetCode number zero-padded to four digits, then the problem name
in `snake_case`.

```
01_arrays_hashing/0001_two_sum.cpp
07_trees/0104_maximum_depth_of_binary_tree.cpp
13_1d_dp/0746_min_cost_climbing_stairs.cpp
```

### File header

Every solution starts with this comment block:

```cpp
// 1. Two Sum
// https://leetcode.com/problems/two-sum/
//
// Pattern:  Arrays & Hashing
// Approach: One pass with a hash map from value -> index; for each number look up
//           target - num before inserting the current number.
// Time:     O(n)
// Space:    O(n)
// Solved:   independently
```

`Solved:` is one of `independently`, `with help (hint)`, or `with help (solution)` — and if help
was needed, add a line saying what the missing idea was. That note is the whole reason the field
exists; a problem marked `with help` is one to revisit.

## Progress

| Pattern | Solved / Total |
| --- | --- |
| 01 Arrays & Hashing | 0 / 9 |
| 02 Two Pointers | 0 / 5 |
| 03 Sliding Window | 0 / 6 |
| 04 Stack | 0 / 7 |
| 05 Binary Search | 0 / 7 |
| 06 Linked List | 0 / 11 |
| 07 Trees | 0 / 15 |
| 08 Tries | 0 / 3 |
| 09 Heap / Priority Queue | 0 / 7 |
| 10 Backtracking | 0 / 9 |
| 11 Graphs | 0 / 13 |
| 12 Advanced Graphs | 0 / 6 |
| 13 1-D DP | 0 / 12 |
| 14 2-D DP | 0 / 11 |
| 15 Greedy | 0 / 8 |
| 16 Intervals | 0 / 6 |
| 17 Math & Geometry | 0 / 8 |
| 18 Bit Manipulation | 0 / 7 |
| **Total** | **0 / 150** |
