# Queue - Hard Practice Exercises

## Level 1: Monotonic Deque

### Exercise 1: Sliding Window Maximum

**Difficulty:** Hard

**Problem:** Given an array of integers and a window size K, find the maximum value in every contiguous window of size K.

**Input:**

```text
nums = [1, 3, -1, -3, 5, 3, 6, 7]
k = 3
```

**Output:**

```text
[3, 3, 5, 5, 6, 7]
```

**Task:**
- Use a Deque to store indices of candidate maximum elements.
- Remove indices that are outside the current window from the Front.
- Remove smaller or equal elements from the Rear.
- The Front should represent the maximum element in the current window.
- Write the time and space complexity.

---

## Level 2: Advanced BFS and Shortest Path

### Exercise 2: Shortest Path in a Binary Matrix

**Difficulty:** Hard

**Problem:** Given an N × N binary matrix, find the length of the shortest clear path from the top-left cell to the bottom-right cell. A cell with value `0` is clear and a cell with value `1` is blocked. Movement is allowed in eight directions. Return `-1` if no clear path exists.

**Input:**

```text
[
  [0, 1],
  [1, 0]
]
```

**Output:**

```text
-1
```

**Task:**
- Use BFS with a Queue to explore cells by increasing path length.
- Track visited cells to avoid processing a cell repeatedly.
- Consider all eight possible movement directions.
- Return the shortest path length when the destination is reached.
- Write the time and space complexity.

---

### Exercise 3: Open the Lock

**Difficulty:** Hard

**Problem:** A lock has four wheels, each showing a digit from 0 to 9. Each wheel can rotate forward or backward, wrapping between 0 and 9. Given a list of dead-end combinations and a target combination, find the minimum number of turns required to reach the target from `"0000"`. Return `-1` if it is impossible.

**Input:**

```text
deadends = ["0201", "0101", "0102", "1212", "2002"]
target = "0202"
```

**Output:**

```text
6
```

**Task:**
- Model each lock combination as a state.
- Use BFS to explore states reachable in one turn.
- Use a Set to avoid revisiting states and to skip dead ends.
- Track the number of turns level by level.
- Write the time and space complexity.

---

### Exercise 4: Minimum Knight Moves

**Difficulty:** Hard

**Problem:** Given a chessboard that extends infinitely in all directions, find the minimum number of moves a knight needs to reach a target position `(x, y)` starting from `(0, 0)`.

**Input:**

```text
x = 5
y = 5
```

**Output:**

```text
4
```

**Task:**
- Model each board position as a state.
- Use BFS to explore the eight possible knight moves.
- Track visited positions to avoid repeated work.
- Use symmetry or coordinate bounds to keep the search manageable.
- Write the time and space complexity.

---

## Practice Completion Checklist

- [ ] I can use a Monotonic Deque for sliding window problems.
- [ ] I can model grid cells as BFS states.
- [ ] I can find shortest paths in unweighted state spaces.
- [ ] I can use a visited set to avoid repeated exploration.
- [ ] I can process BFS level by level to count steps.
- [ ] I can analyze time and space complexity.
