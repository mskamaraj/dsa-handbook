# Recursion - Hard Practice Exercises

## Level 1: Explore Multiple Choices

### Exercise 1: Generate All Permutations of a String

**Difficulty:** Hard

**Problem:** Given a string containing distinct characters, generate all possible permutations of the string.

**Input:**

```text
abc
```

**Output:**

```text
["abc", "acb", "bac", "bca", "cab", "cba"]
```

**Task:**
- Select one character at a time for the current position.
- Explore the remaining choices recursively.
- Ensure each permutation is generated exactly once.
- Write the time and space complexity.

---

### Exercise 2: Solve the Subset Sum Problem

**Difficulty:** Hard

**Problem:** Given an array of positive integers and a target sum, determine whether there is a subset whose elements add up to the target. Each array element can be selected at most once.

**Input:**

```text
arr = [3, 4, 5, 2]
target = 9
```

**Output:**

```text
true
```

**Explanation:**

One valid subset is `[4, 5]`.

**Task:**
- At each position, explore selecting or not selecting the current element.
- Define base conditions for a completed or unsuccessful search.
- Write the time and space complexity.

---

## Level 2: Backtracking

### Exercise 3: Generate Combinations for a Target Sum

**Difficulty:** Hard

**Problem:** Given an array of distinct positive integers and a target value, generate all unique combinations that sum to the target. You may use each candidate number more than once.

**Input:**

```text
candidates = [2, 3, 6, 7]
target = 7
```

**Output:**

```text
[[2, 2, 3], [7]]
```

**Task:**
- Explore possible candidate choices recursively.
- Allow a candidate to be reused.
- Avoid generating duplicate combinations in a different order.
- Write the time and space complexity.

---

### Exercise 4: Solve the Rat in a Maze Problem

**Difficulty:** Hard

**Problem:** Given an `N x N` maze, find all valid paths from the top-left cell to the bottom-right cell. A cell with value `1` is open, and a cell with value `0` is blocked.

The rat can move up, down, left, or right. A path must not visit the same cell more than once.

**Input:**

```text
maze = [
    [1, 1, 0],
    [1, 1, 0],
    [0, 1, 1]
]
```

**Output:**

```text
All valid paths from (0, 0) to (2, 2)
```

**Task:**
- Explore each valid movement recursively.
- Track visited cells to prevent cycles within a path.
- Backtrack when a path cannot reach the destination.
- Write the time and space complexity.

---

### Exercise 5: Solve the N-Queens Problem

**Difficulty:** Hard

**Problem:** Given an integer `N`, place `N` queens on an `N x N` chessboard such that no two queens attack each other. No two queens can share the same row, column, or diagonal.

Generate all valid board configurations.

**Input:**

```text
4
```

**Output:**

```text
All valid configurations of 4 queens on a 4 x 4 board
```

**Task:**
- Place one queen in each row.
- Explore valid column positions recursively.
- Check column and diagonal constraints before placing a queen.
- Backtrack when a placement prevents a valid solution.
- Write the time and space complexity.

---

## Practice Completion Checklist

- [ ] I can explore multiple choices using recursion.
- [ ] I understand the choose, explore, and undo pattern.
- [ ] I can use backtracking to explore possible solutions.
- [ ] I can identify and prune invalid choices.
- [ ] I can analyse time and space complexity.
