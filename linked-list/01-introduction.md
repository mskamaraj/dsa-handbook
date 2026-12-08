# 01 – Introduction to Linked Lists

## 1. Problem Statement

Consider an application that maintains a list of employees, orders, or transactions.

We can use an Array to store these records. However, inserting or deleting an element in the middle of an Array may require shifting multiple elements.

For example, consider the following Array:

```text
Index:  0    1    2    3    4
       [10] [20] [30] [40] [50]
```

If we want to insert `25` between `20` and `30`, we need to shift the existing elements to make room.

What if we frequently insert and delete elements?

Can we organize data in a way that allows us to connect elements without shifting the remaining elements?

This is one of the problems Linked Lists help solve.

## 2. What is a Linked List?

A Linked List is a linear data structure in which elements are stored as individual objects called **Nodes**.

Each node contains:

1. **Data:** The actual value stored in the node.
2. **Reference:** A link to another node in the sequence.

Unlike Arrays, Linked List elements do not need to occupy consecutive memory locations.

Each node maintains a reference to the next node, creating a chain of connected elements.

### Example

```text
Head
 |
 v
[10 | next] → [20 | next] → [30 | next] → [40 | null]
```

Here:

- Each box represents a Node.
- The first part stores the data.
- The second part stores the reference to the next node.
- `Head` points to the first node.
- The last node points to `null`, indicating the end of the list.

## 3. Understanding a Node

A Node is the fundamental building block of a Linked List.

Consider a node containing the value `10`.

```text
+------+--------+
| Data |  Next  |
+------+--------+
|  10  |   •    |
+------+--------+
```

The `Next` reference stores the address/reference of another node.

A simple Node implementation:

```java
class Node {
    int data;
    Node next;

    Node(int data) {
        this.data = data;
        this.next = null;
    }
}
```

In this implementation:

- `data` stores the value.
- `next` stores the reference to the next node.
- Initially, `next` is `null` because the node is not connected to another node.

## 4. How are Nodes Connected?

Let's create three nodes containing `10`, `20`, and `30`.

```java
Node first = new Node(10);
Node second = new Node(20);
Node third = new Node(30);
```

Now connect them:

```java
first.next = second;
second.next = third;
```

The resulting Linked List:

```text
first
  |
  v
[10 | •] → [20 | •] → [30 | null]
              ^           ^
            second       third
```

Notice that we are not storing all elements inside a single continuous memory block.

Instead, each node maintains a reference to the next node.

## 5. Understanding Head and Tail

Two important references help us manage a Linked List.

**Head:**
- Points to the first node.
- Acts as the entry point to the Linked List.
- We use it to access all other nodes.

**Tail:**
- Points to the last node.
- The last node's `next` reference is `null` in a non-circular Singly Linked List.
- Maintaining a tail reference can make insertion at the end more efficient.

Example:

```text
Head                         Tail
 |                             |
 v                             v
[10 | •] → [20 | •] → [30 | null]
```

## 6. How do we Access Elements?

Unlike Arrays, Linked Lists do not support direct index-based access.

To access an element, we start from the Head and follow the references until we reach the required node.

For example, to access the value `30`:

```text
Head
 |
 v
[10] → [20] → [30] → [40]
              ^
              |
         Target Node
```

We need to traverse the first two nodes before reaching the target.

This process is called **Traversal**.

## 7. Array vs Linked List

Both Arrays and Linked Lists are linear data structures, but they organize data differently.

| Comparison | Array | Linked List |
|---|---|---|
| Memory organization | Contiguous memory | Nodes connected using references |
| Size | Typically fixed for basic arrays | Dynamic |
| Access by index | O(1) | O(N) |
| Search | O(N) | O(N) |
| Insert at beginning | O(N) | O(1) |
| Delete at beginning | O(N) | O(1) |
| Extra memory | No reference required per element | Stores references between nodes |

*Note: Linked List insertion and deletion complexities assume that the required node or its predecessor is already available. Finding the position may require O(N) traversal.*

## 8. Common Linked List Operations

A Linked List supports several fundamental operations.

| Operation | Description |
|---|---|
| Traversal | Visit every node in the list |
| Insertion | Add a new node |
| Deletion | Remove an existing node |
| Searching | Find a node containing a given value |
| Updating | Modify the data stored in a node |
| Reversing | Change the direction of node connections |

We will implement these operations in detail when we learn Singly and Doubly Linked Lists.

## 9. Real-World Applications

1. **Music Playlist:** Songs can be connected in sequence, allowing users to move between tracks.
2. **Browser Navigation:** A browser can maintain a sequence of visited pages to support Back and Forward navigation.
3. **Undo and Redo:** Applications can maintain a sequence of editing actions to move backward and forward through changes.

## 10. Hands-on Thinking

Before moving to the implementation, think about these questions:

1. Why can't we directly access the 5th element of a Linked List like an Array?
2. What happens if we lose the reference to the Head node?
3. How can we connect a new node between two existing nodes?
4. What happens if the last node does not point to `null`?
5. Why might a Linked List be useful when an application frequently inserts and deletes elements?

## Completion Checklist

- [ ] Understand why Linked Lists are needed.
- [ ] Understand what a Node represents.
- [ ] Identify Data and Next references.
- [ ] Understand Head and Tail.
- [ ] Understand how nodes are connected.
- [ ] Understand how traversal works.
- [ ] Compare Arrays and Linked Lists.
- [ ] Identify real-world applications.

**Learning Outcome:** Understand how Linked Lists organize data using nodes and references, and explain how they differ from Arrays.

**Next Chapter:** Types of Linked Lists – Singly, Doubly and Circular Linked Lists.
