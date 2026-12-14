# Tree Problem-Solving Patterns

Tree problems become easier when you recognize the type of work the problem requires. Start by identifying the expected output, then use the clues below to choose a suitable pattern.

## 1. Identify the Right Pattern

| Look for these clues in the problem | Pattern | Typical problems |
|---|---|---|
| The answer depends on results from the left and right subtrees. | [Subtree-Based Recursion](patterns/01-sub-tree.md) | Height, depth, node count, diameter |
| You must carry or remember information along a root-to-node path. | [Tree Path Tracking](patterns/02-tree-path-tracking.md) | Root-to-leaf paths, path sum |
| Nodes must be processed one level at a time. | [Level-Based Processing (BFS)](patterns/03-level-based-processing-bfs.md) | Level order, right-side view, minimum depth |
| The input is a BST and its ordering helps narrow the search. | [BST Ordering-Based Search](patterns/04-bst-ordering-based-search.md) | Search, minimum, maximum, Kth smallest |
| Every node must satisfy a rule based on its position or its ancestors. | [Tree Validation Using Constraints](patterns/05-tree-validation-using-constraints.md) | Validate BST, balanced tree, complete tree |
| You need to find the lowest shared ancestor of two nodes. | [Lowest Common Ancestor (LCA)](patterns/06-lowest-common-ancestor.md) | LCA of two nodes |
| You are given traversal sequences or structural information to build a tree. | [Tree Construction](patterns/07-tree-construction.md) | Build from preorder and inorder |
| You need to change the tree's structure or node values. | [Tree Transformation](patterns/08-tree-transformation.md) | Invert, flatten, merge a tree |

These clues suggest a starting approach; they are not strict rules. A problem may fit more than one pattern. Check the input, expected output and constraints before choosing.

## 2. Learn the Patterns

Each guide explains the core idea, walks through one example in Java, and provides exercises to practise.

1. [Subtree-Based Recursion](patterns/01-sub-tree.md)
2. [Tree Path Tracking](patterns/02-tree-path-tracking.md)
3. [Level-Based Processing (BFS)](patterns/03-level-based-processing-bfs.md)
4. [BST Ordering-Based Search](patterns/04-bst-ordering-based-search.md)
5. [Tree Validation Using Constraints](patterns/05-tree-validation-using-constraints.md)
6. [Lowest Common Ancestor (LCA)](patterns/06-lowest-common-ancestor.md)
7. [Tree Construction](patterns/07-tree-construction.md)
8. [Tree Transformation](patterns/08-tree-transformation.md)

## 3. Practice Approach

For each pattern:

1. Understand the core idea.
2. Trace the worked example.
3. Try the exercises without looking at the solutions.
4. Review your approach and identify what you can improve.

**Learning Goal:** Recognize common tree problem patterns, choose an appropriate approach, and solve unfamiliar problems independently.
