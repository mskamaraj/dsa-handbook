# 03 – Stack Operations

A Stack allows access to elements only from the Top. Every operation follows the LIFO (Last In, First Out) principle.

In this chapter, we will understand how each operation works, trace the changes to the Stack, and analyze its time complexity.

## 1. Push – Insert an Element

The `push()` operation adds a new element to the Top of the Stack.

### Example

Start with an empty Stack and perform:

1. `push(10)`
2. `push(20)`
3. `push(30)`

After these operations:

```text
       +-----+
       |  30 | <- Top
       +-----+
       |  20 |
       +-----+
       |  10 |
       +-----+
```

Each new element becomes the Top.

**Implementation idea:**
- Array: Move the `top` index forward and store the new element.
- Linked List: Create a node and insert it at the head.

**Time Complexity:** O(1) for both implementations in the implementations covered in the previous chapter.

## 2. Pop – Remove the Top Element

The `pop()` operation removes and returns the element at the Top of the Stack.

Continuing from the previous example:

```text
Before Pop:

       +-----+
       |  30 | <- Top
       +-----+
       |  20 |
       +-----+
       |  10 |
       +-----+

Pop() returns 30

After Pop:

       +-----+
       |  20 | <- Top
       +-----+
       |  10 |
       +-----+
```

After removing the Top element, the element below it becomes the new Top.

**Implementation idea:**
- Array: Return the element at `top`, then decrement `top`.
- Linked List: Return the head node's data, then move the head to the next node.

**Time Complexity:** O(1) for both implementations.

## 3. Peek – View the Top Element

The `peek()` operation returns the Top element without removing it.

Example:

```text
       +-----+
       |  30 | <- Top
       +-----+
       |  20 |
       +-----+
       |  10 |
       +-----+

Peek() returns 30
```

The Stack remains unchanged after Peek.

**Time Complexity:** O(1) for both implementations.

### Pop vs Peek

| Operation | What it does | Does Stack change? |
|---|---|---|
| Pop | Returns and removes the Top element | Yes |
| Peek | Returns the Top element | No |

## 4. isEmpty – Check Whether the Stack Is Empty

The `isEmpty()` operation checks whether the Stack contains any elements.

- Array implementation: The Stack is empty when `top == -1`.
- Linked List implementation: The Stack is empty when `top == null`.

Example:

```text
Empty Stack:       Stack with elements:

    (empty)          +-----+
                     |  20 | <- Top
                     +-----+
                     |  10 |
                     +-----+
```

**Time Complexity:** O(1) for both implementations.

## 5. Size – Count the Number of Elements

The `size()` operation returns the number of elements currently present in the Stack.

For the array implementation:

`size = top + 1`

For the Linked List implementation, maintain a size variable:
- Increment it after a successful Push.
- Decrement it after a successful Pop.

Example:

```text
       +-----+
       |  30 | <- Top
       +-----+
       |  20 |
       +-----+
       |  10 |
       +-----+

Size() returns 3
```

**Time Complexity:** O(1) when the size is maintained or derived from the Top index.

## 6. Stack Overflow and Stack Underflow

Stack operations must handle boundary conditions.

### Stack Overflow

Stack Overflow occurs when we try to push an element into a Stack that has reached its capacity.

For example, if an array-based Stack has capacity 3:

```text
       +-----+
       |  30 | <- Top
       +-----+
       |  20 |
       +-----+
       |  10 |
       +-----+

Push(40) -> Stack Overflow
```

The fixed-size array implementation from the previous chapter checks whether the Stack is full before inserting an element.

A Linked List-based Stack does not have a predefined capacity, but insertion can still fail if the system runs out of memory.

### Stack Underflow

Stack Underflow occurs when we try to remove an element from an empty Stack.

```text
Stack: (empty)

Pop() -> Stack Underflow
```

Always check whether the Stack is empty before performing Pop or Peek.

## 7. Trace a Sequence of Stack Operations

Consider the following sequence:

| Step | Operation | Returned Value | Stack (Bottom → Top) |
|---|---|---|---|
| 1 | Push(10) | — | 10 |
| 2 | Push(20) | — | 10, 20 |
| 3 | Push(30) | — | 10, 20, 30 |
| 4 | Pop() | 30 | 10, 20 |
| 5 | Push(40) | — | 10, 20, 40 |
| 6 | Peek() | 40 | 10, 20, 40 |
| 7 | Pop() | 40 | 10, 20 |
| 8 | Size() | 2 | 10, 20 |

**Key observation:** Every insertion and removal happens at the Top. The order of the remaining elements is preserved.

## 8. Time Complexity Summary

| Operation | Array Implementation | Linked List Implementation |
|---|---:|---:|
| Push | O(1) | O(1) |
| Pop | O(1) | O(1) |
| Peek | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Size | O(1) | O(1) |

These complexities apply to the implementations covered in this course: a fixed-size array and a Linked List with a Top reference. A dynamically resizing array may have O(1) amortized Push complexity.

## 9. Hands-on Thinking

For the following sequence, identify the returned values and the final Stack:

```text
Push(5)
Push(15)
Push(25)
Pop()
Push(35)
Peek()
Pop()
Size()
```

Answer these questions:

1. Which value is returned by the first Pop?
2. Which value is returned by Peek?
3. Which value is returned by the second Pop?
4. What is the final size of the Stack?
5. What elements remain in the Stack from Bottom to Top?

Additional questions:

6. What is Stack Underflow?
7. When can Stack Overflow occur in an array-based Stack?
8. Why does Peek not change the Stack?
9. Why do Push and Pop take O(1) time in both implementations?

## Completion Checklist

- [ ] Understand Push and how it changes the Top.
- [ ] Understand Pop and how it changes the Top.
- [ ] Explain the difference between Pop and Peek.
- [ ] Check whether a Stack is empty.
- [ ] Find the current size of a Stack.
- [ ] Understand Stack Overflow and Stack Underflow.
- [ ] Trace a sequence of Stack operations.
- [ ] Explain the time complexity of each operation.

**Learning Outcome:** Understand Stack operations, trace changes to the Top, handle boundary conditions, and analyze the time complexity of each operation.

**Next Chapter:** Stack Applications – Explore how Stack is used in function calls, undo operations, expression evaluation and bracket matching.
