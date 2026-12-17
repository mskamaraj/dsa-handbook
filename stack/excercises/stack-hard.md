# Stack - Hard Practice Exercises

## Level 1: Advanced Monotonic Stack

### Exercise 1: Largest Rectangle in Histogram

**Difficulty:** Hard

**Problem:** Given an array where each value represents the height of a histogram bar and each bar has width 1, find the largest rectangular area that can be formed.

**Input:**

```text
[2, 1, 5, 6, 2, 3]
```

**Output:**

```text
10
```

**Task:**
- Use a Monotonic Stack to track bar indices.
- For each bar, determine the nearest smaller bar on both sides.
- Calculate the maximum rectangle area.
- Write the time and space complexity.

---

### Exercise 2: Maximal Rectangle

**Difficulty:** Hard

**Problem:** Given a binary matrix containing only `0` and `1`, find the largest rectangle containing only `1`s.

**Input:**

```text
[
  [1, 0, 1, 0, 0],
  [1, 0, 1, 1, 1],
  [1, 1, 1, 1, 1],
  [1, 0, 0, 1, 0]
]
```

**Output:**

```text
6
```

**Task:**
- Convert each row into histogram heights using the rows processed so far.
- Apply the Largest Rectangle in Histogram approach for each row.
- Track the maximum area across all rows.
- Write the time and space complexity.

---

## Level 2: Advanced Stack Design and Processing

### Exercise 3: Trapping Rain Water

**Difficulty:** Hard

**Problem:** Given an array representing the heights of elevation bars, calculate how much rainwater can be trapped between the bars.

**Input:**

```text
[0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]
```

**Output:**

```text
6
```

**Task:**
- Solve the problem using a Stack of indices.
- Identify the left and right boundaries when a valley is closed.
- Calculate the trapped water for each completed section.
- Write the time and space complexity.

---

### Exercise 4: Basic Calculator

**Difficulty:** Hard

**Problem:** Given a string containing a valid arithmetic expression with non-negative integers, `+`, `-`, parentheses and spaces, evaluate the expression.

**Input:**

```text
"(1+(4+5+2)-3)+(6+8)"
```

**Output:**

```text
23
```

**Task:**
- Use a Stack to preserve the calculation state when entering parentheses.
- Handle multi-digit numbers and whitespace.
- Respect the order implied by parentheses and signs.
- Write the time and space complexity.

---

### Exercise 5: Maximum Frequency Stack

**Difficulty:** Hard

**Problem:** Design a data structure that supports `push(x)` and `pop()`. The pop operation should remove the element with the highest frequency. When multiple elements have the same frequency, remove the most recently pushed one among them.

**Input:**

```text
push(5)
push(7)
push(5)
push(7)
push(4)
push(5)
pop()
pop()
pop()
pop()
```

**Output:**

```text
5
7
5
4
```

**Task:**
- Track the frequency of each value.
- Maintain groups of values by frequency.
- Use Stack behavior to resolve ties by recency.
- Aim for O(1) average time for both operations.
- Write the time and space complexity.

---

## Practice Completion Checklist

- [ ] I can use a Monotonic Stack to find boundaries efficiently.
- [ ] I can solve histogram and matrix rectangle problems.
- [ ] I can calculate trapped water using a Stack.
- [ ] I can use a Stack to evaluate expressions with parentheses.
- [ ] I can design a frequency-aware Stack data structure.
- [ ] I can explain the time and space complexity of my solutions.
