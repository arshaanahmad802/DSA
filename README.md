# 75 Hard DSA — Complete Self-Contained Notes

> A single source of truth: theory, brute force, and optimal solutions for all 75 problems.
> All code is written in **Java** (interview-ready, no shortcuts).

---

## How to Use These Notes

1. **Read the topic theory first** at the top of each file. It contains everything you need to know about the data structure / pattern.
2. **For each problem**, read in this order:
   - Problem statement & example
   - Brute force approach (always start here in interviews — it shows your thought process)
   - Optimal approach with the *insight* that unlocks it
   - Edge cases & follow-up variations
3. **Re-implement from memory** after 2–3 days. If you can't, re-read the *insight* line.

---

## Index

| # | Topic | File | Problems |
|---|-------|------|----------|
| 1 | Arrays & Hashing | [01-arrays-hashing.md](./01-arrays-hashing.md) | 8 |
| 2 | Two Pointers | [02-two-pointers.md](./02-two-pointers.md) | 4 |
| 3 | Sliding Window | [03-sliding-window.md](./03-sliding-window.md) | 3 |
| 4 | Stack | [04-stack.md](./04-stack.md) | 2 |
| 5 | Binary Search | [05-binary-search.md](./05-binary-search.md) | 2 |
| 6 | Linked List | [06-linked-list.md](./06-linked-list.md) | 6 |
| 7 | Trees | [07-trees.md](./07-trees.md) | 11 |
| 8 | Tries | [08-tries.md](./08-tries.md) | 3 |
| 9 | Heap / Priority Queue | [09-heap.md](./09-heap.md) | 2 |
| 10 | Backtracking | [10-backtracking.md](./10-backtracking.md) | 2 |
| 11 | Graphs | [11-graphs.md](./11-graphs.md) | 8 |
| 12 | Advanced Graphs (MST) | [12-advanced-graphs.md](./12-advanced-graphs.md) | 1 |
| 13 | 1-D Dynamic Programming | [13-dp-1d.md](./13-dp-1d.md) | 10 |
| 14 | 2-D Dynamic Programming | [14-dp-2d.md](./14-dp-2d.md) | 2 |
| 15 | Greedy | [15-greedy.md](./15-greedy.md) | 2 |
| 16 | Intervals | [16-intervals.md](./16-intervals.md) | 5 |
| 17 | Math & Geometry | [17-math-geometry.md](./17-math-geometry.md) | 2 |
| 18 | Bit Manipulation | [18-bit-manipulation.md](./18-bit-manipulation.md) | 3 |

**Total: 75 problems**

---

## Big-O Cheat Sheet

| Operation | Array | Hash Map | Sorted Array | BST (avg) | Heap | Linked List |
|-----------|-------|----------|--------------|-----------|------|-------------|
| Access | O(1) | — | O(1) | O(log n) | — | O(n) |
| Search | O(n) | O(1) | O(log n) | O(log n) | O(n) | O(n) |
| Insert | O(n) | O(1) | O(n) | O(log n) | O(log n) | O(1) |
| Delete | O(n) | O(1) | O(n) | O(log n) | O(log n) | O(1) |
| Find min | O(n) | O(n) | O(1) | O(log n) | O(1) | O(n) |

| Algorithm | Time | Space |
|-----------|------|-------|
| Binary Search | O(log n) | O(1) |
| Merge Sort | O(n log n) | O(n) |
| Quick Sort | O(n log n) avg, O(n²) worst | O(log n) |
| Heap Sort | O(n log n) | O(1) |
| BFS / DFS | O(V + E) | O(V) |
| Dijkstra (heap) | O((V+E) log V) | O(V) |
| Floyd-Warshall | O(V³) | O(V²) |
| Kruskal's MST | O(E log E) | O(V) |

---

## The 7 Universal Patterns

1. **Two Pointers** — sorted arrays, palindromes, removing duplicates
2. **Sliding Window** — substrings, contiguous subarrays
3. **Fast & Slow Pointers** — cycle detection in linked lists
4. **Merge Intervals** — overlapping ranges
5. **Cyclic Sort** — arrays with numbers in range [1..n]
6. **Tree BFS / DFS** — level-order, path problems
7. **Dynamic Programming** — overlapping subproblems + optimal substructure

---

## Interview Strategy (the 5-step framework)

1. **Clarify** — input range, duplicates allowed, return type, edge cases (empty, single element)
2. **Examples** — walk through 1–2 small inputs by hand
3. **Brute force** — always state it first, even if you don't code it
4. **Optimize** — identify the bottleneck, choose the right data structure
5. **Code & test** — clean code, then dry-run with the example

---

## Suggested 8-Week Plan

| Week | Topics | Goal |
|------|--------|------|
| 1 | Arrays, Hashing, Two Pointers | 12 problems |
| 2 | Sliding Window, Stack, Binary Search | 7 problems |
| 3 | Linked List, Trees (part 1) | 11 problems |
| 4 | Trees (part 2), Tries, Heap | 11 problems |
| 5 | Backtracking, Graphs | 10 problems |
| 6 | Advanced Graphs, 1-D DP | 11 problems |
| 7 | 2-D DP, Greedy, Intervals | 9 problems |
| 8 | Math, Bit Manipulation, **Revision** | 5 + revise all |

---

Good luck. Ship it.
