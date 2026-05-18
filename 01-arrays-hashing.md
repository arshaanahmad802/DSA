# Topic 1: Arrays & Hashing

## Theory

### Array
A contiguous block of memory storing same-type elements. Access by index in **O(1)**.

| Operation | Time |
|-----------|------|
| Access by index | O(1) |
| Search (unsorted) | O(n) |
| Insert/Delete at end | O(1) amortized |
| Insert/Delete at middle | O(n) |

### HashMap (`HashMap<K, V>`) and HashSet (`HashSet<E>`)
Backed by a hash table. Average **O(1)** for `put`, `get`, `remove`, `contains`.
Worst case O(n) when many collisions occur.

```java
Map<Integer, Integer> map = new HashMap<>();
map.put(1, 100);                  // insert
map.get(1);                       // 100
map.containsKey(1);               // true
map.getOrDefault(2, 0);           // 0
map.put(1, map.getOrDefault(1, 0) + 1);  // frequency-counter idiom

Set<Integer> set = new HashSet<>();
set.add(5);
set.contains(5);                  // true
```

### Why Hashing Beats Brute Force
The classic trade: convert an O(n) lookup into O(1) by **trading space for time**.
Almost every "find a pair / triplet / target" problem is solved by hashing or sorting + two pointers.

### Common Patterns
1. **Frequency map** — count occurrences (`map.merge(k, 1, Integer::sum)`)
2. **Seen set** — detect duplicates / visited
3. **Complement lookup** — for `target - num`, ask "have I seen the complement?"
4. **Prefix products / sums** — eliminate inner loop

---

## 1. Two Sum

> Given an array `nums` and an integer `target`, return **indices** of the two numbers that add up to `target`. Each input has exactly one solution; you may not use the same element twice.

**Example**: `nums = [2,7,11,15]`, `target = 9` → `[0,1]`

### Brute Force — O(n²) time, O(1) space
Check every pair.

```java
public int[] twoSum(int[] nums, int target) {
    for (int i = 0; i < nums.length; i++) {
        for (int j = i + 1; j < nums.length; j++) {
            if (nums[i] + nums[j] == target) return new int[]{i, j};
        }
    }
    return new int[]{};
}
```

### Optimal — O(n) time, O(n) space
**Insight**: while scanning, ask "did I already see `target - nums[i]`?" — that's a hash map lookup.

```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (seen.containsKey(complement)) {
            return new int[]{seen.get(complement), i};
        }
        seen.put(nums[i], i);
    }
    return new int[]{};
}
```

**Edge cases**: duplicates (`[3,3], target=6`), negatives.

---

## 2. Best Time to Buy and Sell Stock

> Given prices on consecutive days, find the **max profit** from one buy and one sell. Return 0 if no profit.

**Example**: `[7,1,5,3,6,4]` → `5` (buy at 1, sell at 6)

### Brute Force — O(n²)
Try every (buy, sell) pair.

```java
public int maxProfit(int[] prices) {
    int best = 0;
    for (int i = 0; i < prices.length; i++) {
        for (int j = i + 1; j < prices.length; j++) {
            best = Math.max(best, prices[j] - prices[i]);
        }
    }
    return best;
}
```

### Optimal — O(n) time, O(1) space
**Insight**: track the **minimum price seen so far**; for each day compute `price - minSoFar`.

```java
public int maxProfit(int[] prices) {
    int minPrice = Integer.MAX_VALUE, best = 0;
    for (int p : prices) {
        minPrice = Math.min(minPrice, p);
        best = Math.max(best, p - minPrice);
    }
    return best;
}
```

This is also "Kadane on differences" — see DP section.

---

## 3. Contains Duplicate

> Return `true` if any value appears at least twice.

### Brute Force — O(n²)
Compare every pair.

### Better — O(n log n)
Sort, check adjacent.

### Optimal — O(n) time, O(n) space
**Insight**: a `HashSet` answers "have I seen this before?" in O(1).

```java
public boolean containsDuplicate(int[] nums) {
    Set<Integer> seen = new HashSet<>();
    for (int n : nums) {
        if (!seen.add(n)) return true;   // add returns false if already present
    }
    return false;
}
```

---

## 4. Product of Array Except Self

> Return array `out` where `out[i]` = product of all elements **except** `nums[i]`. **No division** allowed. Solve in **O(n)**.

**Example**: `[1,2,3,4]` → `[24,12,8,6]`

### Brute Force — O(n²)
Two loops; outer picks index, inner multiplies others.

