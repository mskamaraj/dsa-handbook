# 03 – Internal Execution of Recursive Calls

[← Back to Recursion Course](../README.md)

## 1. How Does a Recursive Call Work Internally?

When a function calls itself, a new invocation of that function is created.

Each invocation gets its own stack frame containing its parameters, local variables and execution state.

Consider:

```java
public int calculate(int n) {

    if (n == 0) {
        return 0;
    }

    return n + calculate(n - 1);
}
```

Calling:

```java
calculate(3);
```

Creates the following sequence of function invocations:

```text
calculate(3)
    |
    v
calculate(2)
    |
    v
calculate(1)
    |
    v
calculate(0)
```

Although the same function is being called repeatedly, each invocation maintains its own execution state.

## 2. How Are Recursive Calls Stored in the Stack?

Every recursive invocation creates a new stack frame.

Let's visualize the stack when `calculate(3)` reaches its base condition.

```text
              CALL STACK

       +----------------------+
       | calculate(0)         | <- Current execution
       | n = 0                |
       +----------------------+
       | calculate(1)         |
       | n = 1                |
       +----------------------+
       | calculate(2)         |
       | n = 2                |
       +----------------------+
       | calculate(3)         |
       | n = 3                |
       +----------------------+
```

Notice:

- Every invocation has its own parameter `n`.
- Previous invocations remain active.
- Each previous invocation is waiting for its recursive call to return.
- The most recent invocation is at the top of the stack.

This is how the call stack manages recursive execution.

## 3. What Happens When the Base Condition Is Reached?

The base condition stops further recursive calls.

In our example:

```java
if (n == 0) {
    return 0;
}
```

When `calculate(0)` executes, it returns `0` to its caller.

Its stack frame is removed, and the previous invocation resumes.

This begins the **returning phase**, also known as stack unwinding.

## 4. What Happens After a Recursive Call?

This is one of the most important concepts in recursion.

Consider:

```java
public int calculateSum(int n) {

    if (n == 0) {
        return 0;
    }

    int result = n + calculateSum(n - 1);

    return result;
}
```

Execute:

```java
calculateSum(3);
```
Let's understand what happens internally.

![Recursive Call](diagrams/recursive-call.png)

### 4.1 Calling Phase

The function keeps calling itself until it reaches the base condition.

```text
calculateSum(3)
    waits for calculateSum(2)

calculateSum(2)
    waits for calculateSum(1)

calculateSum(1)
    waits for calculateSum(0)

calculateSum(0)
    returns 0
```

At this point, the pending invocations can resume.

### 4.2 Returning Phase

Execution resumes from the statement immediately after the recursive call.

Let's trace the calculations:

```text
calculateSum(0) = 0

calculateSum(1) = 1 + 0 = 1

calculateSum(2) = 2 + 1 = 3

calculateSum(3) = 3 + 3 = 6
```

<text weight="medium">Execution trace</text>

| Invocation | Child returns | Calculation | Result |
|---|---:|---|---:|
| calculateSum(0) | — | Base condition | 0 |
| calculateSum(1) | 0 | 1 + 0 | 1 |
| calculateSum(2) | 1 | 2 + 1 | 3 |
| calculateSum(3) | 3 | 3 + 3 | 6 |

**Important:** After a recursive call returns, the previous invocation does not start from the beginning. It resumes from where it was paused.

## 5. How Can We Use Local Variables After a Recursive Call?

Each invocation maintains its own local variables.

These variables remain available while that invocation is waiting for its recursive call to return.

Consider:

```java
public int calculate(int n) {

    if (n == 0) {
        return 0;
    }

    int current = n * 10;

    int childResult = calculate(n - 1);

    int finalResult = current + childResult;

    return finalResult;
}
```

Calling:

```java
calculate(3);
```

Let's trace the values maintained by each invocation.

| Invocation | `current` | `childResult` | `finalResult` |
|---|---:|---:|---:|
| calculate(3) | 30 | 60 | 90 |
| calculate(2) | 20 | 40 | 60 |
| calculate(1) | 10 | 0 | 10 |
| calculate(0) | — | — | 0 returned |

