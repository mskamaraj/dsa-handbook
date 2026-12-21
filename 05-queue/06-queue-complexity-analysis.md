# 06 – Queue Complexity Analysis

Understanding Queue complexity helps you choose the right implementation and evaluate Queue-based solutions.

## 1. Complexity of Queue Operations

For a Queue containing **N elements**, operation complexity depends on how the Queue is implemented.

| Operation | Circular Array Queue | Linked List Queue |
|---|---:|---:|
| Enqueue | O(1) | O(1) |
| Dequeue | O(1) | O(1) |
| Peek / Front | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Size | O(1) when maintained | O(1) when maintained |

These complexities assume the implementation maintains Front and Rear positions or references.

**Important:** A simple array implementation that shifts every remaining element after Dequeue takes O(N) for that Dequeue. A circular array avoids shifting by reusing freed positions.

## 2. Space Complexity of a Queue

If a Queue stores **N elements**, its space complexity is:

**O(N)**

- Circular Array Queue: O(C), where C is the allocated capacity.
- Linked List Queue: O(N) nodes, with additional memory for links.

The maximum number of elements stored determines the Queue's space usage.

## 3. Complexity of Queue-Based Algorithms

| Problem / Pattern | Time Complexity | Space Complexity |
|---|---:|---:|
| Process N items using a Queue | O(N) | O(N) |
| BFS on a graph | O(V + E) | O(V) |
| Binary Tree Level Order Traversal | O(N) | O(W) auxiliary Queue space |
| First Non-Repeating Character in a Stream | O(N) | O(K) |
| Sliding Window Maximum using Deque | O(N) | O(K) |

Where:
- `N` is the number of input elements or tree nodes.
- `V` is the number of graph vertices.
- `E` is the number of graph edges.
- `W` is the maximum width of the tree.
- `K` is the window size for sliding window problems, or the number of distinct characters for the stream problem.

## 4. Why is BFS O(V + E)?

In Breadth-First Search:

- Each vertex is enqueued and processed at most once when a visited set is used.
- Each edge is examined a constant number of times in an adjacency-list representation.
- Therefore, the total time complexity is O(V + E).

The Queue and visited set together require O(V) additional space.

## 5. Why is Sliding Window Maximum O(N)?

Using a Monotonic Deque:

- Each array index is added to the Deque at most once.
- Each index is removed from the Deque at most once.
- Each removal happens from either the Front or Rear.

Therefore, the total work across all windows is O(N), not O(N × K).

The Deque stores at most K candidate indices, so its auxiliary space is O(K).

## 6. How to Analyze a Queue Problem

Ask these questions:

1. How many elements can enter the Queue?
2. How many times can each element be removed?
3. Does processing a node require examining its neighbors?
4. What is the maximum number of elements stored at once?
5. Do I need additional structures such as a visited set or frequency map?
6. Am I using a Queue or a Deque?

Remember:
- **Time complexity** measures how the work grows with input size.
- **Space complexity** measures how the extra memory grows with input size.
- A Queue can require O(N) space even when the algorithm runs in O(N) time.

## 7. Hands-on Exercises

For each problem, identify the time and auxiliary space complexity. Explain your reasoning.

1. Enqueue N elements and then Dequeue all of them.
2. Perform BFS on a graph with V vertices and E edges.
3. Perform level-order traversal of a binary tree containing N nodes.
4. Find the first non-repeating character after each character arrives in a stream.
5. Find the maximum element in every window of size K using a Deque.

## Completion Checklist

- [ ] Explain the time complexity of Enqueue and Dequeue.
- [ ] Compare circular array and linked list Queue operations.
- [ ] Explain why storing N elements requires O(N) space.
- [ ] Analyze BFS time and space complexity.
- [ ] Explain the complexity of level-order traversal.
- [ ] Explain why a Monotonic Deque solution can run in O(N) time.
- [ ] Distinguish time complexity from space complexity.

**Learning Outcome:** Analyze the time and space complexity of Queue operations and common Queue-based algorithms, and explain why the chosen complexity is appropriate.

**Chapter Complete:** You have covered Queue fundamentals, operations, applications, problem-solving patterns and complexity analysis.
