# Pattern 2: Tree Path Tracking

## 1. Pattern

Tree Path Tracking is used when a problem requires maintaining information about the path from the root to the current node. We carry information such as a running sum or a list of node values while traversing the tree, and use it to check conditions at leaf nodes or along a path.

## 2. Solution: Path Sum

**Problem:** Given the root of a Binary Tree and a target sum, determine whether there is a root-to-leaf path whose node values add up to the target sum.

Consider this example:

```text
          10
         /  \
        5    8
       / \
      2   3
```

**Target Sum:** `17`

**How do we solve this problem?**

- Start at the root node `10`.
- Subtract `10` from the target sum. Remaining sum is `7`.
- Move to the left child `5`. Remaining sum is `2`.
- Move to the left child `2`.
- Since `2` is a leaf node and the remaining sum is `2`, we found a valid path.

The path is **10 → 5 → 2**, and its sum is **17**.

**Python Solution:**

```python
def has_path_sum(root: Node, target: int) -> bool:

    if root is None:
        return False

    if root.left is None and root.right is None:
        return target == root.data

    remaining = target - root.data

    return (
        has_path_sum(root.left, remaining)
        or has_path_sum(root.right, remaining)
    )
```

**How does the solution work?**

1. Return `False` if the node is `None`.
2. At a leaf node, check whether its value matches the remaining target.
3. Subtract the current node's value from the target.
4. Recursively check the left and right subtrees.
5. Return `True` if either subtree contains a valid path.

## 3. Exercises to Practice

1. **Print Root-to-Leaf Paths:** Print all paths from the root to every leaf node.
2. **All Path Sum:** Find all root-to-leaf paths whose node values add up to a given target sum.
3. **Maximum Path Sum:** Find the maximum sum among all root-to-leaf paths.
4. **Count Path Sum:** Count the number of root-to-leaf paths whose values add up to a given target.
5. **Longest Root-to-Leaf Path:** Find the longest path from the root to any leaf node.

## 4. Solutions to Practice Exercises

Solutions will be added here as the exercises are covered.
