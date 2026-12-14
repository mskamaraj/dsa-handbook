# Pattern 2: Tree Path Tracking

## 1. Pattern

Tree Path Tracking is used when we need to pass information from a parent node to its child nodes while traversing the tree. For example, while finding root-to-leaf paths, we keep track of the nodes visited along the way and print the path when we reach a leaf node.

## 2. Solution: Print All Root-to-Leaf Paths

**Problem:** Given the root of a Binary Tree, print all paths from the root node to every leaf node.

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
- Move to node `2`. Since it is a leaf, print the path `10 → 5 → 2`.
- Backtrack to node `5` and explore node `3`.
- Since `3` is a leaf, print the path `10 → 5 → 3`.
- Backtrack to node `10` and explore node `8`.
- Since `8` is a leaf, print the path `10 → 8`.

**Output:**

```text
10 → 5 → 2
10 → 5 → 3
10 → 8
```

**Python Solution:**

```java
private void rootToLeaf(Node node, Stack<Integer> path, List<List<Integer>> result) {

    if (node == null) {
        return;
    }

    path.push(node.data);

    if (node.left == null && node.right == null) {
        result.add(new ArrayList<>(path));
    }

    rootToLeaf(node.left, path, result);
    rootToLeaf(node.right, path, result);

    path.pop();
}
```

**How does the solution work?**

1. Add the current node's value to the path.
2. If the node is a leaf, print the path.
3. Otherwise, traverse the left and right children.
4. Remove the current node from the path before returning (backtracking).

## 3. Exercises to Practice

1. **Path Sum:** Check whether a root-to-leaf path exists with a given sum.
2. **All Path Sum:** Find all root-to-leaf paths whose values add up to a target sum.
3. **Maximum Path Sum:** Find the maximum sum among all root-to-leaf paths.
4. **Count Paths:** Count the number of root-to-leaf paths.
5. **Longest Path:** Find the longest root-to-leaf path.

## 4. Solutions to Practice Exercises

Solutions will be added here as the exercises are covered.
