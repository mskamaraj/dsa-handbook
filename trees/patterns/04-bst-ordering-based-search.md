# Pattern 4: BST Ordering-Based Search

## 1. Pattern

BST Ordering-Based Search uses the Binary Search Tree rule to decide where to search next. If the target is smaller than the current node, move left; if it is larger, move right. This helps us skip the subtree that cannot contain the target.

## 2. Solution: Search in a Binary Search Tree

**Problem:** Given the root of a BST and a target value, return the node containing that value. Return `null` if it does not exist.

Consider this example:

```text
          50
         /  \
        30   70
       / \   / \
      20 40 60 80
```

**Target:** `60`

**How do we search?**

- Start at `50`. Since `60` is greater, move right.
- At `70`, since `60` is smaller, move left.
- Reach `60`. The target is found.

**Java Solution:**

```java
public Node searchBST(Node root, int target) {
    if (root == null || root.data == target) {
        return root;
    }

    if (target < root.data) {
        return searchBST(root.left, target);
    }

    return searchBST(root.right, target);
}
```

**How does the solution work?**

1. If the node is `null`, the target is not present.
2. If the current node matches the target, return it.
3. If the target is smaller, search the left subtree.
4. Otherwise, search the right subtree.

## 3. Exercises to Practice

1. **Minimum in BST:** Find the smallest value in a BST.
2. **Maximum in BST:** Find the largest value in a BST.
3. **Insert into BST:** Insert a value into its correct position in a BST.
4. **Kth Smallest:** Find the Kth smallest value in a BST.
5. **Range Sum:** Calculate the sum of all BST node values within a given range.

## 4. Solutions to Practice Exercises

### 4.1 Minimum in BST

```java
public int findMin(Node root) {
    if (root == null) {
        throw new IllegalArgumentException("Tree is empty");
    }

    while (root.left != null) {
        root = root.left;
    }

    return root.data;
}
```

### 4.2 Maximum in BST

```java
public int findMax(Node root) {
    if (root == null) {
        throw new IllegalArgumentException("Tree is empty");
    }

    while (root.right != null) {
        root = root.right;
    }

    return root.data;
}
```

### 4.3 Insert into BST

```java
public Node insert(Node root, int value) {
    if (root == null) {
        return new Node(value);
    }

    if (value < root.data) {
        root.left = insert(root.left, value);
    } else if (value > root.data) {
        root.right = insert(root.right, value);
    }

    return root;
}
```

### 4.4 Kth Smallest

```java
public int kthSmallest(Node root, int k) {
    Stack<Node> stack = new Stack<>();
    Node current = root;

    while (current != null || !stack.isEmpty()) {
        while (current != null) {
            stack.push(current);
            current = current.left;
        }

        current = stack.pop();
        k--;

        if (k == 0) {
            return current.data;
        }

        current = current.right;
    }

    throw new IllegalArgumentException("k is out of range");
}
```

### 4.5 Range Sum

```java
public int rangeSumBST(Node root, int low, int high) {
    if (root == null) {
        return 0;
    }

    if (root.data < low) {
        return rangeSumBST(root.right, low, high);
    }

    if (root.data > high) {
        return rangeSumBST(root.left, low, high);
    }

    return root.data
        + rangeSumBST(root.left, low, high)
        + rangeSumBST(root.right, low, high);
}
```
