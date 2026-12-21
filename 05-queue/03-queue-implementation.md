# 03 – Queue Implementation

A Queue can be implemented using different data structures. In this chapter, we will implement a Queue using:

1. **Array:** A circular array with a fixed capacity.
2. **Linked List:** Nodes connected through references, with a dynamic size.

Both implementations support the same core operations: Enqueue, Dequeue, Peek, isEmpty and Size.

## 1. Array-based Queue (Circular Array)

A simple array Queue can waste space after Dequeue operations if elements are shifted or if freed positions are not reused. A **circular array** solves this by wrapping the Front and Rear indices back to the beginning of the array.

### Java Implementation

```java
class ArrayQueue {
    private final int[] items;
    private int front;
    private int rear;
    private int size;

    public ArrayQueue(int capacity) {
        if (capacity <= 0) {
            throw new IllegalArgumentException("Capacity must be positive");
        }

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

### Understand the Variables

| Variable | Purpose |
|---|---|
| `items` | Stores Queue elements |
| `front` | Index of the next element to be removed |
| `rear` | Index of the most recently inserted element |
| `size` | Number of elements currently in the Queue |

### How Circular Indexing Works

The expression `(index + 1) % capacity` moves an index forward. When it reaches the end of the array, it wraps around to index 0.

For example, with a capacity of 4:

```text
Index:       0      1      2      3
           +------+------+------+------+
           |  40  |  20  |  30  |      |
           +------+------+------+------+
              ↑             ↑
             Rear          Front
```

The exact positions depend on the operations performed. The important idea is that freed positions can be reused without shifting elements.

### Operation Complexity

| Operation | Time Complexity |
|---|---:|
| Enqueue | O(1) |
| Dequeue | O(1) |
| Peek | O(1) |
| isEmpty | O(1) |
| Size | O(1) |

**Limitation:** The array has a fixed capacity. Enqueue fails when the Queue is full.

## 2. Linked List-based Queue

A Linked List Queue stores each element in a node. It maintains two references:

- `front`: points to the first node, which will be removed next.
- `rear`: points to the last node, where a new element is added.

### Java Implementation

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

### Understand the Variables

| Variable | Purpose |
|---|---|
| `Node` | Stores a value and a reference to the next node |
| `front` | Points to the first node |
| `rear` | Points to the last node |
| `size` | Tracks the number of nodes |

### How Enqueue Works

1. Create a new node.
2. If the Queue is empty, set both `front` and `rear` to the new node.
3. Otherwise, connect the current `rear` to the new node.
4. Move `rear` to the new node.

### How Dequeue Works

1. Check whether the Queue is empty.
2. Store the value at `front`.
3. Move `front` to the next node.
4. If `front` becomes null, set `rear` to null as well.
5. Return the removed value.

The last step is important: after removing the only node, both references must indicate that the Queue is empty.

### Operation Complexity

| Operation | Time Complexity |
|---|---:|
| Enqueue | O(1) |
| Dequeue | O(1) |
| Peek | O(1) |
| isEmpty | O(1) |
| Size | O(1) |

**Limitation:** Each node requires extra memory for its next reference. The Queue grows dynamically until available memory is exhausted.

## 3. Compare Array and Linked List Implementations

| Comparison | Circular Array | Linked List |
|---|---|---|
| Storage | Contiguous array | Nodes connected by references |
| Capacity | Fixed | Dynamic |
| Enqueue | O(1) | O(1) |
| Dequeue | O(1) | O(1) |
| Extra memory | No per-element link | Link reference per node |
| Space | O(C), where C is capacity | O(N), for N stored elements |

Both approaches provide O(1) time for core Queue operations when implemented with Front and Rear positions or references.

## 4. Hands-on Practice

1. Implement the circular array Queue and test Enqueue until it becomes full.
2. Dequeue two elements and then Enqueue two more. Verify that the circular array reuses freed positions.
3. Implement the Linked List Queue and test Enqueue and Dequeue.
4. Dequeue the only element in a Linked List Queue. Verify that both `front` and `rear` become null.
5. Add a method to display all elements from Front to Rear.
6. What happens if Dequeue is called on an empty Queue?
7. Which implementation would you choose if the maximum Queue size is known in advance? Explain why.

## Completion Checklist

- [ ] Understand how a circular array stores Queue elements.
- [ ] Explain the purpose of Front, Rear and Size.
- [ ] Understand how circular indexing reuses array positions.
- [ ] Implement Enqueue, Dequeue, Peek, isEmpty and Size using an array.
- [ ] Implement the same operations using a Linked List.
- [ ] Handle empty and full Queue conditions.
- [ ] Compare the trade-offs between the two implementations.

**Learning Outcome:** Implement a Queue using a circular array and a Linked List, explain how Front and Rear are maintained, and compare the trade-offs of both approaches.

**Next Chapter:** Queue Applications – Explore how Queues are used in scheduling, buffering and breadth-first traversal.
