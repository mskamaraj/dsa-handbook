# Tree Complexity Analysis

## Introduction

Tree complexity analysis helps us understand the time and space required by tree operations and algorithms. The complexity mainly depends on the number of nodes (`N`), tree height (`H`), and tree structure.

## 1. Understanding Tree Properties

Before analysing a tree algorithm, understand these properties:

| Property | Meaning | Complexity to calculate |
|---|---|---|
| Number of Nodes | Total nodes in the tree | O(N) |
| Height | Longest path from root to a leaf | O(N) |
| Depth | Number of edges from root to a node | O(H) |
| Balanced Tree | Left and right subtree heights are approximately balanced | Height: O(log N) |
| Skewed Tree | Each node has only one child, forming a chain | Height: O(N) |

**Example:**

Consider a tree with 7 nodes.

- If the tree is balanced, its height is approximately O(log N).
- If the tree is skewed, its height is O(N).

The tree structure directly affects the performance of many tree operations.

## 2. Complexity of Tree Operations

Tree operations have different complexities depending on whether we use a regular Binary Tree or a Binary Search Tree (BST).

### 2.1 Search

**Binary Tree:**

There is no ordering property, so we may need to visit every node to find a value.

- Time: O(N)
- Space: O(H) for recursive search.

**Binary Search Tree:**

We compare the target value with the current node and choose either the left or right subtree.

- Balanced BST: O(log N)
- Skewed BST: O(N)
- Recursive space: O(H)

**Example:** Searching for 60 in a balanced BST with 7 nodes may require only a few comparisons, while searching a skewed BST may require visiting all 7 nodes.

### 2.2 Insertion

**Binary Tree:**

Insertion depends on the placement rule. If we insert at the first available position using level-order traversal:

- Time: O(N)
- Auxiliary space: O(N) for the queue.

If the insertion position is already known, insertion itself can take O(1).

**Binary Search Tree:**

Compare the new value with each node and follow the appropriate subtree until an empty position is found.

- Balanced BST: O(log N)
- Skewed BST: O(N)
- Recursive space: O(H)

### 2.3 Deletion

**Binary Tree:**

A common deletion approach finds the target node and the deepest rightmost node, then replaces the target with the deepest node's value.

- Time: O(N)
- Auxiliary space: O(N) when using level-order traversal.

**Binary Search Tree:**

First find the node, then handle one of three cases:
1. Node has no children.
2. Node has one child.
3. Node has two children.

- Balanced BST: O(log N)
- Skewed BST: O(N)
- Recursive space: O(H)

## 3. Complexity of Tree Traversals

A traversal visits each node once.

### 3.1 Depth-First Search (DFS)

DFS explores one branch before moving to another.

Types:
- Preorder: Root → Left → Right
- Inorder: Left → Root → Right
- Postorder: Left → Right → Root

**Time Complexity: O(N)**

Every node is visited exactly once.

**Space Complexity: O(H)** for recursive traversal, due to the recursion stack.

- Balanced tree: O(log N)
- Skewed tree: O(N)

**Example:** For a tree with 7 nodes, preorder, inorder and postorder each visit all 7 nodes.

### 3.2 Breadth-First Search (BFS)

BFS visits nodes level by level using a Queue.

**Time Complexity: O(N)**

Every node is inserted into and removed from the queue once.

**Space Complexity: O(W)**, where W is the maximum number of nodes at any level.

- Balanced tree: O(N) in the worst case.
- Skewed tree: O(1) queue space for a single-child chain.

For a complete binary tree, the last level can contain approximately half of all nodes. Therefore, the queue can require O(N) space.

## 4. Complexity of Recursive Tree Algorithms

When analysing recursive algorithms, consider:

1. How many recursive calls are made?
2. How much work is performed in each call?
3. How deep can the recursion stack become?

**Example: Maximum Depth of a Binary Tree**

```java
public int maxDepth(Node root) {
    if (root == null) {
        return 0;
    }

    int left = maxDepth(root.left);
    int right = maxDepth(root.right);

    return Math.max(left, right) + 1;
}
```

