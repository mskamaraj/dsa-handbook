# DSA Fundamentals – Getting Started

Data Structures and Algorithms (DSA) are the foundation of problem-solving in software engineering. They help us organize data, process it efficiently and choose suitable solutions for a given problem.

This chapter introduces the basics you should understand before moving into individual data structures and algorithms.

[← Back to Course Home](../README.md)

## 1. What Are Data Structures and Algorithms?

### Data Structure

A **data structure** is a way of organizing and storing data so that it can be accessed, updated and processed efficiently.

Examples:
- An Array stores elements in an indexed sequence.
- A Stack follows the Last In, First Out (LIFO) principle.
- A Queue follows the First In, First Out (FIFO) principle.
- A HashMap stores data as key-value pairs.

### Algorithm

An **algorithm** is a finite set of well-defined steps used to solve a problem or perform a task.

For example, to find a number in an array, we can:
1. Start from the first element.
2. Compare each element with the target.
3. Return the index when the target is found.
4. Return -1 if the target is not present.

This approach is called **Linear Search**.

### How Do They Work Together?

A data structure organizes the data, while an algorithm defines how we process that data.

Choosing the right combination can make a solution simpler and more efficient.

**Example:** If we need to frequently check whether an item exists, a HashSet may be more suitable than repeatedly searching through a list.

## 2. Common Types of Data Structures

Data structures can be grouped in different ways. The following are common categories used in interview preparation.

### 2.1 Linear Data Structures

Elements are organized in a sequence. Each element is typically connected to the previous or next element in the logical order.

| Data Structure | Description | Common Use |
|---|---|---|
| Array | Stores elements using indexes | Indexed data and traversal |
| String | Represents a sequence of characters | Text processing |
| Linked List | Stores elements as connected nodes | Dynamic collections and node operations |
| Stack | Follows LIFO order | Undo operations, expression processing |
| Queue | Follows FIFO order | Task scheduling and request processing |
| Deque | Supports insertion and removal at both ends | Sliding-window problems |

### 2.2 Non-Linear Data Structures

Elements are not arranged in one simple sequence. They can represent hierarchical or network relationships.

| Data Structure | Description | Common Use |
|---|---|---|
| Tree | Represents hierarchical relationships | File systems and search structures |
| Binary Tree | A tree where each node has at most two children | Tree traversal and hierarchical data |
| Binary Search Tree (BST) | A binary tree organized by an ordering rule | Searching and ordered data |
| Heap | A tree-based structure that maintains a priority relationship | Priority queues and scheduling |
| Graph | Represents vertices connected by edges | Networks, maps and dependencies |

### 2.3 Hash-Based Data Structures

Hash-based structures use a hash function to help store and retrieve data.

| Data Structure | Description | Common Use |
|---|---|---|
| HashSet | Stores unique elements | Membership and duplicate checks |
| HashMap | Stores key-value pairs | Frequency counting and lookup |

**Note:** A Set and a Map are abstract data types (ADTs). HashSet and HashMap are common hash-based implementations of those abstractions.

### 2.4 Other Important Structures

| Data Structure | Description | Common Use |
|---|---|---|
| Trie | Stores strings through shared prefixes | Prefix search and autocomplete |
| Disjoint Set Union (DSU) | Tracks connected components using disjoint sets | Connectivity and cycle detection |
| Segment Tree | Supports efficient range queries and updates | Range sum/minimum/maximum queries |
| Fenwick Tree (Binary Indexed Tree) | Supports efficient prefix queries and updates | Cumulative frequency and sum queries |

You do not need to master every structure at once. Start with arrays, strings, linked lists, stacks, queues, hashing and trees, then move to more specialized structures.

## 3. Common Algorithm Categories

An algorithm is a method for solving a problem. The following categories cover many techniques used in coding interviews.

| Category | What It Does | Examples |
|---|---|---|
| Searching | Finds an element or position | Linear Search, Binary Search |
| Sorting | Arranges elements in a required order | Bubble Sort, Insertion Sort, Merge Sort, Quick Sort |
| Traversal | Visits elements in a data structure | Array traversal, Tree traversal, Graph traversal |
| Recursion | Solves a problem by calling a function on smaller subproblems | Tree traversal, factorial |
| Backtracking | Explores choices and reverses a choice when it cannot lead to a valid solution | Subsets, permutations, N-Queens |
| Greedy | Makes a locally optimal choice at each step | Activity Selection, interval scheduling |
| Divide and Conquer | Divides a problem into smaller subproblems, solves them and combines results | Merge Sort, Quick Sort |
| Dynamic Programming | Reuses results of overlapping subproblems | Fibonacci, Coin Change, Knapsack |
| Graph Algorithms | Processes relationships and paths in graphs | BFS, DFS, Dijkstra's Algorithm |
| String Algorithms | Processes text and searches for patterns | KMP, Rabin-Karp |
| Bit Manipulation | Uses bitwise operations to process binary representations | Check/set bits, XOR techniques |

