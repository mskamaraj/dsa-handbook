# Linked List Traversal

## 1. Introduction

Traversal is the process of visiting each node in a Linked List, starting from the Head and moving through the references until the end of the list.

Unlike arrays, Linked Lists do not support direct index-based access. We need to traverse the nodes to access their elements.

## 2. Singly Linked List Traversal

Consider the following Linked List:

`10 → 20 → 30 → 40 → null`

We start from Head and follow the `next` reference until we reach `null`.

### 2.1 Java Implementation

```java
Node current = head;

while (current != null) {
    System.out.println(current.data);
    current = current.next;
}
```

**How it works:**

1. Start from Head.
2. Visit the current node.
3. Move to the next node.
4. Continue until the current node becomes null.

### 2.2 Find the Length of a Linked List

We can use traversal to count the total number of nodes.

```java
int count = 0;
Node current = head;

while (current != null) {
    count++;
    current = current.next;
}

System.out.println("Length: " + count);
```

**Example:**

Input: `10 → 20 → 30 → 40 → null`

Output: `4`

**Key concept:** Every time we visit a node, increment the counter.

- Time Complexity: O(N)
- Space Complexity: O(1)

## 3. Doubly Linked List Traversal
Unlike a Singly Linked List, where each node maintains only a reference to the next node, a Doubly Linked List maintains two references:
prev: Points to the previous node.

- `prev`: Points to the previous node.
- `next`: Points to the next node.

Each node contains three fields:

`Previous | Data | Next`

```java
public class Node {
   Node prev;
   int data;
   Node next;

   public Node(int data) {
      this.data = data;
   }
}
```

### 3.1 Doubly Linked List Operations

Similar to a Singly Linked List, we can insert and remove elements at the beginning, end, or any given position in a Doubly Linked List.

The key difference is that each node maintains two references: `prev` and `next`.

**Insertion:**
- Update the new node's `prev` and `next` references.
- Update the adjacent nodes to point to the new node.
- Adjust Head or Tail when inserting at either end.

**Deletion:**
- Update the previous node's `next` reference to skip the node being removed.
- Update the next node's `prev` reference to skip the node being removed.
- Adjust Head or Tail when deleting from either end.

**Key Concept:** Unlike a Singly Linked List, a Doubly Linked List allows us to access both the previous and next nodes directly, making backward traversal and deletion of a known node easier. The additional `prev` reference requires extra memory per node.

### 3.2 Forward Traversal

Start from Head and follow the `next` reference until reaching null.

```java
Node current = head;

while (current != null) {
    System.out.println(current.data);
    current = current.next;
}
```

Output: `10 20 30 40`

### 3.3 Backward Traversal

Start from Tail and follow the `prev` reference until reaching null.

```java
Node current = tail;

while (current != null) {
    System.out.println(current.data);
    current = current.prev;
}
```

Output: `40 30 20 10`

## 4. Circular Singly Linked List Traversal

In a Circular Singly Linked List, the last node points back to the first node instead of pointing to null.

Consider:

`10 → 20 → 30 → 40 → Head`

If we use the same `while (current != null)` condition, traversal will never terminate because the list does not contain a null reference at the end.

### 4.1 Java Implementation

```java
if (head != null) {
    Node current = head;

    do {
        System.out.println(current.data);
        current = current.next;

    } while (current != head);
}
```

**How it works:**

1. Start from Head.
2. Visit the current node.
3. Move to the next node.
4. Stop when we reach Head again.

**Key concept:** Use a `do-while` loop because we must visit the Head node at least once.

## 5. Circular Doubly Linked List Traversal

A Circular Doubly Linked List supports movement in both directions, with the first and last nodes connected.

### 5.1 Forward Traversal

```java
if (head != null) {
    Node current = head;

    do {
        System.out.println(current.data);
        current = current.next;

    } while (current != head);
}
```

### 5.2 Backward Traversal

```java
if (tail != null) {
    Node current = tail;

    do {
        System.out.println(current.data);
        current = current.prev;

    } while (current != tail);
}
```

**Key concept:** Stop when traversal returns to the starting node instead of waiting for null.

## 6. Complexity Analysis

| Operation | Time Complexity | Space Complexity |
|---|---|---|
| Singly Linked List traversal | O(N) | O(1) |
| Find length | O(N) | O(1) |
| Doubly Linked List forward traversal | O(N) | O(1) |
| Doubly Linked List backward traversal | O(N) | O(1) |
| Circular Singly Linked List traversal | O(N) | O(1) |
| Circular Doubly Linked List traversal | O(N) | O(1) |

## 7. Hands-on Exercises

1. Print all elements in a Singly Linked List.
2. Find the length of a Linked List.
3. Count the number of even and odd elements.
4. Find the sum of all elements.
5. Find the maximum and minimum elements.

## Learning Goal

Develop the ability to traverse different types of Linked Lists, retrieve information from nodes, calculate list length, and understand how traversal termination differs between linear and circular structures.
