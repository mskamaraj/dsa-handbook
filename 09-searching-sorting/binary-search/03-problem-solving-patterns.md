# Chapter – Binary Search Problem-Solving Patterns

## 1. Understanding Binary Search Patterns

Binary Search is not limited to finding an exact element in a sorted array. By changing how we update the search boundaries, we can solve different problems such as finding occurrences, boundaries, closest values and optimal answers.

### 1.1. Common Binary Search Patterns

| Order | Pattern | What It Finds |
|---:|---|---|
| 1 | Exact Search | Index of a target in sorted data |
| 2 | First Occurrence | First index where the target appears |
| 3 | Last Occurrence | Last index where the target appears |
| 4 | Lower Bound | First element greater than or equal to the target |
| 5 | Upper Bound | First element strictly greater than the target |
| 6 | Floor | Largest element less than or equal to the target |
| 7 | Ceiling | Smallest element greater than or equal to the target |
| 8 | Closest Element | Element with the smallest difference from the target |
| 9 | Search in Rotated Array | Find an element in a sorted array rotated at a pivot |
| 10 | Binary Search on Answer | Find the minimum or maximum feasible answer in an ordered range |

### 1.2. Exact Search

Use this pattern when the goal is to find a target in a sorted array.

**Approach:**

- If the middle element equals the target, return its index.
- If the middle element is smaller, search the right half.
- If the middle element is greater, search the left half.

**Example:**

```text
Array:  [2, 4, 6, 8, 10, 12]
Target: 8
Output: 3
```

### 1.3. First and Last Occurrence

When an array contains duplicate values, regular Binary Search may return any matching index. To find the first or last occurrence, continue searching even after finding the target.

**First Occurrence:**

- When the middle element equals the target, store the index as a possible answer.
- Continue searching the left half.
- Return the stored index after the search ends.

**Last Occurrence:**

- When the middle element equals the target, store the index as a possible answer.
- Continue searching the right half.
- Return the stored index after the search ends.

**Example:**

```text
Array:  [1, 2, 4, 4, 4, 6, 8]
Target: 4

First occurrence: Index 2
Last occurrence:  Index 4
```

### 1.4. Lower Bound and Upper Bound

These patterns help find positions around a target in a sorted array.

- **Lower Bound:** Index of the first element greater than or equal to the target.
- **Upper Bound:** Index of the first element strictly greater than the target.

**Example:**

```text
Array:  [1, 2, 4, 4, 6, 8]
Target: 4

Lower Bound: Index 2
Upper Bound: Index 4
```

If no qualifying element exists, both patterns return the array length.

### 1.5. Floor and Ceiling

These patterns find the nearest values on either side of a target.

- **Floor:** Largest element less than or equal to the target.
- **Ceiling:** Smallest element greater than or equal to the target.

**Example:**

```text
Array:  [1, 2, 3, 5, 6, 8, 10]
Target: 4

Floor:   3
Ceiling: 5
```

### 1.6. Closest Element

Use this pattern when the goal is to find the element with the smallest absolute difference from the target.

**Approach:**

1. Use Binary Search to find the target or the position where it would be inserted.
2. Compare the neighbouring elements around that position.
3. Return the element with the smaller difference.

**Example:**

```text
Array:  [1, 3, 6, 8, 10]
Target: 7
Output: 6
```

If two elements have the same difference, follow the tie-breaking rule given in the problem.

### 1.7. Search in a Rotated Sorted Array

A sorted array may be rotated at an unknown pivot.

**Example:**

```text
Original: [0, 1, 2, 4, 5, 6, 7]
Rotated:  [4, 5, 6, 7, 0, 1, 2]
```

**Approach:**

1. Find the middle element.
2. Identify which half is sorted.
3. Check whether the target lies within the sorted half.
4. Search the appropriate half and repeat.

This approach works in logarithmic time for a rotated sorted array with distinct elements.

### 1.8. Binary Search on Answer

Sometimes the problem does not ask us to find an element in an array. Instead, it asks for the minimum or maximum value that satisfies a condition.

This is called **Binary Search on Answer**.

**Example:** Find the minimum eating speed required to finish all banana piles within a given number of hours.

**Approach:**

1. Define the minimum and maximum possible answers.
2. Check whether the middle value satisfies the condition.
3. If it satisfies the condition, try to find a smaller or larger valid answer, depending on the problem.
4. If it does not satisfy the condition, eliminate the half that cannot contain a valid answer.
5. Continue until the optimal answer is found.

**Important:** The feasibility condition must be monotonic. For example, if a speed is sufficient, every higher speed should also be sufficient.

---

## 2. How to Identify the Right Pattern?

Read the problem carefully and identify what it is asking you to find.

| Problem Requirement | Pattern to Consider |
|---|---|
| Find whether a target exists | Exact Search |
| Find the first matching index | First Occurrence |
| Find the last matching index | Last Occurrence |
| Find the first value greater than or equal to target | Lower Bound |
| Find the first value greater than target | Upper Bound |
| Find the largest value not greater than target | Floor |
| Find the smallest value not less than target | Ceiling |
| Find the value closest to target | Closest Element |
| Search in a rotated sorted array | Rotated Array Search |
| Find the minimum or maximum feasible value | Binary Search on Answer |

### A Useful Checklist

Before applying Binary Search, ask:

1. Is the input sorted or rotated sorted?
2. Is there an ordered range of possible answers?
3. Can I eliminate one half of the search space safely?
4. If searching for an optimal answer, is the feasibility condition monotonic?
5. Do I need an exact match, a boundary or an optimal value?

---

## 3. Examples and Practice

Practice identifying and applying the patterns through the following exercises:

- [Easy Problems](exercises/easy.md)
- [Medium Problems](exercises/medium.md)
- [Hard Problems](exercises/hard.md)

---

## 4. Quick Revision

| Pattern | Key Idea |
|---|---|
| Exact Search | Return when the target is found |
| First Occurrence | Store match and continue left |
| Last Occurrence | Store match and continue right |
| Lower Bound | Find first value `>= target` |
| Upper Bound | Find first value `> target` |
| Floor | Find largest value `<= target` |
| Ceiling | Find smallest value `>= target` |
| Closest Element | Compare nearest candidates |
| Rotated Array Search | Identify the sorted half |
| Binary Search on Answer | Search an ordered answer range using a monotonic condition |

**Challenge:** For each exercise, identify the Binary Search pattern before writing the code. Explain why one half of the search space can be eliminated at every step.
