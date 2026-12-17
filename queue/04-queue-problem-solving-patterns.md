# 04 – Queue Problem-Solving Patterns

Queue problems become easier when you identify the order in which items need to be processed and what information must remain available.

A Queue is especially useful when a problem involves **first-in-first-out processing**, **level-by-level traversal**, or **processing a moving window of elements**.

## 1. Identify the Right Pattern

| Problem clues | Queue pattern | Common examples |
|---|---|---|
| Items must be processed in arrival order. | FIFO Processing / Simulation | Number of Recent Calls |
| Nodes must be explored level by level. | Breadth-First Search | Binary Tree Level Order Traversal |
| The first item in a stream that has not repeated must be tracked. | Queue with Frequency Tracking | First Non-Repeating Character in a Stream |
| The maximum or minimum in a moving window is required efficiently. | Monotonic Deque | Sliding Window Maximum |
| A grid or graph must be explored by minimum number of steps when edges have equal cost. | BFS / Shortest Path | Rotting Oranges, Shortest Path in a Binary Matrix |

These clues help identify a possible Queue approach. A problem may require additional data structures such as a HashMap, Set or Deque.

## 2. Understand the Core Patterns

### A. FIFO Processing and Simulation

Use a Queue when items must be processed in the order they arrive.

Example: Requests arrive as `R1`, `R2`, `R3`.

- Enqueue each incoming request.
- Dequeue the Front request when it is ready to be processed.
- Continue until all pending requests are handled.

**Typical problem:** Number of Recent Calls.

### B. Breadth-First Search (BFS)

Use a Queue when you need to explore nodes level by level or find the shortest path in an unweighted graph.

- Add the starting node to the Queue.
- Remove and process the Front node.
- Add its unvisited neighbors to the Rear.
- Continue until the Queue is empty or the target is found.

**Typical problems:** Binary Tree Level Order Traversal, Rotting Oranges.

### C. Queue with Frequency Tracking

Use a Queue when items arrive as a stream and you need to preserve their arrival order while tracking additional information such as frequency.

For example, to find the first non-repeating character:
- Track the frequency of each character.
- Add incoming characters to the Queue.
- Remove characters from the Front while they are repeating.
- The Front represents the first non-repeating candidate.

**Typical problem:** First Non-Repeating Character in a Stream.

### D. Monotonic Deque

A Deque (Double-Ended Queue) allows insertion and removal at both ends.

A Monotonic Deque maintains candidate elements in increasing or decreasing order. It is useful when a problem asks for the maximum or minimum within a moving window.

For a sliding window maximum:
- Remove indices that are outside the current window from the Front.
- Remove smaller or equal candidates from the Rear.
- The Front stores the index of the maximum candidate.

**Typical problem:** Sliding Window Maximum.

## 3. How to Approach a Queue Problem

When solving a new problem, ask:

1. Must elements be processed in the order they arrive?
2. Do I need to explore nodes level by level?
3. Do I need to find a shortest path in an unweighted graph?
4. Do I need to maintain a moving window?
5. Would a Deque help me remove elements from both ends?
6. What condition tells me when to Enqueue or Dequeue?

Then follow this process:

1. Identify what each Queue element represents.
2. Decide when an element enters the Queue.
3. Define when an element leaves the Queue.
4. Determine whether a visited set, frequency map or Deque is required.
5. Trace the Queue with a small example.
6. Analyze time and space complexity.

## 4. Problems to Solve

Practice the problems in order of difficulty. Try to identify the Queue pattern before writing code.

| Difficulty | Practice Focus | Exercises |
|---|---|---|
| Easy | FIFO operations, simple simulation and basic Queue usage | [Solve Easy Problems](excercises/queue-easy.md) |
| Medium | Queue design, stream processing, circular Queue and BFS | [Solve Medium Problems](excercises/queue-medium.md) |
| Hard | Monotonic Deque, optimized sliding windows and shortest paths | [Solve Hard Problems](excercises/queue-hard.md) |

**Practice Guidelines:**

- Understand the problem and expected output before coding.
- Identify what each Queue element represents.
- Track Front and Rear after each operation.
- Decide whether a Queue or Deque is more suitable.
- Trace the approach with a small example.
- Try solving independently before looking at solutions.
- Analyze time and space complexity.

## Completion Checklist

- [ ] Recognize FIFO processing and simulation problems.
- [ ] Understand why BFS uses a Queue.
- [ ] Recognize level-order traversal and shortest-path problems.
- [ ] Understand Queue with frequency tracking.
- [ ] Understand the purpose of a Monotonic Deque.
- [ ] Explain when to Enqueue and Dequeue.
- [ ] Solve Easy, Medium and Hard Queue exercises.
- [ ] Choose a suitable Queue approach for an unfamiliar problem.

**Learning Outcome:** Recognize common Queue and Deque problem-solving patterns, identify when to add and remove elements, and select an appropriate approach before writing code.

**Next Chapter:** Queue Complexity Analysis – Analyze the time and space complexity of Queue operations and Queue-based algorithms.
