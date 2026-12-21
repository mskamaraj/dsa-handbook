# Chapter – Big O Notation

## 1. Introduction to Big O Notation

### What is Big O Notation?

Big O notation describes how the time or memory required by an algorithm grows as the input size increases.

It helps us compare algorithms without depending on a specific computer, programming language or execution environment.

**Example:**

To find a number in an array, we can check every element one by one (Linear Search), or repeatedly eliminate half of a sorted array (Binary Search). Both solve the same problem, but their performance grows differently as the input becomes larger.

### Why do we need Big O Notation?

Big O helps us:

- Compare different solutions to the same problem.
- Understand how an algorithm behaves with large inputs.
- Identify performance bottlenecks.
- Choose suitable algorithms and data structures.
- Understand how a solution scales as input size increases.

### What is Input Size?

Input size represents the amount of data an algorithm processes. It is commonly represented by **N**.

| Input | Input Size |
|---|---|
| Array | Number of elements |
| String | Number of characters |
| Linked List | Number of nodes |
| Tree | Number of nodes |
| Graph | Number of vertices (V) and edges (E) |

---

## 2. Common Time Complexities

Time complexity describes how the number of operations grows as input size increases. It does not represent exact execution time in seconds.

### 2.1. O(1) – Constant Time

The number of operations does not grow with input size.

**Example:**

```java
int first = arr[0];
```

Accessing an element by index takes constant time, whether the array contains 10 or 1,000,000 elements.

**Time Complexity: O(1)**

### 2.2. O(log N) – Logarithmic Time

The search space is reduced by a constant factor at every step. Binary Search divides the search space by two.

**Example:**

```java
int left = 0;
int right = arr.length - 1;

while (left <= right) {
    int mid = left + (right - left) / 2;

    if (arr[mid] == target) {
        return mid;
    } else if (arr[mid] < target) {
        left = mid + 1;
    } else {
        right = mid - 1;
    }
}
```

At each iteration, approximately half of the remaining elements are eliminated.

**Time Complexity: O(log N)**

### 2.3. O(N) – Linear Time

The number of operations grows proportionally with the input size.

**Example:**

```java
int max = arr[0];

for (int i = 1; i < arr.length; i++) {
    if (arr[i] > max) {
        max = arr[i];
    }
}
```

The loop visits each element once.

**Time Complexity: O(N)**

### 2.4. O(N log N) – Linearithmic Time

The algorithm performs logarithmic work across approximately N elements or processes.

**Example:** Merge Sort divides the array into smaller parts, sorts them and merges the results.

**Time Complexity: O(N log N)**

### 2.5. O(N²) – Quadratic Time

The number of operations grows approximately with the square of the input size. This commonly happens with two nested loops that each run N times.

**Example:**

```java
for (int i = 0; i < arr.length; i++) {
    for (int j = 0; j < arr.length; j++) {
        System.out.println(arr[i] + ", " + arr[j]);
    }
}
```

For every element, the inner loop visits all N elements.

**Time Complexity: O(N²)**

### 2.6. O(2ᴺ) – Exponential Time

The number of operations can double when one more input element is added. This often occurs when an algorithm explores two choices at every step.

**Example:** Generating all possible subsets of a set.

**Time Complexity: O(2ᴺ)**

### 2.7. Comparing Common Complexities

| Complexity | Name | Typical Example |
|---|---|---|
| O(1) | Constant | Array index access |
| O(log N) | Logarithmic | Binary Search |
| O(N) | Linear | Linear Search |
| O(N log N) | Linearithmic | Merge Sort |
| O(N²) | Quadratic | Two nested loops |
| O(2ᴺ) | Exponential | Generating all subsets |

As input size grows, algorithms with lower growth rates generally scale better. Actual performance also depends on implementation details and the input.

---

## 3. How to Calculate Time Complexity?

Count how the main operations grow with input size. Focus on the growth rate rather than exact operation counts.

### 3.1. Single Loop

```java
for (int i = 0; i < n; i++) {
    System.out.println(i);
}
```

The loop executes N times.

**Time Complexity: O(N)**

### 3.2. Nested Loops

```java
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        System.out.println(i + j);
    }
}
```

The outer loop executes N times. For every outer iteration, the inner loop also executes N times.

Total operations grow as N × N.

**Time Complexity: O(N²)**

### 3.3. Consecutive Loops

```java
for (int i = 0; i < n; i++) {
    System.out.println(i);
}

for (int j = 0; j < n; j++) {
    System.out.println(j);
}
```

The loops execute N + N = 2N times. Ignore the constant factor.

