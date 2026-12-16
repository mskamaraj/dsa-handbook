# Types of Trees and Their Applications

## 1. Introduction

Trees are hierarchical data structures used to organize and represent information through parent-child relationships.

Different types of trees are designed to solve different problems, such as searching, sorting, indexing, representing hierarchies, and making decisions.

Let's understand the commonly used types of trees and their real-world applications.

## 2. Types of Trees

### 2.1 General Tree (N-ary Tree)

**Definition:** A General Tree allows each node to have any number of children.

**Example:**

```text
             A
          /  |  \
         B   C   D
        / \      |
       E   F     G
```

**Applications:**
- File and directory structures.
- Organization hierarchies.
- Product category hierarchies.
- XML and JSON document structures.

### 2.2 Binary Tree

**Definition:** A Binary Tree is a tree in which each node can have at most two children: a left child and a right child.

**Example:**

```text
             A
           /   \
          B     C
         / \     \
        D   E     F
```

**Applications:**
- Expression trees in compilers.
- Hierarchical decision-making.
- Foundation for Binary Search Trees and Heaps.
- Representing mathematical expressions.

#### 2.2.1 Types of Binary Trees Based on Structure

Binary trees can have different structural properties depending on how their nodes and levels are arranged.

##### 2.2.1.1 Full Binary Tree

**Definition:** A Full Binary Tree is a binary tree in which every node has either zero or exactly two children.

**Example:**

```text
        10
       /  \
      20   30
     / \
    40  50
```

**Key characteristics:**
- A node cannot have only one child.
- Every node is either a leaf or has exactly two children.

**Problem-solving applications:**
- Counting leaf and internal nodes.
- Solving problems involving relationships between the number of nodes.

##### 2.2.1.2 Complete Binary Tree

**Definition:** A Complete Binary Tree is a binary tree in which every level is completely filled except possibly the last level. Nodes in the last level are filled from left to right.

**Example:**

```text
        10
       /  \
      20   30
     / \   /
    40 50 60
```

**Key characteristics:**
- All levels before the last are completely filled.
- The last level is filled from left to right, without gaps.

**Problem-solving applications:**
- Understanding Heap structures.
- Representing binary trees using arrays.
- Checking whether a binary tree is complete.

##### 2.2.1.3 Perfect Binary Tree

**Definition:** A Perfect Binary Tree is a binary tree in which every internal node has exactly two children and all leaf nodes are at the same level.

**Example:**

```text
        10
       /  \
      20   30
     / \   / \
    40 50 60 70
```

**Key characteristics:**
- Every internal node has exactly two children.
- All leaf nodes are at the same level.
- Every level is completely filled.

**Problem-solving applications:**
- Calculating the number of nodes or leaf nodes from the height.
- Understanding relationships between tree height and node count.

##### 2.2.1.4 Skewed Binary Tree

**Definition:** A Skewed Binary Tree is a binary tree in which each node has only one child. The tree can be left-skewed or right-skewed.

**Example – Right-Skewed Binary Tree:**

```text
    10
      \
       20
         \
          30
            \
             40
```

**Key characteristics:**
- Each node has at most one child.
- The structure resembles a linked list.
- A tree with N nodes can have a height of N - 1 when height is measured in edges.

**Problem-solving applications:**
- Understanding worst-case tree height.
- Analyzing recursion depth and time complexity.
- Recognizing when tree operations can degrade to linear time.

##### 2.2.1.5 Balanced Binary Tree

**Definition:** A Balanced Binary Tree is a binary tree whose left and right subtree heights remain within a defined difference at every node. A commonly used height-balanced condition requires the difference to be no more than one.

**Example:**

```text
             40
           /    \
         20      60
        / \     / \
       10 30   50 70
```

**Key characteristics:**
- The tree avoids becoming highly skewed.
- Its height remains proportional to the logarithm of the number of nodes when it is height-balanced.
- AVL trees and Red-Black trees are examples of self-balancing Binary Search Trees; they use different balancing rules.

**Problem-solving applications:**
- Understanding efficient tree search.
- Checking whether a binary tree is height-balanced.
- Understanding why self-balancing search trees are useful.

##### 2.2.1.6 Symmetric Tree

**Definition:**

A Symmetric Tree is a binary tree that is a mirror image of itself around its center. The left and right subtrees must have matching structures and node values in mirrored positions.

**Example:**

```text
          10
        /    \
       20     20
      / \    / \
     30 40  40 30
```

**Key characteristics:**
- The left and right subtrees are mirror images of each other.
- Corresponding nodes must have the same values.
- The structure of both subtrees must be mirrored.

**Problem-solving applications:**
- Checking whether a Binary Tree is symmetric.
- Comparing two trees for mirror equality.
- Practising recursive tree comparison and DFS traversal.

#### 2.2.2 Binary Search Tree (BST)

**Definition:** A Binary Search Tree is a Binary Tree where:
- Values in the left subtree are smaller than the node.
- Values in the right subtree are greater than the node.
- Both subtrees follow the same rule.

**Example:**

```text
             50
           /    \
         30      70
        / \     / \
       20  40  60  80
```

