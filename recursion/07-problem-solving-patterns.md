# 07 – Recursion Problem-Solving Patterns

## 1. Learning Objectives

By the end of this chapter, you should be able to:

- Recognize common recursive problem-solving patterns.
- Identify how a problem can be reduced into smaller subproblems.
- Decide whether a problem requires one or multiple recursive calls.
- Understand the difference between divide and conquer and backtracking.
- Select an appropriate recursive approach for a given problem.

## 2. Why Do We Need Recursion Patterns?

When solving coding interview problems, the challenge is not just writing a recursive function.

The real challenge is identifying:

1. What is the current problem?
2. Can it be reduced into a smaller problem?
3. What choices or operations are available?
4. What should happen when the recursive call returns?

Different problems follow different recursive structures.

For example:

- Calculating factorial reduces the input by one.
- Binary search reduces the search space by half.
- Generating subsequences explores two choices.
- Generating permutations explores multiple possible arrangements.

Understanding these patterns helps us recognize the approach before writing code.

## 3. Pattern 1 – Reduce the Problem by One

**Concept**

The problem becomes smaller by reducing the input by one unit in every recursive call.

This is one of the simplest recursive patterns.

**Example: Calculate Factorial**

Given a number `N`, calculate its factorial.

Mathematical relationship:

```text
factorial(n) = n * factorial(n - 1)

Base condition:
factorial(0) = 1
```

**Java Implementation**

```java
int factorial(int n) {

    if (n == 0) {
        return 1;
    }

    return n * factorial(n - 1);
}
```

**How it works**

For `factorial(4)`:

```text
factorial(4)
    = 4 * factorial(3)
    = 4 * 3 * factorial(2)
    = 4 * 3 * 2 * factorial(1)
    = 4 * 3 * 2 * 1 * factorial(0)
    = 24
```

**How to identify this pattern**

- The input decreases or progresses by one step.
- Each invocation makes one recursive call.
- The result is constructed using the smaller problem's result.

**Other problems that follow this pattern:**

- Sum of N natural numbers.
- Calculate the power of a number using the basic approach.
- Count digits in a number.
- Print numbers in ascending or descending order.

## 4. Pattern 2 – Reduce the Search Space

**Concept**

Instead of reducing the input by one, reduce the problem's search space in every recursive call.

This is useful when the problem can eliminate a portion of the input after each decision.

**Example: Binary Search**

Given a sorted array and a target value, find the target's index.

The search space is reduced by half in every recursive call.

**Java Implementation**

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

**How it works**

Consider the following sorted array:

```text
[10, 20, 30, 40, 50, 60, 70]

Target = 60
```

The search progresses as follows:

```text
Step 1: [10, 20, 30, 40, 50, 60, 70]
                         ↑
                        Mid

Step 2: [50, 60, 70]
             ↑
            Mid

Step 3: [60]
         ↑
       Found
```

Each recursive call searches only the relevant half.

**How to identify this pattern**

- The input is divided into smaller search regions.
- A decision eliminates part of the search space.
- Usually, only one recursive branch is required.

**Other problems that follow this pattern:**

- Find an element in a sorted array.
- Find the first or last occurrence of an element in a sorted array.
- Find the insertion position in a sorted array.

## 5. Pattern 3 – Make Multiple Choices

**Concept**

Some problems require exploring multiple possible choices at every step.

For each choice, we make a recursive call and explore the resulting subproblem.

**Example: Generate All Subsequences**

Given a string, generate all possible subsequences.

For every character, we have two choices:

1. Include the character.
2. Exclude the character.

**Java Implementation**

```java
void generateSubsequences(
        String str,
        int index,
        String current) {

    if (index == str.length()) {
        System.out.println(current);
        return;
    }

    // Choice 1: Include the current character
    generateSubsequences(
        str,
        index + 1,
        current + str.charAt(index)
    );

    // Choice 2: Exclude the current character
    generateSubsequences(
        str,
        index + 1,
        current
    );
}
```

**How it works**

For the input `"ab"`:

```text
                     ""
                   /    \
                 "a"     ""
                /  \    /  \
              "ab" "a" "b"  ""
```

The generated subsequences are:

```text
["ab", "a", "b", ""]
```

Each character creates two possible choices.

For a string of length `N`, the total number of subsequences is:

\[
2^N
\]

**How to identify this pattern**

- Each step offers two or more choices.
- Every choice leads to a smaller subproblem.
- All possible outcomes need to be explored.

**Other problems that follow this pattern:**

- Generate all subsequences.
- Subset sum.
- Count ways to climb stairs.
- Generate all combinations.

## 6. Pattern 4 – Divide and Conquer

**Concept**

Divide and conquer breaks a problem into smaller independent subproblems, solves them recursively, and combines their results.

Unlike the previous pattern, the focus here is not simply exploring choices. It is solving smaller portions of the original problem and combining their results.

**Example: Merge Sort**

Given an array, sort its elements using Merge Sort.

The approach:

1. Divide the array into two halves.
2. Recursively sort the left half.
3. Recursively sort the right half.
4. Merge the two sorted halves.

**Java Implementation**

```java
void mergeSort(int[] arr, int left, int right) {

    if (left >= right) {
        return;
    }

    int mid = left + (right - left) / 2;

    // Sort the left half
    mergeSort(arr, left, mid);

    // Sort the right half
    mergeSort(arr, mid + 1, right);

    // Combine the sorted halves
    merge(arr, left, mid, right);
}
```

