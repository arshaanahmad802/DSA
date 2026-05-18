# Topic 6: Linked List

## Theory

A **Linked List** is a chain of nodes; each node holds a value and a `next` pointer (and optionally `prev`).

### Standard Node (used by LeetCode)

```java
public class ListNode {
    int val;
    ListNode next;
    ListNode() {}
    ListNode(int val) { this.val = val; }
    ListNode(int val, ListNode next) { this.val = val; this.next = next; }
}
```

### Strengths vs. Arrays
| | Array | Linked List |
|---|---|---|
| Random access | O(1) | O(n) |
| Insert at head | O(n) | O(1) |
| Insert in middle (with reference) | O(n) | O(1) |
| Cache locality | Excellent | Poor |

### Three Tricks That Solve 80% of LL Problems
1. **Dummy / sentinel head** — avoid special-casing the head when it might change.
2. **Two pointers (slow & fast)** — cycle detection, finding the middle, kth-from-end.
3. **In-place reversal** — uses `prev`, `curr`, `next`.

### In-place Reversal Idiom

```java
ListNode prev = null, curr = head;
while (curr != null) {
    ListNode next = curr.next;
    curr.next = prev;
    prev = curr;
    curr = next;
}
return prev;   // new head
```

---

## 20. Reverse a Linked List

> Reverse the list and return the new head.

### Brute Force / Easier — O(n) time, O(n) space
Push values to a stack, then build a new list.

### Optimal — O(n) time, O(1) space (Iterative)

```java
public ListNode reverseList(ListNode head) {
    ListNode prev = null, curr = head;
    while (curr != null) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```

### Recursive — O(n) time, O(n) stack

```java
public ListNode reverseList(ListNode head) {
    if (head == null || head.next == null) return head;
    ListNode newHead = reverseList(head.next);
    head.next.next = head;
    head.next = null;
    return newHead;
}
```

---

## 21. Detect Cycle in a Linked List

> Return `true` if a cycle exists.

### Brute Force — O(n) time, O(n) space
Walk and store visited nodes in a `HashSet`.

```java
public boolean hasCycle(ListNode head) {
    Set<ListNode> seen = new HashSet<>();
    while (head != null) {
        if (!seen.add(head)) return true;
        head = head.next;
    }
    return false;
}
```

### Optimal — O(n) time, O(1) space (Floyd's Tortoise & Hare)
**Insight**: a slow pointer (1 step) and fast pointer (2 steps) will meet inside any cycle. If no cycle, fast hits `null`.

```java
public boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```

**Bonus** (Linked List Cycle II — find the **start** of the cycle): after meeting, reset one pointer to `head`; move both one step at a time; they meet at the cycle start.

---

## 22. Merge Two Sorted Lists

> Merge two sorted lists `l1` and `l2` into one sorted list.

### Optimal — O(n + m) time, O(1) space (Iterative with dummy)

```java
public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(-1), tail = dummy;
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) { tail.next = l1; l1 = l1.next; }
        else                  { tail.next = l2; l2 = l2.next; }
        tail = tail.next;
    }
    tail.next = (l1 != null) ? l1 : l2;
    return dummy.next;
}
```

### Recursive — O(n + m) time, O(n + m) stack

```java
public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
    if (l1 == null) return l2;
    if (l2 == null) return l1;
    if (l1.val <= l2.val) { l1.next = mergeTwoLists(l1.next, l2); return l1; }
    else                  { l2.next = mergeTwoLists(l1, l2.next); return l2; }
}
```

---

## 23. Merge K Sorted Lists

> Given `k` sorted lists, merge them into one sorted list.

### Brute Force — O(N log N), O(N) space
Collect all values, sort, build a new list. (`N = total nodes`)

### Better — O(kN) time
Repeatedly merge two at a time (`l1 ⊕ l2`, then ⊕ l3, etc.).

### Optimal A — O(N log k) time, O(k) space (Min-Heap)
**Insight**: at each step, the smallest remaining head among `k` lists is the next node. A heap gives that in O(log k).

```java
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>((a, b) -> a.val - b.val);
    for (ListNode l : lists) if (l != null) pq.offer(l);

    ListNode dummy = new ListNode(-1), tail = dummy;
    while (!pq.isEmpty()) {
        ListNode smallest = pq.poll();
        tail.next = smallest;
        tail = tail.next;
        if (smallest.next != null) pq.offer(smallest.next);
    }
    return dummy.next;
}
```

### Optimal B — O(N log k) time, O(1) space (Divide & Conquer)
Pair-merge lists like merge-sort.

```java
public ListNode mergeKLists(ListNode[] lists) {
    if (lists == null || lists.length == 0) return null;
    int interval = 1, n = lists.length;
    while (interval < n) {
        for (int i = 0; i + interval < n; i += interval * 2) {
            lists[i] = mergeTwoLists(lists[i], lists[i + interval]);
        }
        interval *= 2;
    }
    return lists[0];
}
```

---

## 24. Remove Nth Node From End of List

> Remove the n-th node from the end and return the head.

### Brute Force — Two passes
Pass 1: count length L. Pass 2: walk `L - n` steps, unlink.

### Optimal — One pass, O(n) time, O(1) space
**Insight**: place two pointers `fast` and `slow` with a **gap of n** between them. Move both until `fast` reaches the end; `slow` now points to the node **before** the one to remove. Use a dummy to handle removing the head.

```java
public ListNode removeNthFromEnd(ListNode head, int n) {
    ListNode dummy = new ListNode(0, head);
    ListNode fast = dummy, slow = dummy;

    for (int i = 0; i < n; i++) fast = fast.next;     // advance fast by n
    while (fast.next != null) { fast = fast.next; slow = slow.next; }

    slow.next = slow.next.next;                        // unlink
    return dummy.next;
}
```

---

## 25. Reorder List

> Given `L0 → L1 → … → Ln-1`, reorder to `L0 → Ln-1 → L1 → Ln-2 → L2 → Ln-3 → …`. Modify in-place.

**Example**: `1→2→3→4→5` → `1→5→2→4→3`

### Brute Force — O(n) time, O(n) space
Store nodes in an array; build new pointers using two indices from both ends.

### Optimal — O(n) time, O(1) space (3-step recipe)
1. **Find middle** (slow/fast).
2. **Reverse second half**.
3. **Merge** two halves alternately.

```java
public void reorderList(ListNode head) {
    if (head == null || head.next == null) return;

    ListNode slow = head, fast = head;
    while (fast.next != null && fast.next.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }

    ListNode prev = null, curr = slow.next;
    slow.next = null;
    while (curr != null) {
        ListNode tmp = curr.next;
        curr.next = prev;
        prev = curr;
        curr = tmp;
    }

    ListNode first = head, second = prev;
    while (second != null) {
        ListNode t1 = first.next, t2 = second.next;
        first.next = second;
        second.next = t1;
        first = t1;
        second = t2;
    }
}
```

---

## Topic Summary

| Problem | Trick |
|---------|-------|
| Reverse Linked List | `prev / curr / next` rewire |
| Detect Cycle | Floyd's slow/fast |
| Merge Two Sorted | Dummy head + tail pointer |
| Merge K Sorted | Min-heap or divide & conquer |
| Remove Nth From End | Two pointers with n-gap |
| Reorder List | Find middle → reverse second half → merge |
