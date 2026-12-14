# Pattern 7: Tree Construction

## 1. Pattern

Tree Construction is used when we are given traversal sequences or other information about a tree and need to rebuild its structure. We identify the root, find the left and right subtree boundaries, and repeat the process recursively.

## 2. Solution: Construct a Tree from Preorder and Inorder

**Problem:** Given the preorder and inorder traversal arrays of a Binary Tree with unique values, construct the original tree.

Consider these traversals:

```text
Preorder:  [10, 20, 40, 50, 30]
Inorder:   [40, 20, 50, 10, 30]
```

**How do we construct the tree?**

- The first value in preorder, `10`, is the root.
- Find `10` in inorder. Values to its left belong to the left subtree; values to its right belong to the right subtree.
- The left subtree contains `20, 40, 50`; the right subtree contains `30`.
- Repeat the same process for each subtree.

**Constructed Tree:**

```text
          10
         /  \
        20   30
       / \
      40  50
```

**Java Solution:**

```java
private int preIndex;
private Map<Integer, Integer> inorderIndex;

public Node buildTree(int[] preorder, int[] inorder) {
    preIndex = 0;
    inorderIndex = new HashMap<>();

    for (int i = 0; i < inorder.length; i++) {
        inorderIndex.put(inorder[i], i);
    }

    return build(preorder, 0, inorder.length - 1);
}

private Node build(int[] preorder, int left, int right) {
    if (left > right) {
        return null;
    }

    int value = preorder[preIndex++];
    Node root = new Node(value);
    int mid = inorderIndex.get(value);

    root.left = build(preorder, left, mid - 1);
    root.right = build(preorder, mid + 1, right);

    return root;
}
```

**How does the solution work?**

1. Use the first unused preorder value as the root.
2. Find that value's position in inorder.
3. Build the left subtree using the values before the root.
4. Build the right subtree using the values after the root.
5. Repeat until each subtree is constructed.

## 3. Exercises to Practice

1. **Inorder and Postorder:** Construct a Binary Tree from inorder and postorder traversals.
2. **BST from Preorder:** Construct a BST from its preorder traversal.
3. **Maximum Binary Tree:** Construct a tree where each parent is the maximum value in its subtree.
4. **Sorted Array to BST:** Convert a sorted array into a height-balanced BST.
5. **Level Order Construction:** Construct a Binary Tree from its level order representation.

## 4. Solutions to Practice Exercises

### 4.1 Inorder and Postorder

```java
private int postIndex;
private Map<Integer, Integer> inorderPositions;

public Node buildFromInorderPostorder(int[] inorder, int[] postorder) {
    postIndex = postorder.length - 1;
    inorderPositions = new HashMap<>();

    for (int i = 0; i < inorder.length; i++) {
        inorderPositions.put(inorder[i], i);
    }

    return buildPostorder(inorder, postorder, 0, inorder.length - 1);
}

private Node buildPostorder(int[] inorder, int[] postorder,
                            int left, int right) {
    if (left > right) return null;

    int value = postorder[postIndex--];
    Node root = new Node(value);
    int mid = inorderPositions.get(value);

    root.right = buildPostorder(inorder, postorder, mid + 1, right);
    root.left = buildPostorder(inorder, postorder, left, mid - 1);

    return root;
}
```

### 4.2 BST from Preorder

```java
private int index;

public Node bstFromPreorder(int[] preorder) {
    index = 0;
    return buildBST(preorder, Long.MIN_VALUE, Long.MAX_VALUE);
}

private Node buildBST(int[] preorder, long min, long max) {
    if (index == preorder.length) return null;

    int value = preorder[index];

    if (value <= min || value >= max) return null;

    index++;
    Node root = new Node(value);
    root.left = buildBST(preorder, min, value);
    root.right = buildBST(preorder, value, max);

    return root;
}
```

### 4.3 Maximum Binary Tree

```java
public Node constructMaximumBinaryTree(int[] nums) {
    return buildMaximumTree(nums, 0, nums.length - 1);
}

private Node buildMaximumTree(int[] nums, int left, int right) {
    if (left > right) return null;

    int maxIndex = left;

    for (int i = left + 1; i <= right; i++) {
        if (nums[i] > nums[maxIndex]) {
            maxIndex = i;
        }
    }

    Node root = new Node(nums[maxIndex]);
    root.left = buildMaximumTree(nums, left, maxIndex - 1);
    root.right = buildMaximumTree(nums, maxIndex + 1, right);

    return root;
}
```

### 4.4 Sorted Array to BST

```java
public Node sortedArrayToBST(int[] nums) {
    return buildBalanced(nums, 0, nums.length - 1);
}

private Node buildBalanced(int[] nums, int left, int right) {
    if (left > right) return null;

    int mid = left + (right - left) / 2;
    Node root = new Node(nums[mid]);

    root.left = buildBalanced(nums, left, mid - 1);
    root.right = buildBalanced(nums, mid + 1, right);

    return root;
}
```

### 4.5 Level Order Construction

The level order input uses `null` to represent missing children. This example uses `Integer[]` and assumes the input is in standard queue-based level order.

```java
public Node buildFromLevelOrder(Integer[] values) {
    if (values == null || values.length == 0 || values[0] == null) {
        return null;
    }

    Node root = new Node(values[0]);
    Queue<Node> queue = new LinkedList<>();
    queue.offer(root);

    int i = 1;

    while (!queue.isEmpty() && i < values.length) {
        Node current = queue.poll();

        if (i < values.length && values[i] != null) {
            current.left = new Node(values[i]);
            queue.offer(current.left);
        }
        i++;

        if (i < values.length && values[i] != null) {
            current.right = new Node(values[i]);
            queue.offer(current.right);
        }
        i++;
    }

    return root;
}
```
