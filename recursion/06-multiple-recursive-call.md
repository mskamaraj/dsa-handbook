# Understanding Multiple Recursive Calls

## 1. What Are Multiple Recursive Calls?

Until now, we have mostly seen examples where a function makes only one recursive call.

For example:

```java
int calculateSum(int n) {
    if (n == 0) {
        return 0;
    }

    return n + calculateSum(n - 1);
}
```

Here, each invocation makes only one recursive call.

But what happens when a function makes two or more recursive calls?

Consider the Fibonacci sequence.

## 2. Problem Statement – Find the Fibonacci Number

The Fibonacci sequence is a series where each number is the sum of the previous two numbers.

```text
0, 1, 1, 2, 3, 5, 8, 13, 21 ...
```

The mathematical relationship is:

```text
F(n) = F(n - 1) + F(n - 2)
```

Base conditions:

```text
F(0) = 0
F(1) = 1
```

**Task:** Find the Fibonacci number at a given position `n`.

## 3. Recursive Implementation

```java
int fibonacci(int n) {
    if (n == 0) {
        return 0;
    }

    if (n == 1) {
        return 1;
    }

    return fibonacci(n - 1) + fibonacci(n - 2);
}
```

Notice that the function makes two recursive calls:

- `fibonacci(n - 1)`
- `fibonacci(n - 2)`

Both calls must return their results before the addition can be completed.

## 4. Visualize the Recursive Calls

Consider `fibonacci(4)`.

```text
                    fib(4)
                   /      \
              fib(3)      fib(2)
              /   \        /   \
          fib(2) fib(1) fib(1) fib(0)
          /   \
      fib(1) fib(0)
```

Each node represents a function invocation.

- `fib(4)` invokes `fib(3)` and `fib(2)`.
- `fib(3)` invokes `fib(2)` and `fib(1)`.
- `fib(2)` invokes `fib(1)` and `fib(0)`.
- Calls with `0` or `1` reach the base condition.

## 5. Understand the Execution and Return Flow

Let's trace the result of `fibonacci(4)`.

```text
fib(4)
    = fib(3) + fib(2)

    = (fib(2) + fib(1)) + (fib(1) + fib(0))

    = ((1 + 0) + 1) + (1 + 0)

    = 3
```

The important observation is that the parent invocation cannot complete its calculation until both recursive calls return.

This is different from a single recursive call, where each invocation waits for only one child invocation.

## 6. Key Concepts to Understand

| Concept | Explanation |
|---|---|
| Recursive branching | One invocation creates multiple recursive calls. |
| Recursive tree | A visual representation of how calls branch. |
| Base condition | Stops further recursive calls. |
| Return flow | Each invocation receives results from its child calls. |
| Repeated computation | The same subproblem can be calculated more than once. |

**Important:** The Fibonacci implementation above has repeated calculations. For example, `fib(2)` is computed more than once. This makes the basic recursive implementation inefficient for larger inputs.

We will study optimization techniques such as memoization and dynamic programming separately.

## 7. Hands-on Thinking

Before writing code, draw the recursive call structure for:

1. `fibonacci(3)`
2. `fibonacci(5)`

Answer these questions:

- How many recursive calls are made by the initial invocation?
- Which invocations reach the base condition?
- Does every invocation make exactly two recursive calls?
- Why does the parent invocation wait for both results?
- Can you identify repeated calculations?

## 8. Completion Checklist

- [ ] I understand the difference between single and multiple recursive calls.
- [ ] I can identify recursive branching.
- [ ] I can draw a recursive call tree.
- [ ] I understand how results return from multiple calls.
- [ ] I can identify repeated calculations.

## 10. Recursion Practice Problems

Strengthen your understanding by solving one problem from each difficulty level:

- 🟢 **Easy:** [Recursion Easy Practice Exercises](excercises/recursion-easy.md)
- 🟡 **Medium:** [Recursion Medium Practice Exercises](excercises/recursion-medium.md)
- 🔴 **Hard:** [Recursion Hard Practice Exercises](excercises/recursion-hard.md)

## 11. Learning Outcome

The goal is to understand how one function invocation can generate multiple recursive branches and how each branch contributes to the final result.
