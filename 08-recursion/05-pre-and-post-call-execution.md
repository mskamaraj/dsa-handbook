# 05 – Pre-Call and Post-Call Execution

[← Back to Recursion Course](../README.md)

## 1. Understanding Pre-Call and Post-Call Execution

Consider the following recursive function:

```java
public void process(int n) {

    if (n == 0) {
        return;
    }

    System.out.println("Before: " + n);

    process(n - 1);

    System.out.println("After: " + n);
}
```

Calling:

```java
process(3);
```

The function performs two operations:

1. Prints a value before calling itself.
2. Prints another value after the recursive call returns.

This produces two execution phases.

## 2. Pre-Call Activity – Processing Before Recursion

When an operation is placed before the recursive call, it executes while the function moves deeper into recursion.

Example:

```java
public void printNumbers(int n) {

    if (n == 0) {
        return;
    }

    System.out.println(n);

    printNumbers(n - 1);
}
```

Calling:

```java
printNumbers(5);
```

Execution:

```text
printNumbers(5) → Print 5
    printNumbers(4) → Print 4
        printNumbers(3) → Print 3
            printNumbers(2) → Print 2
                printNumbers(1) → Print 1
                    printNumbers(0) → Return
```

Output:

```text
5
4
3
2
1
```

**Observation:** Operations before the recursive call execute in the same order as the calls are made.

## 3. Post-Call Activity – Processing After Recursion

When an operation is placed after the recursive call, it executes when the previous invocation resumes.

Example:

```java
public void printNumbers(int n) {

    if (n == 0) {
        return;
    }

    printNumbers(n - 1);

    System.out.println(n);
}
```

Calling:

```java
printNumbers(5);
```

Execution:

```text
printNumbers(5)
    printNumbers(4)
        printNumbers(3)
            printNumbers(2)
                printNumbers(1)
                    printNumbers(0) → Return

                Print 1
            Print 2
        Print 3
    Print 4
Print 5
```

Output:

```text
1
2
3
4
5
```

**Observation:** Operations after the recursive call execute in reverse order as the stack unwinds.

## 4. Understanding Both Phases Together

Consider:

```java
public void process(int n) {

    if (n == 0) {
        return;
    }

    System.out.println("Before: " + n);

    process(n - 1);

    System.out.println("After: " + n);
}
```

Calling:

```java
process(3);
```

Output:

```text
Before: 3
Before: 2
Before: 1
After: 1
After: 2
After: 3
```

Execution visualization:

```text
Calling Phase              Returning Phase

process(3)
  Before: 3
    |
    v
process(2)
  Before: 2
    |
    v
process(1)
  Before: 1
    |
    v
process(0)
    |
    v
  Return
    |
    v
After: 1
    |
    v
After: 2
    |
    v
After: 3
```

This is the fundamental relationship between recursive calls and stack unwinding.

## 5. Using Post-Call Execution to Solve Problems

Post-call execution is useful when the operation depends on the result of a smaller problem or when processing must happen in reverse order.

### Example 1: Reverse a String

Given a string, print its characters in reverse order.

```java
public void reverse(String str, int index) {

    if (index == str.length()) {
        return;
    }

    reverse(str, index + 1);

    System.out.print(str.charAt(index));
}
```

Input:

```text
hello
```

Output:

```text
olleh
```

Why does this work?

- The recursive calls move towards the end of the string.
- Printing happens only after the recursive call returns.
- Therefore, characters are printed in reverse order.

### Example 2: Calculate Sum During Returning Phase

```java
public int sum(int n) {

    if (n == 0) {
        return 0;
    }

    int result = sum(n - 1);

    return n + result;
}
```

Calling `sum(4)`:

```text
sum(0) = 0
sum(1) = 1 + 0 = 1
sum(2) = 2 + 1 = 3
sum(3) = 3 + 3 = 6
sum(4) = 4 + 6 = 10
```

The calculation happens during the returning phase.

## 6. Hands-on Thinking

For each problem, decide whether the operation should happen before or after the recursive call.

### Problem 1: Print Numbers in Reverse

Given `N`, print numbers from `N` down to `1`.

```text
Input: 5
Output: 5 4 3 2 1
```

### Problem 2: Print Numbers in Forward Order

Given `N`, print numbers from `1` to `N`.

```text
Input: 5
Output: 1 2 3 4 5
```

### Problem 3: Reverse a String

Given a string, print its characters in reverse order.

```text
Input: "recursion"
Output: "noisrucer"
```

### Problem 4: Calculate Sum

Calculate the sum of numbers from `1` to `N`.

```text
Input: 5
Output: 15
```

### Problem 5: Print Array Elements in Reverse

Given an array, print its elements from the last index to the first index.

```text
Input: [10, 20, 30, 40, 50]
Output: 50 40 30 20 10
```

## 7. Completion Checklist

- [ ] I understand pre-call activities.
- [ ] I understand post-call activities.
- [ ] I can predict output based on statement placement.
- [ ] I can explain why post-call operations execute in reverse order.
- [ ] I can use post-call execution to reverse a sequence.
- [ ] I can identify problems that require processing during stack unwinding.

## Learning Outcome

Understand how the placement of operations before or after a recursive call controls execution order.

Develop the ability to use the returning phase to solve problems involving reverse processing, result aggregation and other recursive techniques.

## Next Chapter

**Multiple Recursive Calls – Understanding Recursion Trees and Branching Execution.**
