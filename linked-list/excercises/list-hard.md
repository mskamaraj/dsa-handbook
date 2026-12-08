# Linked List – Hard Practice Exercises

## Level 1: Advanced Traversal and Pointer Manipulation

### Exercise 1: Merge Two Sorted Linked Lists

Difficulty: Hard

Problem: Given the Heads of two sorted Singly Linked Lists, merge them into one sorted Linked List.

Input:

`list1 = [10, 30, 50]`

`list2 = [20, 40, 60]`

Output: `[10, 20, 30, 40, 50, 60]`

Task:
- Traverse both lists.
- Compare the current nodes.
- Connect nodes in sorted order.
- Try solving without creating additional nodes.

---

### Exercise 2: Find the Intersection of Two Linked Lists

Difficulty: Hard

Problem: Given the Heads of two Singly Linked Lists that eventually merge into a common node, find the first shared node.

Input:

`list1 = [10, 20, 30, 40, 50]`

`list2 = [15, 25, 30, 40, 50]`

The nodes containing `30`, `40`, and `50` are shared node objects.

Output: `30`

Task:
- Find the intersection based on node references, not node values.
- Try using an additional data structure to track visited nodes.
- Avoid confusing equal values with shared node references.

---

### Exercise 3: Reverse Nodes in Groups of K

Difficulty: Hard

Problem: Given a Singly Linked List and an integer K, reverse every group of K nodes. If the remaining nodes are fewer than K, leave them unchanged.

Input: `head = [1, 2, 3, 4, 5, 6, 7, 8], K = 3`

Output: `[3, 2, 1, 6, 5, 4, 7, 8]`

Task:
- Reverse nodes in groups of K.
- Connect the reversed groups correctly.
- Handle the remaining nodes.
- Write the time and space complexity.

---

### Exercise 4: Sort a Linked List

Difficulty: Hard

Problem: Given an unsorted Singly Linked List, sort its elements in ascending order.

Input: `head = [40, 10, 30, 20, 50]`

Output: `[10, 20, 30, 40, 50]`

Task:
- Explore Merge Sort for Linked Lists.
- Divide the list into smaller lists.
- Merge the sorted lists.
- Try sorting by rearranging node references instead of swapping data.

---

### Exercise 5: Add Two Numbers Represented by Linked Lists

Difficulty: Hard

Problem: Given two non-empty Singly Linked Lists representing non-negative integers, where each node contains one digit in reverse order, return their sum as a Linked List.

Input:

`list1 = [2, 4, 3]`

`list2 = [5, 6, 4]`

Output: `[7, 0, 8]`

Explanation: 342 + 465 = 807.

Task:
- Traverse both lists simultaneously.
- Maintain the carry value.
- Create result nodes for each digit.
- Handle lists of different lengths.

---

## Level 2: Advanced Doubly and Circular Linked List Problems

### Exercise 6: Reverse a Doubly Linked List

Difficulty: Hard

Problem: Given the Head of a Doubly Linked List, reverse the list by changing the `prev` and `next` references.

Input: `head = [10, 20, 30, 40, 50]`

Output: `[50, 40, 30, 20, 10]`

Task:
- Traverse the list.
- Swap the `prev` and `next` references of each node.
- Update Head and Tail.
- Avoid creating a new Linked List.

---

### Exercise 7: Remove Duplicates from a Sorted Doubly Linked List

Difficulty: Hard

Problem: Given a sorted Doubly Linked List, remove duplicate values while maintaining the correct `prev` and `next` references.

Input: `head = [10, 10, 20, 30, 30, 40, 40, 40]`

Output: `[10, 20, 30, 40]`

Task:
- Traverse the list.
- Identify consecutive duplicate values.
- Update the previous and next node references.
- Ensure Head and Tail remain correct.

---

### Exercise 8: Flatten a Multilevel Doubly Linked List

Difficulty: Hard

Problem: Given a multilevel Doubly Linked List where some nodes have child references to other linked lists, flatten it into a single-level Doubly Linked List.

Input:

`1 ⇄ 2 ⇄ 3 ⇄ 4`

Node `2` has a child list: `7 ⇄ 8 ⇄ 9`

Output:

`1 ⇄ 2 ⇄ 7 ⇄ 8 ⇄ 9 ⇄ 3 ⇄ 4`

Task:
- Traverse the multilevel list.
- Connect child lists at the appropriate position.
- Maintain correct `prev` and `next` references.
- Set child references to null after flattening.

---

### Exercise 9: Rotate a Doubly Linked List by K Positions

Difficulty: Hard

Problem: Given a Doubly Linked List and an integer K, rotate the list to the left by K positions.

Input: `head = [10, 20, 30, 40, 50], K = 2`

Output: `[30, 40, 50, 10, 20]`

Task:
- Find the new Head and Tail.
- Update the `prev` and `next` references.
- Maintain the correct list structure.

---

### Exercise 10: Split a Doubly Linked List into Two Halves

Difficulty: Hard

Problem: Given a Doubly Linked List, split it into two independent Doubly Linked Lists. If the number of nodes is odd, the first list should contain one extra node.

Input: `head = [10, 20, 30, 40, 50]`

Output:

`list1 = [10, 20, 30]`

`list2 = [40, 50]`

Task:
- Find the middle position using the list length.
- Disconnect the two halves.
- Update Head and Tail references.
- Ensure both resulting lists have correct `prev` and `next` connections.

---

## Practice Completion Checklist

- [ ] I can merge two sorted Linked Lists.
- [ ] I can find the intersection of two Linked Lists.
- [ ] I can reverse nodes in groups of K.
- [ ] I can sort a Linked List.
- [ ] I can add two numbers represented by Linked Lists.
- [ ] I can reverse a Doubly Linked List.
- [ ] I can remove duplicates from a Doubly Linked List.
- [ ] I can flatten a Multilevel Doubly Linked List.
- [ ] I can rotate a Doubly Linked List.
- [ ] I can split a Doubly Linked List into two halves.
- [ ] I can analyse time and space complexity.
