# Chapter – Trees

## 1. Introduction to Trees

### What is a Tree?

A Tree is a non-linear hierarchical data structure consisting of nodes connected through edges.

Unlike linear data structures such as Arrays and Linked Lists, Trees represent relationships between elements in a parent-child hierarchy.

**Example:**

A company's organizational hierarchy:

```text
             CEO
              |
       +------+------+
       |             |
    Manager A     Manager B
       |             |
    +--+--+       +--+--+
    |     |       |     |
   Dev1  Dev2    Dev3  Dev4
```

Here:

- CEO is the Root node.
- Managers are child nodes of CEO.
- Developers are child nodes of their respective managers.
- Developers are Leaf nodes.

### Why do we need Trees?

Trees are useful when data has hierarchical relationships or when efficient searching and organizing of data is required.

Examples:
![Tree Applications](diagrams/trees-applications.png)

---

## 2. Tree Terminologies

Understand the following terminology before implementing Trees.

![Tree Data Structure Terminology](diagrams/tree-terminology-2.png)

## Tree Terminology

### 2.1. Basic Structure

| Order | Terminology | Definition |
|---:|---|---|
| 1 | Node | An individual element in a Tree. |
| 2 | Edge | Connection between two nodes. |
| 3 | Root | The topmost node of a Tree. |

### 2.2. Node Relationships

| Order | Terminology | Definition |
|---:|---|---|
| 4 | Parent | A node that has one or more children. |
| 5 | Child | A node directly connected below a parent. |
| 6 | Sibling | Nodes sharing the same parent. |
| 7 | Leaf | A node with no children. |
| 8 | Internal Node | A node with at least one child. |

### 2.3. Hierarchical Relationships

| Order | Terminology | Definition |
|---:|---|---|
| 9 | Ancestor | Any node above a given node. |
| 10 | Descendant | Any node below a given node. |
| 11 | Subtree | A node and all its descendants. |

### 2.4. Tree Measurements

| Order | Terminology | Definition |
|---:|---|---|
| 12 | Degree | Number of children of a node. |
| 13 | Level | The position of a node relative to the root, starting at level 0. |
| 14 | Depth | Number of edges from the root to a node. |
| 15 | Height | Number of edges on the longest downward path from a node to a leaf. |

**Note:**
- Level and depth are equivalent under the convention used here (root at level 0).
- Height is measured downward, from a node to its deepest leaf.
- The height of a leaf node is 0.

## 3. Examples and Practice

Understand and practice identifying these fundamental Tree concepts:

- Root
- Level
- Depth
- Height
- Leaf Node
- Non-leaf Node

## 3.1. Learn the Concepts – Example Tree

Consider the following Binary Tree:

```text
             A
           /   \
          B     C
         / \   / \
        D   E F   G
```

### Terminology Explained

| Concept | Explanation | Example |
|---|---|---|
| Root | The topmost node in a Tree | A |
| Level | Position of a node from the root, starting at 0 | D is at Level 2 |
| Depth | Number of edges from the root to a node | Depth of E is 2 |
| Height | Number of edges in the longest downward path from a node to a leaf | Height of the Tree is 2 |
| Leaf Node | A node that does not have any children | D, E, F, G |
| Non-leaf Node | A node that has at least one child | A, B, C |

### Important Notes

- Root starts at Level 0.
- Level and depth are equivalent under this convention.
- Depth is measured from the root to a node.
- Height is measured downward from a node to its deepest leaf.
- A leaf node has height 0.

### 3.2. Practice Exercise 1

Consider the following Binary Tree:

```text
             A
           /   \
          B     C
         /       \
        D         E
       /           \
      F             G
```

### Questions

1. Identify the root node.
2. What is the level of node G?
3. What is the depth of node F?
4. What is the height of the Tree?
5. Identify all leaf nodes.
6. Identify all non-leaf nodes.
7. What is the height of the subtree rooted at C?
8. Which node has the maximum depth?
9. How many levels are present?

## 3.3. Practice Exercise 2

Consider the following Binary Tree:

```text
             A
           /   \
          B     C
         / \     \
        D   E     F
           / \
          G   H
```

### Questions

1. Identify the root node.
2. What is the level of node H?
3. What is the depth of node F?
4. What is the height of the Tree?
5. Identify all leaf nodes.
6. Identify all non-leaf nodes.
7. What is the height of the subtree rooted at B?
8. Which node has the maximum depth?
9. How many levels are present?
10. Which level has the maximum number of nodes?

## 3.3. Practice Exercise 3

Consider the following Binary Tree:

```text
                 1
               /   \
              2     3
             / \   / \
            4   5 6   7
               /
              8
```

### Questions

1. Identify the root node.
2. What is the level of node 8?
3. What is the depth of node 6?
4. What is the height of the Tree?
5. Identify all leaf nodes.
6. Identify all non-leaf nodes.
7. What is the height of the subtree rooted at node 2?
8. Which node has the maximum depth?
9. How many levels are present?
10. What is the maximum breadth (width) of the Tree?

## 4. Quick Revision

| Terminology | Remember |
|---|---|
| Root | Topmost node |
| Level | Position from root, starting at 0 |
| Depth | Number of edges from root to a node |
| Height | Longest downward path to a leaf, measured in edges |
| Leaf Node | Node with zero children |
| Non-leaf Node | Node with at least one child |

**Challenge:** Try identifying all the concepts without referring to the definitions. Explain your reasoning before moving to next chapter.
---