# 01 – Introduction to Stack

## 1. Problem Statement

Consider an application where users perform actions and may need to undo the most recent action.

For example:

1. A user types some text.
2. The user applies formatting.
3. The user deletes a sentence.

If the user selects **Undo**, which action should be reversed first?

The most recent action should be reversed before the earlier actions. This follows a simple rule: the last action performed is the first action to be undone.

How can we organize data so that the most recently added element is always the first one we access or remove?

A Stack is a data structure that helps solve this problem.

## 2. What is a Stack?

A Stack is a linear data structure that follows the **Last In, First Out (LIFO)** principle.

This means the last element added to the Stack is the first element removed.

Think of a stack of plates:

- You place a new plate on the top.
- You remove a plate from the top.
- You cannot directly remove a plate from the middle without first removing the plates above it.

### Example

```text
       +-----+
       |  30 |  <- Top
       +-----+
       |  20 |
       +-----+
       |  10 |
       +-----+
```

Here:
- `10` was added first.
- `20` was added second.
- `30` was added last.
- When we remove an element, `30` is removed first.

## 3. Understanding LIFO

LIFO stands for **Last In, First Out**.

Consider the following operations:

1. Push `10`
2. Push `20`
3. Push `30`
4. Pop

After the first three operations:

```text
       +-----+
       |  30 |  <- Top
       +-----+
       |  20 |
       +-----+
       |  10 |
       +-----+
```

After `Pop`, the top element `30` is removed:

```text
       +-----+
       |  20 |  <- Top
       +-----+
       |  10 |
       +-----+
```

The last element inserted (`30`) is the first element removed.

## 4. Understanding the Top

The **Top** represents the position of the most recently inserted element in a Stack.

All insertion and deletion operations happen at the Top.

```text
       +-----+
       |  30 |  <- Top
       +-----+
       |  20 |
       +-----+
       |  10 |
       +-----+
```

We do not access or remove elements directly from the middle or bottom of a Stack.

## 5. Common Stack Operations

A Stack supports the following fundamental operations:

| Operation | Description |
|---|---|
| Push | Add an element to the top of the Stack |
| Pop | Remove and return the top element |
| Peek / Top | View the top element without removing it |
| isEmpty | Check whether the Stack contains any elements |
| Size | Return the number of elements in the Stack |

We will implement and analyse these operations in the next chapter.

## 6. Real-World Applications

1. **Undo / Redo:** Text editors keep track of recent actions so users can undo or redo changes.
2. **Browser Navigation:** Browser history can use Stack-like behavior to support backward navigation.
3. **Function Calls:** Programs use a call stack to manage active function calls and return to the previous function.
4. **Expression Evaluation:** Stacks help evaluate expressions and manage operators.
5. **Bracket Matching:** Compilers and editors use Stack-based techniques to check whether brackets are correctly nested.

## 7. Where Do We Use Stacks in Programming?

Stacks are useful when the most recent item must be processed first.

Common problem types include:

- Reversing data.
- Matching parentheses and brackets.
- Tracking previous elements.
- Processing nested structures.
- Backtracking and depth-first search.
- Finding the next greater or smaller element using a Monotonic Stack.

## 8. Hands-on Thinking

Before moving to Stack implementation, think about these questions:

1. Why does removing an element from a Stack always remove the most recently inserted element?
2. If we push `10`, `20`, and `30`, which element will `Pop` return first?
3. What is the difference between `Pop` and `Peek`?
4. Can we directly access the bottom element of a Stack?
5. Why is a Stack useful for implementing Undo functionality?
6. How does a Stack help manage nested brackets?

## Completion Checklist

- [ ] Understand what a Stack is.
- [ ] Understand the LIFO principle.
- [ ] Identify the Top of a Stack.
- [ ] Understand Push, Pop, Peek and isEmpty.
- [ ] Identify real-world applications of Stacks.
- [ ] Recognize programming problems where a Stack is useful.

**Learning Outcome:** Understand the Stack data structure, explain the LIFO principle, and identify problems where a Stack is an appropriate solution.

**Next Chapter:** Stack Implementation – Implementing a Stack using Arrays and Linked Lists.
