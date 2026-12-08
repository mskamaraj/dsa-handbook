# Binary Tree – Fundamentals, Construction and Traversals

## 1. Introduction to Binary Tree

### What is a Binary Tree?

A Binary Tree is a hierarchical data structure in which each node can have at most two children:

- Left Child
- Right Child

A node can have zero, one or two children.

**Example:**

```text
             10
           /    \
         20      30
        / \        \
       40  50       60
```

### Key Characteristics

- Each node can have at most two children.
- The topmost node is called the Root.
- A node without children is called a Leaf Node.
- Each child can become the parent of another subtree.
- A Binary Tree does not necessarily follow any ordering rule.

## 2. Applications of Binary Trees

| Application | How Trees Are Used |
|---|---|
| Expression Trees | Represent mathematical expressions and evaluation order. |
| Decision Trees | Represent decisions and possible outcomes. |
| Binary Search Trees | Organize data for ordered searching. |
| Heaps | Support priority-based processing. |
| Huffman Trees | Support data compression. |

Note: These applications use different types of trees or tree-based structures. Not every application uses an ordinary Binary Tree.

## 3. Binary Tree Structure in Java

Before constructing a Binary Tree, let's understand how an individual node is represented.

### TreeNode Class

```java
class TreeNode {
    int data;
    TreeNode left;
    TreeNode right;

    TreeNode(int data) {
        this.data = data;
        this.left = null;
        this.right = null;
    }
}
```

### Understanding the Structure

| Field | Purpose |
|---|---|
| data | Stores the value of the node. |
| left | Reference to the left child. |
| right | Reference to the right child. |

Each TreeNode object stores its own value and references to its children.

## 4. Constructing a Binary Tree

Let's construct the following Binary Tree using Java.

```text
             10
           /    \
         20      30
        / \        \
       40  50       60
```

### Step 1: Create the Nodes

```java
TreeNode root = new TreeNode(10);

TreeNode node20 = new TreeNode(20);
TreeNode node30 = new TreeNode(30);
TreeNode node40 = new TreeNode(40);
TreeNode node50 = new TreeNode(50);
TreeNode node60 = new TreeNode(60);
```

### Step 2: Connect the Nodes

```java
root.left = node20;
root.right = node30;

node20.left = node40;
node20.right = node50;

node30.right = node60;
```

### Step 3: Understand the Result

- Node 10 is the root.
- Nodes 20 and 30 are children of 10.
- Nodes 40 and 50 are children of 20.
- Node 60 is the right child of 30.

**Important:** Constructing a Binary Tree means creating nodes and connecting them using left and right references.

## 5. Tree Traversal Techniques

Tree Traversal means visiting every node in a Tree in a specific order.

There are two major traversal approaches:

1. Depth-First Search (DFS)
2. Breadth-First Search (BFS)

### 5.1 Depth-First Search (DFS)

DFS explores a branch as deeply as possible before backtracking to explore another branch.

There are three commonly used DFS traversal techniques.

Consider this Binary Tree:

```text
             A
           /   \
          B     C
         / \   / \
        D   E F   G
```

#### A. Preorder Traversal

**Order: Root → Left → Right**

Steps:
1. Visit the root.
2. Traverse the left subtree.
3. Traverse the right subtree.

Output:

```text
A → B → D → E → C → F → G
```

#### B. Inorder Traversal

**Order: Left → Root → Right**

Steps:
1. Traverse the left subtree.
2. Visit the root.
3. Traverse the right subtree.

Output:

```text
D → B → E → A → F → C → G
```

#### C. Postorder Traversal

**Order: Left → Right → Root**

Steps:
1. Traverse the left subtree.
2. Traverse the right subtree.
3. Visit the root.

Output:

```text
D → E → B → F → G → C → A
```

### DFS Comparison

| Traversal | Visiting Order |
|---|---|
| Preorder | Root → Left → Right |
| Inorder | Left → Root → Right |
| Postorder | Left → Right → Root |

### 5.2 Breadth-First Search (BFS)

BFS explores nodes level by level, starting from the root.

It commonly uses a **Queue** to maintain the nodes waiting to be visited.

Example:

```text
             A
           /   \
          B     C
         / \   / \
        D   E F   G
```

**Level Order Traversal:**

```text
A → B → C → D → E → F → G
```

Steps:

1. Add the root to the Queue.
2. Remove the front node and visit it.
3. Add its left child to the Queue, if present.
4. Add its right child to the Queue, if present.
5. Repeat until the Queue is empty.

### DFS vs BFS

| DFS | BFS |
|---|---|
| Explores depth first. | Explores level by level. |
| Uses recursion or a Stack. | Uses a Queue. |
| Includes Preorder, Inorder and Postorder. | Commonly implemented as Level Order Traversal. |
| Useful for exploring paths and subtrees. | Useful for level-based processing. |

## 6. Searching in a Binary Tree

Searching means finding whether a particular value exists in a Tree.

