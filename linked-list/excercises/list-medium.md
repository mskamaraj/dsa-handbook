# Linked List – Medium Practice Exercises

## Level 1: Traversal-Based Problem Solving

### Exercise 1: Find the Middle Element

Difficulty: Medium

Problem: Given the Head of a Singly Linked List, find the middle element. If the list has an even number of nodes, return the second middle element.

Input: `head = [10, 20, 30, 40, 50]`

Output: `30`

Task:
- Traverse the list to determine its length.
- Identify the middle position.
- Return the middle element.

---

### Exercise 2: Find the Nth Element from the End

Difficulty: Medium

Problem: Given a Singly Linked List and an integer N, find the Nth element from the end.

Input: `head = [10, 20, 30, 40, 50], N = 2`

Output: `40`

Task:
- Find the length of the list.
- Calculate the corresponding position from the beginning.
- Retrieve the required element.

---

### Exercise 3: Reverse a Singly Linked List

Difficulty: Medium

Problem: Given the Head of a Singly Linked List, reverse the list and return the new Head.

Input: `head = [10, 20, 30, 40]`

Output: `[40, 30, 20, 10]`

Task:
- Implement an iterative solution.
- Update the `next` references.
- Write the time and space complexity.

---

### Exercise 4: Find the Second Largest Element

Difficulty: Medium

Problem: Given a Singly Linked List, find the second largest distinct element.

Input: `head = [10, 40, 20, 40, 30]`

Output: `30`

Task:
- Traverse the list once.
- Maintain the largest and second largest distinct values.
- Handle lists that do not contain two distinct values.

---

### Exercise 5: Check Whether a Linked List Is a Palindrome

Difficulty: Medium

Problem: Given a Singly Linked List, determine whether its elements form a palindrome.

Input: `head = [1, 2, 3, 2, 1]`

Output: `true`

Task:
- Compare elements from both ends logically.
- Try solving using a Stack.
- Explore a solution using an additional data structure.

---

## Level 2: Doubly and Circular Linked List Problems

### Exercise 6: Backward Traversal of a Doubly Linked List

Difficulty: Medium

Problem: Given the Tail of a Doubly Linked List, print all elements in reverse order.

Input: `head = [10, 20, 30, 40]`

Output: `[40, 30, 20, 10]`

Task:
- Start traversal from Tail.
- Use the `prev` reference.
- Stop when the current node becomes null.

---

### Exercise 7: Find the Length of a Circular Linked List

Difficulty: Medium

Problem: Given the Head of a Circular Singly Linked List, calculate the total number of nodes.

Input: `head = [10, 20, 30, 40, 50]` (circular)

Output: `5`

Task:
- Traverse the list exactly once.
- Stop when traversal reaches Head again.
- Handle an empty circular list.

---

### Exercise 8: Check Whether a Doubly Linked List Is a Palindrome

Difficulty: Medium

Problem: Given the Head and Tail of a Doubly Linked List, determine whether the list reads the same forward and backward.

Input: `head = [10, 20, 30, 20, 10]`

Output: `true`

Task:
- Use two pointers starting at Head and Tail.
- Compare values while moving inward.
- Avoid using an additional data structure.

---

### Exercise 9: Rotate a Linked List by K Positions

Difficulty: Medium

Problem: Given a Singly Linked List and an integer K, rotate the list to the right by K positions.

Input: `head = [10, 20, 30, 40, 50], K = 2`

Output: `[40, 50, 10, 20, 30]`

Task:
- Find the length of the list.
- Identify the new Tail and Head.
- Update the required references.

---

### Exercise 10: Remove Duplicates from a Sorted Linked List

Difficulty: Medium

Problem: Given a sorted Singly Linked List, remove duplicate elements while retaining only one occurrence of each value.

Input: `head = [10, 10, 20, 30, 30, 40]`

Output: `[10, 20, 30, 40]`

Task:
- Traverse the list.
- Compare consecutive nodes.
- Update references to remove duplicate nodes.

---

## Practice Completion Checklist

- [ ] I can find the middle element.
- [ ] I can find the Nth element from the end.
- [ ] I can reverse a Singly Linked List.
- [ ] I can find the second largest distinct element.
- [ ] I can check whether a Linked List is a palindrome.
- [ ] I can traverse a Doubly Linked List backwards.
- [ ] I can calculate the length of a Circular Linked List.
- [ ] I can compare nodes from both ends of a Doubly Linked List.
- [ ] I can rotate a Linked List.
- [ ] I can remove duplicates from a sorted Linked List.
- [ ] I can analyse time and space complexity.
