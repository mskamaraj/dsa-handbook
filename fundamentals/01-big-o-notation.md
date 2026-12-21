# Chapter 1 – Big O Notation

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

```java
int first = arr[0];
```

Accessing an element by index takes constant time, whether the array contains 10 or 1,000,000 elements.

**Time Complexity: O(1)**

### 2.2. O(log N) – Logarithmic Time

The search space is reduced by a constant factor at every step. Binary Search divides the search space by two.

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

Study each code example and identify its time complexity before checking the answer. Focus on how the number of operations changes as the input grows.

### 7.1. O(1) – Constant Time

The number of operations stays approximately constant, regardless of input size.

**Example 1: Access an array element by index**

```python
arr = [10, 20, 30, 40, 50]
print(arr[2])  # Output: 30
```

**Example 2: Retrieve a value from a dictionary**

```python
employee = {"id": 101, "name": "Ravi", "age": 30}
print(employee["name"])  # Output: Ravi
```

**Example 3: Check whether an item exists in a set**

```python
passed_tests = {101, 102, 103, 104}
print(103 in passed_tests)  # Output: True
```

**Example 4: Check whether a number is even**

```python
def is_even(number):
    return number % 2 == 0

print(is_even(100))  # Output: True
```

**Example 5: Swap two variables**

```python
a = 10
b = 20
a, b = b, a
print(a, b)  # Output: 20 10
```

**Example 6: Update a dictionary entry**

```python
frequency = {"apple": 2, "banana": 3}
frequency["apple"] = 5
print(frequency)
```

**Example 7: Push an item onto a stack**

```python
stack = [10, 20, 30]
stack.append(40)
print(stack)
```

**Example 8: Return a fixed value**

```python
def get_status():
    return "PASS"
```

**Expected Time Complexity: O(1)** for each example, assuming the usual average-case dictionary/set operations and stack append.

### 7.2. O(N) – Linear Time

The number of operations grows proportionally with the input size.

**Example 1: Print every element in a list**

```python
arr = [10, 20, 30, 40, 50]

for number in arr:
    print(number)
```

**Example 2: Find the sum of all numbers**

```python
arr = [10, 20, 30, 40, 50]
total = 0

for number in arr:
    total += number

print(total)  # Output: 150
```

**Example 3: Count even numbers**

```python
arr = [1, 2, 3, 4, 5, 6]
count = 0

for number in arr:
    if number % 2 == 0:
        count += 1

print(count)  # Output: 3
```

**Example 4: Find a number in a list**

```python
arr = [10, 20, 30, 40, 50]
target = 40

for number in arr:
    if number == target:
        print("Found")
        break
```

Worst-case time complexity is O(N); the loop may stop earlier if the target is found.

**Example 5: Process two separate lists**

```python
employees = ["Ravi", "Priya", "Arun"]
projects = ["Ads", "Payments"]

for employee in employees:
    print(employee)

for project in projects:
    print(project)
```

**Time Complexity: O(N + M)**, where N is the number of employees and M is the number of projects.

### 7.3. O(N²) – Quadratic Time

Two nested loops that each iterate over N elements commonly result in quadratic time complexity.

**Example 1: Print every possible pair of numbers**

```python
arr = [10, 20, 30]

for first in arr:
    for second in arr:
        print(first, second)
```

**Example 2: Print every unique pair of numbers**

```python
arr = [10, 20, 30]

for i in range(len(arr)):
    for j in range(i + 1, len(arr)):
        print(arr[i], arr[j])
```

The inner loop runs fewer times as i increases, but the total number of pairs still grows quadratically.

**Example 3: Match every student with every subject**

```python
students = ["Ravi", "Priya", "Arun"]
subjects = ["Maths", "Science"]

for student in students:
    for subject in subjects:
        print(student, subject)
```

**Time Complexity: O(N × M)**, where N is the number of students and M is the number of subjects. If both lists have the same size, this becomes O(N²).

### 7.4. O(log N) – Logarithmic Time

**Example: Binary Search**

```python
def binary_search(arr, target):
    left = 0
    right = len(arr) - 1

    while left <= right:
        mid = (left + right) // 2

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1


arr = [10, 20, 30, 40, 50, 60, 70, 80]
print(binary_search(arr, 70))  # Output: 6
```

The search range is approximately halved in every iteration.

**Time Complexity: O(log N)**

### 7.5. O(N log N) – Linearithmic Time

**Example: Merge Sort**

Merge Sort repeatedly divides an array into smaller parts and merges the sorted parts.

**Time Complexity: O(N log N)**

### 7.6. Simplifying Big O Expressions

**Drop constant factors**

Big O describes the rate of growth, so constant multipliers are ignored.

```text
O(2N)  → O(N)
O(5N)  → O(N)
O(10)  → O(1)
```

**Drop non-dominant terms**

Keep the term that grows fastest as N increases.

```text
O(N² + N)    → O(N²)
O(N + log N) → O(N)
```

### 7.7. Practice: Analyse Sorting Strings

Consider an array containing N strings. Each string contains up to K characters.

1. Sorting the characters within one string takes O(K log K).
2. Sorting the characters in all N strings takes O(N × K log K).
3. Sorting the array of N strings using a comparison sort takes O(N log N) string comparisons.
4. If comparing two strings can take O(K), sorting the array takes O(N × K log N).

**Combined Time Complexity:**

```text
O(N × K log K) + O(N × K log N)
= O(NK(log K + log N))
```

This analysis assumes string comparisons take O(K) in the worst case and each string has at most K characters.

### 7.8. Compare the Growth

The following table shows representative operation counts for common complexity classes. For O(N + M), assume M = N. For O(N × M), assume M = N.

| N | O(1) | O(log N) (approx.) | O(N) | O(N + M) | O(N × M) | O(N²) |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1 | 1 | 1 | 2 | 1 | 1 |
| 10 | 1 | 4 | 10 | 20 | 100 | 100 |
| 100 | 1 | 7 | 100 | 200 | 10,000 | 10,000 |
| 1,000 | 1 | 10 | 1,000 | 2,000 | 1,000,000 | 1,000,000 |
| 10,000 | 1 | 14 | 10,000 | 20,000 | 100,000,000 | 100,000,000 |

The logarithmic values are rounded up. These are illustrative growth counts, not exact runtime measurements.

### 7.9. Self-Practice Questions

Try these without looking at the examples above:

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

For each question, identify the time complexity and auxiliary space complexity where applicable.

**Challenge:** Write a small code example for O(1), O(log N), O(N), O(N log N) and O(N²). Explain how the number of operations changes as N increases.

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
