# Pattern 5: Tree Validation Using Constraints

## 1. Pattern

Tree Validation Using Constraints is used when every node must follow a rule based on its position in the tree. We pass the allowed limits or conditions from parent to child and check whether each node follows those rules.

## 2. Solution: Validate a Binary Search Tree

**Problem:** Given the root of a Binary Tree, determine whether it is a valid BST.

Consider this example:

```text
          10
         /  \
        5    15
            /  \
           6    20
```

**Is this a valid BST?**

- The left child of `10` is `5`, which is smaller than `10`.
- The right child of `10` is `15`, which is greater than `10`.
- Node `6` is in the right subtree of `10`, so it must be greater than `10`.
- But `6` is smaller than `10`, so the tree is not a valid BST.

**Output:** `false`

**Java Solution:**

```java
public boolean isValidBST(Node root) {
    return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
}

private boolean validate(Node node, long min, long max) {
    if (node == null) {
        return true;
    }

    if (node.data <= min || node.data >= max) {
        return false;
    }

    return validate(node.left, min, node.data)
        && validate(node.right, node.data, max);
}
```

**How does the solution work?**

1. Start with the full allowed range for the root.
2. For the left child, update the maximum allowed value to the current node's value.
3. For the right child, update the minimum allowed value to the current node's value.
4. If any node is outside its allowed range, return `false`.

## 3. Exercises to Practice

1. **Balanced Binary Tree:** Check whether the height difference between left and right subtrees is at most one for every node.
2. **Complete Binary Tree:** Check whether every level is full except possibly the last, which is filled from left to right.
3. **Symmetric Tree:** Check whether the left and right subtrees are mirror images.
4. **Same Tree:** Check whether two Binary Trees have the same structure and node values.
5. **Subtree Check:** Check whether one Binary Tree is contained within another.

## 4. Solutions to Practice Exercises

### 4.1 Balanced Binary Tree

```java
public boolean isBalanced(Node root) {
    return height(root) != -1;
}

private int height(Node node) {
    if (node == null) {
        return 0;
    }

    int left = height(node.left);
    if (left == -1) return -1;

    int right = height(node.right);
    if (right == -1) return -1;

    if (Math.abs(left - right) > 1) {
        return -1;
    }

    return Math.max(left, right) + 1;
}
```

### 4.2 Complete Binary Tree

```java
public boolean isCompleteTree(Node root) {
    if (root == null) return true;

    Queue<Node> queue = new LinkedList<>();
    queue.offer(root);
    boolean foundMissingChild = false;

    while (!queue.isEmpty()) {
        Node node = queue.poll();

        if (node.left != null) {
            if (foundMissingChild) return false;
            queue.offer(node.left);
        } else {
            foundMissingChild = true;
        }

        if (node.right != null) {
            if (foundMissingChild) return false;
            queue.offer(node.right);
        } else {
            foundMissingChild = true;
        }
    }

    return true;
}
```

### 4.3 Symmetric Tree

```java
public boolean isSymmetric(Node root) {
    return root == null || isMirror(root.left, root.right);
}

private boolean isMirror(Node left, Node right) {
    if (left == null || right == null) {
        return left == right;
    }

    return left.data == right.data
        && isMirror(left.left, right.right)
        && isMirror(left.right, right.left);
}
```

### 4.4 Same Tree

```java
public boolean isSameTree(Node p, Node q) {
    if (p == null || q == null) {
        return p == q;
    }

    return p.data == q.data
        && isSameTree(p.left, q.left)
        && isSameTree(p.right, q.right);
}
```

### 4.5 Subtree Check

```java
public boolean isSubtree(Node root, Node subRoot) {
    if (subRoot == null) return true;
    if (root == null) return false;

    if (isSameTree(root, subRoot)) {
        return true;
    }

    return isSubtree(root.left, subRoot)
        || isSubtree(root.right, subRoot);
}

private boolean isSameTree(Node p, Node q) {
    if (p == null || q == null) {
        return p == q;
    }

    return p.data == q.data
        && isSameTree(p.left, q.left)
        && isSameTree(p.right, q.right);
}
```
## 5. Additional Problems to Practice from geeksforgeeks
1. **Two Mirror Trees** - https://www.geeksforgeeks.org/problems/two-mirror-trees/1 