**Applications:**
- Maintaining sorted data.
- Searching for records.
- Finding minimum and maximum values.
- Range-based queries.

### 2.3 Heap

**Definition:** A Heap is a Complete Binary Tree that follows a specific ordering property.

Two common types:

- **Min Heap:** Parent value is smaller than or equal to its children.
- **Max Heap:** Parent value is greater than or equal to its children.

**Example – Min Heap:**

```text
             10
           /    \
         20      30
        / \     /
       40  50  60
```

**Applications:**
- Priority queues.
- CPU and job scheduling.
- Finding the smallest or largest K elements.
- Heap Sort.
- Graph algorithms such as Dijkstra's algorithm.

### 2.4 B-Tree

**Definition:** A B-Tree is a self-balancing search tree where each node can store multiple keys and have multiple children.

Unlike a Binary Search Tree, a B-Tree is not restricted to two children per node.

**Conceptual Example:**

```text
              [20 | 40]
             /    |    \
          [10]  [30]  [50 | 60]
```

**Applications:**
- Database indexing.
- File system indexing.
- Efficient access to large datasets stored on disk.

### 2.5 B+ Tree

**Definition:** A B+ Tree is a variation of the B-Tree where actual data records or record pointers are stored at the leaf level, while internal nodes guide the search.

Leaf nodes are commonly linked to support sequential and range access.

**Conceptual Example:**

```text
              [20 | 40]
             /    |    \
          [10]  [20,30] [40,50,60]
             ↔       ↔
```

**Applications:**
- Database indexes.
- Range queries.
- Ordered data retrieval.
- Disk-based storage systems.

### 2.6 Trie (Prefix Tree)

**Definition:** A Trie is a tree used to store strings character by character. Each path represents a prefix or word.

**Example:**

```text
              Root
               |
               C
               |
               A
              / \
             T   R
                 |
                 T
```

The paths represent words such as CAT and CART.

**Applications:**
- Autocomplete and search suggestions.
- Dictionary applications.
- Spell checkers.
- Prefix-based searching.
- IP routing.

### 2.7 Decision Tree

**Definition:** A Decision Tree represents decisions and their possible outcomes through branches. Each internal node represents a decision, and leaf nodes represent outcomes.

**Example:**

```text
              Is it raining?
               /       \
             Yes        No
             /           \
        Take Umbrella   Go Outside
```

**Applications:**
- Machine learning classification.
- Rule-based systems.
- Business decision-making.
- Troubleshooting systems.
- Risk assessment.

## 3. Quick Comparison

| Tree Type | Key Property | Common Application |
|---|---|---|
| General Tree | Any number of children | File systems |
| Binary Tree | At most 2 children | Expression trees |
| Full Binary Tree | Every node has 0 or 2 children | Node-count problems |
| Complete Binary Tree | Last level filled from left to right | Heaps |
| Perfect Binary Tree | All levels completely filled | Node-count and height problems |
| Skewed Binary Tree | Each node has only one child | Worst-case height analysis |
| Balanced Binary Tree | Subtree heights remain within a defined difference | Efficient tree operations |
| Binary Search Tree | Left values smaller, right values greater | Ordered searching |
| Heap | Complete tree with heap ordering | Priority queues |
| B-Tree | Multiple keys and children per node | Database indexing |
| B+ Tree | Data at leaf level, linked leaves | Database range queries |
| Trie | Stores strings by prefixes | Autocomplete |
| Decision Tree | Branches represent decisions | Classification systems |

## 4. Important Takeaways

1. A General Tree can have any number of children.
2. A Binary Tree allows at most two children per node.
3. Full, Complete, Perfect, Skewed, and Balanced Binary Trees describe different structural properties.
4. A Binary Search Tree adds an ordering rule to a Binary Tree.
5. A Binary Search Tree can also have a balanced or skewed structure.
6. Heaps are useful when priority-based retrieval is required.
7. B-Trees and B+ Trees are designed for efficient indexing of large datasets.
8. Tries are useful for prefix-based string searching.
9. Decision Trees represent decisions and their outcomes.

**Important:** These tree categories are not mutually exclusive. For example, a Binary Search Tree can also be balanced, full, complete, or skewed, depending on its structure and values.

## 5. Suggested Learning Sequence

Learn these tree types in the following order:

1. Binary Tree and its structural variations.
2. Binary Search Tree (BST).
3. General Tree.
4. Heap.
5. B-Tree and B+ Tree.
6. Trie.
7. Decision Tree.

**Remember:** Understand the purpose and defining property of each tree type. We will explore implementation, traversal, insertion, deletion, and complexity in the respective chapters.

**Interview Focus:** Binary Trees and Binary Search Trees (BST) are among the commonly discussed tree structures in product-based company interviews. We will cover their concepts, traversals, problem-solving patterns, and implementation in detail.

Other tree types such as Heaps, Tries, B-Trees, and B+ Trees are introduced to help you understand their purpose and real-world applications. These are included primarily for additional learning and conceptual awareness.

**You don't need to memorize every tree type. Focus on understanding what problem each type solves.**
