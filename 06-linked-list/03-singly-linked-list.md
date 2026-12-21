# Singly Linked List – Operations and Applications

## 1. Introduction

A Singly Linked List stores elements as nodes. Each node contains data and a reference to the next node.

## 2. Basic Linked List Operations

### 2.1 Add Element (Insertion)

- Insert an element at the beginning.
- Insert an element at the end.
- Understand how Head and Tail references change.

### 2.2 Remove Element (Deletion)

- Remove the first element.
- Remove the last element.
- Handle empty and single-node lists.

### 2.3 Retrieve Element

- Retrieve an element using its index.
- Understand why traversal is required to access an element.

### 2.4 Size of the List

- Calculate the number of nodes.
- Understand how the size changes when elements are added or removed.

## 3. Java Implementation – Linked List Operations

We will use small Java code snippets to understand how insertion and deletion work.

Assume we have the following Node structure:

```java
class Node {
    int data;
    Node next;
}
```

The Linked List maintains two references:

- `head`: Points to the first node.
- `tail`: Points to the last node.

### 3.1 Insert at the Beginning

Create a new node and make it point to the current Head. Update Head to the new node.

```java
public void addFirst(int data) {

   Node newNode = new Node(data);
   newNode.data = value;

   newNode.next = head;
   head = newNode;

   if (tail == null) {
      tail = newNode;
   }
}
```

**Key concept:** The new node becomes the first node in the list.

### 3.2 Insert at the End

Connect the current Tail to the new node and update Tail.

```java
public void addLast(int data) {
   Node newNode = new Node(data);
   newNode.data = value;

   if (head == null) {
       head = newNode;
       tail = newNode;
   } else {
       tail.next = newNode;
       tail = newNode;
   }
}
```

**Key concept:** The new node becomes the last node in the list.

### 3.3 Remove from the Beginning

Move Head to the next node.

```java
public void removeFirst() {
   if (head != null) {
       head = head.next;
   }

   if (head == null) {
       tail = null;
   }
}
```

**Key concept:** The second node becomes the first node. If the list becomes empty, Tail must also be updated.

### 3.4 Remove from the End

Find the node before Tail, disconnect the last node, and update Tail.

```java
public void removeLast() {
   if (head == tail) {
       head = null;
       tail = null;
   } else {
       Node current = head;

       while (current.next != tail) {
           current = current.next;
       }

       current.next = null;
       tail = current;
   }
}
```

**Key concept:** A Singly Linked List cannot directly access the previous node. We must traverse from Head to find it.

## 4. Linked List – Time Complexity

| Operation | Time Complexity |
|---|---|
| Insert at beginning | O(1) |
| Insert at end | O(1) |
| Remove from beginning | O(1) |
| Remove from end | O(N) |
| Retrieve by index | O(N) |
| Get size (maintained counter) | O(1) |

*Note: Insertion at the end takes O(1) because we maintain a Tail reference. Removing the last node takes O(N) because we must find its previous node.*

## 5. Stack – Concepts and Applications

A Stack follows the **LIFO (Last In, First Out)** principle.

### 5.1 Basic Stack Operations

| Operation | Description |
|---|---|
| Push | Add an element to the top |
| Pop | Remove the top element |
| Peek | Retrieve the top element without removing it |
| IsEmpty | Check whether the Stack is empty |

### 5.2 Stack Using Linked List

A Stack can be implemented using a Singly Linked List.

**Implementation approach:**

- Use Head as the Stack Top.
- Push uses insertion at the beginning.
- Pop uses removal from the beginning.

### 5.3 Java Implementation – Push

Add a new element at the beginning of the Linked List.

```java
public void push(int value) {
    Node newNode = new Node(data);
    newNode.next = head;
    head = newNode;
}
```

**Key concept:** The newly added node becomes the Stack Top.

### 5.4 Java Implementation – Pop

Remove the element at the beginning of the Linked List.

```java
public int pop() {
    if (head == null) {
        throw new RuntimeException("Stack is empty");
    }

    int value = head.data;
    head = head.next;

    return value;
}
```

**Key concept:** The current Head is removed, and the next node becomes the new Stack Top.

### 5.5 Stack – Time Complexity

| Operation | Time Complexity |
|---|---|
| Push | O(1) |
| Pop | O(1) |
| Peek | O(1) |
| IsEmpty | O(1) |

## 6. Real-World Applications

### Linked List

- **Hash Table:** Stores entries in a linked list when multiple keys map to the same bucket.
- **Download Manager:** Maintains a sequence of pending download tasks.
- **Memory Management:** Maintains a list of available memory blocks.

### Stack

- **Undo Functionality:** Reverts the most recently performed action first.
- **Function Call Management:** Tracks active function calls using a call stack.
- **Expression Evaluation:** Uses a stack to process expressions and operators.

## 7. Hands-on Exercises

1. Insert elements at the beginning of a Linked List.
2. Insert elements at the end of a Linked List.
3. Remove the first and last elements.
4. Retrieve an element using its index.
5. Find the middle element of a Linked List.
6. Implement Push and Pop using a Linked List.
7. Reverse a Stack using another Stack.

## Learning Goal

Understand how Linked List references change during insertion and deletion, and learn how to implement Stack operations using a Linked List.
