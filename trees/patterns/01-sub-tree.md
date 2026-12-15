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

**Java Solution:**

```java
public int maxDepth(Node root) {
    if (root == null) {
        return 0;
    }

    int left = maxDepth(root.left);
    int right = maxDepth(root.right);

    return Math.max(left, right) + 1;
}
```

**How does the solution work?**

1. Return `0` when the node is `null`.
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

```java
public int countLeafNodes(Node root) {
    if (root == null) {
        return 0;
    }

    if (root.left == null && root.right == null) {
        return 1;
    }

    int left = countLeafNodes(root.left);
    int right = countLeafNodes(root.right);

    return left + right;
}
```

### 4.2 Count Nodes

```java
public int count(Node root) {
    if (root == null) {
        return 0;
    }

    int left = count(root.left);
    int right = count(root.right);

    return left + right + 1;
}
```

### 4.3 Sum of Nodes

```java
public int sumOfNodes(Node root) {
    if (root == null) {
        return 0;
    }

    int left = sumOfNodes(root.left);
    int right = sumOfNodes(root.right);

    return left + right + root.data;
}
```

### 4.4 Minimum Depth

```java
public int minDepth(Node root) {
    if (root == null) {
        return 0;
    }

    if (root.left == null && root.right == null) {
        return 1;
    }

    int left = Integer.MAX_VALUE;
    int right = Integer.MAX_VALUE;

    if (root.left != null) {
        left = minDepth(root.left);
    }

    if (root.right != null) {
        right = minDepth(root.right);
    }

    return Math.min(left, right) + 1;
}
```

## 5. Additional Problems to Practice from geeksforgeeks
1. **Transform to Sum Tree** - https://www.geeksforgeeks.org/problems/transform-to-sum-tree/1?source=explore
2. **Height of Spiral Tree** - https://www.geeksforgeeks.org/problems/height-of-spiral-tree/1?source=explore
3. **Tilt of Binary Tree** - https://www.geeksforgeeks.org/problems/tilt-of-binary-tree/1?source=explore

