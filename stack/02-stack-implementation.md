# 02 – Stack Implementation

A Stack is an abstract data type. It defines how data should be added and removed, but it does not depend on one specific way of storing the elements.

We can implement a Stack using different data structures. In this chapter, we will implement it using:

1. Arrays
2. Linked Lists

Both implementations follow the same LIFO principle. The difference is how the elements are stored and how the Top is maintained.

## 1. Implementing a Stack Using an Array

An array stores elements in contiguous positions. To implement a Stack, we use an array and an integer variable called `top`.

- Initially, `top = -1`, which means the Stack is empty.
- When an element is inserted, we increment `top` and place the element at that index.
- When an element is removed, we read the element at `top` and decrement `top`.

### Example

Suppose we insert `10`, `20`, and `30`.

```text
Array: [10, 20, 30, _, _]
                 ^
                top = 2
```

The most recently inserted element, `30`, is at the Top.

### Java Implementation

```java
class ArrayStack {
    private int[] items;
    private int top;

    public ArrayStack(int capacity) {
        items = new int[capacity];
        top = -1;
    }

    public void push(int value) {
        if (top == items.length - 1) {
            throw new IllegalStateException("Stack is full");
        }

        items[++top] = value;
    }

    public int pop() {
        if (isEmpty()) {
            throw new IllegalStateException("Stack is empty");
        }

        return items[top--];
    }

    public int peek() {
        if (isEmpty()) {
            throw new IllegalStateException("Stack is empty");
        }

        return items[top];
    }

    public boolean isEmpty() {
        return top == -1;
    }

    public int size() {
        return top + 1;
    }
}
```

### How the Array Implementation Works

- `items` stores the Stack elements.
- `top` tracks the index of the current top element.
- `push()` inserts an element at the next available position.
- `pop()` returns the top element and moves `top` one position down.
- `peek()` returns the top element without removing it.

This implementation uses a fixed-size array. If the array becomes full, it cannot accept more elements.

## 2. Implementing a Stack Using a Linked List

A Linked List stores elements as nodes. Each node contains:
- The data.
- A reference to the next node.

For a Stack implementation, we use the head of the Linked List as the Top.

- Initially, `top = null`, which means the Stack is empty.
- To insert an element, create a new node and make it the new Top.
- To remove an element, remove the current Top and move Top to the next node.

### Example

After inserting `10`, `20`, and `30`:

```text
top
 |
 v
+----+------+    +----+------+    +----+------+
| 30 | next | -> | 20 | next | -> | 10 | null |
+----+------+    +----+------+    +----+------+
```

The most recently inserted element, `30`, is at the head of the Linked List.

### Java Implementation

```java
class LinkedListStack {
    private static class Node {
        int data;
        Node next;

        Node(int data) {
            this.data = data;
        }
    }

    private Node top;
    private int size;

    public void push(int value) {
        Node newNode = new Node(value);
        newNode.next = top;
        top = newNode;
        size++;
    }

    public int pop() {
        if (isEmpty()) {
            throw new IllegalStateException("Stack is empty");
        }

        int value = top.data;
        top = top.next;
        size--;
        return value;
    }

    public int peek() {
        if (isEmpty()) {
            throw new IllegalStateException("Stack is empty");
        }

        return top.data;
    }

    public boolean isEmpty() {
        return top == null;
    }

    public int size() {
        return size;
    }
}
```

### How the Linked List Implementation Works

- Each `Node` stores a value and a reference to the next node.
- `top` points to the first node in the Linked List.
- `push()` adds a new node at the head.
- `pop()` removes the head node and updates Top.
- `peek()` reads the data in the head node without removing it.

Unlike the fixed-size array implementation, this implementation can grow as needed, subject to available memory.

## 3. Comparing Both Implementations

| Aspect | Array | Linked List |
|---|---|---|
| Storage | Contiguous array positions | Separate nodes connected by references |
| Top tracking | Integer index | Reference to the head node |
| Capacity | Fixed in this implementation | Grows as nodes are added, subject to memory |
| Push | O(1) | O(1) |
| Pop | O(1) | O(1) |
| Peek | O(1) | O(1) |
| Extra memory | No node reference per element | Each node stores a next reference |

Both implementations provide constant-time Stack operations when using the Top correctly.

## 4. Hands-on Thinking

1. In the array implementation, why is `top` initialized to `-1`?
2. What happens if we call `pop()` when the Stack is empty?
3. What happens if we push more elements than the array capacity?
4. In the Linked List implementation, why do we insert and remove nodes at the head?
5. What does the `top` reference point to when the Linked List Stack is empty?
6. Which implementation would you choose if the maximum number of elements is known in advance? Why?

## Completion Checklist

- [ ] Understand how an array can represent a Stack.
- [ ] Understand how the `top` index is maintained.
- [ ] Understand how a Linked List can represent a Stack.
- [ ] Understand why the head node is used as the Top.
- [ ] Implement Stack using an array.
- [ ] Implement Stack using a Linked List.
- [ ] Compare the trade-offs of both implementations.

**Learning Outcome:** Implement a Stack using arrays and Linked Lists, explain how each implementation maintains the Top, and understand the trade-offs between them.

**Next Chapter:** Stack Operations – Understand the behavior and complexity of Push, Pop, Peek and other Stack operations.
