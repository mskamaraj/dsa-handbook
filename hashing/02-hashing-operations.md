# 02 – Hashing Operations

Hash-based data structures help us store, retrieve, and manage data efficiently. In this chapter, we will understand the common operations supported by a **HashSet** and a **HashTable**.

A **HashSet** stores unique elements, while a **HashTable** stores data as key-value pairs.

## 1. Insert – Add an Element or Entry

The Insert operation adds an element to a HashSet or a key-value pair to a HashTable.

### HashSet Example

Start with an empty HashSet and perform:

1. `insert(10)`
2. `insert(20)`
3. `insert(30)`

After these operations:

```text
HashSet = {10, 20, 30}
```

Adding an element that already exists does not create a duplicate.

```text
Insert(20)

HashSet = {10, 20, 30}
```

### HashTable Example

Insert an employee ID with the corresponding employee name:

```text
Insert(101, "Ravi")

HashTable:
101 → Ravi
```

The key is used to locate the associated value.

**Time Complexity:** O(1) on average.

## 2. Search / Lookup – Find an Element or Value

Search checks whether an element exists in a HashSet. Lookup retrieves the value associated with a key in a HashTable.

### HashSet Example

```text
HashSet = {10, 20, 30, 40}

Search(30) → Found
Search(50) → Not Found
```

### HashTable Example

```text
HashTable:
101 → Ravi
102 → Priya
103 → Arun

Lookup(102) → Priya
```

**Time Complexity:** O(1) on average.

## 3. Delete – Remove an Element or Entry

The Delete operation removes an element from a HashSet or a key-value entry from a HashTable.

### HashSet Example

```text
Before:
HashSet = {10, 20, 30, 40}

Delete(20)

After:
HashSet = {10, 30, 40}
```

### HashTable Example

```text
Before:
101 → Ravi
102 → Priya
103 → Arun

Delete(102)

After:
101 → Ravi
103 → Arun
```

**Time Complexity:** O(1) on average.

## 4. Update – Change a Value

A HashTable allows us to update the value associated with an existing key.

### Example

```text
Before:
101 → Ravi

Update(101, "Raj")

After:
101 → Raj
```

The key remains the same, while the associated value changes.

A HashSet does not store key-value pairs. To change an element, remove the existing element and insert the new one.

**Time Complexity:** O(1) on average when the key is already known.

## 5. Common Set Operations

Sets support operations that help us compare and combine collections.

| Operation | Description | Example |
|---|---|---|
| Union | Combines elements from both Sets | `{1, 2} ∪ {2, 3} = {1, 2, 3}` |
| Intersection | Returns elements common to both Sets | `{1, 2} ∩ {2, 3} = {2}` |
| Difference | Returns elements in the first Set but not the second | `{1, 2} - {2, 3} = {1}` |

These are Set operations. A particular HashSet library may provide built-in methods for them, or they can be implemented using basic Set operations.

## 6. Handling Duplicate Elements

One important feature of a Set is that it stores only unique elements.

### Example

Input:

```text
[10, 20, 30, 20, 40, 10]
```

Insert each element into a HashSet:

```text
HashSet = {10, 20, 30, 40}
```

Duplicate values are not added again.

This makes a HashSet useful for removing duplicates and checking whether an element has already been encountered.

## 7. Time Complexity Summary

Hash-based operations are O(1) on average. Collisions can increase the time required.

| Operation | Average Case | Worst Case |
|---|---:|---:|
| Insert | O(1) | O(N) |
| Search / Lookup | O(1) | O(N) |
| Delete | O(1) | O(N) |
| Update | O(1) | O(N) |

**Note:** The worst-case complexity depends on the HashTable implementation and its collision-handling strategy.

## 8. Hands-on Thinking

Consider the following operations on a HashSet:

```text
Insert(5)
Insert(15)
Insert(25)
Insert(15)
Delete(5)
Search(25)
Insert(35)
```

Answer these questions:

1. Which elements are present after all operations?
2. Does inserting 15 twice create a duplicate?
3. What is the result of Search(25)?
4. What happens if you delete an element that does not exist?

Now consider the following operations on a HashTable:

```text
Insert(101, "Ravi")
Insert(102, "Priya")
Update(101, "Raj")
Lookup(102)
Delete(101)
```

5. What value is returned by Lookup(102)?
6. What value is associated with key 101 before deletion?
7. Which entries remain after Delete(101)?

## Completion Checklist

- [ ] Understand how to insert elements into a HashSet.
- [ ] Understand how to insert key-value pairs into a HashTable.
- [ ] Search for elements and look up values using keys.
- [ ] Delete elements and entries.
- [ ] Update values associated with keys.
- [ ] Explain Union, Intersection, and Difference.
- [ ] Use a HashSet to identify and remove duplicates.
- [ ] Understand the average and worst-case time complexity.

**Learning Outcome:** Understand common operations on HashSets and HashTables, and identify when each structure is useful.

**Next Chapter:** Hash Functions and Collision Handling – Understand how keys are mapped to storage locations and how collisions are handled.
