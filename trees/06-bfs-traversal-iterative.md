# Breadth-First Search (BFS) Traversal – Iterative Approach

## 1. How is BFS Different from DFS?

In the previous chapter, we learned Depth-First Search (DFS), where we explore one branch as deeply as possible before moving to another branch.

Consider the following Binary Tree:

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

Using DFS Preorder, we visit nodes in this order:

```text
10 → 20 → 40 → 50 → 30 → 60 → 70
```

DFS explores the left branch deeply before moving to the right branch.

What if we want to visit all nodes at the same level before moving to the next level?

This is where Breadth-First Search (BFS) is useful.

## 2. What is Breadth-First Search (BFS)?

Breadth-First Search is a tree traversal technique in which we visit all nodes level by level, starting from the root.

Consider the same tree:

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

BFS visits the nodes in the following order:

```text
Level 0: 10
Level 1: 20, 30
Level 2: 40, 50, 60, 70
```

Expected traversal output:

```text
10 → 20 → 30 → 40 → 50 → 60 → 70
```

Notice that BFS completes the current level before moving to the next level.

This traversal is also known as **Level Order Traversal**.

## 3. What do we need to implement BFS?

To implement BFS using loops, we need:

1. **TreeNode:** Represents each node and its left and right children.
2. **Queue:** Maintains the nodes waiting to be explored.
3. **Loop:** Repeatedly processes nodes until the Queue becomes empty.

### Why a Queue?

A Queue follows FIFO (First In, First Out).

Think about people waiting at a ticket counter:

- The first person to enter the queue is served first.
- New people join at the back of the queue.
- People are served in the order they arrived.

BFS follows the same principle.

When we visit a node:
1. We process the current node.
2. We add its left child to the Queue, if available.
3. We add its right child to the Queue, if available.
4. We process the next node in the Queue.

This ensures that nodes are visited level by level.

In Java, we can use `Queue` with `ArrayDeque`.

```java
Queue<TreeNode> queue = new ArrayDeque<>();
```

## 4. BFS Traversal – Step-by-Step Execution

Let's use the following tree:

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

Initially, the Queue contains only the root node.

```text
Queue: [10]
```

Now, process each node and add its children to the Queue.

| Step | Node Visited | Queue After Processing |
|---|---:|---|
| 1 | 10 | 20, 30 |
| 2 | 20 | 30, 40, 50 |
| 3 | 30 | 40, 50, 60, 70 |
| 4 | 40 | 50, 60, 70 |
| 5 | 50 | 60, 70 |
| 6 | 60 | 70 |
| 7 | 70 | Empty |

Final traversal:

```text
10 → 20 → 30 → 40 → 50 → 60 → 70
```

Notice how the Queue maintains the order of nodes waiting to be processed.

## 5. Java Implementation – Iterative BFS

We will use the same `TreeNode` structure introduced in the Binary Tree chapter.

```java
class TreeNode {
    int data;
    TreeNode left;
    TreeNode right;

    TreeNode(int data) {
        this.data = data;
    }
}
```

### BFS Implementation

```java
import java.util.Queue;
import java.util.ArrayDeque;

public void bfsTraversal(TreeNode root) {

    if (root == null) {
        return;
    }

    Queue<TreeNode> queue = new ArrayDeque<>();

    // Add the root node
    queue.offer(root);

    while (!queue.isEmpty()) {

        // Remove the first node from the Queue
        TreeNode current = queue.poll();

        // Visit the node
        System.out.println(current.data);

        // Add the left child
        if (current.left != null) {
            queue.offer(current.left);
        }

        // Add the right child
        if (current.right != null) {
            queue.offer(current.right);
        }
    }
}
```

### How does it work?

1. Check whether the root is null.
2. Create an empty Queue.
3. Add the root node to the Queue.
4. Continue processing while the Queue is not empty.
5. Remove the first node from the Queue.
6. Visit the node.
7. Add its left and right children, if available.
8. Repeat until every node is visited.

### Important Queue Operations

| Operation | Description |
|---|---|
| `offer()` | Adds an element to the back of the Queue |
| `poll()` | Removes and returns the first element |
| `peek()` | Returns the first element without removing it |
| `isEmpty()` | Checks whether the Queue is empty |

**Important:** We add the left child before the right child. This ensures that nodes at each level are visited from left to right.

### BFS Level Order – Grouping Nodes by Level

The previous implementation prints all nodes in BFS order.

What if we want to group the nodes by their levels?

Expected output:

```text
[
    [10],
    [20, 30],
    [40, 50, 60, 70]
]
```

We can achieve this by capturing the Queue size at the beginning of each level.

