# Doubly Linked List – Operations and Applications

## 1. Introduction

A Doubly Linked List stores elements as nodes. Each node contains three parts:

- `prev`: Reference to the previous node.
- `data`: Stores the element.
- `next`: Reference to the next node.

Unlike a Singly Linked List, a Doubly Linked List supports traversal in both forward and backward directions.

**Structure:**

```text
null ← 10 ⇄ 20 ⇄ 30 ⇄ 40 → null
        ↑                       ↑
       Head                    Tail
```

Each node maintains references to both its previous and next nodes.

## 2. Basic Linked List Operations

### 2.1 Add Element (Insertion)

- Insert an element at the beginning.
- Insert an element at the end.
- Understand how Head and Tail references change.
- Update both `prev` and `next` references.

### 2.2 Remove Element (Deletion)

- Remove the first element.
- Remove the last element.
- Handle empty and single-node lists.
- Update the neighboring nodes' references.

### 2.3 Retrieve Element

- Retrieve an element using its index.
- Understand how traversal can happen from either Head or Tail.
- Choose the direction that requires fewer steps.

### 2.4 Size of the List

- Calculate the number of nodes.
- Understand how the size changes when elements are added or removed.

## 3. Java Implementation – Linked List Operations

We will use small Java code snippets to understand how insertion and deletion work.

Assume we have the following Node structure:

```java
class Node {
    int data;
    Node prev;
    Node next;

    Node(int data) {
        this.data = data;
    }
}
```

The Doubly Linked List maintains two references:

- `head`: Points to the first node.
- `tail`: Points to the last node.

### 3.1 Insert at the Beginning

Create a new node, connect it to the current Head, and update the previous reference of the old Head.

```java
Node newNode = new Node(value);

newNode.next = head;

if (head != null) {
    head.prev = newNode;
} else {
    tail = newNode;
}

head = newNode;
```

**Key concept:**

The new node becomes the first node. The old Head's `prev` reference must point to the new node.

### 3.2 Insert at the End

Connect the current Tail to the new node and update Tail.

```java
Node newNode = new Node(value);

newNode.prev = tail;

if (tail != null) {
    tail.next = newNode;
} else {
    head = newNode;
}

tail = newNode;
```

**Key concept:**

The new node becomes the last node. Its `prev` reference points to the previous Tail.

### 3.3 Remove from the Beginning

Move Head to the next node and update its previous reference.

```java
if (head != null) {
    head = head.next;

    if (head != null) {
        head.prev = null;
    } else {
        tail = null;
    }
}
```

**Key concept:**

The second node becomes the new Head. Its `prev` reference must be set to `null`.

### 3.4 Remove from the End

Move Tail to the previous node and update its next reference.

```java
if (tail != null) {
    tail = tail.prev;

    if (tail != null) {
        tail.next = null;
    } else {
        head = null;
    }
}
```

**Key concept:**

The previous node becomes the new Tail. Its `next` reference must be set to `null`.

### 3.5 Insert at a Given Position

First, traverse the list to locate the node at the required position. Then connect the new node between the two existing nodes.

For inserting `25` between `20` and `30`:

**Before:**

```text
20 ⇄ 30
```

**After:**

```text
20 ⇄ 25 ⇄ 30
```

Reference updates:

```java
newNode.prev = current;
newNode.next = current.next;

current.next.prev = newNode;
current.next = newNode;
```

**Key concept:**

Both neighboring nodes must be updated to maintain the two-way connection.

### 3.6 Remove a Given Node

If a reference to the node is already available, connect its previous and next nodes directly.

```java
if (node.prev != null) {
    node.prev.next = node.next;
} else {
    head = node.next;
}

if (node.next != null) {
    node.next.prev = node.prev;
} else {
    tail = node.prev;
}
```

**Key concept:**

A Doubly Linked List can remove a known node without traversing the list to find its previous node.

## 4. Linked List – Time Complexity

| Operation | Time Complexity |
|---|---|
| Insert at beginning | O(1) |
| Insert at end | O(1) |
| Remove from beginning | O(1) |
| Remove from end | O(1) |
| Retrieve by index | O(N) |
| Search by value | O(N) |
| Remove a known node reference | O(1) |
| Insert at a given position | O(N) |
| Get size (maintained counter) | O(1) |

**Important observations:**

- Maintaining both Head and Tail allows insertion and deletion at either end in O(1).
- Removing the last node is O(1), unlike a Singly Linked List, because we can directly access the previous node using `tail.prev`.
- Insertion or deletion at an arbitrary position requires traversal to locate the position, but updating the references takes O(1).
- Each node requires additional memory to store the `prev` reference.

## 5. Deque – Concepts and Applications

A Deque (Double-Ended Queue) allows insertion and deletion from both ends.

### 5.1 Basic Deque Operations

| Operation | Description |
|---|---|
| AddFirst | Add an element at the beginning |
| AddLast | Add an element at the end |
| RemoveFirst | Remove the first element |
| RemoveLast | Remove the last element |
| PeekFirst | Retrieve the first element |
| PeekLast | Retrieve the last element |
| IsEmpty | Check whether the Deque is empty |

### 5.2 Deque Using Doubly Linked List

A Doubly Linked List is a natural way to implement a Deque because it supports efficient operations at both ends.

| Deque Operation | Linked List Operation |
|---|---|
| AddFirst | Insert at beginning |
| AddLast | Insert at end |
| RemoveFirst | Remove from beginning |
| RemoveLast | Remove from end |

### 5.3 Deque – Time Complexity

| Operation | Time Complexity |
|---|---|
| AddFirst | O(1) |
| AddLast | O(1) |
| RemoveFirst | O(1) |
| RemoveLast | O(1) |
| PeekFirst | O(1) |
| PeekLast | O(1) |

## 6. Real-World Applications

### Doubly Linked List

- **Browser Navigation:** Move backward and forward between previously visited pages.
- **Music Playlist:** Navigate to the previous or next song.
- **Undo/Redo Functionality:** Move between previous and subsequent application states.
- **LRU Cache:** Maintain the order of recently accessed entries and efficiently move or remove known nodes.
- **Deque Implementation:** Support insertion and deletion from both ends.

### Deque

- **Task Scheduling:** Add urgent tasks at the front and regular tasks at the back.
- **Sliding Window Problems:** Efficiently maintain elements at both ends of a window.
- **Palindrome Checking:** Compare elements from the front and back.

## 7. Hands-on Exercises

1. Create a Doubly Linked List and insert elements at the beginning.
2. Insert elements at the end of a Doubly Linked List.
3. Remove the first and last elements.
4. Traverse the list in the forward direction.
5. Traverse the list in the backward direction.
6. Retrieve an element using its index.
7. Insert an element at a given position.
8. Remove a node using its reference.
9. Reverse a Doubly Linked List.
10. Implement a Deque using a Doubly Linked List.
11. Implement browser navigation using a Doubly Linked List.
12. Design an LRU Cache using a HashMap and Doubly Linked List.

## Learning Goal

Understand how a Doubly Linked List maintains connections between neighboring nodes, perform insertion and deletion efficiently at both ends, and apply its bidirectional structure to solve real-world problems.
