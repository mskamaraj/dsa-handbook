# Recursion - Medium Practice Exercises

## Level 1: Work with Recursive Results

### Exercise 1: Check Whether an Array Is Sorted

**Difficulty:** Medium

**Problem:** Given an array of integers, determine whether it is sorted in non-decreasing order using recursion.

**Input:**

```text
[10, 20, 20, 40, 50]
```

**Output:**

```text
true
```

**Task:**
- Compare adjacent elements using recursion.
- Return `false` as soon as an out-of-order pair is found.
- Write the time and space complexity.

---

### Exercise 2: Find the First Occurrence of a Target

**Difficulty:** Medium

**Problem:** Given an array of integers and a target value, return the index of the target's first occurrence using recursion. Return `-1` if the target does not exist.

**Input:**

```text
arr = [4, 7, 2, 7, 9]
target = 7
```

**Output:**

```text
1
```

**Task:**
- Use an index to track the current position.
- Stop when the target is found or the array ends.
- Write the time and space complexity.

---

## Level 2: Understand Multiple Recursive Calls

### Exercise 3: Calculate the Nth Fibonacci Number

**Difficulty:** Medium

**Problem:** Given a non-negative integer `N`, return the Nth Fibonacci number using the basic recursive approach.

The sequence starts with `F(0) = 0` and `F(1) = 1`. Each subsequent number is the sum of the previous two numbers.

**Input:**

```text
6
```

**Output:**

```text
8
```

**Task:**
- Implement using two recursive calls.
- Identify both base conditions.
- Draw the recursive call structure for `N = 4`.
- Write the time and space complexity.

---

### Exercise 4: Generate All Subsequences of a String

**Difficulty:** Medium

**Problem:** Given a string, generate all possible subsequences while preserving the relative order of characters. A character can either be included or excluded.

**Input:**

```text
abc
```

**Output:**

```text
["", "a", "b", "c", "ab", "ac", "bc", "abc"]
```

**Task:**
- At each position, explore the choice to include or exclude the character.
- Use recursion to explore both choices.
- Ensure every subsequence is generated exactly once.
- Write the time and space complexity.

---

### Exercise 5: Count Ways to Reach the Nth Stair

**Difficulty:** Medium

**Problem:** You are standing at the bottom of a staircase with `N` steps. You can climb either one step or two steps at a time. Return the number of distinct ways to reach the top.

**Input:**

```text
4
```

**Output:**

```text
5
```

**Task:**
- Identify the choices available at each step.
- Define the base conditions.
- Express the solution using multiple recursive calls.
- Draw the recursive call structure for `N = 4`.
- Write the time and space complexity.

---

## Practice Completion Checklist

- [ ] I can use recursive calls to explore multiple choices.
- [ ] I can combine results returned by recursive calls.
- [ ] I can draw and trace a recursive call structure.
- [ ] I can identify repeated calculations.
- [ ] I can analyse time and space complexity.
