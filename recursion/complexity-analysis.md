# Complexity Analysis of Recursive Algorithms

## 1. Why Is Complexity Analysis Different for Recursion?

When analyzing an iterative algorithm, we generally count how many times a loop executes.

For example:

```java
void printNumbers(int n) {
    for (int i = 1; i <= n; i++) {
        System.out.println(i);
    }
}
```

The loop executes `N` times.

- Time Complexity: \(O(N)\)
- Auxiliary Space Complexity: \(O(1)\)

But recursive algorithms work differently.

Every recursive invocation creates another function call. These calls remain active until their execution completes.

Therefore, we need to consider two things:

1. How many recursive calls are executed?
2. How many recursive calls remain active in memory at the same time?

The first helps us calculate time complexity. The second helps us calculate auxiliary space complexity.

## 2. Understanding Recursion Depth

Recursion depth is the maximum number of function invocations that remain active at the same time.

Consider:

```java
int calculateSum(int n) {
    if (n == 0) {
        return 0;
    }

    return n + calculateSum(n - 1);
}
```

For `calculateSum(4)`, the execution progresses as follows:

```text
calculateSum(4)
    calculateSum(3)
        calculateSum(2)
            calculateSum(1)
                calculateSum(0)
```

At the deepest point, five function invocations are active.

After reaching the base condition, the calls return one by one.

```text
calculateSum(0) returns 0
calculateSum(1) returns 1
calculateSum(2) returns 3
calculateSum(3) returns 6
calculateSum(4) returns 10
```

For an input of `N`:

- Number of invocations: `N + 1`
- Maximum recursion depth: `N + 1`

Therefore:

- Time Complexity: \(O(N)\)
- Auxiliary Space Complexity: \(O(N)\)

**Important:** Even though the function performs only a small amount of work per invocation, the active function calls require stack space.

## 3. Pattern 1 – Single Recursive Call

When each invocation makes one recursive call and reduces the input by one, the number of calls is proportional to `N`.

### Example: Factorial

```java
int factorial(int n) {
    if (n == 0) {
        return 1;
    }

    return n * factorial(n - 1);
}
```

For `factorial(5)`:

```text
factorial(5)
    factorial(4)
        factorial(3)
            factorial(2)
                factorial(1)
                    factorial(0)
```

Each invocation performs constant work apart from the recursive call.

| Metric | Complexity | Reason |
|---|---|---|
| Time | \(O(N)\) | One invocation for each input value |
| Auxiliary Space | \(O(N)\) | Maximum of N + 1 active invocations |

### General Rule

If each invocation makes one recursive call and reduces the problem size by one:

\[
T(N) = T(N-1) + O(1)
\]

The resulting time complexity is:

\[
O(N)
\]

## 4. Pattern 2 – Multiple Recursive Calls

When one invocation makes multiple recursive calls, the total number of invocations can grow much faster.

### Example: Fibonacci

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

Each invocation makes two recursive calls, except the base cases.

For `fibonacci(4)`:

```text
                    fib(4)
                   /      \
              fib(3)      fib(2)
              /   \        /   \
          fib(2) fib(1) fib(1) fib(0)
          /   \
      fib(1) fib(0)
```

Notice that `fib(2)` is calculated more than once.

This repeated computation increases execution time.

### Time Complexity

The recurrence relation is:

\[
T(N) = T(N-1) + T(N-2) + O(1)
\]

The number of recursive invocations grows exponentially.

A commonly used upper bound is:

\[
O(2^N)
\]

### Space Complexity

Although the total number of calls is exponential, they do not all remain active simultaneously.

The deepest chain of recursive calls reduces the input by one at a time.

Therefore:

- Time Complexity: \(O(2^N)\)
- Auxiliary Space Complexity: \(O(N)\)

**Key Learning:** The number of total recursive calls determines execution time, while the maximum number of simultaneously active calls determines call-stack space.

## 5. Pattern 3 – Divide and Conquer

In divide and conquer, a problem is divided into smaller independent subproblems. The results are combined to solve the original problem.

### Example: Binary Search

```java
int binarySearch(int[] arr, int left, int right, int target) {

    if (left > right) {
        return -1;
    }

    int mid = left + (right - left) / 2;

    if (arr[mid] == target) {
        return mid;
    }

    if (target < arr[mid]) {
        return binarySearch(arr, left, mid - 1, target);
    }

    return binarySearch(arr, mid + 1, right, target);
}
```

At each invocation, the search space is reduced approximately by half.

For an array of eight elements:

```text
8 elements
    ↓
4 elements
    ↓
2 elements
    ↓
1 element
```

The recurrence relation is:

\[
T(N) = T(N/2) + O(1)
\]

The number of recursive levels is approximately:

\[
\log_2 N
\]

Therefore:

- Time Complexity: \(O(\log N)\)
- Auxiliary Space Complexity: \(O(\log N)\)

### Example: Merge Sort

Merge Sort divides the input into two halves, recursively sorts both halves, and merges the results.

Its recurrence relation is:

\[
T(N) = 2T(N/2) + O(N)
\]

Explanation:

- Two recursive calls process the two halves.
- Merging the sorted halves takes linear time.

Therefore:

- Time Complexity: \(O(N \log N)\)
- Auxiliary Space Complexity: \(O(N)\) for the temporary merge storage, plus \(O(\log N)\) call-stack space.

The total auxiliary space remains \(O(N)\).

## 6. Understanding Recurrence Relations

