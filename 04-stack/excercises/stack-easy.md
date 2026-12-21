# Stack - Easy Practice Exercises

## Level 1: Understand Stack Operations

### Exercise 1: Implement a Stack

**Difficulty:** Easy

**Problem:** Design a Stack that supports `push`, `pop`, `peek` and `isEmpty` operations.

**Input:**

```text
push(10)
push(20)
peek()
pop()
peek()
```

**Output:**

```text
20
20
10
```

**Task:**
- Implement the Stack using an array or list.
- Track the top element correctly.
- Handle pop and peek when the Stack is empty.
- Write the time and space complexity.

---

### Exercise 2: Reverse a String Using a Stack

**Difficulty:** Easy

**Problem:** Given a string, reverse it using a Stack.

**Input:**

```text
hello
```

**Output:**

```text
olleh
```

**Task:**
- Push each character onto the Stack.
- Build the reversed string by popping characters.
- Write the time and space complexity.

---

## Level 2: Matching and Basic Processing

### Exercise 3: Valid Parentheses

**Difficulty:** Easy

**Problem:** Given a string containing the characters `()`, `{}` and `[]`, determine whether the brackets are correctly matched and nested.

**Input:**

```text
{[()]}
```

**Output:**

```text
true
```

**Task:**
- Push every opening bracket onto the Stack.
- For each closing bracket, check whether it matches the top.
- Return false for an unmatched or incorrectly ordered bracket.
- Write the time and space complexity.

---

### Exercise 4: Remove Adjacent Duplicates

**Difficulty:** Easy

**Problem:** Given a string, repeatedly remove adjacent equal characters until no adjacent duplicates remain.

**Input:**

```text
abbaca
```

**Output:**

```text
ca
```

**Task:**
- Use a Stack to keep the processed characters.
- Compare each character with the top of the Stack.
- Remove the top when the characters are equal; otherwise, push the current character.
- Write the time and space complexity.

---

### Exercise 5: Implement a Stack Using Two Queues

**Difficulty:** Easy

**Problem:** Implement Stack operations using two Queues. Your implementation should support `push`, `pop`, `top` and `isEmpty`.

**Input:**

```text
push(1)
push(2)
top()
pop()
top()
```

**Output:**

```text
2
2
1
```

**Task:**
- Use only Queue operations to implement the Stack.
- Decide which operation should be made efficient: push or pop.
- Explain the time complexity of each operation.

---

## Practice Completion Checklist

- [ ] I can implement basic Stack operations.
- [ ] I can use a Stack to reverse a string.
- [ ] I can solve bracket-matching problems.
- [ ] I can process adjacent duplicates using a Stack.
- [ ] I can implement a Stack using Queues.
- [ ] I can analyse time and space complexity.
