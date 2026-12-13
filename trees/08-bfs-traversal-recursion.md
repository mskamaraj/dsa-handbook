# Breadth-First Search (BFS) Traversal using Recursion

## 1. Understanding the BFS Traversal Approach

In the previous chapter, we learned how to traverse a binary tree using Depth-First Search (DFS).

DFS explores one branch deeply before moving to another branch.

What if we want to visit all nodes at the same level before moving to the next level?

This is where Breadth-First Search (BFS) is useful.

Consider the following binary tree:

```text
             10
           /    \\
         20      30
        /  \\    /  \\
       40  50  60  70
```

The fundamental movement of BFS traversal is:

**Visit Current Level → Move to Next Level**

To achieve BFS iteratively, we use:

1. **Queue:** Maintains the order in which nodes should be visited.
2. **Iteration:** A `while` loop processes nodes until the Queue becomes empty.

In this lesson, we will understand how recursion can replace the loop while the Queue continues to maintain the level-order traversal.

## 2 Understand Iterative BFS

We start by adding the root node to the Queue.

For every node removed from the Queue:

1. Process the current node.
2. Add its left child to the Queue, if available.
3. Add its right child to the Queue, if available.
4. Continue until the Queue is empty.

### Step 1 - Iterative approach – Using a while loop

```java
void bfs(Node root) {
    if (root == null) {
        return;
    }

    Queue<Node> queue = new ArrayDeque<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        Node current = queue.poll();

        System.out.println(current.value);

        if (current.left != null) {
            queue.offer(current.left);
        }

        if (current.right != null) {
            queue.offer(current.right);
        }
    }
}
```

### Understand the Queue

| Step | Node visited | Queue after processing |
|---|---:|---|
| 1 | 10 | 20, 30 |
| 2 | 20 | 30, 40, 50 |
| 3 | 30 | 40, 50, 60, 70 |
| 4 | 40 | 50, 60, 70 |
| 5 | 50 | 60, 70 |
| 6 | 60 | 70 |
| 7 | 70 | Empty |

**Traversal:** `10 → 20 → 30 → 40 → 50 → 60 → 70`

The Queue follows FIFO (First In, First Out). This ensures that nodes are processed in the order they are added.

## Step 2 – Replace the while Loop with Recursion

In the iterative approach, the `while` loop repeatedly processes nodes until the Queue becomes empty.

Can we achieve the same repetition using recursion?

The idea is simple:

1. Check whether the Queue is empty. If it is, return.
2. Remove the next node from the Queue.
3. Process the node.
4. Add its left and right children.
5. Call the same function again.

### Step 3 - Recursive approach – Using function calls

```java
void bfsRecursive(Queue<Node> queue) {
    if (queue.isEmpty()) {
        return;
    }

    Node current = queue.poll();

    System.out.println(current.value);

    if (current.left != null) {
        queue.offer(current.left);
    }

    if (current.right != null) {
        queue.offer(current.right);
    }

    bfsRecursive(queue);
}
```

To start the traversal:

```java
Queue<Node> queue = new ArrayDeque<>();
queue.offer(root);

bfsRecursive(queue);
```

Each recursive call processes one node from the Queue.

When the Queue becomes empty, the base condition stops the recursion.

**Key takeaway:** The iterative approach uses a `while` loop to process the Queue repeatedly. The recursive approach calls the function again to process the next Queue element.

**Important:** Recursion does not replace the Queue. The Queue is still required to maintain BFS order.

## Step 4 – Trace the Recursive BFS Execution

Consider the same binary tree:

```text
             10
           /    \\
         20      30
        /  \\    /  \\
       40  50  60  70
```

The recursive function processes one node at a time.

| Recursive call | Node processed | Queue after adding children |
|---|---:|---|
| `bfsRecursive(queue)` | 10 | 20, 30 |
| `bfsRecursive(queue)` | 20 | 30, 40, 50 |
| `bfsRecursive(queue)` | 30 | 40, 50, 60, 70 |
| `bfsRecursive(queue)` | 40 | 50, 60, 70 |
| `bfsRecursive(queue)` | 50 | 60, 70 |
| `bfsRecursive(queue)` | 60 | 70 |
| `bfsRecursive(queue)` | 70 | Empty |
| `bfsRecursive(queue)` | Queue is empty | Return |

**Traversal:** `10 → 20 → 30 → 40 → 50 → 60 → 70`