These categories can overlap. For example, Merge Sort is both a sorting algorithm and a divide-and-conquer algorithm.

## 4. Programming Prerequisites

Before learning data structures and algorithms, you should be comfortable with the basic concepts of **at least one programming language**.

You do not need to know multiple languages to start DSA. Learn the fundamentals in one language and use it consistently for practice.

### 4.1 Essential Programming Concepts

| Topic | What You Should Know |
|---|---|
| Variables and Data Types | Declare variables and understand integers, decimals, characters, strings and booleans |
| Operators | Use arithmetic, comparison and logical operators |
| Conditional Statements | Write `if`, `else if` and `else` conditions |
| Looping Statements | Use `for`, `while` and (where available) enhanced/foreach loops |
| Functions / Methods | Define methods, pass parameters and return values |
| Arrays | Declare, initialize, access and traverse arrays |
| Strings | Create strings and perform basic operations |
| Classes and Objects | Understand basic object-oriented concepts, especially when using Java |
| Input and Output | Read input and print results |
| Debugging | Read errors, use a debugger or print statements, and trace program execution |

### 4.2 Example: Basic Concepts in Java

**Variables and data types**

```java
int age = 25;
String name = "Ravi";
boolean isActive = true;
```

**Conditional statement**

```java
int number = 10;

if (number % 2 == 0) {
    System.out.println("Even");
} else {
    System.out.println("Odd");
}
```

**Looping statement**

```java
for (int i = 0; i < 5; i++) {
    System.out.println(i);
}
```

**Method**

```java
public static int add(int a, int b) {
    return a + b;
}
```

**Array traversal**

```java
int[] numbers = {10, 20, 30};

for (int number : numbers) {
    System.out.println(number);
}
```

If you can understand and write examples like these without help, you have the programming foundation needed to begin DSA.

## 5. Important Skills for Interview Preparation

Knowing the syntax of a programming language is only the starting point. To solve interview problems, develop these skills:

1. **Understand the problem:** Identify the input, expected output and constraints.
2. **Work through examples:** Trace the input manually and identify edge cases.
3. **Start with a simple solution:** Build a correct brute-force approach first.
4. **Choose a suitable data structure:** Consider how data needs to be stored, accessed and updated.
5. **Identify an algorithm or pattern:** Look for opportunities to use searching, sorting, Two Pointer, Sliding Window, hashing, recursion or other techniques.
6. **Analyze complexity:** Explain the time and space requirements.
7. **Write and test the code:** Validate normal cases, boundary cases and invalid inputs where relevant.
8. **Explain your approach:** Communicate why the solution works and what trade-offs it makes.

## 6. Recommended Learning Path

Follow this sequence to build your foundation progressively:

1. Programming language fundamentals.
2. Big O notation and complexity analysis.
3. Arrays and Strings.
4. Linked Lists.
5. Stack and Queue.
6. Hashing.
7. Trees, Binary Trees and Binary Search Trees.
8. Searching and Sorting.
9. Recursion and Backtracking.
10. Heaps and Priority Queues.
11. Graphs and Graph Algorithms.
12. Greedy Algorithms and Dynamic Programming.
13. Common Problem-Solving Patterns.

The sequence is a learning guide. Some topics, such as recursion and problem-solving patterns, will be revisited as you learn more data structures.

## 7. Learning Material

| Topic | What You Will Learn | Course Material |
|---|---|---|
| Big O Notation | Analyze algorithm time and space complexity | [Open Big O Notation](01-big-o-notation.md) |

## 8. Readiness Checklist

Before moving to the next topic, check whether you can:

- [ ] Declare variables and use common data types.
- [ ] Write conditional statements.
- [ ] Use loops to repeat operations.
- [ ] Create and call functions or methods.
- [ ] Work with arrays and strings at a basic level.
- [ ] Read input and display output.
- [ ] Trace code execution and debug simple errors.
- [ ] Explain the difference between a data structure and an algorithm.
- [ ] Explain why choosing a suitable data structure matters.

**Learning Goal:** Build the programming and conceptual foundation required to understand data structures, implement algorithms and solve coding interview problems systematically.
