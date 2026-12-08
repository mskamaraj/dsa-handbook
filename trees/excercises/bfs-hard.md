# BFS - Hard Practice Exercises

## Level 1: Advanced Tree Traversal

### Exercise 1: Zigzag Level Order Traversal

**Difficulty:** Hard

**Problem:** Given the root of a Binary Tree, return its level order traversal in zigzag order. The first level should be traversed from left to right, the second from right to left, and so on.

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
  [10],
  [30, 20],
  [40, 50, 60, 70]
]
```

**Task:**
- Implement using BFS.
- Alternate the traversal direction at each level.
- Write the time and space complexity.

---

### Exercise 2: Vertical Order Traversal of a Binary Tree

**Difficulty:** Hard

**Problem:** Given the root of a Binary Tree, group nodes according to their vertical columns. Nodes in the same column should be ordered from top to bottom. If multiple nodes share the same row and column, order them by value.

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
- Implement using BFS.
- Maintain row and column positions for each node.
- Sort nodes sharing the same row and column by value.
- Write the time and space complexity.

---

## Level 2: Advanced BFS Applications

### Exercise 3: Serialize and Deserialize a Binary Tree

**Difficulty:** Hard

**Problem:** Serialize a Binary Tree into a string representation using Level Order Traversal. Deserialize the string to reconstruct the original Binary Tree.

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
- Implement serialization using BFS.
- Implement deserialization using a Queue.
- Preserve the original tree structure.
- Write the time and space complexity.

---

### Exercise 4: Find Nodes at Distance K from a Target Node

**Difficulty:** Hard

**Problem:** Given the root of a Binary Tree, a target node, and an integer `k`, return all nodes that are exactly `k` edges away from the target node. Nodes can be located in the target's subtrees or elsewhere in the tree.

**Input:**

```text
          10
         /  \
        20   30
       / \   / \
      40 50 60 70

Target = 20
K = 2
```

**Output:**

```text
[30]
```

**Task:**
- Build a mapping of each node to its parent.
- Use BFS starting from the target node.
- Traverse left, right and parent connections.
- Avoid visiting the same node more than once.
- Write the time and space complexity.

---

### Exercise 5: Connect Nodes at the Same Level

**Difficulty:** Hard

**Problem:** Given the root of a Binary Tree, connect each node to the next node at the same level using a `next` pointer. The last node at each level should point to `null`.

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
10 → null

20 → 30 → null

40 → 50 → 60 → 70 → null
```

**Task:**
- Implement using BFS.
- Connect nodes at each level using their `next` pointers.
- Ensure the last node at every level points to `null`.
- Write the time and space complexity.

---

## Practice Completion Checklist

- [ ] I can implement Zigzag Level Order Traversal.
- [ ] I understand how to track row and column positions.
- [ ] I can perform Vertical Order Traversal.
- [ ] I can serialize and deserialize a Binary Tree.
- [ ] I can find nodes at a given distance from a target.
- [ ] I can connect nodes at the same level.
- [ ] I can combine BFS with additional data structures.
- [ ] I can analyse time and space complexity.
