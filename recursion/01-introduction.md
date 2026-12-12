# 01 – Introduction to Recursion

[← Back to Recursion Course](../README.md)

## 1. What Is Recursion?

Recursion is a programming technique in which a method calls itself to solve a problem by breaking it into smaller versions of the same problem.

Let's understand this with a simple example.

Suppose we need to calculate the sum of numbers from 1 to 5.

We can represent the problem as:

```text
sum(5) = 5 + 4 + 3 + 2 + 1
```

Instead of calculating everything at once, we can express it as:

```text
sum(5) = 5 + sum(4)
sum(4) = 4 + sum(3)
sum(3) = 3 + sum(2)
sum(2) = 2 + sum(1)
sum(1) = 1 + sum(0)
```

Notice that we are solving the same problem with a smaller input each time.

This is the fundamental idea of recursion.

## 2. Why Do We Need Recursion?

Consider the problem of calculating the sum of the first N natural numbers.

We can solve this using a loop:

```java
int sum = 0;

for (int i = 1; i <= 5; i++) {
    sum += i;
}
```

We can also express the same problem recursively:

```java
int sum(int n) {
    if (n == 0) {
        return 0;
    }

    return n + sum(n - 1);
}
```

The recursive approach expresses the problem using a smaller version of itself.

For example:

```text
sum(5) = 5 + sum(4)
```

To calculate `sum(5)`, we first need the result of `sum(4)`.

Similarly, `sum(4)` depends on `sum(3)`.

We continue until we reach `sum(0)`, which gives us the stopping value.

**Why is this useful?**

Some problems naturally contain smaller versions of the same problem. Recursion allows us to express these relationships directly instead of manually managing every step.

For example:
- Processing nested folders.
- Traversing tree structures.
- Exploring multiple possible paths.
- Solving divide and conquer problems.

## 3. How Does Recursion Work Internally?

When a method calls itself, Java creates a new method call with its own execution state.

Each method call maintains information such as:

- Method parameters.
- Local variables.
- Where execution should continue after the method returns.
- The method's execution state.

These method calls are managed using a memory structure called the **Call Stack**.

Let's understand this with the following code:

```java
int sum(int n) {
    if (n == 0) {
        return 0;
    }

    return n + sum(n - 1);
}
```

When we call:

```java
sum(3);
```

The execution begins as follows:

```text
sum(3)
  → 3 + sum(2)
        → 2 + sum(1)
              → 1 + sum(0)
```

At this point, `sum(0)` returns `0`.

Now the pending method calls start completing in reverse order.

```text
sum(0) = 0
sum(1) = 1 + 0 = 1
sum(2) = 2 + 1 = 3
sum(3) = 3 + 3 = 6
```

The final result is `6`.

There are two important stages:

1. **Calling Stage:** Each method calls another method and waits for its result.
2. **Returning Stage:** Once the base condition is reached, the pending calls resume and return their results.

## 4. Understanding the Call Stack

The Call Stack follows the LIFO (Last In, First Out) principle.

The last method call added to the stack is the first one to complete.

Let's trace `sum(3)`.

### 4.1 Calling Stage – Stack Building

When `sum(3)` executes, it calls `sum(2)`. That call invokes `sum(1)`, which invokes `sum(0)`.

Each call is added to the stack.

<text weight="medium" color="secondary" size="xs">Stack grows downward in this representation</text>

```text
┌───────────────┐
│ sum(0)        │ ← Current execution
├───────────────┤
│ sum(1)        │ Waiting for sum(0)
├───────────────┤
│ sum(2)        │ Waiting for sum(1)
├───────────────┤
│ sum(3)        │ Waiting for sum(2)
└───────────────┘
```

Each method call has its own value of `n`.

| Method Call | Parameter | Waiting For |
|---|---:|---|
| sum(3) | 3 | sum(2) |
| sum(2) | 2 | sum(1) |
| sum(1) | 1 | sum(0) |
| sum(0) | 0 | Nothing |

### 4.2 Returning Stage – Stack Unwinding

When `sum(0)` executes, the base condition is satisfied and it returns `0`.

The method calls then resume in reverse order.

```text
sum(0) returns 0
       ↓
sum(1) returns 1 + 0 = 1
       ↓
sum(2) returns 2 + 1 = 3
       ↓
sum(3) returns 3 + 3 = 6
```

Each completed method call is removed from the stack.

This process is called **Stack Unwinding**.

### 4.3 Important Concepts

| Concept | Explanation |
|---|---|
| Call Stack | Memory structure that manages active method calls |
| Stack Frame | Information maintained for an individual method call |
| Base Condition | Condition that stops further recursive calls |
| Recursive Call | A method calling itself |
| Stack Unwinding | Returning from recursive calls in reverse order |

**Important:** If a recursive method never reaches its base condition, it can continue creating method calls until the available stack space is exhausted, resulting in a StackOverflowError.

## 5. Simple Recursive Examples

