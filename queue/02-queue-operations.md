# 02 – Queue Operations

A Queue follows the FIFO (First In, First Out) principle. New elements are added at the Rear, and elements are removed from the Front.

In this chapter, we will understand how each operation works, trace the changes to the Queue, and review common boundary conditions.

## 1. Enqueue – Insert an Element

The `enqueue()` operation adds a new element at the Rear of the Queue.

### Example

Start with an empty Queue and perform:

1. `enqueue(10)`
2. `enqueue(20)`
3. `enqueue(30)`

After these operations:

```text
Front                              Rear
  ↓                                  ↓
+-----+     +-----+     +-----+
|  10 | --> |  20 | --> |  30 |
+-----+     +-----+     +-----+
```

Each new element is added after the current Rear.

**Time Complexity:** O(1) when the implementation maintains a Rear reference or index.

## 2. Dequeue – Remove the Front Element

The `dequeue()` operation removes and returns the element at the Front.

```text
Before Dequeue:

Front                              Rear
  ↓                                  ↓
+-----+     +-----+     +-----+
|  10 | --> |  20 | --> |  30 |
+-----+     +-----+     +-----+

Dequeue() returns 10

After Dequeue:

Front                    Rear
  ↓                        ↓
+-----+     +-----+
|  20 | --> |  30 |
+-----+     +-----+
```

After removing the Front element, the next element becomes the new Front.

**Time Complexity:** O(1) when the implementation advances a Front index or reference instead of shifting all elements.

## 3. Peek / Front – View the First Element

The `peek()` operation returns the Front element without removing it.

```text
Front                              Rear
  ↓                                  ↓
+-----+     +-----+     +-----+
|  10 | --> |  20 | --> |  30 |
+-----+     +-----+     +-----+

Peek() returns 10
```

The Queue remains unchanged after Peek.

| Operation | What it does | Does Queue change? |
|---|---|---|
| Dequeue | Returns and removes the Front element | Yes |
| Peek | Returns the Front element | No |

**Time Complexity:** O(1).

## 4. isEmpty – Check Whether the Queue Is Empty

The `isEmpty()` operation checks whether the Queue contains any elements.

The exact empty condition depends on the implementation. For example, a linked Queue can be empty when its Front reference is null.

**Time Complexity:** O(1).

## 5. Size – Count the Number of Elements

The `size()` operation returns the number of elements currently present in the Queue.

Maintain a size counter and update it after every successful Enqueue and Dequeue.

**Time Complexity:** O(1) when the size is maintained.

## 6. Queue Overflow and Underflow

### Queue Overflow

Queue Overflow occurs when we try to insert an element into a fixed-capacity Queue that is full.

For a fixed-capacity Queue, check whether space is available before Enqueue.

A circular Queue can reuse positions freed by Dequeue operations.

### Queue Underflow

Queue Underflow occurs when we try to remove an element from an empty Queue.

Always check whether the Queue is empty before performing Dequeue or Peek.

## 7. Trace a Sequence of Queue Operations

Consider the following sequence:

| Step | Operation | Returned Value | Queue (Front → Rear) |
|---|---|---|---|
| 1 | Enqueue(10) | — | 10 |
| 2 | Enqueue(20) | — | 10, 20 |
| 3 | Enqueue(30) | — | 10, 20, 30 |
| 4 | Dequeue() | 10 | 20, 30 |
| 5 | Enqueue(40) | — | 20, 30, 40 |
| 6 | Peek() | 20 | 20, 30, 40 |
| 7 | Dequeue() | 20 | 30, 40 |
| 8 | Size() | 2 | 30, 40 |

**Key observation:** New elements join at the Rear, and removal always happens at the Front.

## 8. Time Complexity Summary

For a Queue implementation that maintains Front and Rear references or indices:

| Operation | Time Complexity |
|---|---:|
| Enqueue | O(1) |
| Dequeue | O(1) |
| Peek / Front | O(1) |
| isEmpty | O(1) |
| Size | O(1) when maintained |

A simple array implementation that shifts all remaining elements after Dequeue can take O(N) for that operation. A circular array avoids this shifting.


## 9. Java Implementation Examples

The following examples implement the same Queue operations using two different data structures:

- **Array-based Queue:** Uses a fixed-size circular array. The `front` and `rear` indices wrap around when they reach the end of the array.
- **Linked List-based Queue:** Uses nodes and maintains both `front` and `rear` references. It can grow until memory is exhausted.

