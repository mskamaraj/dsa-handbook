# Chapter – Binary Search

## 1. Introduction to Binary Search

### What is Binary Search?

Binary Search is an efficient searching algorithm used to find an element in a **sorted collection**.

Instead of checking each element one by one, Binary Search compares the target with the middle element and eliminates the half that cannot contain the target.

This process continues until the target is found or the search space becomes empty.

**Example:**

Find the target value `7` in the sorted array:

```text
Array:  [1, 3, 5, 7, 9, 11, 13]
                 ^
              Middle = 7
```

The middle element is `7`, so the target is found.

### Why do we need Binary Search?

When searching an element in a collection, Linear Search checks elements one by one. Its time complexity is **O(N)**.

Binary Search eliminates half of the remaining search space at every step. Its time complexity is **O(log N)**.

For example, when searching in 1,000,000 sorted elements:

- Linear Search may check up to 1,000,000 elements.
- Binary Search needs approximately 20 comparisons in the worst case.

Binary Search is useful because it:

- Searches large sorted collections efficiently.
- Reduces the number of comparisons.
- Helps find the first or last occurrence of an element.
- Helps identify boundaries such as floor, ceiling and insertion position.
- Can find an optimal answer when the search condition is monotonic.

### Real-World Applications

Binary Search and its underlying principle are useful in several real-world scenarios:

- **Dictionary lookup:** Find a word using alphabetical order.
- **Contact directory:** Locate a name in a sorted list of contacts.
- **Product catalogue:** Find a product or price in a catalogue sorted by name or price.
- **Sorted records:** Find a record or the position where a value should appear.
- **Capacity planning:** Find the minimum capacity required when a feasibility check changes monotonically.
- **Scheduling:** Find the minimum time or resource value that satisfies a given condition.

### Data Structures Where Binary Search Can Be Used

Binary Search works best when the search space is ordered and its middle element can be accessed efficiently.

| Data Structure | Applicability | Explanation |
|---|---|---|
| Sorted Array | Yes | Direct index access allows efficient access to the middle element. |
| Sorted Dynamic Array | Yes | Supports indexed access, making it suitable for Binary Search. |
| Sorted Matrix | In suitable cases | Can be applied when rows or the entire matrix follow a defined sorted order. |
| Binary Search Tree | Related search principle | Search follows comparisons through the left or right subtree. This is tree searching, not the classic array-based Binary Search algorithm. |
| Linked List | Not efficient | Reaching the middle requires traversal, so the usual performance benefit is lost. |
| Hash Table / Hash Set | No | These structures use hashing and do not maintain sorted positional order. |

**Remember:**
- Binary Search is an algorithm, not a data structure.
- A sorted array is the most common structure used to demonstrate Binary Search.
- Binary Search can also be applied to an ordered range of possible answers when a condition is monotonic.

### When can we use Binary Search?

Before applying Binary Search, check:

1. Is the data sorted, or can the possible answers be arranged in an ordered range?
2. Can a comparison or condition tell us which half can be safely eliminated?
3. Does the search space have a monotonic property, where the condition changes in one direction and does not switch back?

If these conditions hold, Binary Search may be a suitable approach.

---

## 2. Examples and Practice

### 2.1. Understand the Search Process

Consider the following sorted array. Find the target value `9`.

```text
Array:  [1, 3, 5, 7, 9, 11, 13]
```

**Step 1:** Find the middle element.

- Middle element = `7`
- Target `9` is greater than `7`.
- Eliminate the left half, including `7`.

```text
          [9, 11, 13]
```

**Step 2:** Find the middle element of the remaining search space.

- Middle element = `11`
- Target `9` is smaller than `11`.
- Search the left half.

```text
          [9]
```

**Step 3:** Compare the remaining element.

- Middle element = `9`
- Target found.

### 2.2. Practice Exercise 1

Consider the following sorted array:

```text
Array:  [2, 4, 6, 8, 10, 12, 14, 16]
Target: 12
```

**Questions:**

1. What is the first middle element?
2. Should the next search happen in the left or right half?
3. What is the next middle element?
4. How many comparisons are required to find the target?
5. What is the index of the target?

### 2.3. Practice Exercise 2

Consider the following sorted array:

```text
Array:  [5, 10, 15, 20, 25, 30, 35, 40, 45]
Target: 18
```

**Questions:**

1. What is the first middle element?
2. Which half should be eliminated?
3. What is the next middle element?
4. Is the target present in the array?
5. How many comparisons are required before concluding that the target is not present?

---

## 3. Quick Revision

| Concept | Remember |
|---|---|
| Binary Search | Searches by repeatedly dividing the search space in half |
| Requirement | Sorted data or an ordered search space |
| Middle Element | The element checked at each step |
| Search Space | The range in which the target may exist |
| Time Complexity | O(log N) |
| Space Complexity | O(1) for the iterative approach |
| Common Use | Searching sorted data and finding boundaries |

**Challenge:** Explain how Binary Search eliminates half of the search space at each step. Try solving the practice exercises without looking at the example.
