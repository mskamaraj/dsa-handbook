# DFS Traversal – Hard Exercises

**Difficulty:** Hard

## Level 1: Advanced Tree Traversal

### 1. Find the Lowest Common Ancestor (LCA) of Two Nodes

**Problem:** Given a binary tree and two nodes, find their lowest common ancestor (the deepest node that is an ancestor of both).

**Input:**
```text
        10
       /  \
      20   30
     / \
    40  50

p = 40
q = 50
```

**Output:** `20`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

### 2. Find the Path from Root to a Given Node

**Problem:** Given a binary tree and a target value, return the path from the root to the target node.

**Input:**
```text
        10
       /  \
      20   30
     / \
    40  50

Target = 50
```

**Output:** `[10, 20, 50]`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

### 3. Find All Root-to-Leaf Paths

**Problem:** Given a binary tree, return all paths from the root to its leaf nodes.

**Input:**
```text
        10
       /  \
      20   30
     / \
    40  50
```

**Output:**
```text
[
  [10, 20, 40],
  [10, 20, 50],
  [10, 30]
]
```

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

### 4. Check Whether a Root-to-Leaf Path Has a Given Sum

**Problem:** Given a binary tree and a target sum, determine whether any root-to-leaf path has a sum equal to the target.

**Input:**
```text
        10
       /  \
      20   30
     / \
    40  50

Target = 70
```

**Output:** `true`

**Explanation:** `10 + 20 + 40 = 70`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

### 5. Find the Maximum Path Sum in a Binary Tree

**Problem:** Find the maximum sum of values along any path between two nodes. The path can start and end at any nodes but must be connected.

**Input:**
```text
       -10
       /  \
      9    20
          /  \
         15   7
```

**Output:** `42`

**Explanation:** `15 + 20 + 7 = 42`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

## Level 2: Advanced Tree Problems

### 6. Serialize and Deserialize a Binary Tree

**Problem:** Convert a binary tree into a string representation (serialization), and reconstruct the original tree from that representation (deserialization).

**Input:**
```text
        10
       /  \
      20   30
          /
         40
```

**Output:**
```text
Serialized: [10, 20, 30, null, null, 40, null]
```

**Task:**
- Implement serialization and deserialization.
- Preserve the original tree structure.
- Write the time and space complexity.

### 7. Flatten a Binary Tree into a Linked List

**Problem:** Flatten a binary tree into a linked-list-like structure using the right pointers. The resulting order must follow preorder traversal. Set every left pointer to null.

**Input:**
```text
        10
       /  \
      20   30
     / \
    40  50
```

**Output:**
```text
10
 \
  20
   \
    40
     \
      50
       \
        30
```

**Task:**
- Implement using an iterative approach.
- Modify the original tree in place.
- Write the time and space complexity.

### 8. Recover a Binary Search Tree

**Problem:** Two nodes in a Binary Search Tree have been swapped by mistake. Identify and correct the swapped nodes without changing the tree structure.

**Input:**
```text
        10
       /  \
      20   30
     / \
    5   15
```

**Output:**
```text
        10
       /  \
      5    30
     / \
    20  15
```

**Task:**
- Implement using an iterative approach.
- Restore the BST property.
- Write the time and space complexity.

### 9. Find the Boundary Traversal of a Binary Tree

**Problem:** Return the boundary nodes of a binary tree in anticlockwise order:
- Root node.
- Left boundary excluding leaf nodes.
- All leaf nodes from left to right.
- Right boundary excluding leaf nodes, in reverse order.

**Input:**
```text
        10
       /  \
      20   30
     / \   / \
    40 50 60 70
```

**Output:** `[10, 20, 40, 50, 60, 70, 30]`

**Task:**
- Implement using an iterative approach.
- Avoid duplicate nodes in the result.
- Write the time and space complexity.

### 10. Find the Vertical Order Traversal of a Binary Tree

**Problem:** Group nodes according to their vertical columns. Nodes in the same column should be ordered from top to bottom. If multiple nodes share the same row and column, order them by value.

**Input:**
```text
          10
         /  \
        20   30
       / \   / \
      40 50 60 70
```

**Output:**
```text
[
  [40],
  [20],
  [10, 50, 60],
  [30],
  [70]
]
```

**Task:**
- Implement using an iterative approach.
- Maintain row and column positions for each node.
- Write the time and space complexity.

## Completion Checklist

- [ ] Solve all 10 problems.
- [ ] Use iterative traversal techniques wherever applicable.
- [ ] Identify when additional data structures are required.
- [ ] Analyse time and space complexity.
- [ ] Test edge cases such as an empty tree, a single node, a skewed tree, and duplicate values where applicable.
