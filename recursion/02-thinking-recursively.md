# Chapter 02: Thinking Recursively

## 1. How to Think Recursively?

When solving a problem using recursion, ask three questions:

1. **What is the smallest problem I can solve directly?**
2. **How can I solve the current problem using a smaller version of the same problem?**
3. **How does the problem become smaller with every recursive call?**

Let's understand this with a simple example.

### Problem: Calculate the sum of numbers from 1 to N

For example:

```text
Input: 5
Output: 15

1 + 2 + 3 + 4 + 5 = 15
```

Instead of calculating the entire sum at once, break it into smaller problems.

```text
sum(5) = 5 + sum(4)
sum(4) = 4 + sum(3)
sum(3) = 3 + sum(2)
sum(2) = 2 + sum(1)
sum(1) = 1
```

Notice the pattern:

```text
sum(n) = n + sum(n - 1)
```

We have reduced the problem from `sum(n)` to `sum(n - 1)`.

## 2. Identify the Base Condition

A recursive function must know when to stop calling itself.

This stopping condition is called the **base condition** or **base case**.

For our example:

```text
sum(1) = 1
```

When `n` reaches 1, we already know the answer. There is no need for another recursive call.

```java
public int sum(int n) {
    if (n == 1) {
        return 1;
    }

    return n + sum(n - 1);
}
```

**Important:** Without a valid base condition, recursion may continue until the call stack runs out of space, resulting in a `StackOverflowError` in Java.

## 3. Define the Recursive Relationship

A recursive relationship explains how the current problem can be solved using a smaller instance of the same problem.

For our sum example:

```text
sum(n) = n + sum(n - 1)
```

Let's look at another example.

### Problem: Calculate Factorial of N

```text
5! = 5 × 4 × 3 × 2 × 1 = 120
```

Break it into smaller problems:

```text
5! = 5 × 4!
4! = 4 × 3!
3! = 3 × 2!
2! = 2 × 1!
1! = 1
```

The recursive relationship is:

```text
factorial(n) = n × factorial(n - 1)
```

Base condition:

```text
factorial(1) = 1
```

Java implementation:

```java
public int factorial(int n) {
    if (n == 1) {
        return 1;
    }

    return n * factorial(n - 1);
}
```

## 4. Trace the Recursive Execution

Understanding the recursive relationship is only one part. You must also understand how calls are executed and how results return.

Consider:

```java
sum(4);
```

### Calling phase

Each function call waits for the next recursive call to return.

```text
sum(4)
  → 4 + sum(3)
        → 3 + sum(2)
              → 2 + sum(1)
                    → 1
```

### Returning phase

Once the base condition is reached, the pending operations are completed in reverse order.

```text
sum(1) = 1
sum(2) = 2 + 1 = 3
sum(3) = 3 + 3 = 6
sum(4) = 4 + 6 = 10
```

This is how recursion uses the call stack to remember pending operations.

## 5. A Simple Framework for Solving Recursive Problems

Use this checklist whenever you encounter a problem that may be solved using recursion.

| Step | Question | Purpose |
|---|---|---|
| 1 | What is the input? | Understand the problem |
| 2 | What is the smallest valid input? | Identify the base case |
| 3 | Can I reduce the problem size? | Find the smaller subproblem |
| 4 | How do I combine the smaller result? | Define the recursive relationship |
| 5 | Does every call move towards the base case? | Ensure termination |
| 6 | What happens while calls return? | Understand the final result |

## 6. Hands-on Thinking

Try to identify the base condition and recursive relationship for each problem. Do not write code immediately.

### Problem 1: Print Numbers

Given `N`, print numbers from `N` down to `1`.

```text
Input: 5
Output: 5 4 3 2 1
```

Think about:
- What is the smallest value?
- How can you print the current number and solve the remaining problem?

### Problem 2: Calculate Power

Calculate \(a^n\), where `a` is the base and `n` is the exponent.

```text
Input: a = 2, n = 4
Output: 16
```

Think about:
- What is the result when the exponent is zero?
- How can you reduce the exponent?

### Problem 3: Reverse a String

Given a string, return its reverse.

```text
Input: "hello"
Output: "olleh"
```

Think about:
- What is the smallest string you can reverse?
- How can you reduce the string size?

### Problem 4: Sum of Array Elements

Calculate the sum of all elements in an array.

```text
Input: [2, 4, 6, 8]
Output: 20
```

Think about:
- What should happen when all elements have been processed?
- How can you calculate the sum using the remaining elements?

## 7. Completion Checklist

- [ ] I can identify the smallest problem that can be solved directly.
- [ ] I can define a base condition.
- [ ] I can express a problem using a smaller version of itself.
- [ ] I can identify the recursive relationship.
- [ ] I can trace the calling and returning phases.
- [ ] I can explain why recursion terminates.

## 8. Learning Outcome

The objective is not to memorize recursive code.

The objective is to recognize how a problem can be reduced into smaller instances of itself, identify when to stop, and understand how the results are built during the return phase.

## Next Chapter

**Recursion with Multiple Recursive Calls** — understand problems where a function makes more than one recursive call, using examples such as Fibonacci numbers.
