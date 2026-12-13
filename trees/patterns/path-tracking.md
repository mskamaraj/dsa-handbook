# Pattern 2: Tree Path Tracking

## 1. Pattern

Tree Path Tracking means traversing a tree while maintaining information about the path from the root to the current node. This information could be a running sum, a list of node values, or a condition that needs to be checked when reaching a leaf node.

## 2. Solution – Path Sum

**Problem:** Given a Binary Tree and a target sum, determine whether there is a root-to-leaf path whose node values add up to the target.

**Example:**

```text
          10
         /  \
        5    8
       / \
      2   3
```

**Target Sum:** `17`

**Approach:**
- Subtract the current node's value from the target.
- Continue traversing the left and right subtrees.
- At a leaf node, check whether the remaining sum equals the leaf's value.

**Java Solution:**

```java
boolean hasPathSum(Node root, int target) {
    if (root == null) {
        return false;
    }

    if (root.left == null && root.right == null) {
        return target == root.val;
    }

    int remaining = target - root.val;

    return hasPathSum(root.left, remaining) ||
           hasPathSum(root.right, remaining);
}
```

**Output:** `true` (10 → 5 → 2 = 17)

## 3. Exercises to Practice

1. Given a Binary Tree, print all root-to-leaf paths.
2. Given a Binary Tree, find all root-to-leaf paths whose node values add up to a target sum.
3. Given a Binary Tree, find the maximum root-to-leaf path sum.
4. Given a Binary Tree, count the number of root-to-leaf paths with a given sum.
5. Given a Binary Tree, find the longest root-to-leaf path.
