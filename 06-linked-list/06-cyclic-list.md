# Linked List – Cycle Detection and Slow/Fast Pointer Technique

[← Back to Linked List Course](../README.md)

## 1. What Is a Cyclic Linked List?

A normal linked list ends when the last node points to null, whereas in a circular linked list, the last node points back to the head, forming a circle.

A **cyclic linked list** occurs when a node points back to one of the previous nodes instead of pointing to `null` or head.

**Normal Linked List**

```text
10 → 20 → 30 → 40 → null

```
**Circular Linked List**

```text
┌──────────────────────────┐
↓                          │
10 → 20 → 30 → 40 ─────────┘
```


**Cyclic Linked List**

```text
10 → 20 → 30 → 40
     ↑         |
     └─────────┘
```

In this example, node `40` points back to node `20`. Traversing the list repeatedly visits the same nodes, creating an infinite loop.

## 2. When Can This Problem Occur in the Real World?

A cycle can occur when references between nodes are incorrectly connected.

Consider an application that maintains a sequence of tasks using a linked list:

```text
Task A → Task B → Task C → Task D → null
```

Suppose a programming error connects Task D back to Task B:

```text
Task A → Task B → Task C → Task D
              ↑                 |
              └─────────────────┘
```

A traversal that expects to reach `null` will continue indefinitely.

**Practical scenarios:**

- **Linked List Implementation:** An incorrect pointer update during insertion or deletion can create an unintended cycle.
- **In-memory Data Structures:** An object or node reference may accidentally point to an earlier node.
- **Task or Workflow Chains:** A sequence represented using linked nodes may contain an unintended backward reference, causing repeated processing.

*Note:* Cycles in general workflow or dependency graphs are usually detected using graph algorithms such as DFS. This chapter focuses on cycle detection in linked lists.

## 3. How Do We Detect a Cycle?

Think About It. How can you determine whether a singly linked list contains a cycle?

Hints:
- How would you know when to stop traversing?
- Think about how you can remember the nodes you have already visited.
- Can you use an additional data structure to track visited nodes?

We will explore two approaches:

1. Brute Force – Track Visited Nodes Using HashSet.
2. Optimized Approach – Slow and Fast Pointers (Floyd's Cycle Detection Algorithm).

### 3.1 Brute Force – Track Visited Nodes

**Idea:** While traversing the linked list, maintain a set of nodes that have already been visited.

Before processing each node:

1. Check whether the current node is already present in the set.
2. If it is present, a cycle exists.
3. Otherwise, add the node to the set and move to the next node.
4. If traversal reaches `null`, no cycle exists.

**Java snippet:**

```java
public boolean hasCycle(Node head) {
    Set<Node> visited = new HashSet<>();
    Node current = head;

    while (current != null) {
        if (visited.contains(current)) {
            return true;
        }

        visited.add(current);
        current = current.next;
    }

    return false;
}
```

**Example:**

```text
10 → 20 → 30 → 40
     ↑         |
     └─────────┘
```

| Current node | Already visited? | Action |
|---|---|---|
| 10 | No | Add 10 |
| 20 | No | Add 20 |
| 30 | No | Add 30 |
| 40 | No | Add 40 |
| 20 | Yes | Cycle detected |

**Complexity Analysis**

- Time Complexity: O(N) – Each node is visited at most once before a repeat is detected.
- Space Complexity: O(N) – The set stores visited nodes.

**Important:** We must track node references, not just node values. Two different nodes can contain the same value.

### 3.2 Optimized Approach – Slow and Fast Pointers

Can we detect a cycle without maintaining an additional data structure?

**Idea:** Use two pointers that move at different speeds.

- Slow pointer moves one node at a time.
- Fast pointer moves two nodes at a time.

If there is no cycle, the fast pointer eventually reaches `null`.

If there is a cycle, the fast pointer eventually catches up with the slow pointer.

**Java snippet:**

```java
public boolean hasCycle(Node head) {
    Node slow = head;
    Node fast = head;

    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;

        if (slow == fast) {
            return true;
        }
    }

    return false;
}
```

**Why do the pointers meet?**

Imagine two people running on a circular track:

- Person A moves one step at a time.
- Person B moves two steps at a time.

Person B will eventually catch Person A because both are moving around the same circular track.

The same principle works with a cyclic linked list.

**Complexity Analysis**

- Time Complexity: O(N)
- Space Complexity: O(1) – Only two pointers are used.

### 3.3 Comparing Both Approaches

| Approach | Time Complexity | Space Complexity |
|---|---:|---:|
| HashSet | O(N) | O(N) |
| Slow/Fast Pointers | O(N) | O(1) |

The slow/fast pointer approach is preferred because it detects a cycle without using additional memory.

## 4. Other Problems We Can Solve Using Slow and Fast Pointers

The slow and fast pointer technique is useful beyond cycle detection. It helps solve several common linked list problems efficiently.

### 4.1 Find the Middle Node

**Problem:** Given a linked list, find its middle node.

**Approach:**
- Slow moves one node at a time.
- Fast moves two nodes at a time.
- When fast reaches the end, slow will be at the middle.

Example:

```text
10 → 20 → 30 → 40 → 50
          ↑
        Middle
```

For an even number of nodes, this approach returns the second middle node.

### 4.2 Find the Starting Node of a Cycle

**Problem:** If a linked list contains a cycle, find the node where the cycle begins.

**Approach:**

1. Use slow and fast pointers to detect a cycle.
2. Once they meet, move one pointer back to the head.
3. Move both pointers one node at a time.
4. The node where they meet again is the starting node of the cycle.

### 4.3 Find the Length of a Cycle

**Problem:** Find the number of nodes present in a cycle.

**Approach:**

1. Detect the cycle using slow and fast pointers.
2. Keep one pointer at the meeting node.
3. Move another pointer one node at a time, counting each step.
4. Stop when it returns to the meeting node.

The count represents the cycle length.

### 4.4 Find the Nth Node from the End

**Problem:** Find the Nth node from the end of a linked list.

**Approach:**

1. Move the fast pointer N nodes ahead.
2. Move both pointers one node at a time.
3. When fast reaches `null`, slow points to the Nth node from the end.

This is a related two-pointer technique that maintains a fixed gap between the pointers.

### 4.5 Check Whether a Linked List Is a Palindrome

**Problem:** Determine whether a linked list reads the same forward and backward.

Example:

```text
1 → 2 → 3 → 2 → 1
```

**Approach:**

1. Use slow and fast pointers to find the middle.
2. Reverse the second half of the linked list.
3. Compare the first half with the reversed second half.
4. Optionally restore the original list.

For an odd number of nodes, skip the middle node during comparison.

## 5. Complexity Summary

| Problem | Time Complexity | Space Complexity |
|---|---:|---:|
| Cycle Detection – HashSet | O(N) | O(N) |
| Cycle Detection – Slow/Fast | O(N) | O(1) |
| Find Middle Node | O(N) | O(1) |
| Find Cycle Starting Node | O(N) | O(1) |
| Find Cycle Length | O(N) | O(1) |
| Nth Node from End | O(N) | O(1) |
| Check Palindrome | O(N) | O(1) |

## 6. Exercises and Practice

Practice these problems in order. Start with understanding pointer movement, then apply the technique to more complex problems.

### Easy

1. **Detect a Cycle Using HashSet:** Given a linked list, determine whether it contains a cycle using a HashSet.
2. **Find the Middle Node:** Find the middle node of a singly linked list.
3. **Find the Middle Node in an Even-Length List:** Return the second middle node when the list has an even number of nodes.
4. **Find the Nth Node from the End:** Find the Nth node from the end using two pointers.

### Medium

5. **Detect a Cycle Using Slow and Fast Pointers:** Solve cycle detection without using additional data structures.
6. **Find the Starting Node of a Cycle:** Return the node where the cycle begins.
7. **Find the Length of a Cycle:** Calculate the number of nodes in a cycle.
8. **Check Whether a Linked List Is a Palindrome:** Determine whether the linked list reads the same in both directions.

### Hard

9. **Remove a Cycle from a Linked List:** Detect and remove a cycle while preserving the remaining list.
10. **Reorder a Linked List:** Rearrange the list in the order `L0 → Ln → L1 → Ln-1 → ...`.
11. **Split a Linked List into Two Halves:** Use slow and fast pointers to divide the list into two parts.
12. **Find the Intersection of Two Linked Lists:** Identify the node at which two linked lists merge.

## 7. Completion Checklist

- [ ] Understand what a cyclic linked list is.
- [ ] Explain how an unintended cycle can occur.
- [ ] Implement cycle detection using a HashSet.
- [ ] Explain Floyd's Cycle Detection Algorithm.
- [ ] Implement cycle detection using slow and fast pointers.
- [ ] Find the middle node of a linked list.
- [ ] Find the starting node and length of a cycle.
- [ ] Apply two-pointer techniques to other linked list problems.

## Learning Goal

Develop the ability to identify cycles in linked lists, understand the trade-offs between brute-force and optimized solutions, and apply slow/fast pointer techniques to solve linked list interview problems independently.
