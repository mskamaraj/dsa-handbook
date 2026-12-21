# Linked List – Cycle Detection Exercises (Medium)

[← Back to Linked List Course](../../README.md)

## 1. Find the Starting Node of a Cycle

**Difficulty:** Medium

**Problem Statement:** Given a linked list containing a cycle, return the node where the cycle begins.

**Input:**
```text
head = 10 → 20 → 30 → 40 → 50
           ↑                   |
           └───────────────────┘
```

**Output:**
```text
20
```

**Tasks:**
- Detect the cycle.
- Identify the node where the cycle starts.
- Return `null` if no cycle exists.

## 2. Find the Length of a Cycle Using Slow and Fast Pointers

**Difficulty:** Medium

**Problem Statement:** Given a linked list containing a cycle, calculate the number of nodes in the cycle using the meeting point of slow and fast pointers.

**Input:**
```text
head = 10 → 20 → 30 → 40 → 50
                 ↑              |
                 └──────────────┘
```

**Output:**
```text
3
```

**Tasks:**
- Detect the cycle using slow and fast pointers.
- Calculate the cycle length without using a HashSet.

## 3. Remove a Cycle from a Linked List

**Difficulty:** Medium

**Problem Statement:** Given a linked list containing a cycle, remove the cycle without losing any nodes. The resulting list must end with `null`.

**Input:**
```text
head = 10 → 20 → 30 → 40 → 50
           ↑                   |
           └───────────────────┘
```

**Output:**
```text
10 → 20 → 30 → 40 → 50 → null
```

**Tasks:**
- Detect the cycle.
- Identify the link that creates the cycle.
- Update the link to make the list linear.

## 4. Check Whether a Linked List Has a Cycle of Length K

**Difficulty:** Medium

**Problem Statement:** Given a linked list and an integer `k`, determine whether the cycle in the linked list contains exactly `k` nodes.

**Input:**
```text
head = 10 → 20 → 30 → 40 → 50
           ↑                   |
           └───────────────────┘

k = 4
```

**Output:**
```text
true
```

**Tasks:**
- Detect whether a cycle exists.
- Calculate its length.
- Compare the cycle length with `k`.

## 5. Find the Number of Nodes Before the Cycle

**Difficulty:** Medium

**Problem Statement:** Given a linked list containing a cycle, calculate the number of nodes from the head up to, but not including, the node where the cycle begins.

**Input:**
```text
head = 10 → 20 → 30 → 40 → 50
                 ↑              |
                 └──────────────┘
```

**Output:**
```text
2
```

**Tasks:**
- Detect the cycle.
- Find the starting node of the cycle.
- Count the nodes before the cycle begins.

## Completion Checklist

- [ ] Find the starting node of a cycle.
- [ ] Calculate cycle length using slow and fast pointers.
- [ ] Remove a cycle without losing nodes.
- [ ] Check whether a cycle has a given length.
- [ ] Count nodes before the cycle begins.