### What happens internally?

1. `calculate(3)` creates its local variable `current = 30`.
2. It invokes `calculate(2)` and waits.
3. `calculate(2)` creates its own `current = 20`.
4. This continues until `calculate(0)` returns.
5. `calculate(1)` resumes and uses its own `current = 10`.
6. The returned value is used to calculate `finalResult`.
7. The same process continues for the remaining invocations.

Final result:

```text
calculate(3) = 90
```

**Key concept:** A child invocation does not overwrite its parent's local variables. Each invocation maintains its own independent local state.

## 6. Pre-Call and Post-Call Activities

A recursive function can perform operations both before and after the recursive call.

Where you place the operation determines when it executes.

### 6.1 Activity Before the Recursive Call

```java
public void process(int n) {

    if (n == 0) {
        return;
    }

    System.out.println("Before: " + n);

    process(n - 1);
}
```

Output:

```text
Before: 3
Before: 2
Before: 1
```

The print statement executes while recursive calls are being created.

### 6.2 Activity After the Recursive Call

```java
public void process(int n) {

    if (n == 0) {
        return;
    }

    process(n - 1);

    System.out.println("After: " + n);
}
```

Output:

```text
After: 1
After: 2
After: 3
```

The print statement executes when the recursive calls return.

### 6.3 Activity Before and After the Recursive Call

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

Output:

```text
Before: 3
Before: 2
Before: 1
After: 1
After: 2
After: 3
```

This demonstrates two execution phases:

| Calling Phase | Returning Phase |
|---|---|
| Calls move deeper | Calls complete in reverse order |
| Operations before recursive calls execute | Operations after recursive calls execute |
| Stack frames accumulate | Stack frames are removed |

## 7. How Does Recursion Work with Objects?

Recursion can also operate on objects such as arrays, linked lists and trees.

Consider:

```java
public void process(int[] numbers, int index) {

    if (index == numbers.length) {
        return;
    }

    System.out.println(numbers[index]);

    process(numbers, index + 1);
}
```

Here:

- `index` is a local variable belonging to each invocation.
- `numbers` is a local reference variable belonging to each invocation.
- The array object is shared by the invocations because they receive references to the same array.

Each invocation has its own `index`, but all invocations can access the same array.

This is important when implementing recursion on arrays, linked lists and trees.

## 8. Hands-on Thinking

Trace the following programs without executing them first.

### Exercise 1: Understand Calling and Returning Phases

```java
public void print(int n) {

    if (n == 0) {
        return;
    }

    System.out.println(n);

    print(n - 1);

    System.out.println(n);
}
```

Questions:

- What is printed during the calling phase?
- What is printed during the returning phase?
- Why does the second print happen in reverse order?

### Exercise 2: Understand Local Variables

```java
public int calculate(int n) {

    if (n == 0) {
        return 0;
    }

    int value = n * 2;

    int result = calculate(n - 1);

    return value + result;
}
```

Questions:

- What is the value of `value` in each invocation?
- Does a child invocation overwrite its parent's `value`?
- When is `result` assigned?
- What is the final return value for `calculate(3)`?

### Exercise 3: Post-Call Activity

Write a recursive method that prints numbers from `1` to `N`.

Think about:

- Should the print statement happen before or after the recursive call?
- Why does the output order change when you move the print statement?

## 9. Completion Checklist

- [ ] I understand how recursive invocations create stack frames.
- [ ] I can visualize multiple recursive calls in the stack.
- [ ] I understand how each invocation maintains its own local variables.
- [ ] I understand what happens when the base condition returns.
- [ ] I can explain stack unwinding.
- [ ] I can use local variables after a recursive call.
- [ ] I understand pre-call and post-call activities.
- [ ] I can trace recursive execution without running the code.

## Learning Outcome

Understand how recursive function calls are managed internally, how each invocation maintains its own execution state, and how execution resumes during stack unwinding.

The goal is to visualize recursion as a sequence of function invocations rather than treating it as a programming trick.

## Next Chapter

**Thinking Recursively – How to Identify the Base Condition and Define the Recursive Relationship.**
