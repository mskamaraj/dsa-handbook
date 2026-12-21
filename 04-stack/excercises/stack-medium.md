# Stack - Medium Practice Exercises

## Level 1: Apply Stack to Sequences

### Exercise 1: Next Greater Element

**Difficulty:** Medium

**Problem:** Given an array of integers, find the next greater element for every element. The next greater element is the first greater element to its right. Return `-1` when no greater element exists.

**Input:**

```text
[4, 5, 2, 10, 8]
```

**Output:**

```text
[5, 10, 10, -1, -1]
```

**Task:**
- Use a Stack to store elements whose next greater element is not yet found.
- Pop elements when the current element is greater than the Stack top.
- Write the time and space complexity.

---

### Exercise 2: Daily Temperatures

**Difficulty:** Medium

**Problem:** Given an array where each value represents the temperature on a day, return the number of days to wait until a warmer temperature. Return `0` when no warmer day exists.

**Input:**

```text
[73, 74, 75, 71, 69, 72, 76, 73]
```

**Output:**

```text
[1, 1, 4, 2, 1, 1, 0, 0]
```

**Task:**
- Store unresolved day indices in a Stack.
- Use the current temperature to resolve earlier days.
- Write the time and space complexity.

---

## Level 2: Stack Design and Expression Processing

### Exercise 3: Min Stack

**Difficulty:** Medium

**Problem:** Design a Stack that supports `push`, `pop`, `top` and `getMin`. The `getMin` operation should return the minimum element currently in the Stack in O(1) time.

**Input:**

```text
push(5)
push(2)
push(8)
getMin()
pop()
getMin()
```

**Output:**

```text
2
2
```

**Task:**
- Design a way to track the minimum element as the Stack changes.
- Ensure `getMin` runs in O(1) time.
- Write the time and space complexity of each operation.

---

### Exercise 4: Evaluate Reverse Polish Notation

**Difficulty:** Medium

**Problem:** Given an expression in Reverse Polish Notation (postfix notation), evaluate it and return the result. Supported operators are `+`, `-`, `*` and `/`.

**Input:**

```text
["2", "1", "+", "3", "*"]
```

**Output:**

```text
9
```

**Task:**
- Push number tokens onto the Stack.
- When an operator appears, pop the required operands and apply the operator in the correct order.
- Write the time and space complexity.

---

### Exercise 5: Simplify a Unix Path

**Difficulty:** Medium

**Problem:** Given an absolute Unix path, simplify it by resolving `.`, `..` and repeated slashes.

**Input:**

```text
"/home//user/../documents/."
```

**Output:**

```text
"/home/documents"
```

**Task:**
- Split the path into components.
- Use a Stack to track the directory names that remain.
- Handle `..` without moving above the root directory.
- Write the time and space complexity.

---

### Exercise 6: Asteroid Collision

**Difficulty:** Medium

**Problem:** Given an array of integers representing asteroids moving in a row, positive values move right and negative values move left. When two asteroids collide, the smaller one explodes; equal-sized asteroids both explode. Return the state after all collisions.

**Input:**

```text
[5, 10, -5]
```

**Output:**

```text
[5, 10]
```

**Task:**
- Use a Stack to maintain asteroids that are still present.
- Identify when two asteroids move toward each other.
- Handle all collision outcomes.
- Write the time and space complexity.

---

## Practice Completion Checklist

- [ ] I can identify when a Monotonic Stack is useful.
- [ ] I can solve next-greater-element problems.
- [ ] I can design a Stack with an additional O(1) operation.
- [ ] I can evaluate postfix expressions.
- [ ] I can use a Stack to process paths and sequences.
- [ ] I can analyse time and space complexity.
