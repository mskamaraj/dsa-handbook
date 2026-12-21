# Linked List – Cycle Detection Exercises (Hard)

[← Back to Linked List Course](../../README.md)

## 1. Find the Intersection of Two Cyclic Linked Lists

**Difficulty:** Hard

**Problem Statement:** Given two linked lists that both contain cycles, determine whether they share any common node. If they do, return the first common node reachable from both lists.

**Input:**
```text
List 1: 10 → 20 → 30 → 40
                  ↑       |
                  └───────┘

List 2: 15 → 25 → 30
```

**Output:**
```text
30
```

**Tasks:**
- Detect cycles in both lists.
- Determine whether the lists share a common node.
- Return the first common node or `null`.

## 2. Determine Whether Two Cyclic Lists Share the Same Cycle

**Difficulty:** Hard

**Problem Statement:** Given two linked lists that contain cycles, determine whether both lists enter the same cycle, even if their cycle starting nodes are different.

**Input:**
```text
List 1: 10 → 20 → 30 → 40
                  ↑       |
                  └───────┘

List 2: 15 → 25 → 40
```

**Output:**
```text
true
```

**Tasks:**
- Detect the cycle in each list.
- Identify their respective cycle starting nodes.
- Determine whether both cycles belong to the same circular structure.

## 3. Find the First Common Node in Two Linked Lists with Different Cycle Entry Points

**Difficulty:** Hard

**Problem Statement:** Two linked lists share a common cycle but enter it at different nodes. Find the first common node reachable from both list heads. If the lists share a cycle but have different entry points, return the cycle entry point of the first list.

**Input:**
```text
List 1: 10 → 20 → 30 → 40 → 50
                  ↑         |
                  └─────────┘

List 2: 15 → 40
```

**Output:**
```text
40
```

**Tasks:**
- Identify the cycle entry point of each list.
- Determine whether both lists share the same cycle.
- Find the required common node.

## 4. Find the Distance Between Two Nodes in a Cycle

**Difficulty:** Hard

**Problem Statement:** Given a cyclic linked list and two node references that belong to its cycle, calculate the number of forward links required to travel from the first node to the second node.

**Input:**
```text
Cycle: 20 → 30 → 40 → 50
        ↑               |
        └───────────────┘

Start = 30
Target = 50
```

**Output:**
```text
2
```

**Tasks:**
- Confirm that both nodes belong to the cycle.
- Traverse the cycle from the start node.
- Calculate the forward distance to the target node.

## 5. Identify Whether a Linked List Has a Self-Loop or a Longer Cycle

**Difficulty:** Hard

**Problem Statement:** Given a linked list, determine whether its cycle is a self-loop or a cycle involving multiple nodes.

A self-loop occurs when a node points to itself.

**Input 1:**
```text
10 → 20 → 30
     ↑     |
     └─────┘
```

**Output 1:**
```text
Longer Cycle
```

**Input 2:**
```text
10 → 20 → 30
          ↑
          └──
```

**Output 2:**
```text
Self-Loop
```

**Tasks:**
- Detect whether a cycle exists.
- Find the cycle length.
- Classify the cycle as a self-loop or a longer cycle.

## Completion Checklist

- [ ] Find intersections between cyclic linked lists.
- [ ] Determine whether two lists share the same cycle.
- [ ] Handle different cycle entry points.
- [ ] Calculate distances between nodes in a cycle.
- [ ] Distinguish self-loops from longer cycles.