Since an ordinary Binary Tree has no ordering rule, we may need to visit every node in the worst case.

Two approaches:

- DFS: Search using recursive traversal or an explicit Stack.
- BFS: Search using a Queue and level order traversal.

Both approaches have O(N) worst-case time complexity for N nodes.


## 7. Real-World Applications of Tree Traversals

Different traversal techniques solve different problems depending on the order in which we need to process nodes.

### 1. Preorder Traversal (Root → Left → Right)

1. **Backup Folder Structure:** Record a folder before its subfolders so the complete hierarchy can be recreated.
2. **Organization Hierarchy:** Export a manager before listing their reporting employees.
3. **Application Configuration:** Load parent configurations before processing nested configurations.

### 2. Inorder Traversal (Left → Root → Right)

1. **Product Price Listing:** Display products from lowest to highest price using a Binary Search Tree (BST).
2. **Student Roll Number Listing:** Retrieve student roll numbers in ascending order using a BST.
3. **File Version Listing:** Display file versions in ascending order using a BST.

### 3. Postorder Traversal (Left → Right → Root)

1. **Directory Size Calculation:** Calculate the total folder size after calculating the sizes of its subfolders.
2. **Application Shutdown:** Stop dependent services before shutting down the services they depend on.
3. **Expression Evaluation:** Evaluate inner mathematical operations before performing outer operations.

### 4. Breadth-First Search (BFS) – Level Order Traversal

1. **Organization Reporting:** Display employees level by level, starting from the CEO and moving through each management level.
2. **Social Network Connections:** Find direct connections first, followed by friends-of-friends.
3. **File System Search:** Find files or folders at a particular directory depth by exploring one level at a time.

### Think and Explore

Can you identify three more real-world applications for each traversal technique?

Consider software applications, operating systems, databases, automation testing, and Artificial Intelligence.

**Remember:**
- Preorder: Process the parent before its children.
- Inorder: Process the left subtree, parent, and right subtree.
- Postorder: Process children before the parent.
- BFS: Process all nodes at the current level before moving to the next level.

## 8. Exercises – Tree Construction and Traversals

For each exercise:

1. Draw the Tree.
2. Construct the Tree using Java.
3. Identify the Preorder traversal.
4. Identify the Inorder traversal.
5. Identify the Postorder traversal.
6. Identify the Level Order traversal.

**Try to derive the traversal sequences independently before checking your code.**

### Exercise 1 – Basic Binary Tree

Construct the following Binary Tree:

```text
             1
           /   \
          2     3
         / \   / \
        4   5 6   7
```

Questions:

1. Create all the TreeNode objects.
2. Connect the nodes to construct the Tree.
3. Identify the Preorder traversal.
4. Identify the Inorder traversal.
5. Identify the Postorder traversal.
6. Identify the Level Order traversal.

### Exercise 2 – Unbalanced Binary Tree

```text
             10
           /    \
          20     30
         /         \
        40          50
       /
      60
```

Questions:

1. Construct the Tree using Java.
2. Identify the Preorder traversal.
3. Identify the Inorder traversal.
4. Identify the Postorder traversal.
5. Identify the Level Order traversal.
6. Identify all leaf nodes.

### Exercise 3 – Different Child Combinations

```text
              15
            /    \
           10     25
          /      /  \
         8      20   30
          \          /
           9        28
```

Questions:

1. Construct the Tree using Java.
2. Identify the Preorder traversal.
3. Identify the Inorder traversal.
4. Identify the Postorder traversal.
5. Identify the Level Order traversal.
6. Identify the nodes that have only one child.

### Exercise 4 – Searching

Using Exercise 1:

1. Implement a DFS-based search.
2. Implement a BFS-based search.
3. Search for an existing value.
4. Search for a value that does not exist.
5. Compare the approaches.

## 9. Complexity Analysis

For a Binary Tree containing N nodes:

| Operation | Time Complexity |
|---|---|
| Constructing N manually connected nodes | O(N) |
| DFS traversal | O(N) |
| BFS traversal | O(N) |
| Searching using DFS | O(N) |
| Searching using BFS | O(N) |

### Space Complexity

- Recursive DFS uses call stack space proportional to the tree height.
- Iterative DFS uses additional Stack space.
- BFS uses a Queue that can hold up to the maximum width of the Tree.

## 10. Completion Checklist

- [ ] Understand Binary Tree fundamentals.
- [ ] Explain real-world applications.
- [ ] Implement the TreeNode class in Java.
- [ ] Construct a Binary Tree manually.
- [ ] Explain DFS and its three traversal techniques.
- [ ] Implement BFS using a Queue.
- [ ] Implement DFS and BFS searching.
- [ ] Solve the construction and traversal exercises.
- [ ] Analyze time and space complexity.

---

**Learning Outcome:** Independently construct a Binary Tree using Java, visualize its parent-child relationships, and implement traversal and searching techniques using DFS and BFS.
