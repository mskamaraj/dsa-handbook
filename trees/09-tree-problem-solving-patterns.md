# Tree Problem-Solving Patterns

This chapter covers eight common patterns used to solve Binary Tree and Binary Search Tree problems. For each pattern, understand the idea, study one solution, and then practise related problems.

## 1. Subtree-Based Recursion

### Pattern

Solve a problem by finding the results of the left and right subtrees, then combine them with the current node to get the answer.

### Solution: Find Maximum Depth

**Problem:** Find the maximum number of nodes along a path from the root to a leaf.

**Approach:** Find the depth of the left and right subtrees. Return one plus the larger depth. If the node is null, return zero.

```java
int maxDepth(Node root) {
    if (root == null) {
        return 0;
    }

    int left = maxDepth(root.left);
    int right = maxDepth(root.right);

    return 1 + Math.max(left, right);
}
```

### Exercises to Practice

1. Given a Binary Tree, count the total number of nodes.
2. Given a Binary Tree, calculate the sum of all node values.
3. Given a Binary Tree, find its minimum depth.
4. Given a Binary Tree, check whether it is height-balanced.
5. Given a Binary Tree, find its diameter.

## 2. Tree Path Tracking

### Pattern

Traverse the tree while maintaining information about the path from the root to the current node, such as a running sum or a list of node values. Use this information when reaching a leaf or checking a path condition.

### Solution: Path Sum

**Problem:** Determine whether the tree has a root-to-leaf path whose node values add up to a target sum.

**Approach:** Subtract each visited node's value from the target. At a leaf, check whether the remaining target equals the leaf's value.

```java
boolean hasPathSum(Node root, int target) {
    if (root == null) {
        return false;
    }

    if (root.left == null && root.right == null) {
        return target == root.val;
    }

    int remaining = target - root.val;

    return hasPathSum(root.left, remaining)
        || hasPathSum(root.right, remaining);
}
```

### Exercises to Practice

1. Given a Binary Tree, print all root-to-leaf paths.
2. Given a Binary Tree, find all root-to-leaf paths whose values add up to a target sum.
3. Given a Binary Tree, find the maximum root-to-leaf path sum.
4. Given a Binary Tree, count the root-to-leaf paths with a given sum.
5. Given a Binary Tree, find the longest root-to-leaf path.

## 3. Level-Based Processing (BFS)

### Pattern

Process nodes level by level using a Queue. This pattern is useful when a problem asks for information about each level, a specific depth, or the first node found at a particular level.

### Solution: Level Order Traversal

**Problem:** Return the node values level by level from left to right.

**Approach:** Add the root to a Queue. For each level, process the number of nodes currently in the Queue and add their children for the next level.

```java
List<List<Integer>> levelOrder(Node root) {
    List<List<Integer>> result = new ArrayList<>();

    if (root == null) {
        return result;
    }

    Queue<Node> queue = new LinkedList<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int size = queue.size();
        List<Integer> level = new ArrayList<>();

        for (int i = 0; i < size; i++) {
            Node node = queue.poll();
            level.add(node.val);

            if (node.left != null) {
                queue.offer(node.left);
            }
            if (node.right != null) {
                queue.offer(node.right);
            }
        }

        result.add(level);
    }

    return result;
}
```

### Exercises to Practice

1. Given a Binary Tree, find the average value of nodes at each level.
2. Given a Binary Tree, find the maximum value at each level.
3. Given a Binary Tree, return the right-side view.
4. Given a Binary Tree, find its minimum depth.
5. Given a Binary Tree, return its zigzag level order traversal.

## 4. BST Ordering-Based Search

### Pattern

Use the Binary Search Tree property to decide which subtree to explore. If the target is smaller than the current node, search left; if it is larger, search right. This avoids visiting unnecessary nodes.

### Solution: Search in a BST

**Problem:** Find a node with the given target value in a Binary Search Tree.

**Approach:** Compare the target with the current node and continue searching in the appropriate subtree.

```java
Node searchBST(Node root, int target) {
    if (root == null || root.val == target) {
        return root;
    }

    if (target < root.val) {
        return searchBST(root.left, target);
    }

    return searchBST(root.right, target);
}
```

### Exercises to Practice

1. Given a BST, find the minimum value.
2. Given a BST, find the maximum value.
3. Given a BST and a target, find its inorder successor.
4. Given a BST, find the Kth smallest element.
5. Given a BST and a range, return all values within that range.

## 5. Tree Validation Using Constraints

### Pattern

Validate a tree by checking whether every node satisfies the rules allowed by its position. Some rules depend not only on the parent but also on constraints inherited from ancestors.