The `merge()` method combines the two sorted portions into one sorted section.

**How it works**

```text
             [8, 3, 5, 2]

              /       \
          [8, 3]     [5, 2]

          /   \       /   \
        [8]   [3]   [5]   [2]

          \   /       \   /
          [3, 8]     [2, 5]

              \       /
             [2, 3, 5, 8]
```

**How to identify this pattern**

- The problem can be divided into smaller independent parts.
- Each part can be solved recursively.
- The results are combined to solve the original problem.

**Other problems that follow this pattern:**

- Quick Sort.
- Merge Sort.
- Recursive matrix multiplication.

## 7. Pattern 5 – Backtracking: Choose, Explore and Undo

**Concept**

Backtracking is a recursive problem-solving technique used when we need to explore possible solutions while maintaining a current selection or state.

The general approach is:

1. Choose an option.
2. Explore the resulting state recursively.
3. Undo the choice.
4. Try another option.

Undoing the previous choice allows us to explore another possibility without carrying forward changes from the previous branch.

**Example: Generate All Permutations**

Given a string containing distinct characters, generate all possible arrangements.

For the input `"abc"`, we need to generate:

```text
abc
acb
bac
bca
cab
cba
```

**Java Implementation**

```java
void generatePermutations(
        char[] chars,
        int index) {

    if (index == chars.length) {
        System.out.println(new String(chars));
        return;
    }

    for (int i = index; i < chars.length; i++) {

        // Choose
        swap(chars, index, i);

        // Explore
        generatePermutations(chars, index + 1);

        // Undo the choice
        swap(chars, index, i);
    }
}

void swap(char[] chars, int i, int j) {
    char temp = chars[i];
    chars[i] = chars[j];
    chars[j] = temp;
}
```

**How it works**

At each position, we select one of the remaining characters.

For example:

```text
Input: abc

Position 0:
Choose a → Explore remaining bc
Choose b → Explore remaining ac
Choose c → Explore remaining ab
```

After exploring one possibility, we restore the original state and try the next choice.

**How to identify this pattern**

- There are multiple possible choices.
- We need to explore different arrangements or combinations.
- A choice changes the current state.
- We need to undo the change before exploring another choice.

**Other problems that follow this pattern:**

- Generate permutations.
- Generate combinations.
- Rat in a Maze.
- N-Queens.
- Combination Sum.

## 8. Compare the Recursion Patterns

| Pattern | How the Problem Becomes Smaller | Typical Recursive Calls | Example |
|---|---|---|---|
| Reduce by One | Decrease input by one | One | Factorial |
| Reduce Search Space | Eliminate part of the search space | Usually one | Binary Search |
| Multiple Choices | Explore different choices | Two or more | Subsequences |
| Divide and Conquer | Divide into independent subproblems | Two or more | Merge Sort |
| Backtracking | Choose, explore, and undo | Multiple possible branches | Permutations |

**Important distinction:**

Multiple recursive calls, divide and conquer, and backtracking can all involve branching. They describe different problem-solving ideas:

- Multiple recursive calls describe the structure of the calls.
- Divide and conquer describes how a problem is divided and its results combined.
- Backtracking describes how choices are explored and undone.

These categories can overlap. For example, backtracking commonly uses multiple recursive calls.

## 9. How to Identify the Right Pattern?

When you encounter a recursion problem in an interview, ask these questions:

| Question | Possible Pattern |
|---|---|
| Does the problem become smaller by one step? | Reduce by One |
| Can a decision eliminate half or part of the search space? | Reduce Search Space |
| Does every step offer multiple independent choices to explore? | Multiple Choices |
| Can the problem be divided into independent parts and combined? | Divide and Conquer |
| Do I need to choose, explore, and undo a decision? | Backtracking |

Do not select a pattern just because it resembles a familiar problem. Understand the problem's state, choices, and expected result first.

## 10. Hands-on Thinking

For each problem below, identify the most suitable recursion pattern before implementing it.

1. Calculate the sum of digits of a number.
2. Search for an element in a sorted array.
3. Generate all subsequences of a string.
4. Sort an array using Merge Sort.
5. Generate all permutations of a string.
6. Find whether a subset adds up to a target.
7. Find the first occurrence of an element in a sorted array.
8. Generate all valid combinations that add up to a target.

For each problem, answer:

- What is the current state?
- What is the base condition?
- How does the problem become smaller?
- How many recursive calls are required?
- Does the problem require combining results or undoing choices?

## 11. Completion Checklist

- [ ] I can identify the reduce-by-one pattern.
- [ ] I can identify the reduce-search-space pattern.
- [ ] I understand how multiple choices create recursive branches.
- [ ] I understand divide and conquer.
- [ ] I understand the choose, explore, and undo approach.
- [ ] I can distinguish multiple recursive calls from backtracking.
- [ ] I can identify a suitable pattern before implementing a solution.
- [ ] I can analyse time and space complexity.

## 12. Learning Outcome

The goal is to recognize common recursive problem-solving patterns and independently decide how to break a problem into smaller subproblems.

You should be able to move from understanding the problem to identifying its recursive structure before writing code.

## 13. Next Chapter

**Complexity Analysis of Recursive Algorithms**

Learn how to calculate the time and space complexity of recursive solutions, including problems with multiple recursive calls and branching execution.
