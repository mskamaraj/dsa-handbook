# Tree Traversal using Recursion– Understanding DFS

## 1. Understanding the Tree Traversal Approach

In the previous chapter, we learned how to traverse a binary tree using Depth-First Search (DFS).

To achieve DFS traversal iteratively, we used two important operations:

1. **Iteration:** We used a `while` loop to move towards the leftmost node by repeatedly following the left child.
2. **Stack:** We used a Stack to remember previously visited nodes. Once we reached the leftmost node, we popped nodes from the Stack to return to previous nodes and explore their right subtrees.

Consider the following binary tree:

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

The fundamental movement of DFS traversal is:

**Go Left → Return to Previous Node → Explore Right**

This navigation mechanism is common to all three DFS traversal techniques. However, the position at which we process the current node changes.

| Traversal | When do we process the node? | Traversal order |
|---|---|---|
| Preorder | At the beginning, when visiting the node | Root → Left → Right |
| Inorder | When picking the node from the Stack after completing its left subtree | Left → Root → Right |
| Postorder | After completing both subtrees, using the last-visited-node approach in iterative traversal | Left → Right → Root |

In this lesson, we will understand how recursion achieves the same navigation without explicitly managing a Stack.

We will first use a simple recursive function to reach the leftmost node. Then, we will understand how the recursive call stack automatically brings us back to the previous node, allowing us to explore the right subtree.

Finally, we will apply this understanding to Preorder, Inorder and Postorder traversal.

**Our goal:** Understand the common DFS navigation mechanism and how changing the position of the processing operation produces three different traversal orders.


## Step 1 – Reach the Leftmost Node

Let's start with a simple problem:

**How do we reach the leftmost node starting from the root?**

We can repeatedly follow the left child until there are no more left children.

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

### Iterative approach – Using a while loop

```java
void traverseLeft(Node node) {
    while (node != null) {
        System.out.println(node.value);
        node = node.left;
    }
}
```

Here is how the loop works:

- Start at node 10.
- Move to its left child, 20.
- Move to its left child, 40.
- Node 40 has no left child, so the loop terminates.

Execution:

```text
10 → 20 → 40
```

### Recursive approach – Using function calls

Can we achieve the same movement without using a while loop?

```java
void traverseLeft(Node node) {
    if (node == null) {
        return;
    }
    System.out.println(node.value);
    traverseLeft(node.left);
}
```

Execution:

```text
traverseLeft(10)
       |
       └── traverseLeft(20)
                    |
                    └── traverseLeft(40)
                                 |
                                 └── traverseLeft(null)
```

Each recursive call moves one level down the tree.

When the function receives null, the base condition is satisfied and the function returns.

**Key takeaway:** A while loop repeatedly executes the same logic. Recursion achieves the same repetition by calling the function again with a smaller part of the problem.

Both approaches reach the leftmost node.

## Step 2 – How Do We Return to the Previous Node?

In Step1, we have successfully reached node 40. Now consider the next requirement:

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

**How do we return to node 20 and then to node 10?**

This is where we need to understand how iterative and recursive execution differ.

### Iterative approach – We need to remember previous nodes

When using a while loop, the variable `node` keeps changing.

After reaching node 40, we no longer have a reference to node 20 or node 10 through that variable.

We need to remember the previous nodes before moving further.

One way to achieve this is by using a Stack.

```java
void traverseLeftAndReturn(Node root) {
    Stack<Node> stack = new Stack<>();

    Node current = root;

    // Move towards the leftmost node.
    while (current != null) {
        stack.push(current);
        current = current.left;
    }

    // Return to the previous nodes.
    while (!stack.isEmpty()) {
        Node previous = stack.pop();
        System.out.println(previous.value);
    }
}
```

Let's understand the Stack:

| Operation | Stack (top to bottom) |
|---|---|
| Push 10 | 10 |
| Push 20 | 20, 10 |
| Push 40 | 40, 20, 10 |
| Pop | 20, 10 |
| Pop | 10 |
| Pop | Empty |

The Stack remembers the nodes we visited while moving towards the leftmost node.

When we pop a node, we get the previous node in reverse order.

Return sequence:

```text
40 → 20 → 10
```

### Recursive approach – The runtime call stack remembers previous nodes

Now look at our recursive implementation again:

```java
void traverseLeft(Node node) {
    if (node == null) {
        return;
    }
    System.out.println(node.value);
    traverseLeft(node.left);
    System.out.println(node.value);
}
```

When `traverseLeft(null)` returns, execution resumes in the previous function invocation.

The return sequence is:

```text
traverseLeft(null) returns
          |
          ↓
traverseLeft(40) resumes
          |
          ↓
traverseLeft(20) resumes
          |
          ↓
traverseLeft(10) resumes
```

**Why does this happen?**

Every function invocation maintains its own execution context.

The runtime call stack remembers:

- The node reference belonging to that invocation.
- The position where execution should resume after the recursive call completes.

We don't have to explicitly push or pop nodes. The runtime manages the function call stack for us.

