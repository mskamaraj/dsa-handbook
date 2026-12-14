# Tree Problem-Solving Patterns

This chapter introduces eight common patterns for solving Binary Tree and Binary Search Tree problems. Before choosing an approach, understand what the problem is asking and look for clues in the problem statement.

## 1. How to Identify the Right Pattern

Start by asking these questions:

1. **What is the expected output?** A value, a path, a level-wise result, a modified tree, or a constructed tree?
2. **Does the answer depend on both subtrees?** Consider Subtree-Based Recursion.
3. **Do you need to remember the path from the root?** Consider Tree Path Tracking.
4. **Does the problem ask about nodes level by level?** Consider BFS.
5. **Is the input a BST?** Use its ordering property to guide the search.
6. **Must every node satisfy a rule or constraint?** Consider Tree Validation.
7. **Does the problem ask for a common ancestor?** Consider Lowest Common Ancestor.
8. **Are you given traversal sequences to build a tree?** Consider Tree Construction.
9. **Do you need to change the tree's links or values?** Consider Tree Transformation.

### Pattern Recognition Guide

| Problem statement clues | Pattern to consider |
|---|---|
| Height, depth, number of nodes, diameter | [Subtree-Based Recursion](patterns/01-sub-tree.md) |
| Root-to-leaf path, path sum, path values | [Tree Path Tracking](patterns/02-tree-path-tracking.md) |
| Level order, nodes at a level, right-side view | [Level-Based Processing (BFS)](patterns/03-level-based-processing-bfs.md) |
| Search, minimum, maximum, Kth smallest in a BST | [BST Ordering-Based Search](patterns/04-bst-ordering-based-search.md) |
| Validate BST, balanced tree, complete tree | [Tree Validation Using Constraints](patterns/05-tree-validation-using-constraints.md) |
| Common ancestor of two nodes | [Lowest Common Ancestor (LCA)](patterns/06-lowest-common-ancestor.md) |
| Build a tree from preorder, inorder or postorder | [Tree Construction](patterns/07-tree-construction.md) |
| Invert, flatten, merge or modify a tree | [Tree Transformation](patterns/08-tree-transformation.md) |

These clues help you identify a possible starting pattern. Some problems can be solved using more than one approach, so always consider the input, expected output and constraints before deciding.

## 2. Patterns to Learn

Learn each pattern in its own guide, study the worked Java example, and then practise the exercises.

1. **[Subtree-Based Recursion](patterns/01-sub-tree.md)** – Solve the left and right subtrees, then combine their results at the current node.
2. **[Tree Path Tracking](patterns/02-tree-path-tracking.md)** – Carry information from a parent node to its children while traversing the tree.
3. **[Level-Based Processing (BFS)](patterns/03-level-based-processing-bfs.md)** – Process nodes level by level using a Queue.
4. **[BST Ordering-Based Search](patterns/04-bst-ordering-based-search.md)** – Use the BST ordering property to decide which subtree to search.
5. **[Tree Validation Using Constraints](patterns/05-tree-validation-using-constraints.md)** – Check whether every node satisfies the rules that apply to its position in the tree.
6. **[Lowest Common Ancestor (LCA)](patterns/06-lowest-common-ancestor.md)** – Find the lowest node that is an ancestor of two given nodes.
7. **[Tree Construction](patterns/07-tree-construction.md)** – Build a tree using traversal sequences or other structural information.
8. **[Tree Transformation](patterns/08-tree-transformation.md)** – Modify a tree's structure or node values to meet a required result.

## 3. How to Learn Each Pattern

For each pattern:

1. Understand the core idea.
2. Walk through the sample problem and its Java solution.
3. Trace how the solution processes the tree.
4. Solve the practice problems independently.
5. Review the solutions only after attempting the exercises.

**Learning Goal:** Develop the ability to recognize common Tree problem-solving patterns, choose an appropriate approach, and solve unfamiliar Tree problems independently.
