# Tree Problem-Solving Patterns

## 1. Introduction

Knowing how to create a Binary Tree, perform DFS and BFS traversals, and work with a Binary Search Tree is the foundation.

The next step is learning how to apply these concepts to solve coding interview problems.

Tree problems may look different, but many of them follow a small set of recurring problem-solving patterns. Recognizing these patterns helps you decide:

- Which traversal technique to use.
- Whether to use recursion or iteration.
- What information to maintain while visiting nodes.
- What information to return from a subtree.
- How to combine results from left and right subtrees.

**Goal:** Learn to recognize common Tree problem-solving patterns and apply them independently to new problems.

## 2. A General Approach to Solving Tree Problems

Before writing code, work through these questions:

1. **Understand the input:** Is it a Binary Tree, BST, or another tree structure?
2. **Identify the expected output:** Do you need a value, a path, a count, a modified tree, or a Boolean result?
3. **Look for clues:** Does the problem mention levels, paths, ancestors, ordering, height, or subtree properties?
4. **Choose an approach:** DFS, BFS, or a BST-specific approach.
5. **Define the node-level work:** What should happen when you visit a node?
6. **Decide what information is needed:** Should a recursive call return a value, or should it update a shared result?
7. **Check edge cases:** Empty tree, single node, missing child, skewed tree, and duplicate values where relevant.
8. **Analyze complexity:** Count node visits and consider auxiliary data structures and recursion depth.

## 3. Core Tree Problem-Solving Patterns

### 3.1 Subtree-Based Recursion

**Core idea:** Solve the problem for the left and right subtrees, then combine their results to solve it for the current node.

This pattern is useful when the answer for a node depends on information from its children.

**Common clues:**
- Find the height or size of a tree.
- Calculate a property of every subtree.
- Compare the left and right subtree.
- Find the diameter or check whether a tree is balanced.

**Typical approach:**

1. Handle the base case, usually when the current node is null.
2. Recursively solve the left subtree.
3. Recursively solve the right subtree.
4. Combine both results with the current node's information.
5. Return the result to the parent call.

**Representative problems:**
- Find the maximum depth of a binary tree.
- Count the number of nodes.
- Check whether a binary tree is height-balanced.
- Find the diameter of a binary tree.

**Key learning:** Understand what each recursive call should return and how the parent uses those returned values.

### 3.2 Tree Path Tracking

**Core idea:** Traverse the tree while maintaining information about the path from the root to the current node.

The information may be a running sum, a list of visited node values, or another property of the current path.

**Common clues:**
- Root-to-leaf path.
- Path sum.
- Find all paths that satisfy a condition.
- Determine whether a target exists along a path.

**Typical approach:**

1. Start at the root.
2. Add the current node's information to the path state.
3. Check whether the current node satisfies the required destination condition, such as being a leaf.
4. Explore the left and right children.
5. Backtrack when returning from a child if using a shared path collection.

**Representative problems:**
- Check whether a root-to-leaf path has a target sum.
- Return all root-to-leaf paths.
- Find the maximum root-to-leaf path sum.

**Key learning:** Know when to carry information down the tree and when to undo a change during backtracking.

### 3.3 Level-Based Processing (BFS)

**Core idea:** Process nodes level by level using a Queue.

This pattern is useful when the problem asks for information about a particular level or requires processing nodes in breadth-first order.

**Common clues:**
- Level order.
- Nodes at a given depth.
- Average or maximum value at each level.
- Minimum depth.
- Right-side or left-side view of a tree.

**Typical approach:**

1. Add the root to a Queue.
2. Capture the Queue size to identify the number of nodes at the current level.
3. Process exactly that many nodes.
4. Add their children to the Queue.
5. Repeat until the Queue is empty.

**Representative problems:**
- Level Order Traversal.
- Find the average value at each level.
- Find the maximum value at each level.
- Find the right-side view of a binary tree.
- Find the minimum depth of a binary tree.

**Key learning:** The Queue maintains traversal order, while the captured level size separates one level from the next.

### 3.4 BST Ordering-Based Search

**Core idea:** Use the Binary Search Tree ordering property to decide which subtree needs to be explored.

Unlike a general Binary Tree, a BST can often eliminate half of the remaining search space at each step when it is balanced.

**Common clues:**
- Search for a value in a BST.
- Find minimum or maximum.
- Find predecessor or successor.
- Find the Kth smallest or largest value.
- Find values within a range.

**Typical approach:**

1. Compare the target value with the current node.
2. If equal, the required node or value is found.
3. If the target is smaller, explore the left subtree.
4. If the target is larger, explore the right subtree.
5. Stop when the value is found or the search reaches a null node.

**Representative problems:**
- Search in a BST.
- Find the minimum and maximum values.
- Validate a BST.
- Find the Kth smallest element in a BST.
- Find the lowest common ancestor in a BST.

**Key learning:** Use the BST property to avoid visiting nodes that cannot contain the answer.

### 3.5 Tree Validation Using Constraints

**Core idea:** Verify whether every node satisfies a rule that may depend on its position in the tree or on constraints inherited from its ancestors.

Checking only the immediate parent-child relationship is not always sufficient.

**Common clues:**
- Validate whether a tree follows a defined ordering rule.
- Check whether every node satisfies a range or structural condition.
- Verify whether a tree has a required property.

**Typical approach:**