### Compare both approaches

| Iterative | Recursive |
|---|---|
| We explicitly create a Stack. | Runtime maintains the call stack. |
| We push previous nodes. | Each function invocation retains its own context. |
| We pop to return to previous nodes. | Execution automatically resumes in the caller. |
| We manage the Stack ourselves. | Runtime manages the call stack. |

**Important concept:** Recursion does not eliminate the Stack. It uses the runtime call stack automatically, whereas iterative traversal requires us to manage an explicit Stack when we need to remember previous nodes.

## Step 3 – Explore the Right Subtree

Now we understand two important things:

1. How to move towards the leftmost node.
2. How to return to the previous node.

Let's introduce the next question:

**We have returned to node 20. Its left subtree is completed. What should we explore next?**

We should explore its right child, node 50.

After completing the subtree rooted at 20, we return to node 10 and explore its right subtree.

### Recursive implementation

```java
void traverse(Node node) {
    if (node == null) {
        return;
    }
    traverse(node.left);

    // Execution resumes here after the left subtree completes.

    traverse(node.right);
}
```

### Understand the navigation

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

Execution:

1. Start at node 10.
2. Move left to node 20.
3. Move left to node 40.
4. Return to node 20.
5. Explore its right child, node 50.
6. Return to node 10.
7. Explore its right child, node 30.
8. Repeat the same process for nodes 60 and 70.

The complete movement is:

```text
Explore left subtree of 10
    Explore left subtree of 20
        Visit 40
    Return to 20
        Explore right subtree of 20
            Visit 50
Return to 10
    Explore right subtree of 10
        Explore left subtree of 30
            Visit 60
        Return to 30
            Explore right subtree of 30
                Visit 70
```

The same process is applied at every node.

**Core navigation: Explore Left → Return to Current Node → Explore Right.**

This is the foundation of recursive DFS traversal.

## 2. Understanding the Three DFS Traversals

We now understand how to navigate through the tree.

But there is one more question:

**At what point should we process or visit the current node?**

We can process the current node at three different positions:

1. Before exploring the left subtree.
2. After exploring the left subtree.
3. After exploring both subtrees.

These positions give us Preorder, Inorder and Postorder traversal.

---

## 2.1 Preorder Traversal – Root, Left, Right

In Preorder traversal, we process the current node first, then explore its left subtree, followed by its right subtree.

### Traversal diagram

```text
             10 (1)
           /        \
       20 (2)       30 (5)
       /   \        /    \
   40 (3) 50 (4) 60 (6) 70 (7)
```

The numbers indicate the order in which nodes are visited.

**Traversal sequence:**

```text
10 → 20 → 40 → 50 → 30 → 60 → 70
```

### Iterative approach – Using a Stack

We can use an explicit Stack to maintain the nodes that are yet to be explored.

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
We visit the current node immediately, before moving to its left child. Once the left subtree is completed, we return to the previous node using the Stack and explore its right subtree.

### Recursive approach – Using function calls

```java
void preorder(Node node) {
    if (node == null) {
        return;
    }

    System.out.println(node.value); // Process current node

    preorder(node.left);

    preorder(node.right);
}
```

The current node is processed immediately when its function invocation starts.

**Understand the placement:** Processing happens before exploring either child.

---

## 2.2 Inorder Traversal – Left, Root, Right

In Inorder traversal, we first explore the left subtree, then process the current node, and finally explore the right subtree.

### Traversal diagram

```text
             10 (4)
           /        \
       20 (2)       30 (6)
       /   \        /    \
   40 (1) 50 (3) 60 (5) 70 (7)
```

The numbers indicate the order in which nodes are visited.

**Traversal sequence:**

```text
40 → 20 → 50 → 10 → 60 → 30 → 70
```

### Iterative approach – Using a Stack

We use a Stack to remember the ancestors while moving towards the leftmost node.

```java
void inorderIterative(Node root) {
    Stack<Node> stack = new Stack<>();
    Node current = root;

    while (current != null || !stack.isEmpty()) {

        // Keep moving towards the leftmost node.
        while (current != null) {
            stack.push(current);
            current = current.left;
        }

        // Return to the previous node.
        current = stack.pop();

        System.out.println(current.value);

        // Explore its right subtree.
        current = current.right;
    }
}
```

Understand the execution:

1. Push nodes while moving towards the left.
2. When no more left child exists, pop the previous node.
3. Process that node.
4. Move towards its right child.
5. Repeat.

This is the iterative equivalent of the recursive return journey.

### Recursive approach – Using function calls

```java
void inorder(Node node) {
    if (node == null) {
        return;
    }

    inorder(node.left);

    System.out.println(node.value); // Process current node

    inorder(node.right);
}
```

After the left recursive call completes, execution resumes at the current node.

This is where we process the node before exploring its right subtree.

**Understand the placement:** Processing happens between the left and right recursive calls.

---

## 2.3 Postorder Traversal – Left, Right, Root

In Postorder traversal, we explore both the left and right subtrees before processing the current node.

