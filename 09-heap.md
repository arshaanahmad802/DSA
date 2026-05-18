# Topic 9: Heap / Priority Queue

## Theory

A **Heap** is a complete binary tree satisfying the heap property:
- **Min-heap**: parent ≤ children → root is the minimum.
- **Max-heap**: parent ≥ children → root is the maximum.

Stored as an array: `parent(i) = (i-1)/2`, `left(i) = 2i+1`, `right(i) = 2i+2`.

### Java's `PriorityQueue` is a Min-Heap

```java
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
PriorityQueue<int[]> custom = new PriorityQueue<>((a, b) -> a[0] - b[0]);  // by first element

minHeap.offer(5);
minHeap.peek();   // O(1)
minHeap.poll();   // O(log n)
minHeap.size();
```

### Operations

| Operation | Time |
|-----------|------|
| Insert (`offer`) | O(log n) |
| Peek min/max | O(1) |
| Pop min/max (`poll`) | O(log n) |
| Build heap from array | O(n) (`heapify`) |

### When to Use Heaps
- **Top-K** problems → heap of size k
- **Streaming median** → two heaps
- **Merge K sorted** structures → heap of size k
- **Dijkstra**, Prim's MST, A*

### Top-K Idiom
For "top k largest" → **min-heap of size k**. When size > k, pop the smallest. The heap then holds the k largest. (And vice-versa.)

---

## 40. Top K Frequent Elements

> Given `nums` and integer `k`, return the **k most frequent** elements.

**Example**: `nums = [1,1,1,2,2,3]`, `k = 2` → `[1, 2]`

### Brute Force — O(n²)
Count frequencies, sort by frequency.

### Better — O(n log n)
Frequency map + sort entries by count.

### Heap — O(n log k)

```java
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);

    PriorityQueue<int[]> minHeap = new PriorityQueue<>((a, b) -> a[1] - b[1]);  // by freq asc
    for (var e : freq.entrySet()) {
        minHeap.offer(new int[]{e.getKey(), e.getValue()});
        if (minHeap.size() > k) minHeap.poll();
    }

    int[] res = new int[k];
    for (int i = k - 1; i >= 0; i--) res[i] = minHeap.poll()[0];
    return res;
}
```

### Optimal — O(n) (Bucket Sort)
**Insight**: frequency is bounded by `n`. Make `n + 1` buckets, where `bucket[f]` is the list of numbers with frequency `f`. Walk buckets from high to low.

```java
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);

    List<Integer>[] buckets = new List[nums.length + 1];
    for (var e : freq.entrySet()) {
        int f = e.getValue();
        if (buckets[f] == null) buckets[f] = new ArrayList<>();
        buckets[f].add(e.getKey());
    }

    int[] res = new int[k];
    int idx = 0;
    for (int i = buckets.length - 1; i >= 0 && idx < k; i--) {
        if (buckets[i] != null) {
            for (int v : buckets[i]) {
                res[idx++] = v;
                if (idx == k) break;
            }
        }
    }
    return res;
}
```

---

## 41. Find Median from Data Stream

> Already covered in Topic 5 (Binary Search). Repeated here because the canonical solution is **two heaps**.

### Optimal — O(log n) `addNum`, O(1) `findMedian`

```java
class MedianFinder {
    private final PriorityQueue<Integer> lo = new PriorityQueue<>(Collections.reverseOrder()); // max-heap (smaller half)
    private final PriorityQueue<Integer> hi = new PriorityQueue<>();                            // min-heap (larger half)

    public void addNum(int num) {
        lo.offer(num);
        hi.offer(lo.poll());                       // shift max of lo into hi
        if (hi.size() > lo.size()) lo.offer(hi.poll());
    }

    public double findMedian() {
        if (lo.size() > hi.size()) return lo.peek();
        return (lo.peek() + hi.peek()) / 2.0;
    }
}
```

**Invariants**:
- `lo` holds the smaller half (size `n/2` rounded up).
- `hi` holds the larger half.
- `lo.peek() ≤ hi.peek()`.

---

## Topic Summary

| Problem | Pattern |
|---------|---------|
| Top K Frequent | Min-heap of size k, or bucket sort (O(n)) |
| Median from Stream | Two heaps (max-heap + min-heap), balance sizes |
