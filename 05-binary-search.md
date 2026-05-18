# Topic 5: Binary Search

## Theory

**Binary Search** works on a sorted/monotonic search space, halving it each step → **O(log n)**.

### The Canonical Template

```java
int left = 0, right = n - 1;
while (left <= right) {
    int mid = left + (right - left) / 2;     // avoid integer overflow
    if (nums[mid] == target) return mid;
    if (nums[mid] < target) left = mid + 1;
    else right = mid - 1;
}
return -1;
```

### Pitfalls
1. **Overflow**: `(left + right) / 2` overflows for large `int`. Always use `left + (right - left) / 2`.
2. **Off-by-one**: pick a convention and stick with it. Common choices:
   - `while (left <= right)` with `right = n - 1` and updates `left = mid + 1`, `right = mid - 1`.
   - `while (left < right)` with `right = n` and updates `left = mid + 1`, `right = mid`.
3. **Infinite loop**: if `left = mid` (without +1), make sure the loop condition narrows by other means.

### Generalized Binary Search ("Lower Bound")
Use binary search on **any monotonic predicate** `f(x)`:
> "Find the smallest `x` such that `f(x) == true`."

```java
int left = lo, right = hi;
while (left < right) {
    int mid = left + (right - left) / 2;
    if (f(mid)) right = mid;          // try smaller
    else left = mid + 1;
}
return left;   // first x with f(x) true (assumes one exists)
```

This pattern solves: "Min capacity to ship in D days", "Median of two sorted arrays", etc.

---

## 18. Find Median from Data Stream

> Design a data structure that supports:
> - `addNum(int num)` — add an integer
> - `findMedian()` — return the median of all numbers added so far
>
> **Note**: this is in the binary-search section by tradition (some lists put it in heaps). The cleanest solution uses **two heaps**, but a binary-insertion solution exists too.

### Brute Force — O(n log n) per `findMedian`
Store nums in a list, sort each query.

### Better — O(n) per `addNum`, O(1) per `findMedian`
Maintain a **sorted list** with binary insertion (`Collections.binarySearch` or manual).

### Optimal — O(log n) `addNum`, O(1) `findMedian` (Two Heaps)
**Insight**: keep
- a **max-heap** `lo` of the smaller half
- a **min-heap** `hi` of the larger half

with `|lo.size() - hi.size()| ≤ 1`. Median = top of larger heap, or average of both tops.

```java
class MedianFinder {
    private final PriorityQueue<Integer> lo = new PriorityQueue<>(Collections.reverseOrder()); // max-heap
    private final PriorityQueue<Integer> hi = new PriorityQueue<>();                            // min-heap

    public void addNum(int num) {
        lo.offer(num);
        hi.offer(lo.poll());                       // lo's max → hi
        if (hi.size() > lo.size()) lo.offer(hi.poll());
    }

    public double findMedian() {
        if (lo.size() > hi.size()) return lo.peek();
        return (lo.peek() + hi.peek()) / 2.0;
    }
}
```

---

## 19. Search in Rotated Sorted Array II (with duplicates)

> Same as #8, but values **may repeat**. Return `true`/`false` (existence only).

### Why Duplicates Break #8's Logic
If `nums[left] == nums[mid] == nums[right]`, you **can't tell** which half is sorted. Example: `[1,1,1,0,1]`.

### Optimal — O(log n) average, O(n) worst
**Insight**: handle the ambiguous case by shrinking both ends by 1.

```java
public boolean search(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return true;

        if (nums[left] == nums[mid] && nums[mid] == nums[right]) {
            left++; right--;                              // ambiguous; shrink
        } else if (nums[left] <= nums[mid]) {              // left half sorted
            if (nums[left] <= target && target < nums[mid]) right = mid - 1;
            else left = mid + 1;
        } else {                                           // right half sorted
            if (nums[mid] < target && target <= nums[right]) left = mid + 1;
            else right = mid - 1;
        }
    }
    return false;
}
```

**Worst case**: an array like `[1,1,1,1,1]` searching for 2 forces O(n).

---

## Topic Summary

| Problem | Key Idea |
|---------|----------|
| Find Median from Data Stream | Two heaps (max-heap of small half, min-heap of large half) |
| Search in Rotated Sorted Array II | Handle `nums[left]==nums[mid]==nums[right]` with `left++; right--` |
