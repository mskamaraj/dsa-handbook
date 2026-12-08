# BFS - Medium Practice Exercises

## Level 1: Tree Level Analysis

### Exercise 1: Find the Maximum Width of a Binary Tree

**Difficulty:** Medium

**Problem:** Given the root of a Binary Tree, find the maximum number of nodes present at any level.

**Input:**

```text
          10
         /  \
        20   30
       / \   / \
      40 50 60 70
     /
    80
```

**Output:**

```text
4
```

**Task:**
- Implement using BFS.
- Find the number of nodes at each level.
- Return the maximum count.
- Write the time and space complexity.

---

### Exercise 2: Find the Left View of a Binary Tree

**Difficulty:** Medium

**Problem:** Given the root of a Binary Tree, return the nodes visible when the tree is viewed from the left side.

**Input:**

```text
          10
         /  \
        20   30
       / \     \
      40  50    60
```

**Output:**

```text
[10, 20, 40]
```

**Task:**
- Implement using BFS.
- Return the first node at every level.
- Write the time and space complexity.

---

### Exercise 3: Find the Right View of a Binary Tree

**Difficulty:** Medium

**Problem:** Given the root of a Binary Tree, return the nodes visible when the tree is viewed from the right side.

**Input:**

```text
          10
         /  \
        20   30
       / \     \
      40  50    60
```

**Output:**

```text
[10, 30, 60]
```

**Task:**
- Implement using BFS.
- Return the last node at every level.
- Write the time and space complexity.

---

## Level 2: Advanced Level Order Problems

### Exercise 4: Find the Minimum Depth of a Binary Tree

**Difficulty:** Medium

**Problem:** Given the root of a Binary Tree, find the minimum number of nodes from the root to the nearest leaf node.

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
2
```

**Explanation:** The shortest path to a leaf is `10 → 30`, which contains 2 nodes.

**Task:**
- Implement using BFS.
- Stop when the first leaf node is reached.
- Write the time and space complexity.

---

### Exercise 5: Find the Maximum Sum of Nodes at Any Level

**Difficulty:** Medium

**Problem:** Given the root of a Binary Tree, find the maximum sum of node values present at any level.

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
220
```

**Explanation:** The sum of the last level is `40 + 50 + 60 + 70 = 220`.

**Task:**
- Implement using BFS.
- Calculate the sum at every level.
- Return the maximum level sum.
- Write the time and space complexity.

---

## Practice Completion Checklist

- [ ] I can find the maximum width of a Binary Tree.
- [ ] I can identify the left view of a Binary Tree.
- [ ] I can identify the right view of a Binary Tree.
- [ ] I can find the minimum depth using BFS.
- [ ] I can calculate the maximum level sum.
- [ ] I can use Queue size to process individual levels.
- [ ] I can analyse time and space complexity.
