# Pattern 3: Level-Based Processing (BFS)

## 1. Pattern

Level-Based Processing is used when a problem asks us to process or find information about nodes at each level of a tree. We use a Queue to visit nodes from left to right, one level at a time.

## 2. Solution: Level Order Traversal

**Problem:** Given the root of a Binary Tree, return the node values level by level from left to right.

Consider this example:

```text
          10
         /  \
        20   30
       / \    \
      40  50   60
```

**How do we process the levels?**

- Start by adding the root node `10` to the Queue.
- Process `10`, then add its children `20` and `30`.
- Process `20` and `30`, then add their children.
- Process the last level: `40`, `50`, and `60`.

**Output:**

```text
[[10], [20, 30], [40, 50, 60]]
```

**Java Solution:**

```java
public List<List<Integer>> levelOrder(Node root) {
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
            level.add(node.data);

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

**How does the solution work?**

1. Add the root node to the Queue.
2. Capture the Queue size to know how many nodes belong to the current level.
3. Process those nodes and add their children to the Queue.
4. Store the current level and repeat until the Queue is empty.

## 3. Exercises to Practice

1. **Average of Levels:** Find the average value of nodes at each level.
2. **Maximum Value per Level:** Find the maximum node value at each level.
3. **Right Side View:** Return the node values visible when the tree is viewed from the right.
4. **Minimum Depth:** Find the minimum number of nodes from the root to the nearest leaf.
5. **Zigzag Level Order:** Return the level order traversal with alternating left-to-right and right-to-left directions.

## 4. Solutions to Practice Exercises

### 4.1 Average of Levels

```java
public List<Double> averageOfLevels(Node root) {
    List<Double> result = new ArrayList<>();
    if (root == null) return result;

    Queue<Node> queue = new LinkedList<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int size = queue.size();
        long sum = 0;

        for (int i = 0; i < size; i++) {
            Node node = queue.poll();
            sum += node.data;

            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }

        result.add((double) sum / size);
    }

    return result;
}
```

### 4.2 Maximum Value per Level

```java
public List<Integer> largestValues(Node root) {
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;

    Queue<Node> queue = new LinkedList<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int size = queue.size();
        int max = Integer.MIN_VALUE;

        for (int i = 0; i < size; i++) {
            Node node = queue.poll();
            max = Math.max(max, node.data);

            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }

        result.add(max);
    }

    return result;
}
```

### 4.3 Right Side View

```java
public List<Integer> rightSideView(Node root) {
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;

    Queue<Node> queue = new LinkedList<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int size = queue.size();

        for (int i = 0; i < size; i++) {
            Node node = queue.poll();

            if (i == size - 1) {
                result.add(node.data);
            }

            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
    }

    return result;
}
```

### 4.4 Minimum Depth

```java
public int minDepth(Node root) {
    if (root == null) return 0;

    Queue<Node> queue = new LinkedList<>();
    queue.offer(root);
    int depth = 1;

    while (!queue.isEmpty()) {
        int size = queue.size();

        for (int i = 0; i < size; i++) {
            Node node = queue.poll();

            if (node.left == null && node.right == null) {
                return depth;
            }

            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }

        depth++;
    }

    return depth;
}
```

### 4.5 Zigzag Level Order

```java
public List<List<Integer>> zigzagLevelOrder(Node root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;

    Queue<Node> queue = new LinkedList<>();
    queue.offer(root);
    boolean leftToRight = true;

    while (!queue.isEmpty()) {
        int size = queue.size();
        LinkedList<Integer> level = new LinkedList<>();

        for (int i = 0; i < size; i++) {
            Node node = queue.poll();

            if (leftToRight) {
                level.addLast(node.data);
            } else {
                level.addFirst(node.data);
            }

            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }

        result.add(level);
        leftToRight = !leftToRight;
    }

    return result;
}
```