### Optimal — O(n) time, O(1) extra space (output array doesn't count)
**Insight**: `out[i] = (product of left side) * (product of right side)`. Two passes:
1. First pass: store prefix product to the **left** of `i` in `out[i]`.
2. Second pass (right→left): multiply by running suffix product.

```java
public int[] productExceptSelf(int[] nums) {
    int n = nums.length;
    int[] out = new int[n];

    out[0] = 1;
    for (int i = 1; i < n; i++) {
        out[i] = out[i - 1] * nums[i - 1];   // prefix product
    }

    int suffix = 1;
    for (int i = n - 1; i >= 0; i--) {
        out[i] *= suffix;
        suffix *= nums[i];
    }
    return out;
}
```

**Why no division?** Avoids zero-division when the array contains 0.

---

## 5. Maximum Subarray (Kadane's Algorithm)

> Find the contiguous subarray with the **largest sum**.

**Example**: `[-2,1,-3,4,-1,2,1,-5,4]` → `6` (subarray `[4,-1,2,1]`)

### Brute Force — O(n²) or O(n³)
Try every (i, j) pair; sum each.

### Optimal (Kadane's) — O(n) time, O(1) space
**Insight**: at each index, decide whether to **extend** the current subarray or **start fresh** at the current element.

```java
public int maxSubArray(int[] nums) {
    int curr = nums[0], best = nums[0];
    for (int i = 1; i < nums.length; i++) {
        curr = Math.max(nums[i], curr + nums[i]);   // extend or restart
        best = Math.max(best, curr);
    }
    return best;
}
```

**State**: `curr` = max sum of subarray **ending at i**.

---

## 6. Maximum Product Subarray

> Find the contiguous subarray with the **largest product**.

**Example**: `[2,3,-2,4]` → `6`

### Brute Force — O(n²)
Try every subarray, compute product.

### Optimal — O(n)
**Insight**: a negative number can flip min↔max. Track **both** the running max **and** running min.

```java
public int maxProduct(int[] nums) {
    int curMax = nums[0], curMin = nums[0], best = nums[0];
    for (int i = 1; i < nums.length; i++) {
        int n = nums[i];
        int tempMax = Math.max(n, Math.max(curMax * n, curMin * n));
        curMin = Math.min(n, Math.min(curMax * n, curMin * n));
        curMax = tempMax;
        best = Math.max(best, curMax);
    }
    return best;
}
```

---

## 7. Find Minimum in Rotated Sorted Array

> A sorted array was rotated at an unknown pivot (e.g. `[3,4,5,1,2]`). Find the minimum in **O(log n)**.

### Brute Force — O(n)
Linear scan.

### Optimal — O(log n)
**Insight**: in a rotated sorted array, one half is always sorted. The minimum lies in the **unsorted** half (or at the boundary).

Compare `nums[mid]` with `nums[right]`:
- If `nums[mid] > nums[right]` → min is in **right half**, so `left = mid + 1`.
- Else → min is in **left half (including mid)**, so `right = mid`.

```java
public int findMin(int[] nums) {
    int left = 0, right = nums.length - 1;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] > nums[right]) left = mid + 1;
        else right = mid;
    }
    return nums[left];
}
```

**Why compare with `right`, not `left`?** Comparing with `left` fails on a non-rotated array `[1,2,3]`.

---

## 8. Search in Rotated Sorted Array

> Same setup as above. Return the index of `target`, or -1. **O(log n)**.

### Brute Force — O(n)
Linear scan.

### Optimal — O(log n)
**Insight**: at each `mid`, **one half is sorted**. Determine which, then check if `target` lies inside that sorted half. If yes → search there; else → search the other half.

```java
public int search(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;

        if (nums[left] <= nums[mid]) {                     // left half sorted
            if (nums[left] <= target && target < nums[mid]) right = mid - 1;
            else left = mid + 1;
        } else {                                           // right half sorted
            if (nums[mid] < target && target <= nums[right]) left = mid + 1;
            else right = mid - 1;
        }
    }
    return -1;
}
```

**Trap**: the equality `nums[left] <= nums[mid]` matters when `left == mid` (single element).

---

## Topic Summary

| Problem | Key Trick |
|---------|-----------|
| Two Sum | Complement in HashMap |
| Best Time to Buy/Sell | Track min so far |
| Contains Duplicate | HashSet |
| Product Except Self | Prefix × Suffix |
| Maximum Subarray | Kadane: extend or restart |
| Max Product Subarray | Track both max & min (negatives) |
| Find Min in Rotated | Binary search vs `right` |
| Search Rotated | Identify sorted half each iteration |
