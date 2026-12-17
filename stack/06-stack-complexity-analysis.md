# 06 – Stack Complexity Analysis

Understanding Stack complexity helps you choose the right implementation and evaluate Stack-based solutions.

## 1. Complexity of Stack Operations

For a Stack containing **N elements**, the common operations have the following time complexities:

| Operation | Array-based Stack | Linked List-based Stack |
|---|---:|---:|
| Push | O(1)* | O(1) |
| Pop | O(1) | O(1) |
| Peek | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Size | O(1)** | O(1)** |

- `Push` adds an element at the top.
- `Pop` removes the top element.
- `Peek` reads the top element without removing it.
- These operations do not require traversing all elements.

`* ` For a fixed-size array, Push is O(1) while capacity is available. For a dynamic array, a resize can take O(N), but Push is O(1) amortized.

`** ` Size is O(1) when the implementation maintains a size counter. Without a counter, finding the size may require O(N).

## 2. Space Complexity of a Stack

If a Stack stores **N elements**, its space complexity is:

**O(N)**

The Stack needs memory for each stored element.

- Array-based Stack: O(N) allocated capacity.
- Linked List-based Stack: O(N) nodes, with additional memory for links.

The maximum number of elements stored determines the Stack's space usage.

## 3. Complexity of Stack-Based Algorithms

Many Stack problems process each input element a limited number of times.

| Problem / Pattern | Time Complexity | Space Complexity |
|---|---:|---:|
| Valid Parentheses | O(N) | O(N) |
| Postfix Expression Evaluation | O(N) | O(N) |
| Next Greater Element using Monotonic Stack | O(N) | O(N) |
| Remove Adjacent Duplicates | O(N) | O(N) |

### Why is Monotonic Stack O(N)?

Consider finding the next greater element:

- Each element is pushed onto the Stack at most once.
- Each element is popped from the Stack at most once.
- Even though there is a loop inside another loop, the total number of push and pop operations is at most proportional to N.

Therefore, the overall time complexity is **O(N)**, not O(N²).

## 4. How to Analyze a Stack Problem

Ask these questions:

1. How many input elements are processed?
2. How many times can each element be pushed?
3. How many times can each element be popped?
4. Can the Stack hold all N elements in the worst case?
5. Does the algorithm use any additional data structures?

Remember:
- **Time complexity** measures how the work grows with input size.
- **Space complexity** measures how the extra memory grows with input size.
- A single Stack can require O(N) space even when the algorithm runs in O(N) time.

## 5. Hands-on Exercises

For each problem, identify the time and auxiliary space complexity. Explain your reasoning.

1. Push all elements of an array into a Stack.
2. Pop all elements from a Stack containing N elements.
3. Check whether a string of brackets is valid.
4. Evaluate a postfix expression containing N tokens.
5. Find the next greater element for every element using a Monotonic Stack.
6. Remove adjacent duplicate characters using a Stack.

## Completion Checklist

- [ ] Explain the time complexity of Push, Pop and Peek.
- [ ] Compare the complexity of array-based and linked list-based Stacks.
- [ ] Explain why storing N elements requires O(N) space.
- [ ] Analyze the complexity of bracket matching and postfix evaluation.
- [ ] Explain why a Monotonic Stack solution can run in O(N) time.
- [ ] Distinguish time complexity from space complexity.

**Learning Outcome:** Analyze the time and space complexity of Stack operations and common Stack-based algorithms, and explain why the chosen complexity is appropriate.

**Chapter Complete:** You have covered Stack fundamentals, implementation, operations, applications, problem-solving patterns and complexity analysis.
