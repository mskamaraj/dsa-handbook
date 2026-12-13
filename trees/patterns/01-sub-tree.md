# Pattern 1: Subtree-Based Recursion

## 1. Pattern

Subtree-Based Recursion is used when the answer for a node depends on the results from its left and right subtrees. We recursively solve both subtrees and combine their results to calculate the answer for the current node.

## 2. Solution: Maximum Depth of a Binary Tree

**Problem:** Given the root of a Binary Tree, find the maximum depth of the tree.

Consider this example:

```text
          10
         /  \
        20   30
       / \
      40  50
          /
         60
```

**How do we calculate the maximum depth?**

- Node `40` is a leaf, so its depth is `1`.
- Node `60` is a leaf, so its depth is `1`.
- Node `50` has a subtree depth of `1`, so its depth is `2`.
- Node `20` has left depth `1` and right depth `2`, so its depth is `3`.
- Node `30` is a leaf, so its depth is `1`.
- Node `10` has left depth `3` and right depth `1`, so its depth is `4`.

The maximum depth is **4**, following the path `10 → 20 → 50 → 60`.

**Python Solution:**

```python
def max_depth(root: Node) -> int:
    if root is None:
        return 0

    left = max_depth(root.left)
    right = max_depth(root.right)

    return max(left, right) + 1
```

**How does the solution work?**

1. Return `0` when the node is `None`.
2. Recursively calculate the left subtree's depth.
3. Recursively calculate the right subtree's depth.
4. Return the larger depth plus `1` for the current node.

## 3. Exercises to Practice

1. **Minimum Depth:** Find the minimum number of nodes along a path from the root to the nearest leaf.
2. **Count Nodes:** Find the total number of nodes in a Binary Tree.
3. **Sum of Nodes:** Calculate the sum of all node values in a Binary Tree.
4. **Count Leaf Nodes:** Count the number of leaf nodes in a Binary Tree.

## 4. Solutions to Practice Exercises

### 4.1 Count Leaf Nodes

```python
def count_leaf_nodes(root: Node) -> int:
    if root is None:
        return 0

    if root.left is None and root.right is None:
        return 1

    left = count_leaf_nodes(root.left)
    right = count_leaf_nodes(root.right)

    return left + right
```


### 4.2 Count Nodes

```python
def count(root: Node) -> int:
    if root is None:
        return 0

    left = count(root.left)
    right = count(root.right)

    return left + right + 1
```

### 4.3 Sum of Nodes

```python
def sum_of_nodes(root: Node) -> int:
    if root is None:
        return 0

    left = sum_of_nodes(root.left)
    right = sum_of_nodes(root.right)

    return left + right + root.data
```

### 4.4 Minimum Depth

```python
def min_depth(root: Node) -> int:
    if root is None:
        return 0

    if root.left is None and root.right is None:
        return 1

    left = float('inf')
    right = float('inf')

    if root.left is not None:
        left = min_depth(root.left)

    if root.right is not None:
        right = min_depth(root.right)

    return min(left, right) + 1
```