```java
public void levelOrderTraversal(TreeNode root) {

    if (root == null) {
        return;
    }

    Queue<TreeNode> queue = new ArrayDeque<>();
    queue.offer(root);

    while (!queue.isEmpty()) {

        // Capture the number of nodes at the current level
        int levelSize = queue.size();

        for (int i = 0; i < levelSize; i++) {

            TreeNode current = queue.poll();

            System.out.print(current.data + " ");

            if (current.left != null) {
                queue.offer(current.left);
            }

            if (current.right != null) {
                queue.offer(current.right);
            }
        }

        System.out.println();
    }
}
```

### Why do we need `levelSize`?

Consider the following situation:

```text
Level 0: 10
Level 1: 20, 30
Level 2: 40, 50, 60, 70
```

When we start processing Level 1, the Queue contains:

```text
[20, 30]
```

We capture its size:

```java
int levelSize = queue.size(); // 2
```

We process exactly two nodes during this iteration.

While processing those nodes, their children are added to the Queue. However, those children belong to the next level.

Capturing `levelSize` ensures that we finish processing the current level before moving to the next one.

**Important:** Do not use `queue.size()` directly in the inner loop condition. The Queue size changes as children are added, which can cause multiple levels to be processed together.

## 6. Compare BFS and DFS Traversals

Consider the same Binary Tree:

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

| Comparison | DFS | BFS |
|---|---|---|
| Traversal approach | Explores one branch deeply | Explores level by level |
| Data structure | Stack | Queue |
| Processing order | Preorder, Inorder, Postorder | Level Order |
| Node processing | Goes deep before backtracking | Completes the current level first |
| Common applications | Path-based problems, subtree processing | Level-based problems, minimum-depth search |

### When should we use BFS?

BFS is useful when a problem requires:

- Visiting nodes level by level.
- Finding the nodes at a particular level.
- Finding the minimum depth of a Binary Tree.
- Finding the left or right view of a Binary Tree.
- Finding the shortest path in an unweighted graph.

DFS is useful when a problem requires:

- Exploring root-to-leaf paths.
- Calculating tree height.
- Finding the Lowest Common Ancestor.
- Processing subtrees.
- Performing Preorder, Inorder, or Postorder traversal.

## 7. Time and Space Complexity

Let:

- N represent the total number of nodes.
- W represent the maximum width of the tree (maximum number of nodes at any level).

| Operation | Time Complexity | Auxiliary Space |
|---|---|---|
| BFS Traversal | O(N) | O(W) |
| Level Order Traversal | O(N) | O(W) |

### Why is the time complexity O(N)?

- Every node is added to the Queue exactly once.
- Every node is removed from the Queue exactly once.
- Processing each node takes constant time.

Therefore, the total time complexity is O(N).

### Why is the space complexity O(W)?

The Queue stores nodes waiting to be processed.

In the worst case, it may contain all nodes at the widest level.

For a balanced Binary Tree, the bottom level can contain approximately half of all nodes.

Therefore, the worst-case auxiliary space complexity is O(N).

For a skewed tree, the Queue contains at most one node at a time, so the auxiliary space is O(1).

## 8. Hands-on Exercises

Use the following Binary Tree for the exercises:

```text
             50
           /    \
         30      70
        /  \    /  \
       20  40  60  80
```

**Exercise 1:** Write the BFS traversal output.

**Exercise 2:** Group the nodes by their levels.

**Exercise 3:** Implement BFS traversal using a Queue.

**Exercise 4:** Implement Level Order Traversal and print each level on a separate line.

**Exercise 5:** Construct the following tree programmatically and implement BFS traversal.

```text
             100
            /   \
           50   150
          /       \
         25       175
        /
       10
```

**Exercise 6:** Insert the following values into a BST:

```java
int[] values = {40, 20, 60, 10, 30, 50, 70};
```

Implement BFS traversal and compare its output with the three DFS traversal outputs.

---

## 9. Completion Checklist

- [ ] I understand what Breadth-First Search is.
- [ ] I understand why BFS uses a Queue.
- [ ] I understand FIFO (First In, First Out).
- [ ] I can implement BFS using Java loops.
- [ ] I can implement Level Order Traversal.
- [ ] I understand why we capture `levelSize`.
- [ ] I can differentiate BFS and DFS.
- [ ] I understand the time and space complexity of BFS.
- [ ] I can solve basic tree problems using BFS.

## 10. DFS Practice Problems

Strengthen your understanding by solving one problem from each difficulty level:

- 🟢 **Easy:** [BFS Easy Practice Exercises](excercises/bfs-easy.md)
- 🟡 **Medium:** [BFS Medium Practice Exercises](excercises/bfs-medium.md)
- 🔴 **Hard:** [BFS Hard Practice Exercises](excercises/bfs-hard.md)

---

**Learning Outcome:** I can programmatically traverse a Binary Tree using BFS, understand how a Queue maintains the traversal order, and solve level-based tree problems independently.

**Next Session:** Recursion traversal to solve common Binary Tree interview problems.