1. Start with the allowed constraints for the root.
2. Pass updated constraints to the left and right children.
3. Check whether the current node satisfies its allowed range.
4. Return false as soon as a violation is found.

**Representative problems:**
- Validate a Binary Search Tree.
- Check whether a tree is height-balanced.
- Check whether a binary tree is complete.

**Key learning:** Understand the difference between checking a node locally and validating a property across the entire subtree.

### 3.6 Lowest Common Ancestor (LCA)

**Core idea:** Find the lowest node in a tree that is an ancestor of two given nodes.

An ancestor of a node is any node on the path from the root to that node.

**Common clues:**
- Find the common ancestor of two nodes.
- Find the lowest shared parent.
- Find the point where two root-to-node paths meet.

**Typical approach:**

1. Start searching from the root.
2. Check whether the current node matches either target.
3. Search the left and right subtrees.
4. If one target is found in each subtree, the current node is the lowest common ancestor.
5. Otherwise, propagate the result found from the relevant subtree.

**Representative problems:**
- Lowest Common Ancestor of a Binary Tree.
- Lowest Common Ancestor of a Binary Search Tree.

**Key learning:** Understand how recursive results from the left and right subtrees help identify the common ancestor. The BST version can use its ordering property.

### 3.7 Tree Construction

**Core idea:** Reconstruct a tree from traversal sequences or other structural information.

This pattern tests whether you understand how traversal order relates to tree structure.

**Common clues:**
- Construct a tree from preorder and inorder traversal.
- Construct a tree from inorder and postorder traversal.
- Build a tree from a level-order representation.

**Typical approach:**

1. Identify which traversal provides the root.
2. Locate the root in the other traversal sequence.
3. Use the root's position to separate left and right subtree elements.
4. Recursively construct the left and right subtrees.
5. Connect the constructed subtrees to the root.

**Representative problems:**
- Construct a Binary Tree from Preorder and Inorder Traversal.
- Construct a Binary Tree from Inorder and Postorder Traversal.

**Key learning:** Understand how traversal sequences describe the root and the boundaries of each subtree. For unique node values, preorder with inorder or postorder with inorder is sufficient to reconstruct a binary tree.

### 3.8 Tree Transformation

**Core idea:** Modify the structure or values of a tree while preserving the required relationships.

**Common clues:**
- Invert or mirror a tree.
- Flatten a tree.
- Modify child pointers.
- Convert a tree into another representation.

**Typical approach:**

1. Decide whether the transformation should happen before or after processing the children.
2. Visit the required nodes using DFS or BFS.
3. Update child references or node values.
4. Ensure the transformed structure satisfies the problem requirements.

**Representative problems:**
- Invert a Binary Tree.
- Flatten Binary Tree to Linked List.
- Merge Two Binary Trees.

**Key learning:** Understand how changing child references affects the tree structure and traversal.

## 4. Pattern Recognition Guide

Use the problem statement to identify a likely starting approach.

| Problem statement clue | Pattern to consider |
|---|---|
| Height, depth, size, diameter | Subtree-based recursion |
| Root-to-leaf path, path sum | Tree path tracking |
| Level, depth, right-side view | Level-based processing (BFS) |
| Search, minimum, maximum, Kth smallest | BST ordering |
| Validate BST, balanced, complete | Tree validation |
| Common ancestor of two nodes | Lowest Common Ancestor |
| Build tree from traversal sequences | Tree construction |
| Invert, flatten, merge | Tree transformation |

A clue suggests a starting pattern; it does not guarantee that only one approach is valid. Understand the constraints before choosing the final solution.

## 5. How to Practice Each Pattern

For every pattern:

1. Solve one problem with a guided walkthrough.
2. Trace the solution using a small tree diagram.
3. Implement the solution independently.
4. Solve two or three related problems without looking at the solution.
5. Explain why the selected pattern works.
6. Analyze time and space complexity.
7. Try a variation of the problem.

Do not memorize the implementation. Focus on understanding the decisions that lead to the solution.

## 6. Practice Progression

| Level | Focus | Suggested problems |
|---|---|---|
| Easy | Subtree recursion and path tracking | Maximum Depth, Count Nodes, Path Sum |
| Easy–Medium | BFS and level-based processing | Level Order Traversal, Average of Levels, Minimum Depth |
| Medium | BST and validation | Search in BST, Validate BST, Kth Smallest |
| Medium | Tree properties and paths | Diameter, Balanced Tree, Root-to-Leaf Paths |
| Medium | Ancestors and construction | Lowest Common Ancestor, Construct from Traversals |
| Medium–Hard | Tree transformations | Invert Tree, Flatten Tree, Merge Trees |

## 7. Completion Checklist

- [ ] Identify when to use subtree-based recursion.
- [ ] Solve problems by maintaining root-to-node path information.
- [ ] Apply BFS for level-based problems.
- [ ] Use BST ordering to optimize search.
- [ ] Validate tree properties using constraints.
- [ ] Find the Lowest Common Ancestor.
- [ ] Construct a tree from traversal sequences.
- [ ] Transform a tree by modifying its structure.
- [ ] Explain the selected approach and analyze its complexity.
- [ ] Solve unfamiliar Tree problems independently.

---

**Learning Goal:** Develop the ability to recognize common Tree problem-solving patterns, select an appropriate approach, and independently solve new Tree-based coding interview problems.
