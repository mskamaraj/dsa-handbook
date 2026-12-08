# BFS - Easy Practice Exercises

## Level 1: Understand BFS Traversal

### Exercise 1: BFS Traversal

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree, return its Breadth-First Search (BFS) traversal.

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
[10, 20, 30, 40, 50]
```

**Task:**
- Implement using an iterative approach.
- Use a Queue to traverse the tree.
- Write the time and space complexity.

---

### Exercise 2: Level Order Traversal

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree, return the nodes grouped by their levels.

**Input:**

```text
          10
         /  \
        20   30
       / \    \
      40  50   60
```

**Output:**

```text
[
  [10],
  [20, 30],
  [40, 50, 60]
]
```

**Task:**
- Implement using an iterative approach.
- Group nodes at each level separately.
- Write the time and space complexity.

---

## Level 2: Basic Tree Problem Solving

### Exercise 3: Count Nodes at Each Level

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree, find the number of nodes present at each level.

**Input:**

```text
          10
         /  \
        20   30
       / \    \
      40  50   60
```

**Output:**

```text
[1, 2, 3]
```

**Task:**
- Implement using BFS.
- Return the number of nodes at every level.
- Write the time and space complexity.

---

### Exercise 4: Find the Sum of Nodes at Each Level

**Difficulty:** Easy

**Problem:** Given the root of a Binary Tree, calculate the sum of node values at each level.

**Input:**

```text
          10
         /  \
        20   30
       / \    \
      40  50   60
```

**Output:**

```text
[10, 50, 150]
```

**Task:**
- Implement using BFS.
- Calculate the sum separately for each level.
- Write the time and space complexity.

---

### Exercise 5: Search for an Element Using BFS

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
- Implement using an iterative BFS approach.
- Return `true` if the target exists; otherwise return `false`.
- Write the time and space complexity.

---

## Practice Completion Checklist

- [ ] I can implement BFS using a Queue.
- [ ] I understand FIFO (First In, First Out).
- [ ] I can perform Level Order Traversal.
- [ ] I can group nodes by their levels.
- [ ] I can count nodes at each level.
- [ ] I can calculate the sum of nodes at each level.
- [ ] I can search for an element using BFS.
- [ ] I can analyse time and space complexity.