Notice that the Queue determines which node is processed next. Recursion simply continues the processing until the Queue is empty.

## 3 – Understand Level Order Traversal

BFS traversal is also known as **Level Order Traversal** because we visit nodes level by level, from left to right.

For the example tree, the levels are:

```text
Level 0:          10

Level 1:       20    30

Level 2:     40  50  60  70
```

**Level Order output:**

```text
10
20 30
40 50 60 70
```

The overall traversal sequence is the same as BFS:

`10 → 20 → 30 → 40 → 50 → 60 → 70`

### Step 1 - Iterative approach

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

### Step 2 - Recursive approach 

To print nodes level by level, we need to know how many nodes are currently in the Queue. We process exactly those nodes before moving to the next level.

```java
void levelOrderRecursive(Queue<Node> queue) {
    if (queue.isEmpty()) {
        return;
    }

    int levelSize = queue.size();

    processLevel(queue, levelSize);

    levelOrderRecursive(queue);
}

void processLevel(Queue<Node> queue, int remaining) {
    if (remaining == 0) {
        System.out.println();
        return;
    }

    Node current = queue.poll();

    System.out.print(current.value + " ");

    if (current.left != null) {
        queue.offer(current.left);
    }

    if (current.right != null) {
        queue.offer(current.right);
    }

    processLevel(queue, remaining - 1);
}
```

To start:

```java
Queue<Node> queue = new ArrayDeque<>();
queue.offer(root);

levelOrderRecursive(queue);
```

The `levelSize` captures how many nodes belong to the current level. The helper processes exactly that many nodes, adding their children to the Queue for the next level.

**Key takeaway:** BFS and Level Order Traversal use the same Queue-based navigation. Level Order Traversal additionally tracks the number of nodes at each level so we can separate the output by level.

## 3 Compare Iterative and Recursive BFS

| Iterative BFS | Recursive BFS |
|---|---|
| Uses a `while` loop | Uses recursive function calls |
| Processes nodes until Queue is empty | Calls itself until Queue is empty |
| Uses a Queue | Uses a Queue |
| No recursive call stack | Uses runtime call stack |

## 4 Time and Space Complexity

Let N represent the total number of nodes and W represent the maximum width of the tree.

| Complexity | Iterative BFS | Recursive BFS |
|---|---|---|
| Time | O(N) | O(N) |
| Queue space | O(W) | O(W) |
| Call stack space | O(1) | O(N) |

Every node is processed once, so the time complexity is O(N).

In recursive BFS, each function call remains suspended until the next recursive call completes. Therefore, the recursive call stack can grow to O(N).

**Important:** Recursive BFS is useful for understanding how recursion can replace iteration. However, iterative BFS is generally more space-efficient because it does not create a recursive call stack.

## 5. Hands-on Practice

Use the following binary tree:

```text
             50
           /    \\
         30      70
        /  \\    /  \\
       20  40  60  80
```

**Exercise 1:** Write the BFS traversal output.

**Exercise 2:** Trace the Queue after processing each node.

**Exercise 3:** Implement iterative BFS using a Queue.

**Exercise 4:** Implement recursive BFS by replacing the `while` loop with a recursive function call.

**Exercise 5:** Compare the iterative and recursive execution sequences.

## 6. Completion Checklist

- [ ] I understand why BFS uses a Queue.
- [ ] I understand FIFO (First In, First Out).
- [ ] I can implement BFS using a `while` loop.
- [ ] I can replace the loop with recursive function calls.
- [ ] I understand why the Queue is still required in recursive BFS.
- [ ] I can trace the Queue after processing each node.
- [ ] I understand why BFS is also called Level Order Traversal.
- [ ] I can implement recursive Level Order Traversal and separate nodes by level.
- [ ] I understand the time and space complexity of recursive BFS.

## 7. BFS Practice Problems

Strengthen your understanding by solving one problem from each difficulty level:

- 🟢 **Easy:** [BFS Easy Practice Exercises](excercises/bfs-easy.md)
- 🟡 **Medium:** [BFS Medium Practice Exercises](excercises/bfs-medium.md)
- 🔴 **Hard:** [BFS Hard Practice Exercises](excercises/bfs-hard.md)

## Learning Goal

Develop the ability to understand BFS execution, use recursion to process nodes in Queue order, and independently implement iterative BFS, recursive BFS and recursive Level Order Traversal.

**Remember:** The Queue maintains the level-order traversal. Recursion replaces the loop that repeatedly processes the Queue.
