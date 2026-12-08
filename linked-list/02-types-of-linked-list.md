# 02 – Types of Linked Lists

## 1. Introduction

In the previous chapter, we learned that a Linked List consists of nodes connected using references.

But do all Linked Lists connect nodes in the same way?

No. Depending on how nodes are connected, Linked Lists can be classified into different types.

The four common types are:

1. Singly Linked List
2. Doubly Linked List
3. Circular Singly Linked List
4. Circular Doubly Linked List

Let's understand how each type works.

## 2. Singly Linked List

A Singly Linked List is a linear data structure where each node contains data and a reference to the next node.

Each node points only in the forward direction.

### Structure

![Singly Linked List](diagrams/singly-linked-list.png)


### Characteristics

- Each node contains data and one next reference.
- Traversal is possible only in the forward direction.
- The last node points to `null`.
- Requires less memory compared to a Doubly Linked List.

### Real-World Application

**Download Manager:** Maintains a sequence of pending download tasks that are processed one after another.

**Memory Management:** Maintains a linked list of available memory blocks for allocation.

**Hash Table:** Stores multiple entries in a linked list when different keys map to the same hash table bucket.

## 3. Doubly Linked List

A Doubly Linked List is a data structure where each node contains data and two references:

- Previous: Points to the previous node.
- Next: Points to the next node.

This allows traversal in both forward and backward directions.

### Structure

![Doubly Linked List](diagrams/doubly-linked-list.png)


### Characteristics

- Each node maintains previous and next references.
- Traversal is possible in both directions.
- Requires additional memory to store the previous reference.
- Insertion and deletion can be convenient when the relevant node is already available.

### Real-World Application

**Browser Navigation:** Users can navigate backward and forward through previously visited pages.

**Music Playlist:** Allows users to move to the next or previous song in a playlist.

**Undo/Redo Functionality:** Maintains a sequence of actions so users can move backward to undo and forward to redo changes.

## 4. Circular Singly Linked List

A Circular Singly Linked List is similar to a Singly Linked List, but the last node points back to the first node instead of pointing to `null`.

This creates a circular structure.

### Structure

![Cicurlar Singly Linked List](diagrams/circular-singly-linked-list.png)

```text
       ┌─────────────────────────┐
       ↓                         |
Head → [10] → [20] → [30] → [40] ┘
```

### Characteristics

- Each node contains data and one next reference.
- The last node points to the first node.
- There is no `null` reference at the end of the list.
- Traversal can continue repeatedly around the list.

### Real-World Application

**Round-Robin Scheduling:** An operating system can cycle through processes, giving each process a turn.

**Multiplayer Turn Management:** A game cycles through players, moving to the next player and returning to the first after the last player.

**Continuous Slideshow:** Automatically displays images one after another and returns to the first image after the last one.

## 5. Circular Doubly Linked List

A Circular Doubly Linked List combines the characteristics of a Doubly Linked List and a Circular Linked List.

Each node maintains previous and next references, and the first and last nodes are connected in both directions.

### Structure

![Cicurlar Doubly Linked List](diagrams/circular-doubly-linked-list.png)

```text
       ┌─────────────────────────────┐
       ↓                             |
     [10] ⇄ [20] ⇄ [30] ⇄ [40]
       ↑                             |
       └─────────────────────────────┘
```

- The last node's next reference points to the first node.
- The first node's previous reference points to the last node.

### Characteristics

- Supports forward and backward traversal.
- The first and last nodes are connected.
- No `null` references are required for the end connections.
- Requires two references per node.

### Real-World Application

**Media Navigation:** A media player can move to the next or previous item continuously, wrapping around at either end.

**Image Gallery:** Allows users to navigate forward and backward through images, moving from the last image to the first and vice versa.

**Carousel Navigation:** Allows users to move through items in both directions, continuously cycling between the first and last items.

## 6. Comparison of Linked List Types

| Feature | Singly | Doubly | Circular Singly | Circular Doubly |
|---|---|---|---|---|
| Next reference | Yes | Yes | Yes | Yes |
| Previous reference | No | Yes | No | Yes |
| Forward traversal | Yes | Yes | Yes | Yes |
| Backward traversal | No | Yes | No | Yes |
| Last node points to | null | null | Head | Head |
| First node previous points to | Not applicable | null | Not applicable | Tail |

## 7. When Should We Use Each Type?

| Requirement | Suitable Linked List |
|---|---|
| Forward-only traversal | Singly Linked List |
| Forward and backward navigation | Doubly Linked List |
| Repeated circular traversal in one direction | Circular Singly Linked List |
| Repeated circular traversal in both directions | Circular Doubly Linked List |

## 8. Hands-on Thinking

Before moving to implementation, think about these questions:

1. Why does a Doubly Linked List need an additional previous reference?
2. What is the difference between a Singly Linked List and a Circular Singly Linked List?
3. Why does a Circular Linked List not use `null` to indicate the end?
4. Which Linked List would you choose to implement browser Back and Forward navigation?
5. Which Linked List would be suitable for Round-Robin scheduling?
6. What are the advantages and disadvantages of maintaining both previous and next references?

## Completion Checklist

- [ ] Understand Singly Linked Lists.
- [ ] Understand Doubly Linked Lists.
- [ ] Understand Circular Singly Linked Lists.
- [ ] Understand Circular Doubly Linked Lists.
- [ ] Identify the differences between all four types.
- [ ] Understand when to use each type.
- [ ] Identify real-world applications.

**Learning Outcome:** Understand the different types of Linked Lists, how their nodes are connected, and which structure is suitable for different application requirements.

**Next Chapter:** Singly Linked List – Node Implementation and Basic Operations.