**Analysis:**

- Each node is visited once.
- Each call performs constant work apart from its recursive calls.
- The maximum recursion stack depth is the height of the tree.

| Complexity | Result |
|---|---|
| Time | O(N) |
| Auxiliary Space | O(H) |
| Balanced Tree Space | O(log N) |
| Skewed Tree Space | O(N) |

## 5. Complexity Analysis of Common Tree Problems

### 5.1 Maximum Depth

Find the longest path from root to leaf.

- Time: O(N), because every node may be visited.
- Space: O(H), due to recursion.

### 5.2 Minimum Depth

Find the shortest path from root to a leaf.

- Time: O(N) in the worst case.
- Space: O(H) for recursive DFS.

We may need to explore the entire tree to find the nearest leaf.

### 5.3 Count Nodes

Count the total number of nodes.

- Time: O(N), because every node is visited.
- Space: O(H), due to recursion.

### 5.4 Diameter of Binary Tree

Find the longest path between any two nodes.

A straightforward implementation calculates the height of each subtree repeatedly.

- Time: O(N²) in the worst case.
- Space: O(H).

An optimized implementation calculates height and updates the diameter during the same traversal.

- Time: O(N).
- Space: O(H).

**Key learning:** Avoid repeating the same subtree calculations.

### 5.5 Balanced Binary Tree

Check whether the height difference between the left and right subtrees of every node is at most 1.

A straightforward implementation calculates subtree heights repeatedly.

- Time: O(N²) in the worst case.
- Space: O(H).

An optimized implementation calculates height and checks balance in the same traversal.

- Time: O(N).
- Space: O(H).

### 5.6 Lowest Common Ancestor (LCA)

Find the lowest node that is an ancestor of two given nodes in a Binary Tree.

- Time: O(N), because nodes may need to be searched throughout the tree.
- Space: O(H), due to recursion.

For a BST, its ordering property can reduce the search:

- Balanced BST: O(log N).
- Skewed BST: O(N).

### 5.7 Path Sum

Check whether a root-to-leaf path has a given target sum.

- Time: O(N), because every node may need to be visited.
- Auxiliary Space: O(H), for recursion and the current path.

If all matching paths are stored, the output storage must also be considered separately.

## 6. Complexity Summary

| Operation / Problem | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Count Nodes | O(N) | O(H) |
| Calculate Height | O(N) | O(H) |
| Binary Tree Search | O(N) | O(H) |
| BST Search | O(H) | O(H) |
| BST Insertion | O(H) | O(H) |
| BST Deletion | O(H) | O(H) |
| DFS Traversal (recursive) | O(N) | O(H) |
| BFS Traversal | O(N) | O(W) |
| Maximum Depth | O(N) | O(H) |
| Minimum Depth | O(N) | O(H) |
| Diameter (optimized) | O(N) | O(H) |
| Balanced Tree (optimized) | O(N) | O(H) |
| LCA (Binary Tree) | O(N) | O(H) |
| Path Sum | O(N) | O(H) |

**Note:**
- N = Total number of nodes.
- H = Height of the tree.
- W = Maximum width of the tree.
- Auxiliary space excludes the input tree and, unless stated otherwise, output storage.
- For a balanced tree, H = O(log N). For a skewed tree, H = O(N).
- BST operations are O(H), which becomes O(log N) for a balanced BST and O(N) for a skewed BST.

## 7. Practice Exercises

For each problem, determine the time and auxiliary space complexity. Explain how the answer changes for balanced and skewed trees where applicable.

1. Find the maximum value in a Binary Tree.
2. Search for a value in a Binary Tree.
3. Search for a value in a BST.
4. Insert a node into a BST.
5. Find the Kth smallest element in a BST.
6. Perform iterative DFS traversal.
7. Perform level-order traversal.
8. Find the maximum depth of a Binary Tree.
9. Find the diameter of a Binary Tree using an optimized approach.
10. Check whether a Binary Tree is balanced.

**Learning Goal:** Develop the ability to derive time and space complexity for tree operations, traversals, and recursive algorithms independently.
