# Topic 10: Backtracking

## Theory

**Backtracking** = DFS that systematically explores a solution space, undoing choices when they fail (or when they're complete).

### Universal Template

```java
void backtrack(state, choices, result) {
    if (isGoal(state)) {
        result.add(copyOf(state));
        return;
    }
    for (choice : choices) {
        if (!isValid(state, choice)) continue;
        apply(state, choice);              // make
        backtrack(state, choices, result);
        undo(state, choice);               // unmake (key step!)
    }
}
```

### Where Backtracking Wins
- **Generate all** combinations / permutations / subsets
- **Constraint satisfaction**: Sudoku, N-Queens
- **Path finding** with cell visiting (Word Search)

### Pruning
A correct solution must prune aggressively:
- Skip duplicate choices (sort first, then `if (i > start && nums[i] == nums[i-1]) continue;`)
- Stop exploring when the partial solution can't possibly satisfy the goal

---

## 42. Combination Sum

> Given `candidates` (distinct positive ints) and `target`, return all unique combinations whose sum is `target`. Each candidate may be used **unlimited times**.

**Example**: `candidates = [2,3,6,7]`, `target = 7` → `[[2,2,3], [7]]`

### Optimal — Backtracking with `start` index

```java
public List<List<Integer>> combinationSum(int[] candidates, int target) {
    List<List<Integer>> res = new ArrayList<>();
    Arrays.sort(candidates);                          // optional, enables pruning
    backtrack(candidates, target, 0, new ArrayList<>(), res);
    return res;
}

private void backtrack(int[] cand, int target, int start,
                       List<Integer> path, List<List<Integer>> res) {
    if (target == 0) {
        res.add(new ArrayList<>(path));
        return;
    }
    for (int i = start; i < cand.length; i++) {
        if (cand[i] > target) break;                  // pruning (sorted input)
        path.add(cand[i]);
        backtrack(cand, target - cand[i], i, path, res);   // i (not i+1): reuse allowed
        path.remove(path.size() - 1);
    }
}
```

**Why `start` (not 0)?** Avoids permutations like `[2,3,2]` after we already have `[2,2,3]`.

**Complexity**: O(2^t / m) where t = target, m = min candidate (loose bound). Hard to tighten.

---

## 43. Word Search

> Given a 2-D board of letters and a `word`, return `true` if it can be formed by adjacent (4-directional) cells, each used at most once.

### Optimal — Backtracking, O(M × N × 4^L) time

```java
public boolean exist(char[][] board, String word) {
    int m = board.length, n = board[0].length;
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (dfs(board, i, j, word, 0)) return true;
    return false;
}

private boolean dfs(char[][] b, int i, int j, String w, int idx) {
    if (idx == w.length()) return true;
    if (i < 0 || j < 0 || i >= b.length || j >= b[0].length) return false;
    if (b[i][j] != w.charAt(idx)) return false;

    char tmp = b[i][j];
    b[i][j] = '#';                                    // mark visited
    boolean found = dfs(b, i + 1, j, w, idx + 1)
                 || dfs(b, i - 1, j, w, idx + 1)
                 || dfs(b, i, j + 1, w, idx + 1)
                 || dfs(b, i, j - 1, w, idx + 1);
    b[i][j] = tmp;                                    // restore (backtrack!)
    return found;
}
```

**Critical**: restore `b[i][j]` after recursion — this is the "unmake" step.

---

## Topic Summary

| Problem | Backtracking Choice |
|---------|----------------------|
| Combination Sum | At each step pick `cand[i..n-1]`, allow reuse with `i` |
| Word Search | At each cell try 4 neighbors, mark+unmark visited |

### Backtracking Cousins (good to know)

| Problem | Variation |
|---------|-----------|
| **Subsets** | Include or exclude each element |
| **Permutations** | Pick from remaining unused; track `used[]` |
| **N-Queens** | Place a queen per row; track columns/diagonals |
| **Sudoku Solver** | Try 1..9 in empty cells |
| **Palindrome Partitioning** | Cut after each palindromic prefix |
