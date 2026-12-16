# Pattern 8: Tree Transformation

## 1. Pattern

Tree Transformation is used when a problem asks us to change the structure or values of a tree. We visit the nodes and update their child links or values to create the required tree.

## 2. Solution: Invert a Binary Tree

**Problem:** Given the root of a Binary Tree, invert the tree by swapping the left and right child of every node.

Consider this example:

**Before inversion:**

```text
          10
         /  \
        20   30
       / \
      40  50
```

**After inversion:**

```text
          10
         /  \
        30   20
            / \
           50  40
```

**How do we invert the tree?**

- Swap the left and right children of node `10`.
- Repeat the same operation for each child node.
- Continue until all nodes have been processed.

**Java Solution:**

```java
public void invertTree(Node root) {
    if (root == null) {
        return;
    }

    Node temp = root.left;
    root.left = root.right;
    root.right = temp;

    invertTree(root.left);
    invertTree(root.right);
}
```

**How does the solution work?**

1. Return if the current node is `null`.
2. Swap the left and right children.
3. Recursively invert the left subtree.
4. Recursively invert the right subtree.

## 3. Exercises to Practice

1. **Merge Two Binary Trees:** Combine two trees by adding values where both nodes exist.
2. **Flatten Binary Tree:** Convert a Binary Tree into a linked list following preorder.
3. **Remove Leaf Nodes:** Remove all leaf nodes from a Binary Tree.
4. **Convert to Sum Tree:** Replace each node's value with the sum of its left and right subtrees.
5. **Mirror a Binary Tree:** Create the mirror image of a Binary Tree.

## 4. Solutions to Practice Exercises

### 4.1 Merge Two Binary Trees

```java
public Node mergeTrees(Node root1, Node root2) {
    if (root1 == null) return root2;
    if (root2 == null) return root1;

    root1.data += root2.data;
    root1.left = mergeTrees(root1.left, root2.left);
    root1.right = mergeTrees(root1.right, root2.right);

    return root1;
}
```

### 4.2 Flatten Binary Tree

```java
public void flatten(Node root) {
    if (root == null) return;

    flatten(root.left);
    flatten(root.right);

    Node rightSubtree = root.right;
    root.right = root.left;
    root.left = null;

    Node current = root;
    while (current.right != null) {
        current = current.right;
    }

    current.right = rightSubtree;
}
```

### 4.3 Remove Leaf Nodes

```java
public Node removeLeafNodes(Node root) {
    if (root == null) return null;

    root.left = removeLeafNodes(root.left);
    root.right = removeLeafNodes(root.right);

    if (root.left == null && root.right == null) {
        return null;
    }

    return root;
}
```

### 4.4 Convert to Sum Tree

```java
public int toSumTree(Node root) {
    if (root == null) return 0;

    int originalValue = root.data;
    int leftSum = toSumTree(root.left);
    int rightSum = toSumTree(root.right);

    root.data = leftSum + rightSum;

    return originalValue + leftSum + rightSum;
}
```

### 4.5 Mirror a Binary Tree

Inverting a Binary Tree creates its mirror image, so the same implementation from Section 2 can be reused.

```java
public Node mirrorTree(Node root) {
    if (root == null) return null;

    Node temp = root.left;
    root.left = root.right;
    root.right = temp;

    mirrorTree(root.left);
    mirrorTree(root.right); 

    return root;
}
```

## 5. Additional Problems to Practice from geeksforgeeks
1. **Remove Half Nodes** - https://www.geeksforgeeks.org/problems/remove-half-nodes/1
2. **Convert to Mirror Tree** - https://www.geeksforgeeks.org/problems/mirror-tree/1

