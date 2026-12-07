# DFS Traversal – Medium Exercises

**Difficulty:** Medium

## Level 1: Tree Properties

### 1. Find the Height of a Binary Tree

**Problem:** Given a binary tree, find its height (the number of edges in the longest path from the root to a leaf).

**Input:**
```text
        10
       /  \
      20   30
     / \
    40  50
       /
      60
```

**Output:** `3`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

### 2. Find the Maximum Depth of a Binary Tree

**Problem:** Find the maximum number of nodes along a path from the root to any leaf.

**Input:**
```text
        10
       /  \
      20   30
     /
    40
   /
  50
```

**Output:** `4`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

### 3. Find the Minimum Depth of a Binary Tree

**Problem:** Find the minimum number of nodes along a path from the root to the nearest leaf.

**Input:**
```text
        10
       /  \
      20   30
     /
    40
```

**Output:** `2`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

### 4. Find the Diameter of a Binary Tree

**Problem:** Find the longest path between any two nodes in a binary tree. The path may or may not pass through the root.

**Input:**
```text
        10
       /  \
      20   30
     / \
    40  50
       /
      60
```

**Output:** `4`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

### 5. Check Whether Two Binary Trees Are Identical

**Problem:** Given two binary trees, check whether they have the same structure and identical node values.

**Input:**

Tree 1:
```text
      10
     /  \
    20   30
```

Tree 2:
```text
      10
     /  \
    20   30
```

**Output:** `true`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

## Level 2: Tree Traversal Problems

### 6. Find the Kth Smallest Element in a BST

**Problem:** Given a Binary Search Tree and an integer `k`, find the kth smallest element.

**Input:**
```text
        50
       /  \
      30   70
     / \   / \
    20 40 60 80

k = 3
```

**Output:** `40`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

### 7. Find the Kth Largest Element in a BST

**Problem:** Given a Binary Search Tree and an integer `k`, find the kth largest element.

**Input:**
```text
        50
       /  \
      30   70
     / \   / \
    20 40 60 80

k = 2
```

**Output:** `70`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

### 8. Validate a Binary Search Tree

**Problem:** Given a binary tree, determine whether it satisfies the Binary Search Tree property.

**Input:**
```text
        10
       /  \
      5    15
          /  \
         12   20
```

**Output:** `true`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

### 9. Find the Left View of a Binary Tree

**Problem:** Return the nodes visible when the binary tree is viewed from the left side.

**Input:**
```text
        10
       /  \
      20   30
     / \     \
    40  50    60
```

**Output:** `[10, 20, 40]`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

### 10. Find the Right View of a Binary Tree

**Problem:** Return the nodes visible when the binary tree is viewed from the right side.

**Input:**
```text
        10
       /  \
      20   30
     / \     \
    40  50    60
```

**Output:** `[10, 30, 60]`

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

## Completion Checklist

- [ ] Solve all 10 problems.
- [ ] Use iterative traversal techniques.
- [ ] Identify where a stack is useful.
- [ ] Analyse time and space complexity.
- [ ] Test edge cases such as an empty tree, a single node, and a skewed tree.
