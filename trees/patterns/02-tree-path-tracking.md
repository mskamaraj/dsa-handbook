# Pattern 2: Tree Path Tracking

## 1. Pattern

Tree Path Tracking is used when we need to pass information from a parent node to its child nodes while traversing the tree. For example, while finding root-to-leaf paths, we keep track of the nodes visited along the way and save the path when we reach a leaf node.

## 2. Solution: Print All Root-to-Leaf Paths

**Problem:** Given the root of a Binary Tree, return all paths from the root node to every leaf node.

Consider this example:

```text
          10
         /  \
        5    8
       / \
      2   3
```

**How do we find the paths?**

- Start at node `10` and add it to the path.
- Move to node `5` and add it to the path.
- Move to node `2`. It is a leaf, so save the path `10 → 5 → 2`.
- Go back to node `5` and explore node `3`. Save `10 → 5 → 3`.
- Go back to node `10` and explore node `8`. Save `10 → 8`.

**Output:**

```text
[10, 5, 2]
[10, 5, 3]
[10, 8]
```

**Java Solution:**

```java
public List<List<Integer>> rootToLeaf(Node root) {
    List<List<Integer>> result = new ArrayList<>();
    Stack<Integer> path = new Stack<>();

    traversal(root, path, result);

    return result;
}

private void traversal(Node node, Stack<Integer> path,
                       List<List<Integer>> result) {
    if (node == null) {
        return;
    }

    path.push(node.data);

    if (node.left == null && node.right == null) {
        result.add(new ArrayList<>(path));
    }

    traversal(node.left, path, result);
    traversal(node.right, path, result);

    path.pop();
}
```

**How does the solution work?**

1. Add the current node to the path using `push()`.
2. If the node is a leaf, save a copy of the path.
3. Explore the left and right children.
4. Remove the current node using `pop()` before returning. This is called **backtracking**.

## 3. Exercises to Practice

1. **Path Sum:** Check whether a root-to-leaf path exists with a given sum.
2. **All Path Sum:** Find all root-to-leaf paths whose values add up to a target sum.
3. **Maximum Root-to-Leaf Sum:** Find the maximum sum among all root-to-leaf paths.
4. **Count Paths with Target Sum:** Count the root-to-leaf paths whose values add up to a given target.
5. **Longest Root-to-Leaf Path:** Find the longest path from the root to any leaf.

## 4. Solutions to Practice Exercises

### 4.1 Path Sum

```java
public boolean hasPathSum(Node root, int target) {
    if (root == null) {
        return false;
    }

    if (root.left == null && root.right == null) {
        return target == root.data;
    }

    int remaining = target - root.data;

    return hasPathSum(root.left, remaining)
        || hasPathSum(root.right, remaining);
}
```

### 4.2 All Path Sum

```java
public List<List<Integer>> pathSum(Node root, int target) {
    List<List<Integer>> result = new ArrayList<>();
    findPathSums(root, target, new ArrayList<>(), result);
    return result;
}

private void findPathSums(Node node, int remaining,
                          List<Integer> path,
                          List<List<Integer>> result) {
    if (node == null) {
        return;
    }

    path.add(node.data);
    remaining -= node.data;

    if (node.left == null && node.right == null && remaining == 0) {
        result.add(new ArrayList<>(path));
    } else {
        findPathSums(node.left, remaining, path, result);
        findPathSums(node.right, remaining, path, result);
    }

    path.remove(path.size() - 1);
}
```

### 4.3 Maximum Root-to-Leaf Sum

```java
public int maxRootToLeafSum(Node root) {
    if (root == null) {
        return Integer.MIN_VALUE;
    }

    if (root.left == null && root.right == null) {
        return root.data;
    }

    return root.data + Math.max(
        maxRootToLeafSum(root.left),
        maxRootToLeafSum(root.right)
    );
}
```

### 4.4 Count Paths with Target Sum

```java
public int countPathSum(Node root, int target) {
    if (root == null) {
        return 0;
    }

    if (root.left == null && root.right == null) {
        return target == root.data ? 1 : 0;
    }

    int remaining = target - root.data;

    return countPathSum(root.left, remaining)
         + countPathSum(root.right, remaining);
}
```

### 4.5 Longest Root-to-Leaf Path

```java
public List<Integer> longestRootToLeafPath(Node root) {
    if (root == null) {
        return new ArrayList<>();
    }

    List<Integer> left = longestRootToLeafPath(root.left);
    List<Integer> right = longestRootToLeafPath(root.right);

    List<Integer> longest = left.size() >= right.size() ? left : right;
    longest.add(0, root.data);

    return longest;
}
```
