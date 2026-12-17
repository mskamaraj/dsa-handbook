# 05 – Stack Problem-Solving Patterns

Stack problems become easier when you identify what information needs to be remembered and when it can be removed.

A Stack is especially useful when a problem involves **reverse order**, **nested structures**, or finding the **next or previous greater/smaller element**.

## 1. Identify the Right Pattern

| Problem clues | Stack pattern | Common examples |
|---|---|---|
| Opening and closing symbols must match in the correct order. | Matching and Nested Structures | Valid Parentheses |
| You need the next greater or smaller element to the right. | Monotonic Stack – Next Element | Next Greater Element, Daily Temperatures |
| You need the previous greater or smaller element to the left. | Monotonic Stack – Previous Element | Stock Span |
| You need to remove or process the most recent item first. | Reverse Processing | Remove adjacent duplicates, simplify paths |
| You need to process operators and operands in a specific order. | Expression Processing | Postfix Evaluation |

These clues help identify a possible Stack approach. A problem may require additional data structures or more than one technique.

## 2. Understand the Core Patterns

### A. Matching and Nested Structures

Use a Stack when the most recently opened item must be matched or closed first.

Example:

`{ [ ( ) ] }`

- Push opening brackets.
- When a closing bracket appears, compare it with the top.
- If they match, pop the opening bracket.
- At the end, the Stack should be empty.

**Typical problem:** Valid Parentheses.

### B. Monotonic Stack

A Monotonic Stack maintains elements in increasing or decreasing order.

It helps solve problems where you need to find the next or previous greater or smaller element efficiently.

Example:

`[2, 1, 4]`

For each element, find the next greater element:

| Element | Next greater element |
|---|---|
| 2 | 4 |
| 1 | 4 |
| 4 | -1 |

**Typical problems:** Next Greater Element, Daily Temperatures, Stock Span.

### C. Reverse Processing

Use a Stack when the most recently added item must be processed or removed first.

Example: Remove adjacent duplicate characters.

Input: `abbaca`

As characters are processed, compare the current character with the top of the Stack. If they are equal, remove the top; otherwise, push the current character.

Result: `ca`

**Typical problem:** Remove All Adjacent Duplicates in String.

### D. Expression Processing

Use a Stack to manage operators and operands while evaluating expressions.

For example, postfix expression `2 3 +` is evaluated by pushing the operands, popping them when the operator is found, and pushing the result.

**Typical problem:** Evaluate Reverse Polish Notation.

## 3. How to Approach a Stack Problem

When solving a new problem, ask:

1. Do I need to process elements in reverse order?
2. Do I need to remember earlier elements until a condition is met?
3. Does the current element need to be compared with the most recent unresolved element?
4. Do I need to maintain elements in increasing or decreasing order?
5. What condition tells me when to pop an element?

Then follow this process:

1. Identify what each Stack element represents.
2. Decide when to push an element.
3. Define the exact condition for popping.
4. Determine what the top element tells you.
5. Trace the approach with a small example.
6. Analyze time and space complexity.

## 4. Problems to Solve

Practice the problems in order of difficulty. Try to identify the Stack pattern before writing code.

| Difficulty | Practice Focus | Exercises |
|---|---|---|
| Easy | Stack operations, reversing data, matching brackets and basic processing | [Solve Easy Problems](excercises/stack-easy.md) |
| Medium | Monotonic Stack, Stack design, expression evaluation and sequence processing | [Solve Medium Problems](excercises/stack-medium.md) |
| Hard | Advanced Monotonic Stack, histogram, matrix and expression problems | [Solve Hard Problems](excercises/stack-hard.md) |

**Practice Guidelines:**

- Understand the problem and expected output before coding.
- Identify what each Stack element represents.
- Explain when to push and when to pop.
- Trace the Stack with a small example.
- Try solving independently before looking at solutions.
- Analyze time and space complexity.

## Completion Checklist

- [ ] Recognize matching and nested structure problems.
- [ ] Understand the purpose of a Monotonic Stack.
- [ ] Distinguish next greater/smaller from previous greater/smaller problems.
- [ ] Recognize reverse-processing problems.
- [ ] Identify expression-processing problems.
- [ ] Explain when to push and when to pop.
- [ ] Solve the Easy, Medium and Hard Stack exercises.
- [ ] Choose a suitable Stack approach for an unfamiliar problem.

**Learning Outcome:** Recognize common Stack problem-solving patterns, identify when to push and pop elements, and independently solve Stack-based coding problems.

**Next Chapter:** Stack Complexity Analysis – Analyze the time and space complexity of Stack operations and Stack-based algorithms.
