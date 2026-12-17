# Queue - Easy Practice Exercises

## Level 1: Understand Queue Operations

### Exercise 1: Implement a Queue

**Difficulty:** Easy

**Problem:** Design a Queue that supports `enqueue`, `dequeue`, `peek` and `isEmpty` operations.

**Input:**

```text
enqueue(10)
enqueue(20)
peek()
dequeue()
peek()
```

**Output:**

```text
10
10
20
```

**Task:**
- Implement the Queue using an array or Linked List.
- Track Front and Rear correctly.
- Handle Dequeue and Peek when the Queue is empty.
- Write the time and space complexity.

---

### Exercise 2: Reverse a Queue

**Difficulty:** Easy

**Problem:** Given a Queue of integers, reverse the order of its elements.

**Input:**

```text
[10, 20, 30, 40, 50]
```

**Output:**

```text
[50, 40, 30, 20, 10]
```

**Task:**
- Use a Stack to help reverse the Queue.
- Preserve all elements.
- Write the time and space complexity.

---

## Level 2: Apply Basic Queue Processing

### Exercise 3: Generate Binary Numbers from 1 to N

**Difficulty:** Easy

**Problem:** Given a positive integer N, generate the binary representation of every number from 1 to N in ascending order using a Queue.

**Input:**

```text
5
```

**Output:**

```text
["1", "10", "11", "100", "101"]
```

**Task:**
- Start by inserting the string `"1"` into the Queue.
- Remove the Front string and add its next two binary strings by appending `"0"` and `"1"`.
- Repeat until N binary numbers are generated.
- Write the time and space complexity.

---

### Exercise 4: Number of Recent Calls

**Difficulty:** Easy

**Problem:** Implement a request counter that receives timestamps in increasing order. For each new timestamp `t`, return the number of requests received in the inclusive time range `[t - 3000, t]`.

**Input:**

```text
ping(1)
ping(100)
ping(3001)
ping(3002)
```

**Output:**

```text
1
2
3
3
```

**Task:**
- Store request timestamps in a Queue.
- Add the current timestamp.
- Remove timestamps that are earlier than `t - 3000`.
- Return the current Queue size.
- Write the time and space complexity.

---

## Practice Completion Checklist

- [ ] I can implement basic Queue operations.
- [ ] I can track Front and Rear.
- [ ] I can reverse a Queue using an auxiliary data structure.
- [ ] I can generate sequences using a Queue.
- [ ] I can process time-based requests using a Queue.
- [ ] I can analyze time and space complexity.
