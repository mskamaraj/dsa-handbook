# 01 – Introduction to Recursion

[← Back to Recursion Course](../README.md)

## 1. What Is Recursion?

Recursion is a programming technique in which a function calls itself to solve a problem by breaking it into smaller versions of the same problem.

Let's understand this with a simple problem.

**Problem: Calculate the sum of numbers from 1 to 5.**

We can represent the problem as:

```text
sum(5) = 5 + 4 + 3 + 2 + 1
```

Instead of calculating the entire sum at once, we can break it into smaller problems:

```text
sum(5) = 5 + sum(4)
sum(4) = 4 + sum(3)
sum(3) = 3 + sum(2)
sum(2) = 2 + sum(1)
sum(1) = 1
```

Notice the pattern:

- We are solving the same problem repeatedly.
- Each step reduces the input.
- Eventually, we reach a problem whose answer is already known.

This is the fundamental idea of recursion.

## 2. Why Do We Need Recursion?

Many programming problems involve repeating the same operation on smaller or nested parts of a problem.

Consider these examples:

**Example 1: Processing a folder structure**

A folder can contain files and other folders. Each subfolder can contain more folders.

To process all files, we need to apply the same operation at every folder level.

**Example 2: Traversing a tree**

A tree contains nodes, and each node can have child nodes. We need to perform the same operation on each child and its descendants.

**Example 3: Exploring possible solutions**

When solving a maze, we may explore one path, then continue exploring smaller decisions until we find a solution or reach a dead end.

These problems have something in common: **the same operation needs to be applied to smaller parts of the problem.**

Recursion provides a natural way to express this behavior.

## 3. A Simple Recursive Example

Let's implement the sum of the first N natural numbers.

### Using Iteration

```java
public int sum(int n) {
    int result = 0;

    for (int i = 1; i <= n; i++) {
        result += i;
    }

    return result;
}
```

### Using Recursion

```java
public int sum(int n) {

    if (n == 0) {
        return 0;
    }

    return n + sum(n - 1);
}
```

Calling:

```java
sum(5);
```

The problem is broken down as follows:

```text
sum(5) = 5 + sum(4)
sum(4) = 4 + sum(3)
sum(3) = 3 + sum(2)
sum(2) = 2 + sum(1)
sum(1) = 1 + sum(0)
sum(0) = 0
```

The final result is:

```text
5 + 4 + 3 + 2 + 1 + 0 = 15
```

Two important concepts make this recursive solution work:

**Base Condition:** Defines when the function should stop calling itself.

```java
if (n == 0) {
    return 0;
}
```

**Recursive Call:** The function calls itself with a smaller input.

```java
return n + sum(n - 1);
```

Without a valid base condition, recursive calls may continue indefinitely until the available call stack is exhausted.

We will understand these concepts in detail in the upcoming chapters.

## 4. Recursion vs Iteration

Both recursion and iteration can solve repetitive problems, but they approach repetition differently.

| Aspect | Iteration | Recursion |
|---|---|---|
| Repetition | Uses loops | Uses function calls |
| Termination | Loop condition becomes false | Base condition is reached |
| State management | Variables are updated between iterations | Each invocation maintains its own execution state |
| Memory | Usually constant auxiliary space | Uses call stack space |
| Execution flow | Moves to the next iteration | Calls a smaller problem and returns |

### When should we use iteration?

- Simple sequential operations.
- Array traversal.
- Counting and accumulation.
- When minimizing additional call stack usage is important.

### When should we consider recursion?

- Problems involving hierarchical structures.
- Problems that can be broken into smaller versions of themselves.
- Tree and graph traversal.
- Divide and conquer algorithms.
- Backtracking and exploring possible solutions.

Recursion is not always better than iteration. Choose the approach based on the problem structure, readability and memory constraints.

## 5. Real-World Applications

Recursion is commonly useful when processing nested or hierarchical data.

| Application | Recursive Operation |
|---|---|
| File System | Process files and nested folders |
| HTML DOM | Traverse parent and child elements |
| Organization Hierarchy | Process employees and reporting teams |
| Nested JSON | Process nested objects and arrays |
| Tree Data Structures | Traverse nodes and their subtrees |
| Maze Solving | Explore possible paths |

### Example: File System Traversal

Consider the following folder structure:

```text
Company
├── Engineering
│   ├── Backend
│   │   ├── service.java
│   │   └── config.json
│   └── Frontend
│       └── app.js
├── QA
│   ├── test1.java
│   └── test2.java
└── README.md
```

Suppose we need to count all files inside the `Company` folder.

The operation can be broken down as follows:

1. Count the files directly inside the current folder.
2. Identify all subfolders.
3. Apply the same counting operation to each subfolder.
4. Add the results returned by the subfolders.

The same operation works regardless of how deeply nested the folder structure is.

This is a natural application of recursion.

## 6. Hands-on Thinking

Before learning how to implement recursive solutions, think about whether the following problems can be broken into smaller versions of themselves.

For each problem, consider:

- Can I solve a smaller version of the same problem?
- What should be the smallest problem I can solve directly?
- How can I use the smaller result to solve the original problem?

### Problem 1: Sum of Numbers

Calculate the sum of numbers from 1 to N.

```text
Input: 5
Output: 15
```

### Problem 2: Factorial

Calculate the factorial of a given number.

```text
Input: 5
Output: 120
```

### Problem 3: Reverse a String

Reverse a given string.

```text
Input: "hello"
Output: "olleh"
```

### Problem 4: Count Files in a Folder

Given a folder containing files and nested subfolders, calculate the total number of files.

### Problem 5: Traverse a Tree

Given a tree, visit every node and process its value.

## 7. Completion Checklist

- [ ] I understand what recursion is.
- [ ] I can explain why recursion is useful.
- [ ] I can identify problems that involve smaller versions of the same problem.
- [ ] I understand the difference between recursion and iteration.
- [ ] I can identify real-world applications of recursion.
- [ ] I can recognize problems that may be suitable for recursive solutions.

## Learning Outcome

Understand recursion as a problem-solving technique in which a problem is reduced into smaller versions of itself.

The goal is not to memorize recursive implementations, but to recognize when recursion can provide a natural way to solve a problem.

## Next Chapter

**Understanding Program Execution – Process, Thread, Stack and Heap.** Learn how programs execute, how function calls are managed, and how memory is used before exploring recursive calls internally.