### Traversal diagram

```text
             10 (7)
           /        \
       20 (3)       30 (6)
       /   \        /    \
   40 (1) 50 (2) 60 (4) 70 (5)
```

The numbers indicate the order in which nodes are visited.

**Traversal sequence:**

```text
40 → 50 → 20 → 60 → 70 → 30 → 10
```

### Iterative approach - Using a Stack

One common iterative implementation uses two Stacks.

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

The first Stack collects nodes in a reversed traversal order. The second Stack reverses that order to produce Left → Right → Root.

### Recursive approach – Using function calls

```java
void postorder(Node node) {
    if (node == null) {
        return;
    }

    postorder(node.left);

    postorder(node.right);

    System.out.println(node.value); // Process current node
}
```

The current node is processed only after both recursive calls complete.

**Understand the placement:** Processing happens after exploring both subtrees.

---

## 3. Compare the Three DFS Traversals

The navigation mechanism remains the same. Only the position of the processing statement changes.

| Traversal | Processing position | Order |
|---|---|---|
| Preorder | Before recursive calls | Root → Left → Right |
| Inorder | Between recursive calls | Left → Root → Right |
| Postorder | After recursive calls | Left → Right → Root |

### Compare the recursive implementations

```java
// Preorder
process(node);
preorder(node.left);
preorder(node.right);

// Inorder
inorder(node.left);
process(node);
inorder(node.right);

// Postorder
postorder(node.left);
postorder(node.right);
process(node);
```

All three implementations use the same recursive navigation structure.

**The only difference is when we process the current node.**

## 4. Recursive vs Iterative Traversal

| Traversal | Recursive approach | Iterative approach |
|---|---|---|
| Preorder | Runtime call stack | One explicit Stack |
| Inorder | Runtime call stack | One explicit Stack |
| Postorder | Runtime call stack | One explicit Stack |

The key difference:

- Recursive traversal uses the runtime call stack.
- Iterative traversal uses an explicitly maintained Stack.
- Both approaches can achieve the same traversal order.

## 5. Time and Space Complexity

Let N represent the total number of nodes and H represent the height of the tree.

| Traversal | Time | Auxiliary space |
|---|---|---|
| Recursive DFS | O(N) | O(H) |
| Iterative Preorder | O(N) | O(H) |
| Iterative Inorder | O(N) | O(H) |
| Iterative Postorder | O(N) | O(N) |

Every node is processed once, so the time complexity is O(N).

For recursive DFS, the maximum call-stack depth is proportional to the tree height, so auxiliary space is O(H).

For iterative DFS, space usage depends on the number of nodes stored in the explicit Stack.

## 6. Hands-on Practice

### Exercise 1 – Reach the Leftmost Node

Given the example tree:

- Trace the iterative approach using a while loop.
- Trace the recursive approach using function calls.
- Identify when the base condition is reached.

### Exercise 2 – Understand the Return Journey

- Trace the recursive calls from root to leftmost node.
- Trace how execution returns to the previous function invocation.
- Explain how the runtime call stack remembers the previous node.
- Compare this with the explicit Stack used in iteration.

### Exercise 3 – Predict Traversal Output

Without executing the code, determine the output for:

- Preorder traversal.
- Inorder traversal.
- Postorder traversal.

### Exercise 4 – Compare Implementations

- Trace the iterative Inorder implementation.
- Trace the recursive Inorder implementation.
- Identify how the explicit Stack replaces the runtime call stack.

### Exercise 5 – Implement Independently

Implement all three DFS traversals using both recursive and iterative approaches.

## 7. Completion Checklist

- [ ] I can reach the leftmost node using a while loop.
- [ ] I can achieve the same movement using recursion.
- [ ] I understand why iteration requires an explicit Stack to remember previous nodes.
- [ ] I understand how recursion automatically returns to the previous function invocation.
- [ ] I can explain how the right subtree is explored.
- [ ] I can trace Preorder traversal.
- [ ] I can trace Inorder traversal.
- [ ] I can trace Postorder traversal.
- [ ] I can implement all three recursive traversals.
- [ ] I can implement all three iterative traversals.
- [ ] I understand the difference between the runtime call stack and an explicit Stack.
- [ ] I can analyse traversal time and space complexity.

## 8. DFS Practice Problems

Strengthen your understanding by solving one problem from each difficulty level:

- 🟢 **Easy:** [DFS Easy Practice Exercises](excercises/dfs-easy.md)
- 🟡 **Medium:** [DFS Medium Practice Exercises](excercises/dfs-medium.md)
- 🔴 **Hard:** [DFS Hard Practice Exercises](excercises/dfs-hard.md)

## Learning Goal

Develop the ability to understand recursive tree navigation, trace the execution of DFS traversals, compare recursive and iterative approaches, and independently implement Preorder, Inorder and Postorder traversal.

**Remember:** The goal is not to memorize six different implementations. Understand the common movement — Left, Return, Right — and how changing the position of the processing operation produces different traversal orders.
