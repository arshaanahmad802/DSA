# Topic 7: Trees

## Theory

A **Tree** is a connected acyclic graph. A **Binary Tree** has at most 2 children per node.
A **Binary Search Tree (BST)** maintains: `left subtree < node < right subtree`.

### Standard Node

```java
public class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode() {}
    TreeNode(int val) { this.val = val; }
    TreeNode(int val, TreeNode left, TreeNode right) {
        this.val = val; this.left = left; this.right = right;
    }
}
```

### Traversals

| Order | Visit Sequence | Use |
|-------|----------------|-----|
| **Pre-order** | Node, Left, Right | Copy/clone tree, serialize |
| **In-order** | Left, Node, Right | BST → sorted output |
| **Post-order** | Left, Right, Node | Delete tree, post-processing |
| **Level-order (BFS)** | Layer by layer | Shortest path, level grouping |

### DFS vs BFS
- **DFS**: recursion or `Deque` stack. Memory = tree height.
- **BFS**: `Queue<TreeNode>` (`new ArrayDeque<>()`). Memory = max width.

### BFS Template

```java
Queue<TreeNode> q = new ArrayDeque<>();
q.offer(root);
while (!q.isEmpty()) {
    int size = q.size();
    for (int i = 0; i < size; i++) {
        TreeNode node = q.poll();
        // process node
        if (node.left != null) q.offer(node.left);
        if (node.right != null) q.offer(node.right);
    }
}
```

### BST Property
For every node: all keys in left subtree < node.val < all keys in right subtree.
**Consequence**: in-order traversal of a BST yields a strictly sorted sequence.

---

## 26. Maximum Depth of Binary Tree

> Return the depth (longest root-to-leaf path).

### Optimal — DFS, O(n) time

```java
public int maxDepth(TreeNode root) {
    if (root == null) return 0;
    return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
}
```

### BFS Variant
Level-order traversal, count levels.

```java
public int maxDepth(TreeNode root) {
    if (root == null) return 0;
    Queue<TreeNode> q = new ArrayDeque<>();
    q.offer(root);
    int depth = 0;
    while (!q.isEmpty()) {
        int sz = q.size();
        for (int i = 0; i < sz; i++) {
            TreeNode n = q.poll();
            if (n.left != null) q.offer(n.left);
            if (n.right != null) q.offer(n.right);
        }
        depth++;
    }
    return depth;
}
```

---

## 27. Same Tree

> Return `true` if two trees have the same structure and same values.

### Optimal — O(n)

```java
public boolean isSameTree(TreeNode p, TreeNode q) {
    if (p == null && q == null) return true;
    if (p == null || q == null) return false;
    return p.val == q.val
        && isSameTree(p.left, q.left)
        && isSameTree(p.right, q.right);
}
```

---

## 28. Invert / Flip Binary Tree

> Swap left and right children for every node.

### Optimal — O(n)

```java
public TreeNode invertTree(TreeNode root) {
    if (root == null) return null;
    TreeNode left = invertTree(root.left);
    TreeNode right = invertTree(root.right);
    root.left = right;
    root.right = left;
    return root;
}
```

---

## 29. Binary Tree Maximum Path Sum

> A "path" can start and end at **any** nodes (not necessarily root or leaf), going through parent. Return the max sum of any path.

**Example**: `[-10, 9, 20, null, null, 15, 7]` → `42` (15 → 20 → 7)

### Insight
For each node, the **best path that includes the node** can either:
- Continue **upward** (one branch only): `node.val + max(0, leftGain) ` or  `+ max(0, rightGain)`
- Be a **complete path** that bends at this node: `node.val + leftGain + rightGain`

We update a global `best` with the bending case but **return** only the upward (extendable) case.

### Optimal — O(n)

```java
class Solution {
    private int best = Integer.MIN_VALUE;

    public int maxPathSum(TreeNode root) {
        gain(root);
        return best;
    }

    private int gain(TreeNode node) {
        if (node == null) return 0;
        int left = Math.max(0, gain(node.left));
        int right = Math.max(0, gain(node.right));
        best = Math.max(best, node.val + left + right);
        return node.val + Math.max(left, right);
    }
}
```

