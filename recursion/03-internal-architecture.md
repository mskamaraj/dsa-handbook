# Chapter 03: Internal Architecture of Recursive Calls

## 1. What Happens When a Method Is Called?

Consider a simple Java method:

```java
public void process(int number) {
    int result = number * 2;
    System.out.println(result);
}
```

When `process(10)` is called, the Java runtime creates a new stack frame for that method invocation.

Conceptually, the frame maintains information such as:

- Method parameters.
- Local variables.
- Intermediate computation state.
- Information required to resume execution after another method returns.

Each method invocation has its own execution context.

## 2. What Happens During a Recursive Call?

Consider this example:

```java
public void printNumbers(int n) {
    if (n == 0) {
        return;
    }

    System.out.println(n);
    printNumbers(n - 1);
}
```

When we execute:

```java
printNumbers(3);
```

The method calls itself repeatedly.

### Call stack creation

<text weight="medium">Each recursive call creates a separate invocation and its own local parameter value.</text>

```text
        CALL STACK

    ┌─────────────────┐
    │ printNumbers(0) │  ← Top
    ├─────────────────┤
    │ printNumbers(1) │
    ├─────────────────┤
    │ printNumbers(2) │
    ├─────────────────┤
    │ printNumbers(3) │
    └─────────────────┘
```

Each invocation has its own value of `n`.

| Invocation | Local variable `n` |
|---|---:|
| printNumbers(3) | 3 |
| printNumbers(2) | 2 |
| printNumbers(1) | 1 |
| printNumbers(0) | 0 |

These are separate method invocations. The value of `n` in one invocation does not overwrite the value in another.

## 3. What Happens After a Recursive Call?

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

### Phase 1: Before the recursive call

The execution reaches:

```java
int result = n + calculateSum(n - 1);
```

The current invocation cannot calculate `result` yet because it needs the result of the next recursive call.

It pauses and waits for that call to return.

```text
calculateSum(3)
    waits for calculateSum(2)

calculateSum(2)
    waits for calculateSum(1)

calculateSum(1)
    waits for calculateSum(0)
```

### Phase 2: Base condition

The call `calculateSum(0)` reaches the base condition.

```java
if (n == 0) {
    return 0;
}
```

It returns `0` to its caller.

### Phase 3: After the recursive call

Now execution resumes in `calculateSum(1)`.

The expression becomes:

```java
int result = 1 + 0;
return 1;
```

Then `calculateSum(2)` resumes:

```java
int result = 2 + 1;
return 3;
```

Finally, `calculateSum(3)` resumes:

```java
int result = 3 + 3;
return 6;
```

### Complete execution trace

| Invocation | Action after child returns | Returned value |
|---|---|---:|
| calculateSum(0) | Base condition | 0 |
| calculateSum(1) | 1 + 0 | 1 |
| calculateSum(2) | 2 + 1 | 3 |
| calculateSum(3) | 3 + 3 | 6 |

This process is called **stack unwinding**.

## 4. How Can We Use Local Variables After a Recursive Call?

A method can use its local variables even after the recursive call returns.

Consider this example:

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

Execute:

```java
calculate(3);
```

Let's trace each invocation.

| Invocation | `current` | `childResult` after return | `finalResult` |
|---|---:|---:|---:|
| calculate(3) | 30 | 60 | 90 |
| calculate(2) | 20 | 40 | 60 |
| calculate(1) | 10 | 0 | 10 |
| calculate(0) | Not assigned | Base case returns 0 | — |

Notice what happens:

1. `calculate(3)` stores `current = 30`.
2. It calls `calculate(2)` and waits.
3. The child call returns `60`.
4. The original invocation resumes.
5. It uses its own `current` value and the returned value to calculate `90`.

The local variable `current` remains available because the original stack frame has not been removed yet.

**Important:** A recursive call does not share local variables with its parent invocation. Each invocation maintains its own local state.

## 5. Pre-Call and Post-Call Activities

You can perform operations both before and after a recursive call.

### Example A: Activity before the recursive call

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

The activity happens while calls are being created.

### Example B: Activity after the recursive call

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

The activity happens while the recursive calls return.

### Example C: Activity before and after the recursive call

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

This demonstrates two different execution phases:

- **Calling phase:** Execution moves deeper into recursion.
- **Returning phase:** Execution resumes in reverse order as calls complete.

## 6. Where Are Objects and Variables Stored?

It is useful to distinguish local variables from objects created by a method.

Consider:

```java
public void process(int n) {
    int value = n * 2;

    int[] numbers = new int[3];

    process(n - 1);
}
```

Conceptually:

- `n` and `value` are local variables belonging to that invocation's stack frame.
- `numbers` is a local reference variable in the stack frame.
- The array object is allocated in the heap.
- Each recursive invocation has its own local reference variable, but references can point to the same object if that object is shared.

This distinction matters when recursion works with arrays, linked lists, trees, and other objects.

## 7. Real-World Application: Tree Traversal

Consider a tree:

```text
        10
       /  \
      20   30
     / \
    40  50
```

A recursive traversal can be written as:

```java
public void preorder(Node node) {
    if (node == null) {
        return;
    }

    System.out.println(node.data);

    preorder(node.left);
    preorder(node.right);
}
```

Each invocation processes a different node.

When `preorder(node.left)` returns, execution continues with `preorder(node.right)` using the original invocation's `node` reference.

This is an example of using the current invocation's local state after a recursive call.

## 8. Hands-on Thinking

Trace the following programs without executing them first.

### Exercise 1: Before and After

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

### Exercise 2: Local Variables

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

Write a recursive method that prints numbers from `1` to `N` using a method call that receives `N`.

Think about:
- Should the print statement happen before or after the recursive call?
- Why does the output order change when you move the print statement?

## 9. Completion Checklist

- [ ] I understand what a stack frame represents.
- [ ] I understand how each recursive invocation maintains its own local variables.
- [ ] I can trace recursive calls using a call stack.
- [ ] I understand what happens when a recursive call returns.
- [ ] I can use local variables after a recursive call.
- [ ] I can distinguish pre-call and post-call activities.
- [ ] I understand the difference between stack-local references and heap-allocated objects.

## Learning Outcome

The goal is to understand recursion as a sequence of method invocations, each maintaining its own execution state.

Once you understand how calls are stored, paused, resumed, and removed from the call stack, recursive code becomes much easier to trace and design.

## Next Chapter

**Multiple Recursive Calls** — understand how one invocation can make multiple recursive calls and how their execution is managed by the call stack.
