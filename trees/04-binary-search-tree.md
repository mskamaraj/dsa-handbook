# Binary Search Tree (BST) – Fundamentals and Construction

## 1. Introduction to Binary Search Tree

### What is a Binary Search Tree?

A Binary Search Tree is a special type of Binary Tree that follows an ordering property.

For every node:

- Values in the left subtree are smaller than the node's value.
- Values in the right subtree are greater than the node's value.
- Both subtrees must follow the same ordering rule.

**Example:**

```text
             50
           /    \
         30      70
        / \     / \
       20  40  60  80
```

### Binary Tree vs Binary Search Tree

| Binary Tree | Binary Search Tree |
|---|---|
| Each node can have at most two children. | Each node can have at most two children. |
| No specific ordering is required. | Follows a specific ordering rule. |
| Searching may require visiting every node. | Searching can eliminate part of the tree at each step. |
| Used for hierarchical representation and expression trees. | Used for ordered searching and retrieval. |

**Note:** For this chapter, assume BST values are unique. Duplicate-value handling depends on the implementation policy.

## 2. Applications of Binary Search Trees

- Maintaining dynamically changing sorted data.
- Searching for records.
- Finding minimum and maximum values.
- Finding predecessor and successor values.
- Supporting ordered set and map operations.

Balanced BST implementations are particularly useful when predictable search performance is required.

## 3. Constructing a Binary Search Tree

Unlike manually connecting nodes in a Binary Tree, a BST can be constructed dynamically by inserting values according to its ordering property.

Consider inserting:

```text
50, 30, 70, 20, 40, 60, 80
```

The resulting BST:

```text
             50
           /    \
         30      70
        / \     / \
       20  40  60  80
```

### Insertion Rules

1. If the tree is empty, the new value becomes the root.
2. If the new value is smaller than the current node, move left.
3. If the new value is greater than the current node, move right.
4. Insert the value when the appropriate child position is empty.

## 4. Java Implementation

We will reuse the TreeNode structure introduced in the Binary Tree chapter.

### TreeNode Class

```java
class TreeNode {
    int data;
    TreeNode left;
    TreeNode right;

    TreeNode(int data) {
        this.data = data;
        this.left = null;
        this.right = null;
    }
}
```

### BinarySearchTree Class

Let's implement a `BinarySearchTree` class with an `addElement()` API.

```java
class BinarySearchTree {

    private TreeNode root;

    public void addElement(int value) {

        TreeNode newNode = new TreeNode(value);

        // First element becomes the root
        if (root == null) {
            root = newNode;
            return;
        }

        TreeNode current = root;

        while (true) {

            if (value < current.data) {

                if (current.left == null) {
                    current.left = newNode;
                    break;
                }

                current = current.left;

            } else if (value > current.data) {

                if (current.right == null) {
                    current.right = newNode;
                    break;
                }

                current = current.right;

            } else {
                // Ignore duplicate values
                break;
            }
        }
    }
}
```

### Understanding the Implementation

| Code | Responsibility |
|---|---|
| `root` | Maintains the root node of the BST. |
| `addElement(value)` | Accepts a new value for insertion. |
| `current` | Tracks the node currently being examined. |
| `current.left` | Moves to the left subtree. |
| `current.right` | Moves to the right subtree. |

### Testing the Implementation

```java
public class Main {

    public static void main(String[] args) {

        BinarySearchTree bst = new BinarySearchTree();

        int[] values = {50, 30, 70, 20, 40, 60, 80};

        for (int value : values) {
            bst.addElement(value);
        }
    }
}
```

## 5. Understanding Insertion Step by Step

Let's insert the value `40`.

Starting Tree:

```text
       50
      /
     30
```

Insertion process:

1. Compare 40 with 50.
2. Since 40 is smaller, move left.
3. Compare 40 with 30.
4. Since 40 is greater, move right.
5. The right child of 30 is empty. Insert 40.

Result:

```text
       50
      /
     30
       \
        40
```

## 6. Searching in a BST

Searching in a BST uses its ordering property to decide which direction to follow.

For a search value:

1. Start from the root.
2. If the value matches the current node, return found.
3. If the value is smaller, move left.
4. If the value is greater, move right.
5. If the current node becomes null, the value does not exist.

### Example

Search for `60`:

```text
             50
           /    \
         30      70
        / \     / \
       20  40  60  80
```

Path:

```text
50 → 70 → 60
```

## 8. Traversals in a BST

BSTs support the same traversal techniques as ordinary Binary Trees.

Using this BST:

```text
             50
           /    \
         30      70
        / \     / \
       20  40  60  80
```

| Traversal | Order | Output |
|---|---|---|
| Preorder | Root → Left → Right | 50, 30, 20, 40, 70, 60, 80 |
| Inorder | Left → Root → Right | 20, 30, 40, 50, 60, 70, 80 |
| Postorder | Left → Right → Root | 20, 40, 30, 60, 80, 70, 50 |
| Level Order | Level by Level | 50, 30, 70, 20, 40, 60, 80 |

**Important:** Inorder traversal of a BST with distinct values produces values in sorted ascending order.

## 9. Exercises – BST Construction and Traversals

For each exercise:

1. Create an empty BST.
2. Insert the given values in the exact order.
3. Draw the resulting BST.
4. Identify Preorder, Inorder and Postorder traversals.
5. Identify Level Order traversal.
6. Explain the insertion path for selected values.

### Exercise 1 – Basic BST

Insert the following values:

```text
40, 20, 60, 10, 30, 50, 70
```

Questions:

1. Construct the BST using the `addElement()` API.
2. Draw the resulting Tree.
3. Identify all four traversal sequences.
4. Search for 30.
5. Search for 90.

### Exercise 2 – Different Insertion Order

Insert:

```text
50, 30, 20, 40, 70, 60, 80, 35
```

Questions:

1. Construct the BST using Java.
2. Draw the resulting Tree.
3. Identify all four traversal sequences.
4. Explain the insertion path for 35.
5. Compare its structure with Exercise 1.


## 10. Complexity Analysis

For a BST containing N nodes and height H:

| Operation | Balanced BST | Worst Case (Skewed BST) |
|---|---:|---:|
| Insertion | O(log N) | O(N) |
| Searching | O(log N) | O(N) |
| DFS traversal | O(N) | O(N) |
| BFS traversal | O(N) | O(N) |

A regular BST does not automatically remain balanced. Its performance depends on the shape of the tree.

## 11. Completion Checklist

- [ ] Understand the BST ordering property.
- [ ] Explain the difference between Binary Tree and BST.
- [ ] Implement the TreeNode class.
- [ ] Implement iterative `addElement()`.
- [ ] Construct a BST from a sequence of values.
- [ ] Search for an element in a BST.
- [ ] Perform DFS and BFS traversals.
- [ ] Understand why Inorder traversal produces sorted values.
- [ ] Solve the construction exercises.
- [ ] Analyze time and space complexity.

---

**Learning Outcome:** Independently construct a Binary Search Tree using Java, understand how values are inserted according to the BST property, and perform searching and traversal operations.
