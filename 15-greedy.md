# Topic 15: Greedy

## Theory

A **Greedy** algorithm makes the **locally optimal choice** at each step, hoping it leads to a globally optimal solution.

### When Greedy Works
A problem must satisfy:
1. **Greedy choice property**: a global optimum can be reached by making local optimum choices.
2. **Optimal substructure**: optimal solution contains optimal solutions to subproblems.

If both hold → greedy is correct **and** usually faster than DP.
If only #2 holds → use DP.

### Proof Techniques
- **Exchange argument**: assume an optimal solution differs from the greedy one; show you can swap to match greedy without losing optimality.
- **Induction**: greedy invariant maintained at each step.

### Greedy ≠ DP
Many problems look greedy but require DP (e.g., **Coin Change** with `coins = [1, 3, 4]`, `amount = 6`: greedy picks `4 + 1 + 1 = 3 coins`, but optimal is `3 + 3 = 2 coins`).

---

## 65. Maximum Subarray (Greedy View — Kadane's)

> Find the contiguous subarray with the largest sum.

(See also Topic 1 #5; included here under the **greedy lens**.)

### Greedy Insight
At each index, ask: "Does the current running sum **help** me?" If `runningSum < 0`, throw it away — start a new subarray at the next element. That's the local greedy choice; it's also globally optimal because a subarray with a negative prefix can never be optimal (drop the prefix → larger sum).

```java
public int maxSubArray(int[] nums) {
    int curr = 0, best = Integer.MIN_VALUE;
    for (int n : nums) {
        curr = Math.max(n, curr + n);    // greedy: extend or restart
        best = Math.max(best, curr);
    }
    return best;
}
```

---

## 66. Jump Game II

> `nums[i]` = max jump length from `i`. Return the **minimum number of jumps** to reach the last index. Assume reachable.

**Example**: `[2, 3, 1, 1, 4]` → `2` (`0 → 1 → 4`)

### Brute Force — O(n²) BFS / DP
`dp[i]` = min jumps to reach `i`. For each `i`, look back over `j < i` with `j + nums[j] ≥ i`.

### Optimal — O(n) Greedy ("BFS levels")
**Insight**: think of it as BFS over "jump levels". The current level can reach `[currentEnd]`. Within that range, find the **farthest** index reachable; that's the boundary of the next level.

```java
public int jump(int[] nums) {
    int jumps = 0, currentEnd = 0, farthest = 0;
    for (int i = 0; i < nums.length - 1; i++) {       // up to second-last
        farthest = Math.max(farthest, i + nums[i]);
        if (i == currentEnd) {                         // exhausted current level
            jumps++;
            currentEnd = farthest;
        }
    }
    return jumps;
}
```

**Why we stop at `n - 2`?** Once you can reach the last index, you don't need another jump — the loop's last increment of `currentEnd` past `n-1` is unnecessary.

---

## Topic Summary

| Problem | Greedy Choice |
|---------|---------------|
| Max Subarray | Drop running sum if it goes negative |
| Jump Game II | At each level, jump to the farthest reachable index |

### Classic Greedy Problems (worth knowing)

| Problem | Greedy Strategy |
|---------|------------------|
| **Activity Selection** | Sort by end time; pick earliest-ending compatible activity |
| **Fractional Knapsack** | Sort by `value/weight` descending |
| **Huffman Coding** | Repeatedly merge two least-frequent symbols |
| **Gas Station** (LC 134) | If total gas ≥ total cost, the answer exists; reset start when running out |
| **Task Scheduler** | Use most frequent first, fill cooldowns |