Both implementations support Enqueue, Dequeue, Peek, isEmpty and Size.

### 9.1 Array-based Queue (Circular Array)

```java
class ArrayQueue {
    private final int[] items;
    private int front;
    private int rear;
    private int size;

    public ArrayQueue(int capacity) {
        items = new int[capacity];
        front = 0;
        rear = -1;
        size = 0;
    }

    public void enqueue(int value) {
        if (size == items.length) {
            throw new IllegalStateException("Queue is full");
        }
        rear = (rear + 1) % items.length;
        items[rear] = value;
        size++;
    }

    public int dequeue() {
        if (isEmpty()) {
            throw new IllegalStateException("Queue is empty");
        }
        int value = items[front];
        front = (front + 1) % items.length;
        size--;
        return value;
    }

    public int peek() {
        if (isEmpty()) {
            throw new IllegalStateException("Queue is empty");
        }
        return items[front];
    }

    public boolean isEmpty() {
        return size == 0;
    }

    public int size() {
        return size;
    }
}
```

**How it works:**

- `front` points to the element that will be removed next.
- `rear` points to the most recently inserted element.
- Enqueue moves `rear` forward and inserts the value.
- Dequeue reads the value at `front` and moves `front` forward.
- The modulo operator (`%`) makes the indices wrap around to the beginning of the array.
- `size` distinguishes an empty Queue from a full Queue.

### 9.2 Linked List-based Queue

```java
class LinkedListQueue {
    private static class Node {
        int data;
        Node next;

        Node(int data) {
            this.data = data;
        }
    }

    private Node front;
    private Node rear;
    private int size;

    public void enqueue(int value) {
        Node newNode = new Node(value);

        if (rear == null) {
            front = rear = newNode;
        } else {
            rear.next = newNode;
            rear = newNode;
        }
        size++;
    }

    public int dequeue() {
        if (isEmpty()) {
            throw new IllegalStateException("Queue is empty");
        }
        int value = front.data;
        front = front.next;

        if (front == null) {
            rear = null;
        }
        size--;
        return value;
    }

    public int peek() {
        if (isEmpty()) {
            throw new IllegalStateException("Queue is empty");
        }
        return front.data;
    }

    public boolean isEmpty() {
        return front == null;
    }

    public int size() {
        return size;
    }
}
```

**How it works:**

- `front` points to the first node; `rear` points to the last node.
- Enqueue adds a node after `rear` and updates the `rear` reference.
- Dequeue removes the node at `front` and advances `front`.
- When the last node is removed, both `front` and `rear` become `null`.

### 9.3 Compare the Implementations

| Operation | Circular Array | Linked List |
|---|---:|---:|
| Enqueue | O(1) | O(1) |
| Dequeue | O(1) | O(1) |
| Peek | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Size | O(1) | O(1) |
| Capacity | Fixed | Grows dynamically |

**Key takeaway:** Both implementations provide O(1) time for core Queue operations. A circular array has a fixed capacity, while a linked list allocates nodes as elements are added.

### 9.4 Try the Operations

For either implementation, trace the following sequence and identify the returned values and final Queue:

```text
enqueue(10)
enqueue(20)
enqueue(30)
dequeue()
enqueue(40)
peek()
size()
```

## 10. Hands-on Thinking

For the following sequence, identify the returned values and the final Queue:

```text
Enqueue(5)
Enqueue(15)
Enqueue(25)
Dequeue()
Enqueue(35)
Peek()
Dequeue()
Size()
```

Answer these questions:

1. Which value is returned by the first Dequeue?
2. Which value is returned by Peek?
3. Which value is returned by the second Dequeue?
4. What is the final size of the Queue?
5. What elements remain from Front to Rear?
6. What is Queue Underflow?
7. When can Queue Overflow occur?
8. Why does Peek not change the Queue?

## Completion Checklist

- [ ] Understand Enqueue and how it changes the Rear.
- [ ] Understand Dequeue and how it changes the Front.
- [ ] Explain the difference between Dequeue and Peek.
- [ ] Check whether a Queue is empty.
- [ ] Find the current size of a Queue.
- [ ] Understand Queue Overflow and Underflow.
- [ ] Trace a sequence of Queue operations.
- [ ] Explain the time complexity of each operation.

**Learning Outcome:** Understand Queue operations, trace changes to Front and Rear, handle boundary conditions, and analyze operation complexity.

**Next Chapter:** Queue Applications – Explore how Queues are used in scheduling, buffering and breadth-first traversal.
