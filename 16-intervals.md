# Topic 16: Intervals

## Theory

An **interval** is a pair `[start, end]`. Common operations:
- **Overlap test**: intervals `a` and `b` overlap iff `a.start ≤ b.end AND b.start ≤ a.end`.
- **Merge**: combine overlapping intervals into one.
- **Insert**: place a new interval into a sorted list, merging if needed.
- **Schedule**: pick non-overlapping intervals.

### The Universal Trick: SORT
Almost every interval problem starts with `sort by start` (or sometimes `by end`). After sorting, you can **scan once** and decide based on the previous interval.

### When to Sort by `end` vs `start`
- **Merge / insert / overlap counting** → sort by **start**.
- **Maximize non-overlapping intervals (activity selection)** → sort by **end**.
- **Sweep line / events** → sort all `(point, type)` pairs.

### Sweep Line Pattern
For "max simultaneous overlap" or "rooms required":
1. Convert each `[s, e]` into two events: `(s, +1)` and `(e, -1)`.
2. Sort events; on tie, `-1` before `+1` (closing before opening).
3. Sweep, tracking current concurrency; track max.

---

## 67. Insert Interval

> Given a list of **non-overlapping intervals sorted by start**, insert a new interval `newInterval` and merge if necessary.

**Example**: `intervals = [[1,3],[6,9]]`, `newInterval = [2,5]` → `[[1,5],[6,9]]`

### Optimal — O(n) time, O(n) space (3-phase scan)

```java
public int[][] insert(int[][] intervals, int[] newInterval) {
    List<int[]> res = new ArrayList<>();
    int i = 0, n = intervals.length;

    while (i < n && intervals[i][1] < newInterval[0]) res.add(intervals[i++]);

    while (i < n && intervals[i][0] <= newInterval[1]) {
        newInterval[0] = Math.min(newInterval[0], intervals[i][0]);
        newInterval[1] = Math.max(newInterval[1], intervals[i][1]);
        i++;
    }
    res.add(newInterval);

    while (i < n) res.add(intervals[i++]);
    return res.toArray(new int[res.size()][]);
}
```

---

## 68. Merge Intervals

> Given a list of intervals (possibly overlapping), merge all overlapping intervals.

**Example**: `[[1,3],[2,6],[8,10],[15,18]]` → `[[1,6],[8,10],[15,18]]`

### Optimal — O(n log n) time

```java
public int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[0] - b[0]);

    List<int[]> res = new ArrayList<>();
    for (int[] iv : intervals) {
        if (res.isEmpty() || res.get(res.size() - 1)[1] < iv[0]) {
            res.add(iv);                                      // no overlap
        } else {
            res.get(res.size() - 1)[1] = Math.max(res.get(res.size() - 1)[1], iv[1]);
        }
    }
    return res.toArray(new int[res.size()][]);
}
```

---

## 69. Non-overlapping Intervals

> Given an array of intervals, return the **minimum number to remove** so that the rest are non-overlapping.

**Example**: `[[1,2],[2,3],[3,4],[1,3]]` → `1` (remove `[1,3]`)

### Insight
Equivalent to: find the **maximum number of non-overlapping intervals** we can keep. Classic activity selection.
**Strategy**: sort by **end time**; greedily pick the next interval whose `start ≥ last picked end`.

### Optimal — O(n log n)

```java
public int eraseOverlapIntervals(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[1] - b[1]);            // sort by end
    int kept = 0, lastEnd = Integer.MIN_VALUE;
    for (int[] iv : intervals) {
        if (iv[0] >= lastEnd) {
            kept++;
            lastEnd = iv[1];
        }
    }
    return intervals.length - kept;
}
```

---

## 70. Meeting Rooms

> Given an array of meeting time intervals, determine if a person could **attend all** meetings.

### Optimal — O(n log n)

```java
public boolean canAttendMeetings(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
    for (int i = 1; i < intervals.length; i++) {
        if (intervals[i][0] < intervals[i - 1][1]) return false;
    }
    return true;
}
```

---

## 71. Meeting Rooms II

> Given meeting intervals, return the **minimum number of conference rooms** required.

**Example**: `[[0,30],[5,10],[15,20]]` → `2`

### Optimal A — Min-Heap of End Times, O(n log n)

```java
public int minMeetingRooms(int[][] intervals) {
    if (intervals.length == 0) return 0;
    Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
    PriorityQueue<Integer> heap = new PriorityQueue<>();      // earliest end
    for (int[] iv : intervals) {
        if (!heap.isEmpty() && heap.peek() <= iv[0]) heap.poll();   // reuse a room
        heap.offer(iv[1]);
    }
    return heap.size();
}
```

### Optimal B — Sweep Line / Two Pointers, O(n log n)

```java
public int minMeetingRooms(int[][] intervals) {
    int n = intervals.length;
    int[] starts = new int[n], ends = new int[n];
    for (int i = 0; i < n; i++) { starts[i] = intervals[i][0]; ends[i] = intervals[i][1]; }
    Arrays.sort(starts);
    Arrays.sort(ends);

    int rooms = 0, endPtr = 0;
    for (int i = 0; i < n; i++) {
        if (starts[i] < ends[endPtr]) rooms++;                // need a new room
        else endPtr++;                                        // reuse
    }
    return rooms;
}
```

---

## Topic Summary

| Problem | Sort By | Key Step |
|---------|---------|----------|
| Insert Interval | (already sorted) | 3-phase scan |
| Merge Intervals | start | If `last.end ≥ iv.start`, extend |
| Non-overlapping (min remove) | end | Greedy activity selection |
| Meeting Rooms (boolean) | start | Adjacent-pair overlap check |
| Meeting Rooms II (count) | start | Min-heap of end times **OR** sweep line |