A recurrence relation expresses the running time of a recursive algorithm in terms of the running time of smaller inputs.

Let's compare common recursive structures.

| Algorithm | Recurrence Relation | Time Complexity |
|---|---|---|
| Factorial | \(T(N) = T(N-1) + O(1)\) | \(O(N)\) |
| Binary Search | \(T(N) = T(N/2) + O(1)\) | \(O(\log N)\) |
| Fibonacci | \(T(N) = T(N-1) + T(N-2) + O(1)\) | \(O(2^N)\) upper bound |
| Merge Sort | \(T(N) = 2T(N/2) + O(N)\) | \(O(N \log N)\) |

### How to derive a recurrence relation

For any recursive algorithm:

1. Identify the input size.
2. Count how many recursive calls are made.
3. Identify the input size passed to each call.
4. Calculate the work performed outside recursive calls.
5. Write the recurrence relation.

For example:

```java
int sum(int n) {
    if (n == 0) {
        return 0;
    }

    return n + sum(n - 1);
}
```

- Number of recursive calls: One.
- Input size of the next call: `N - 1`.
- Work outside the recursive call: Constant.

Therefore:

\[
T(N) = T(N-1) + O(1)
\]

## 7. Time Complexity vs Auxiliary Space Complexity

These two measurements answer different questions.

| Metric | What Does It Measure? | What Should We Count? |
|---|---|---|
| Time Complexity | How much work is performed? | Total recursive invocations and work per invocation |
| Auxiliary Space Complexity | How much extra memory is used? | Maximum active call-stack frames and additional data structures |

Consider Fibonacci:

```text
fib(4)
```

The recursive execution contains multiple branches, and some subproblems are repeated.

However, only one path through those branches remains active at a time.

This is why its time complexity can be exponential while its auxiliary call-stack space is linear.

## 8. How to Analyze Any Recursive Algorithm

Use this checklist whenever you encounter a recursive problem.

### Step 1: Identify the base condition

Understand when recursion stops.

### Step 2: Count recursive calls

Determine whether each invocation makes one, two, or more recursive calls.

### Step 3: Understand input reduction

Determine whether the input decreases by one, halves, or follows another pattern.

### Step 4: Calculate work per invocation

Consider operations performed outside recursive calls.

### Step 5: Derive the recurrence relation

Express the execution time in terms of smaller inputs.

### Step 6: Calculate recursion depth

Determine the maximum number of active function invocations.

### Step 7: Account for additional memory

Include temporary arrays, collections, or other data structures created by the algorithm.

## 9. Common Mistakes in Complexity Analysis

| Mistake | Correct Understanding |
|---|---|
| Counting only the initial recursive call | Count all invocations generated by the execution. |
| Assuming two recursive calls always mean \(O(2^N)\) | The input reduction and repeated work determine the actual complexity. |
| Assuming total calls equal stack space | Stack space depends on maximum simultaneous call depth. |
| Ignoring work outside recursive calls | Include merging, copying, comparisons, and other operations. |
| Ignoring temporary data structures | Include additional memory used by the algorithm. |
| Assuming recursion always requires \(O(N)\) space | Space depends on recursion depth and additional allocations. |

## 10. Hands-on Thinking

Analyze the following algorithms without implementing them.

For each problem, identify:

- Number of recursive calls per invocation.
- Input size passed to each recursive call.
- Recurrence relation.
- Time complexity.
- Auxiliary space complexity.

### Exercise 1: Calculate Sum

```java
int sum(int n) {
    if (n == 0) {
        return 0;
    }

    return n + sum(n - 1);
}
```

### Exercise 2: Binary Search

```java
int search(int[] arr, int left, int right, int target) {
    if (left > right) {
        return -1;
    }

    int mid = left + (right - left) / 2;

    if (arr[mid] == target) {
        return mid;
    }

    if (target < arr[mid]) {
        return search(arr, left, mid - 1, target);
    }

    return search(arr, mid + 1, right, target);
}
```

### Exercise 3: Fibonacci

```java
int fib(int n) {
    if (n <= 1) {
        return n;
    }

    return fib(n - 1) + fib(n - 2);
}
```

### Exercise 4: Two Recursive Calls

```java
void process(int n) {
    if (n <= 1) {
        return;
    }

    process(n / 2);
    process(n / 2);
}
```

### Exercise 5: Recursive Loop

```java
void process(int n) {
    if (n <= 0) {
        return;
    }

    for (int i = 0; i < n; i++) {
        System.out.println(i);
    }

    process(n - 1);
}
```

## 11. Completion Checklist

- [ ] I understand recursion depth.
- [ ] I can calculate time complexity for a single recursive call.
- [ ] I can analyze multiple recursive calls.
- [ ] I understand how input reduction affects complexity.
- [ ] I can derive recurrence relations.
- [ ] I can analyze divide-and-conquer algorithms.
- [ ] I understand the difference between total recursive calls and maximum call-stack depth.
- [ ] I can calculate auxiliary space complexity.
- [ ] I can account for additional memory allocations.
- [ ] I can independently analyze recursive algorithms.

## 12. Learning Outcome

The goal is to independently derive the time and auxiliary space complexity of recursive algorithms by understanding their execution structure.

Do not memorize complexity formulas. Understand how recursive calls are generated, how the input is reduced, and how much work and memory each invocation requires.

## 13. Next Chapter

**Real-World Applications of Recursion**

Explore how recursive problem-solving is applied in file systems, nested data structures, document processing, and other software applications.
