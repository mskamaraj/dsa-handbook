# Depth-First Search (DFS) Traversal – Iterative Approach

## 1. How is Tree Traversal Different from Linear Data Structures?

In linear data structures such as Arrays and Linked Lists, elements are arranged sequentially.

For example, consider an array:

```text
[10, 20, 30, 40, 50]
```

We can start from the first element and move to the next element until we reach the end.

In a Linked List, each node maintains a reference to the next node.

```text
10 → 20 → 30 → 40 → 50
```

**What about a Binary Tree?**

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

Unlike linear data structures:

- A node can have two children.
- There is no single next pointer to follow.
- We need to decide whether to visit the left child or right child.
- We need a mechanism to keep track of nodes that are yet to be visited.

This is why tree traversal requires a different approach.

## 2. What is Tree Traversal?

Tree traversal is the process of visiting every node in a tree exactly once.

Consider the following tree:

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

One possible traversal sequence is (Root → Left → Right):

```text
10 → 20 → 40 → 50 → 30 → 60 → 70
```

Another possible sequence is:

```text
40 → 20 → 50 → 10 → 60 → 30 → 70 (Left → Root → Right)
```

Both visit every node, but in different orders.

The order in which we visit nodes determines the type of traversal.

There are two major traversal techniques:

1. Depth-First Search (DFS)
2. Breadth-First Search (BFS)

In this chapter, we focus on DFS.

## 3. What is Depth-First Search (DFS)?

Depth-First Search is a traversal technique in which we explore a branch as deeply as possible before moving to another branch.

Consider this tree:

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

DFS explores one path deeply before visiting the remaining branches.

For example:

```text
10 → 20 → 40
```

After reaching 40, it goes back to the previous node and explores the next available branch.

This process continues until all nodes are visited.

### What do we need to implement DFS?

To implement DFS using loops, we need:

1. **TreeNode:** Represents each node and its left and right children.
2. **Stack:** Keeps track of nodes that need to be explored.
3. **Loop:** Repeatedly processes nodes until the traversal is complete.

Why a Stack?

A Stack follows LIFO (Last In, First Out).

It helps us remember which node to explore next and where to continue when we finish exploring a branch.

In Java, we can use `Stack`.

```java
Stack<TreeNode> stack = new Stack<>();
```

## 4. Types of DFS Traversal

There are three commonly used DFS traversal techniques:

1. Preorder – Root → Left → Right
2. Inorder – Left → Root → Right
3. Postorder – Left → Right → Root

The difference is when we visit the root node.

We will use the same Binary Tree for all three traversals.

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

### 4.1 Preorder Traversal

**Order: Root → Left → Right**

In Preorder traversal, we:

1. Visit the root node.
2. Explore the left subtree.
3. Explore the right subtree.

Expected output:

```text
10 → 20 → 40 → 50 → 30 → 60 → 70
```

**Java Implementation – Iterative**

```java
public void preOrder(TreeNode root) {

    Stack<TreeNode> stack = new Stack<>();
    TreeNode current = root;

    List<Integer> result = new ArrayList<>();

    while (current != null || !stack.isEmpty()) {

        if (current != null) {

            // Visit the node first
            System.out.println(current.data)

            // Remember the current node
            stack.push(current);

            // Explore the left subtree
            current = current.left;

        } else {

            // Return to the previous node
            current = stack.pop();

            // Explore its right subtree
            current = current.right;
        }
    }
}
```

**Why do we visit the node before exploring its children?**

Preorder follows Root → Left → Right.

We visit the current node immediately, before moving to its left child. Once the left subtree is completed, we return to the previous node using the Stack and explore its right subtree.

### 4.2 Inorder Traversal

**Order: Left → Root → Right**

In Inorder traversal, we:

1. Explore the left subtree.
2. Visit the root node.
3. Explore the right subtree.

Expected output:

```text
40 → 20 → 50 → 10 → 60 → 30 → 70
```

**Java Implementation – Iterative**

```java
public void inOrder(TreeNode root) {

    Stack<TreeNode> stack = new Stack<>();
    TreeNode current = root;

    while (current != null || !stack.isEmpty()) {

        if (current != null) {

            // Remember the current node
            stack.push(current);

            // Explore the left subtree
            current = current.left;

        } else {

            // Return to the previous node
            current = stack.pop();

            // Visit the node
            System.out.println(current.data)

            // Explore the right subtree
            current = current.right;
        }
    }
}
```

**How does it work?**

- Keep moving left and push each node onto the Stack.
- When there is no more left child, pop a node and visit it.
- Move to its right child.
- Repeat until both the current node and Stack are empty.

