# Pattern 6: Lowest Common Ancestor (LCA)

## 1. Pattern

The Lowest Common Ancestor pattern is used when we need to find the lowest node that is an ancestor of two given nodes. We search the left and right subtrees to find the target nodes and use the results to identify their common ancestor.

## 2. Solution: Lowest Common Ancestor in a Binary Tree

**Problem:** Given a Binary Tree and two nodes, find their lowest common ancestor. Assume both nodes exist in the tree.

Consider this example:

```text
          10
         /  \
        5    15
       / \
      3   7
```

**Find the LCA of:** `3` and `7`

- Start at node `10`.
- Search the left subtree and find node `3` and node `7` in different branches.
- Their lowest common ancestor is node `5`.

**Output:** `5`

**Java Solution:**

```java
public Node lowestCommonAncestor(Node root, Node p, Node q) {
    if (root == null || root == p || root == q) {
        return root;
    }

    Node left = lowestCommonAncestor(root.left, p, q);
    Node right = lowestCommonAncestor(root.right, p, q);

    if (left != null && right != null) {
        return root;
    }

    return left != null ? left : right;
}
```

**How does the solution work?**

1. If the current node is `null` or matches either target, return it.
2. Search the left subtree.
3. Search the right subtree.
4. If both searches find a target, the current node is the LCA.
5. Otherwise, return the result found in either subtree.

## 3. Exercises to Practice

1. **LCA in a BST:** Find the lowest common ancestor of two nodes in a BST.
2. **Distance Between Nodes:** Find the number of edges on the path between two given nodes.
3. **Node Distance from Root:** Find the number of edges between the root and a given node.
4. **Path Between Two Nodes:** Return the path connecting two given nodes.
5. **LCA of Deepest Leaves:** Find the lowest common ancestor of all deepest leaf nodes.

## 4. Solutions to Practice Exercises

### 4.1 LCA in a BST

```java
public Node lowestCommonAncestorBST(Node root, Node p, Node q) {
    while (root != null) {
        if (p.data < root.data && q.data < root.data) {
            root = root.left;
        } else if (p.data > root.data && q.data > root.data) {
            root = root.right;
        } else {
            return root;
        }
    }

    return null;
}
```

### 4.2 Distance Between Nodes

```java
public int distanceBetweenNodes(Node root, Node p, Node q) {
    Node lca = lowestCommonAncestor(root, p, q);
    return distanceFrom(lca, p, 0) + distanceFrom(lca, q, 0);
}

private int distanceFrom(Node node, Node target, int distance) {
    if (node == null) return -1;
    if (node == target) return distance;

    int left = distanceFrom(node.left, target, distance + 1);
    if (left != -1) return left;

    return distanceFrom(node.right, target, distance + 1);
}
```

### 4.3 Node Distance from Root

```java
public int distanceFromRoot(Node root, Node target) {
    return distanceFrom(root, target, 0);
}

private int distanceFrom(Node node, Node target, int distance) {
    if (node == null) return -1;
    if (node == target) return distance;

    int left = distanceFrom(node.left, target, distance + 1);
    if (left != -1) return left;

    return distanceFrom(node.right, target, distance + 1);
}
```

### 4.4 Path Between Two Nodes

```java
public List<Integer> pathBetweenNodes(Node root, Node p, Node q) {
    Node lca = lowestCommonAncestor(root, p, q);

    List<Integer> first = new ArrayList<>();
    List<Integer> second = new ArrayList<>();

    findPath(lca, p, first);
    findPath(lca, q, second);

    Collections.reverse(first);
    second.remove(0);
    first.addAll(second);

    return first;
}

private boolean findPath(Node node, Node target, List<Integer> path) {
    if (node == null) return false;

    path.add(node.data);

    if (node == target) return true;

    if (findPath(node.left, target, path)
            || findPath(node.right, target, path)) {
        return true;
    }

    path.remove(path.size() - 1);
    return false;
}
```

### 4.5 LCA of Deepest Leaves

```java
public Node lcaDeepestLeaves(Node root) {
    return deepest(root).node;
}

private Result deepest(Node node) {
    if (node == null) {
        return new Result(null, 0);
    }

    Result left = deepest(node.left);
    Result right = deepest(node.right);

    if (left.depth > right.depth) {
        return new Result(left.node, left.depth + 1);
    }

    if (right.depth > left.depth) {
        return new Result(right.node, right.depth + 1);
    }

    return new Result(node, left.depth + 1);
}

private static class Result {
    Node node;
    int depth;

    Result(Node node, int depth) {
        this.node = node;
        this.depth = depth;
    }
}
```
