# DFS - Easy Practice Exercises

## Level 1: Understand Tree Traversal

### Exercise 1: Preorder Traversal

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree, find its Preorder traversal (Root → Left → Right).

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
[10, 20, 40, 50, 30]
```

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

---

### Exercise 2: Inorder Traversal

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree, find its Inorder traversal (Left → Root → Right).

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
[40, 20, 50, 10, 30]
```

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

---

### Exercise 3: Postorder Traversal

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree, find its Postorder traversal (Left → Right → Root).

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
[40, 50, 20, 30, 10]
```

**Task:**
- Implement using an iterative approach.
- Write the time and space complexity.

---

### Exercise 4: Perform All Three DFS Traversals

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree, return its Preorder, Inorder and Postorder traversal results.

**Input:**
```text
          50
         /  \
        30   70
       / \   / \
      20 40 60 80
```

**Output:**
```text
Preorder:  [50, 30, 20, 40, 70, 60, 80]
Inorder:   [20, 30, 40, 50, 60, 70, 80]
Postorder: [20, 40, 30, 60, 80, 70, 50]
```

**Task:**
- Implement all three traversals using an iterative approach.
- Write the time and space complexity.

---

## Level 2: Basic Tree Problem Solving

### Exercise 5: Count Total Nodes

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree, count the total number of nodes.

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
5
```

**Task:**
- Implement using iterative DFS.
- Write the time and space complexity.

---

### Exercise 6: Count Leaf Nodes

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree, count the number of leaf nodes. A leaf node is a node that has no children.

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
3
```

**Task:**
- Implement using iterative DFS.
- Write the time and space complexity.

---

### Exercise 7: Find the Sum of All Nodes

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree, calculate the sum of all node values.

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
150
```

**Task:**
- Implement using iterative DFS.
- Write the time and space complexity.

---

### Exercise 8: Find the Maximum Value

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree, find the maximum value among all its nodes.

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
50
```

**Task:**
- Implement using iterative DFS.
- Write the time and space complexity.

---

### Exercise 9: Search for an Element

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree and a target value, determine whether the target exists in the tree.

**Input:**
```text
          10
         /  \
        20   30
       / \
      40  50

Target = 40
```

**Output:**
```text
true
```

**Task:**
- Implement using iterative DFS.
- Return `true` if the target exists; otherwise return `false`.
- Write the time and space complexity.

---

### Exercise 10: Count Nodes with Only One Child

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree, count the nodes that have exactly one child (either left or right, but not both).

**Input:**
```text
          10
         /  \
        20   30
       /
      40
        \
         50
```

**Output:**
```text
2
```

**Explanation:** Nodes 20 and 40 have exactly one child each.

**Task:**
- Implement using iterative DFS.
- Write the time and space complexity.

---

## Practice Completion Checklist

- [ ] I can implement Preorder traversal.
- [ ] I can implement Inorder traversal.
- [ ] I can implement Postorder traversal.
- [ ] I can use a Stack to visit all nodes.
- [ ] I can count nodes and leaf nodes.
- [ ] I can calculate the sum and maximum value.
- [ ] I can search for an element in a Binary Tree.
- [ ] I can solve basic Binary Tree problems without recursion.