### Solution: Validate a BST

**Problem:** Determine whether a Binary Tree satisfies the Binary Search Tree property.

**Approach:** Pass a valid minimum and maximum range to each node. A node must be within that range. Update the range when moving to its children.

```java
boolean isValidBST(Node root) {
    return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
}

boolean validate(Node node, long min, long max) {
    if (node == null) {
        return true;
    }

    if (node.val <= min || node.val >= max) {
        return false;
    }

    return validate(node.left, min, node.val)
        && validate(node.right, node.val, max);
}
```

### Exercises to Practice

1. Given a Binary Tree, check whether it is height-balanced.
2. Given a Binary Tree, check whether it is complete.
3. Given a Binary Tree, check whether it is symmetric.
4. Given a Binary Tree, check whether it is a valid BST.
5. Given a Binary Tree, check whether it is a subtree of another tree.

## 6. Lowest Common Ancestor (LCA)

### Pattern

Find the lowest node that is an ancestor of two given nodes. Search both subtrees; when the two targets are found on different sides, the current node is their lowest common ancestor.

### Solution: LCA in a Binary Tree

**Problem:** Given two nodes in a Binary Tree, find their lowest common ancestor. Assume both nodes exist in the tree.

**Approach:** If the current node is null or matches either target, return it. Search both subtrees. If both return a node, the current node is the LCA; otherwise, return the result found.

```java
Node lowestCommonAncestor(Node root, Node p, Node q) {
    if (root == null || root == p || root == q) {
        return root;
    }

    Node left = lowestCommonAncestor(root.left, p, q);
    Node right = lowestCommonAncestor(root.right, p, q);

    if (left != null && right != null) {
        return root;
    }

    return left != null ? left : right;
}
```

### Exercises to Practice

1. Given a Binary Tree and two nodes, find their lowest common ancestor.
2. Given a BST and two nodes, find their lowest common ancestor.
3. Given a Binary Tree and two nodes, find the distance between them.
4. Given a Binary Tree and a node, find its distance from the root.
5. Given a Binary Tree and two nodes, find the path between them.

## 7. Tree Construction

### Pattern

Construct a tree from traversal sequences by identifying the root and using its position in another traversal to separate the left and right subtrees. Repeat the same process recursively.

### Solution: Construct a Tree from Preorder and Inorder

**Problem:** Construct a Binary Tree from its preorder and inorder traversal arrays. Assume all node values are unique.

**Approach:** The next preorder value is the root. Find that value in inorder to identify the left and right subtrees, then construct both recursively.

```java
int preIndex = 0;
Map<Integer, Integer> inorderIndex = new HashMap<>();

Node buildTree(int[] preorder, int[] inorder) {
    for (int i = 0; i < inorder.length; i++) {
        inorderIndex.put(inorder[i], i);
    }

    return build(preorder, 0, inorder.length - 1);
}

Node build(int[] preorder, int left, int right) {
    if (left > right) {
        return null;
    }

    int value = preorder[preIndex++];
    Node root = new Node(value);
    int mid = inorderIndex.get(value);

    root.left = build(preorder, left, mid - 1);
    root.right = build(preorder, mid + 1, right);

    return root;
}
```

### Exercises to Practice

1. Construct a Binary Tree from preorder and inorder traversals.
2. Construct a Binary Tree from inorder and postorder traversals.
3. Construct a BST from a preorder traversal.
4. Construct a Binary Tree from a level order representation.
5. Given preorder and postorder traversals, determine whether a unique Binary Tree can be constructed.

## 8. Tree Transformation

### Pattern

Change the structure or values of a tree to meet a required output. This may involve swapping child nodes, modifying links, or combining nodes from multiple trees.

### Solution: Invert a Binary Tree

**Problem:** Invert a Binary Tree by swapping the left and right child of every node.

**Approach:** For each node, swap its children and recursively invert both subtrees.

```java
Node invertTree(Node root) {
    if (root == null) {
        return null;
    }

    Node temp = root.left;
    root.left = root.right;
    root.right = temp;

    invertTree(root.left);
    invertTree(root.right);

    return root;
}
```

### Exercises to Practice

1. Given a Binary Tree, merge it with another Binary Tree.
2. Given a Binary Tree, flatten it into a linked list in preorder.
3. Given a Binary Tree, create its mirror image.
4. Given a Binary Tree, remove all leaf nodes.
5. Given a Binary Tree, replace each node's value with the sum of its subtree.

---

## Practice Reminder

For each pattern, understand the idea, trace the worked solution, and then solve the exercises independently. Focus on recognizing why a pattern works rather than memorizing its code.
