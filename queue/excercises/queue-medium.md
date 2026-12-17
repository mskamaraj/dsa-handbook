# Queue - Medium Practice Exercises

## Level 1: Queue Design

### Exercise 1: Implement a Circular Queue

**Difficulty:** Medium

**Problem:** Design a circular Queue with a fixed capacity. It should support `enQueue`, `deQueue`, `Front`, `Rear`, `isEmpty` and `isFull`.

**Input:**

```text
enQueue(10)
enQueue(20)
enQueue(30)
deQueue()
enQueue(40)
Front()
Rear()
```

**Output:**

```text
20
40
```

**Task:**
- Use an array of fixed capacity.
- Use modular arithmetic to wrap Front and Rear positions.
- Reuse the empty position created by Dequeue.
- Handle full and empty conditions.
- Write the time and space complexity of each operation.

---

### Exercise 2: Implement a Queue Using Two Stacks

**Difficulty:** Medium

**Problem:** Implement Queue operations using two Stacks. Your implementation should support `enqueue`, `dequeue`, `peek` and `isEmpty`.

**Input:**

```text
enqueue(1)
enqueue(2)
peek()
dequeue()
peek()
```

**Output:**

```text
1
1
2
```

**Task:**
- Use two Stacks to implement FIFO behavior.
- Decide when elements should move from the input Stack to the output Stack.
- Ensure elements are transferred only when required.
- Analyze the amortized time complexity of the operations.

---

## Level 2: Stream Processing and BFS

### Exercise 3: First Non-Repeating Character in a Stream

**Difficulty:** Medium

**Problem:** Given a stream of lowercase characters, after each character arrives, find the first non-repeating character seen so far. If no such character exists, return `#`.

**Input:**

```text
a a b c
```

**Output:**

```text
a # b b
```

**Task:**
- Use a Queue to maintain characters in arrival order.
- Use a frequency array or map to track character counts.
- Remove repeating characters from the Front.
- Write the time and space complexity.

---

### Exercise 4: Rotting Oranges

**Difficulty:** Medium

**Problem:** Given a grid where `0` represents an empty cell, `1` a fresh orange and `2` a rotten orange, find the minimum number of minutes until no fresh orange remains. Each minute, a rotten orange makes its adjacent fresh oranges rotten. Return `-1` if some fresh oranges can never become rotten.

**Input:**

```text
[
  [2, 1, 1],
  [1, 1, 0],
  [0, 1, 1]
]
```

**Output:**

```text
4
```

**Task:**
- Use a Queue to store the positions of all initially rotten oranges.
- Process all currently rotten oranges level by level.
- Add newly rotten oranges to the Queue.
- Track elapsed minutes and the number of fresh oranges.
- Write the time and space complexity.

---

### Exercise 5: Binary Tree Level Order Traversal

**Difficulty:** Medium

**Problem:** Given the root of a binary tree, return the values of its nodes level by level from left to right.

**Input:**

```text
        3
       / \
      9  20
         / \
        15  7
```

**Output:**

```text
[[3], [9, 20], [15, 7]]
```

**Task:**
- Use a Queue to process nodes level by level.
- Capture the number of nodes at the start of each level.
- Add the left and right children to the Queue when they exist.
- Write the time and space complexity.

---

## Practice Completion Checklist

- [ ] I can implement a Circular Queue.
- [ ] I can implement a Queue using Stacks.
- [ ] I can combine a Queue with a frequency map.
- [ ] I can solve grid problems using multi-source BFS.
- [ ] I can perform binary tree level-order traversal.
- [ ] I can analyze time and space complexity.