**Time Complexity: O(N)**

### 3.4. Loop That Divides the Input

```java
int value = n;

while (value > 1) {
    value = value / 2;
}
```

The value is divided by two at every iteration.

**Time Complexity: O(log N)**

### 3.5. Nested Loops with Different Bounds

```java
for (int i = 0; i < n; i++) {
    for (int j = 0; j < i; j++) {
        System.out.println(i + j);
    }
}
```

The inner loop executes 0, 1, 2, ... up to N - 1 times. The total number of operations grows proportionally to N × (N - 1) / 2.

Ignore constants and lower-order terms.

**Time Complexity: O(N²)**

---

## 4. Rules for Simplifying Big O

### 4.1. Ignore Constant Factors

```text
O(2N) → O(N)
O(5N) → O(N)
O(10) → O(1)
```

### 4.2. Keep the Dominant Term

Keep the term that grows fastest.

```text
O(N² + N)       → O(N²)
O(N + log N)    → O(N)
O(N² + N log N) → O(N²)
```

### 4.3. Add Complexity for Consecutive Operations

For operations that run one after another, add their costs and simplify.

```text
O(N) + O(N) → O(2N) → O(N)
```

### 4.4. Multiply Complexity for Nested Operations

For nested loops, multiply the number of iterations when each loop's work is repeated by the other.

```text
O(N) × O(N) → O(N²)
```

**Remember:** These are useful rules of thumb. Always inspect loop bounds, early exits and the actual work performed inside each operation.

---

## 5. Best, Average and Worst Case

An algorithm may perform differently depending on the input.

Consider Linear Search in an array:

- **Best Case:** The target is the first element. One comparison is required – O(1).
- **Average Case:** The target is somewhere around the middle on average – O(N).
- **Worst Case:** The target is the last element or is not present. Up to N comparisons are required – O(N).

| Case | Meaning | Linear Search |
|---|---|---|
| Best | Minimum work for an input of size N | O(1) |
| Average | Expected work across typical inputs | O(N) |
| Worst | Maximum work for an input of size N | O(N) |

Big O is an asymptotic upper-bound notation. It is commonly used to describe worst-case growth, but Big O itself does not automatically mean worst case.

---

## 6. Space Complexity

Space complexity describes how memory usage grows with input size.

When analysing an algorithm, distinguish between:

- **Input Space:** Memory occupied by the input.
- **Auxiliary Space:** Extra memory used by the algorithm, excluding the input.

### 6.1. O(1) – Constant Space

```java
int sum = 0;

for (int i = 0; i < arr.length; i++) {
    sum += arr[i];
}
```

Only a fixed number of extra variables are used.

**Auxiliary Space: O(1)**

### 6.2. O(N) – Linear Space

```java
int[] copy = new int[arr.length];

for (int i = 0; i < arr.length; i++) {
    copy[i] = arr[i];
}
```

The new array grows with the input size.

**Auxiliary Space: O(N)**

### 6.3. Recursive Space

Recursive function calls use the call stack. Recursive Binary Search reduces the search range by half at each call.

**Auxiliary Space: O(log N)**

Iterative Binary Search uses a fixed number of variables.

**Auxiliary Space: O(1)**

---

## 7. Practice Exercises

For each example, identify the time complexity. Also determine the auxiliary space complexity where applicable.

1. Access the last element of an array using its index.
2. Find the sum of all elements in an array.
3. Search for an element using Linear Search.
4. Search for an element using Binary Search.
5. Print every pair of elements in an array using two nested loops.
6. Sort an array using Merge Sort.
7. Create a new array and copy all elements from the input array.
8. Divide a number by two repeatedly until it becomes one or less.
9. Run two separate loops, each iterating N times.
10. Generate all possible subsets of an array.

**Challenge:** Write a small Java code example for each of the following complexities: O(1), O(log N), O(N), O(N log N) and O(N²). Explain how the number of operations changes as N increases.

---

## 8. Quick Revision

| Concept | Remember |
|---|---|
| Big O | Describes the growth of time or space requirements |
| N | Input size |
| O(1) | Constant growth |
| O(log N) | Search space is repeatedly reduced |
| O(N) | Work grows linearly with input |
| O(N log N) | Common in efficient comparison sorting |
| O(N²) | Often caused by two nested loops |
| Time Complexity | Growth in operation count |
| Space Complexity | Growth in memory usage |
| Auxiliary Space | Extra memory used, excluding input |
| Dominant Term | Fastest-growing term determines simplified complexity |

**Learning Goal:** Learn to analyse code, estimate time and space complexity, and explain why one solution scales better than another.
