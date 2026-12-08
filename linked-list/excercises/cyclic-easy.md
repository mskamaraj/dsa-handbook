# Linked List – Cycle Detection Exercises (Easy)

[← Back to Linked List Course](../../README.md)

## 1. Detect a Cycle Using HashSet

**Difficulty:** Easy

**Problem Statement:** Given the head of a singly linked list, determine whether the list contains a cycle. Use a HashSet to track visited nodes.

**Input:**
```text
head = 10 → 20 → 30 → 40
                 ↑         |
                 └─────────┘
```

**Output:**
```text
true
```

**Tasks:**
- Implement cycle detection using a HashSet.
- Return `true` if a node is visited more than once; otherwise, return `false`.

## 2. Detect a Cycle in a Linked List Without a Cycle

**Difficulty:** Easy

**Problem Statement:** Given a singly linked list that ends with `null`, determine whether it contains a cycle.

**Input:**
```text
head = 10 → 20 → 30 → 40 → null
```

**Output:**
```text
false
```

**Tasks:**
- Traverse the list and determine whether a cycle exists.
- Handle an empty list and a single-node list.

## 3. Detect a Self-Loop

**Difficulty:** Easy

**Problem Statement:** Given a linked list containing a single node, determine whether the node points to itself.

**Input:**
```text
head = 10
10.next = 10
```

**Output:**
```text
true
```

**Tasks:**
- Identify whether a single node forms a cycle.
- Handle a single node pointing to `null`.

## 4. Detect a Cycle Using Slow and Fast Pointers

**Difficulty:** Easy

**Problem Statement:** Given the head of a singly linked list, determine whether it contains a cycle using two pointers moving at different speeds.

**Input:**
```text
head = 10 → 20 → 30 → 40
           ↑              |
           └──────────────┘
```

**Output:**
```text
true
```

**Tasks:**
- Implement cycle detection using slow and fast pointers.
- Ensure the implementation handles lists without cycles.

## 5. Find the Length of a Circular Loop

**Difficulty:** Easy

**Problem Statement:** Given a linked list containing a cycle, calculate the number of nodes in the cycle.

**Input:**
```text
head = 10 → 20 → 30 → 40 → 50
           ↑                   |
           └───────────────────┘
```

**Output:**
```text
4
```

**Tasks:**
- Detect the cycle.
- Count the number of nodes in the cycle.
- Return `0` if no cycle exists.

## Completion Checklist

- [ ] Detect cycles using a HashSet.
- [ ] Handle lists without cycles.
- [ ] Identify a self-loop.
- [ ] Detect cycles using slow and fast pointers.
- [ ] Calculate the length of a cycle.