**Important:** Inorder traversal of a BST produces values in sorted ascending order, assuming distinct values.

### 4.3 Postorder Traversal

**Order: Left → Right → Root**

In Postorder traversal, we:

1. Explore the left subtree.
2. Explore the right subtree.
3. Visit the root node.

Expected output:

```text
40 → 50 → 20 → 60 → 70 → 30 → 10
```

**Java Implementation – Iterative using One Stack**

```java
public void postOrder(TreeNode root) {

    Stack<TreeNode> stack = new Stack<>();

    TreeNode current = root;
    TreeNode lastVisited = null;

    while (current != null || !stack.isEmpty()) {

        if (current != null) {

            // Remember the current node
            stack.push(current);

            // Explore the left subtree
            current = current.left;

        } else {

            // Check the node at the top of the Stack
            TreeNode node = stack.peek();

            // Explore the right subtree if not visited
            if (node.right != null && lastVisited != node.right) {

                current = node.right;

            } else {

                // Both subtrees are completed. Visit the node.
                System.out.println(node.data);

                // Remember the last visited node
                lastVisited = stack.pop();
            }
        }
    }
}
```

**How does it work?**

- Keep moving left and push every node onto the Stack.
- When there is no more left child, inspect the node at the top of the Stack.
- If it has a right child that has not yet been explored, move to that right child.
- Otherwise, both subtrees are completed. Visit the node and remove it from the Stack.
- Continue until all nodes are visited.

**Why do we need `lastVisited`?**

The `lastVisited` variable helps us identify whether the right subtree of a node has already been explored.

For example, consider node 20:

- First, we explore its left child (40).
- Next, we explore its right child (50).
- Once both children are completed, we visit node 20.

This ensures that we visit a parent only after completing both its left and right subtrees.

---

## 5. Compare the Three DFS Traversals

Using the same tree:

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

| Traversal | Visiting Order | Output |
|---|---|---|
| Preorder | Root → Left → Right | 10, 20, 40, 50, 30, 60, 70 |
| Inorder | Left → Root → Right | 40, 20, 50, 10, 60, 30, 70 |
| Postorder | Left → Right → Root | 40, 50, 20, 60, 70, 30, 10 |

The only difference is when we visit the root node.

## 6. Time and Space Complexity

Let N represent the total number of nodes and H represent the height of the tree.

| Traversal | Time Complexity | Auxiliary Space |
|---|---|---|
| Preorder | O(N) | O(H) |
| Inorder | O(N) | O(H) |
| Postorder (one stack) | O(N) | O(H) |

- Every node is visited exactly once, so time complexity is O(N).
- Preorder and Inorder use a Stack whose size depends on the tree height.
- Postorder uses one Stack and an additional variable to track the last visited node.

## 7. Hands-on Exercises

Use the following tree for the exercises:

```text
              50
            /    \
          30      70
         /  \    /  \
        20  40  60  80
```

**Exercise 1:** Write the Preorder traversal output.

**Exercise 2:** Write the Inorder traversal output.

**Exercise 3:** Write the Postorder traversal output.

**Exercise 4:** Implement all three DFS traversals using Java loops.

**Exercise 5:** Construct the following tree programmatically and implement all three traversals.

```text
              100
             /   \
            50    150
           /        \
          25         175
         /
        10
```

**Exercise 6:** Insert the following values into a BST:

```java
int[] values = {40, 20, 60, 10, 30, 50, 70};
```

Implement the three DFS traversals and compare the outputs.

---

## 9. Completion Checklist

- [ ] I understand how tree traversal differs from array and linked list traversal.
- [ ] I understand why DFS uses a Stack.
- [ ] I can implement Preorder using a loop.
- [ ] I can implement Inorder using a loop.
- [ ] I can implement Postorder using a Stack.
- [ ] I can construct a Binary Tree and traverse all its nodes.
- [ ] I can identify the traversal order by looking at a Binary Tree.

## 10. DFS Practice Problems

Strengthen your understanding by solving one problem from each difficulty level:

- 🟢 **Easy:** [BFS Easy Practice Exercises](excercises/bfs-easy.md)
- 🟡 **Medium:** [BFS Medium Practice Exercises](excercises/bfs-medium.md)
- 🔴 **Hard:** [BFS Hard Practice Exercises](excercises/bfs-hard.md)

---

**Learning Outcome:** I can programmatically traverse a Binary Tree using BFS, understand how a Queue maintains the traversal order, and solve level-based tree problems independently.

**Next Session:** BFS traversal to solve common Binary Tree interview problems.
