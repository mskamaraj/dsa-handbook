# 01 – Introduction to Queue

## 1. Problem Statement

Consider a ticket booking system where customers submit requests.

- Customer A submits a request first.
- Customer B submits a request next.
- Customer C submits a request after B.

Which customer should the system process first?

In many systems, requests are handled in the same order in which they arrive. The first request received should be the first request processed.

How can we organize data so that the earliest inserted element is always the first one to be removed?

A Queue is a data structure that helps solve this problem.

## 2. What is a Queue?

A Queue is a linear data structure that follows the **First In, First Out (FIFO)** principle.

This means the first element added to the Queue is the first element removed.

Think of a line of people waiting at a ticket counter:

- A new person joins at the back of the line.
- The person at the front is served first.
- People are served in the order in which they joined.

### Example

```text
Removal happens here                         Insertion happens here
       Front                                        Rear
         ↓                                            ↓
      +-----+     +-----+     +-----+     +-----+
      |  10 | --> |  20 | --> |  30 | --> |  40 |
      +-----+     +-----+     +-----+     +-----+
```

Here:
- `10` was added first.
- `40` was added last.
- `10` will be removed first.

## 3. Understanding FIFO

FIFO stands for **First In, First Out**.

Consider these operations:

1. Enqueue `10`
2. Enqueue `20`
3. Enqueue `30`
4. Dequeue

Before Dequeue:

```text
Front                              Rear
  ↓                                  ↓
+-----+     +-----+     +-----+
|  10 | --> |  20 | --> |  30 |
+-----+     +-----+     +-----+
```

After Dequeue, `10` is removed:

```text
Front                    Rear
  ↓                        ↓
+-----+     +-----+
|  20 | --> |  30 |
+-----+     +-----+
```

The first element inserted (`10`) is the first element removed.

## 4. Understanding Front and Rear

A Queue has two important positions:

- **Front:** The position from which elements are removed.
- **Rear:** The position where new elements are inserted.

Insertion and deletion happen at different ends:
- Enqueue adds an element at the Rear.
- Dequeue removes an element from the Front.

## 5. Queue vs Stack

| Feature | Queue | Stack |
|---|---|---|
| Principle | FIFO | LIFO |
| Insertion | Rear | Top |
| Removal | Front | Top |
| First item removed | Earliest inserted | Latest inserted |
| Common example | Waiting line | Stack of plates |

## 6. Common Queue Operations

| Operation | Description |
|---|---|
| Enqueue | Add an element at the Rear |
| Dequeue | Remove and return the Front element |
| Peek / Front | View the Front element without removing it |
| isEmpty | Check whether the Queue contains elements |
| Size | Return the number of elements |

We will understand how these operations work and how their complexity depends on the Queue implementation in the next chapter.

## 7. Real-World Applications

1. **Customer Support Requests:** Process incoming support requests in arrival order.
2. **Printer Queue:** Print jobs are handled in the order they are submitted.
3. **Task Scheduling:** A system can maintain pending tasks waiting to be processed.
4. **Network Request Processing:** Servers and services may queue incoming work for processing.
5. **Message Buffering:** Messages wait in a Queue until a consumer processes them.
6. **Breadth-First Search:** Graph and tree traversal can process nodes level by level using a Queue.

## 8. Hands-on Thinking

1. If we enqueue `10`, `20` and `30`, which element will Dequeue return first?
2. What is the difference between Front and Rear?
3. Where does a new element get inserted?
4. From which end is an element removed?
5. How is Queue different from Stack?
6. Why is a Queue suitable for processing customer requests in arrival order?

## Completion Checklist

- [ ] Understand what a Queue is.
- [ ] Explain the FIFO principle.
- [ ] Identify Front and Rear.
- [ ] Understand Enqueue, Dequeue and Peek.
- [ ] Compare Queue and Stack.
- [ ] Identify real-world applications of Queues.

**Learning Outcome:** Understand the Queue data structure, explain FIFO, identify Front and Rear, and recognize problems where a Queue is appropriate.

**Next Chapter:** Queue Operations – Understand Enqueue, Dequeue, Peek and other fundamental operations.