`Math.max(0, ...)` discards negative subtrees (we wouldn't include them).

---

## 30. Binary Tree Level Order Traversal

> Return values level-by-level: `[[root], [level1...], [level2...], ...]`.

### Optimal — BFS, O(n)

```java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;
    Queue<TreeNode> q = new ArrayDeque<>();
    q.offer(root);
    while (!q.isEmpty()) {
        int sz = q.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < sz; i++) {
            TreeNode n = q.poll();
            level.add(n.val);
            if (n.left != null) q.offer(n.left);
            if (n.right != null) q.offer(n.right);
        }
        res.add(level);
    }
    return res;
}
```

---

## 31. Serialize and Deserialize Binary Tree

> Convert a tree to a string and back. Output format is your choice.

### Optimal — Pre-order with `null` markers, O(n)

```java
public class Codec {
    private static final String NULL = "#";
    private static final String SEP = ",";

    public String serialize(TreeNode root) {
        StringBuilder sb = new StringBuilder();
        serHelper(root, sb);
        return sb.toString();
    }

    private void serHelper(TreeNode node, StringBuilder sb) {
        if (node == null) { sb.append(NULL).append(SEP); return; }
        sb.append(node.val).append(SEP);
        serHelper(node.left, sb);
        serHelper(node.right, sb);
    }

    public TreeNode deserialize(String data) {
        Deque<String> tokens = new ArrayDeque<>(Arrays.asList(data.split(SEP)));
        return desHelper(tokens);
    }

    private TreeNode desHelper(Deque<String> tokens) {
        String t = tokens.poll();
        if (NULL.equals(t)) return null;
        TreeNode node = new TreeNode(Integer.parseInt(t));
        node.left = desHelper(tokens);
        node.right = desHelper(tokens);
        return node;
    }
}
```

---

## 32. Subtree of Another Tree

> Return `true` if `subRoot` is a subtree of `root` (matching structure and values).

### Brute Force — O(m × n)
At every node of `root`, check if it equals `subRoot`.

```java
public boolean isSubtree(TreeNode root, TreeNode sub) {
    if (root == null) return false;
    if (isSameTree(root, sub)) return true;
    return isSubtree(root.left, sub) || isSubtree(root.right, sub);
}

private boolean isSameTree(TreeNode a, TreeNode b) {
    if (a == null && b == null) return true;
    if (a == null || b == null) return false;
    return a.val == b.val && isSameTree(a.left, b.left) && isSameTree(a.right, b.right);
}
```

### Optimal — O(m + n) using Tree Hashing / String Match
Serialize both trees with **null markers** and check substring containment. (Use `KMP` for true linear time.)

```java
public boolean isSubtree(TreeNode root, TreeNode sub) {
    return serialize(root).contains(serialize(sub));
}

private String serialize(TreeNode node) {
    if (node == null) return "#";
    return "^" + node.val + "," + serialize(node.left) + "," + serialize(node.right);
}
```

The `^` prefix prevents false matches like `12` matching `2`.

---

## 33. Construct Binary Tree from Preorder and Inorder Traversal

### Insight
- **Preorder[0]** is the root.
- Find that root in **inorder** → everything to its left is the left subtree, right is the right subtree.
- Recurse.

### Optimal — O(n) with HashMap of inorder indices

```java
class Solution {
    private int preIdx = 0;
    private Map<Integer, Integer> inIndex = new HashMap<>();
    private int[] preorder;

    public TreeNode buildTree(int[] preorder, int[] inorder) {
        this.preorder = preorder;
        for (int i = 0; i < inorder.length; i++) inIndex.put(inorder[i], i);
        return build(0, inorder.length - 1);
    }

    private TreeNode build(int inLeft, int inRight) {
        if (inLeft > inRight) return null;
        int rootVal = preorder[preIdx++];
        TreeNode root = new TreeNode(rootVal);
        int mid = inIndex.get(rootVal);
        root.left = build(inLeft, mid - 1);
        root.right = build(mid + 1, inRight);
        return root;
    }
}
```

---

## 34. Validate Binary Search Tree

> Return `true` iff the tree is a valid BST.

### Wrong Approach
Checking only `node.left.val < node.val < node.right.val` is **insufficient** — a left descendant might still be larger than `node`. Each node has bounds inherited from ancestors.

### Optimal — Pass Bounds, O(n)

```java
public boolean isValidBST(TreeNode root) {
    return validate(root, null, null);
}

private boolean validate(TreeNode node, Integer min, Integer max) {
    if (node == null) return true;
    if (min != null && node.val <= min) return false;
    if (max != null && node.val >= max) return false;
    return validate(node.left, min, node.val)
        && validate(node.right, node.val, max);
}
```

### Alternate — In-order traversal
In-order of a valid BST is strictly increasing.

---

## 35. Kth Smallest Element in a BST

### Brute Force — O(n) time, O(n) space
Full in-order traversal into a list, return `list.get(k - 1)`.

### Optimal — O(h + k) time, O(h) space (early-stopping in-order)

```java
public int kthSmallest(TreeNode root, int k) {
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode curr = root;
    while (curr != null || !stack.isEmpty()) {
        while (curr != null) { stack.push(curr); curr = curr.left; }
        curr = stack.pop();
        if (--k == 0) return curr.val;
        curr = curr.right;
    }
    return -1;   // unreachable per problem constraints
}
```

---

## 36. Lowest Common Ancestor of a BST

### Insight
Walk down from root:
- If both `p` and `q` are **smaller** than `root.val` → LCA is in left subtree.
- If both are **larger** → right subtree.
- Otherwise (split point) → `root` is the LCA.

### Optimal — O(h) time, O(1) space

```java
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    while (root != null) {
        if (p.val < root.val && q.val < root.val)      root = root.left;
        else if (p.val > root.val && q.val > root.val) root = root.right;
        else return root;
    }
    return null;
}
```

---

## Topic Summary

| Problem | Trick |
|---------|-------|
| Maximum Depth | `1 + max(left, right)` |
| Same Tree | Recursive structural compare |
| Invert Tree | Swap children recursively |
| Max Path Sum | DFS returning best **upward** branch; update global with **bend** |
| Level Order | BFS with size-of-level batching |
| Serialize/Deserialize | Pre-order with `null` markers |
| Subtree of Another | Recurse + sameTree, or serialize + substring |
| Build from Pre+In | Preorder picks root; inorder splits subtrees |
| Validate BST | Pass `(min, max)` bounds, **not** just children |
| Kth Smallest in BST | In-order, stop at k |
| LCA of BST | Walk down using BST property |