Let's understand recursion through a few simple examples.

### 5.1 Print Numbers from N to 1

```java
void printNumbers(int n) {
    if (n == 0) {
        return;
    }

    System.out.println(n);
    printNumbers(n - 1);
}
```

Calling `printNumbers(5)` produces:

```text
5
4
3
2
1
```

### 5.2 Calculate Factorial

Factorial of a number is the product of all positive integers from 1 to that number.

```text
5! = 5 × 4 × 3 × 2 × 1
```

Recursive implementation:

```java
int factorial(int n) {
    if (n == 0 || n == 1) {
        return 1;
    }

    return n * factorial(n - 1);
}
```

Execution:

```text
factorial(5)
5 × factorial(4)
    4 × factorial(3)
        3 × factorial(2)
            2 × factorial(1)
                1
```

Returning:

```text
factorial(1) = 1
factorial(2) = 2
factorial(3) = 6
factorial(4) = 24
factorial(5) = 120
```

### 5.3 Calculate the Sum of Array Elements

Consider an array:

```text
[10, 20, 30, 40]
```

We can calculate the sum by adding the current element to the sum of the remaining elements.

```java
int arraySum(int[] arr, int index) {
    if (index == arr.length) {
        return 0;
    }

    return arr[index] + arraySum(arr, index + 1);
}
```

Execution:

```text
arraySum(0)
10 + arraySum(1)
      20 + arraySum(2)
             30 + arraySum(3)
                    40 + arraySum(4)
                           0
```

Final result:

```text
10 + 20 + 30 + 40 = 100
```

## 6. Recursion vs Loop (Iteration)

Both approaches can solve repetitive problems, but they manage repetition differently.

| Aspect | Loop | Recursion |
|---|---|---|
| Repetition | Repeats using loop statements | Repeats through method calls |
| Termination | Loop condition becomes false | Base condition is reached |
| State management | Variables are updated in the loop | Each call maintains its own execution state |
| Memory | Usually O(1) auxiliary space | Uses call stack space |
| Execution | Continues with the next iteration | Calls itself and returns through previous calls |
| Risk | Infinite loop | Stack overflow |

**When to use a loop:**
- Simple sequential operations.
- Array traversal.
- Counting and accumulation.
- When avoiding additional call stack memory is important.

**When to use recursion:**
- Hierarchical data traversal.
- Problems that can be broken into smaller similar problems.
- Divide and conquer algorithms.
- Backtracking and exploring possible solutions.

Both approaches can solve many of the same problems. Choose based on the problem structure, readability, and memory constraints.

## 7. Real-World Applications of Recursion

Recursion is useful when an application processes nested or hierarchical data.

| Application | How Recursion Is Used |
|---|---|
| File System | Traverse folders and their subfolders |
| HTML DOM | Process parent elements and nested child elements |
| Organization Hierarchy | Explore managers and their reporting teams |
| Nested JSON | Process nested objects and arrays |
| Tree Data Structures | Traverse nodes and their child subtrees |
| Folder Size Calculation | Calculate total file size across nested folders |
| Maze Solving | Explore possible paths until a solution is found |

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

To calculate the total number of files:

1. Process files directly inside the current folder.
2. Identify its subfolders.
3. Apply the same file-counting operation to every subfolder.
4. Add the results returned by those subfolders.
5. Continue until all folders have been processed.

The same logic works at every folder level, regardless of how deeply nested the structure is.

This is a natural application of recursion.

## 8. Hands-on Thinking

Before implementing recursive solutions, try identifying how the problem can be broken into smaller problems.

1. **Sum of Numbers:** How would you calculate the sum of numbers from 1 to N by reducing the problem size?
2. **Factorial:** How can factorial of N be expressed using factorial of a smaller number?
3. **Array Sum:** How would you calculate the sum of an array by processing one element at a time?
4. **String Reversal:** How would you reverse a string by solving a smaller version of the same problem?
5. **Folder Traversal:** How would you process every file inside a nested folder structure?
6. **Tree Traversal:** How would you visit every node when each node can have multiple children?

For each problem, think about:

- What is the smaller version of the problem?
- When should the process stop?
- What result should each method call return?
- How do the results combine to produce the final answer?

## Completion Checklist

- [ ] Understand what recursion is.
- [ ] Understand why recursion is useful.
- [ ] Understand how recursive method calls work internally.
- [ ] Understand the Call Stack and Stack Frames.
- [ ] Trace the calling and returning stages.
- [ ] Understand stack unwinding.
- [ ] Identify the base condition in a recursive method.
- [ ] Compare recursion with iteration.
- [ ] Identify real-world applications of recursion.
- [ ] Recognize problems that can be solved recursively.

**Learning Outcome:** Understand how recursive methods execute internally, visualize method calls using the Call Stack, and develop the ability to identify problems that can be solved recursively.

**Next Chapter:** Thinking Recursively – How to Identify the Base Condition and Define the Recursive Relationship.
