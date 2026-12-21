# 02 – Hashing Operations

Hash-based data structures help us store, retrieve, and manage data efficiently. In this chapter, we will understand common operations in **HashSet** and **HashMap/Dictionary**.

A **HashSet** stores unique elements, while a **HashMap/Dictionary** stores data as key-value pairs.

## 1. Insert – Add an Element or Entry

The Insert operation adds an element to a HashSet or a key-value pair to a HashMap/Dictionary.

### HashSet Example

Start with an empty HashSet and perform:

1. Add 10
2. Add 20
3. Add 30

```java
Set<Integer> numbers = new HashSet<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);
numbers.add(20);

System.out.println(numbers);
```

Output (order may vary):

```text
[10, 20, 30]
```

Adding an element that already exists does not create a duplicate.

### HashMap Example

Insert an employee ID with the corresponding employee name:

```java
Map<Integer, String> employees = new HashMap<>();

employees.put(101, "Ravi");
employees.put(102, "Priya");
employees.put(103, "Arun");
```

The key is used to locate the associated value.

**Time Complexity:** O(1) on average.

## 2. Search / Lookup – Find an Element or Value

Search checks whether an element exists in a HashSet. Lookup retrieves the value associated with a key in a HashMap.

### HashSet Example

```java
Set<Integer> numbers = new HashSet<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);

System.out.println(numbers.contains(30)); // true
System.out.println(numbers.contains(50)); // false
```

### HashMap Example

```java
Map<Integer, String> employees = new HashMap<>();

employees.put(101, "Ravi");
employees.put(102, "Priya");
employees.put(103, "Arun");

System.out.println(employees.get(102)); // Priya
System.out.println(employees.containsKey(105)); // false
```

- `contains()` checks whether an element exists in a HashSet.
- `get()` retrieves a value using a key.
- `containsKey()` checks whether a key exists in a HashMap.

**Time Complexity:** O(1) on average.

## 3. Delete – Remove an Element or Entry

The Delete operation removes an element from a HashSet or a key-value entry from a HashMap.

### HashSet Example

```java
Set<Integer> numbers = new HashSet<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);

numbers.remove(20);

System.out.println(numbers); // [10, 30]
```

### HashMap Example

```java
Map<Integer, String> employees = new HashMap<>();

employees.put(101, "Ravi");
employees.put(102, "Priya");
employees.put(103, "Arun");

employees.remove(102);
```

After deletion:

```text
101 → Ravi
103 → Arun
```

**Time Complexity:** O(1) on average.

## 4. Update – Change a Value

A HashMap allows us to update the value associated with an existing key.

### Example

```java
Map<Integer, String> employees = new HashMap<>();

employees.put(101, "Ravi");

// Update employee name
employees.put(101, "Raj");

System.out.println(employees.get(101)); // Raj
```

The key remains the same, while the associated value changes.

A HashSet does not store key-value pairs. To change an element, remove the existing element and insert the new one.

**Time Complexity:** O(1) on average.

## 5. Common Set Operations

Sets support operations that help us compare and combine collections.

| Operation | Description | Example |
|---|---|---|
| Union | Combines elements from both Sets | `{1, 2} ∪ {2, 3} = {1, 2, 3}` |
| Intersection | Returns elements common to both Sets | `{1, 2} ∩ {2, 3} = {2}` |
| Difference | Returns elements in the first Set but not the second | `{1, 2} - {2, 3} = {1}` |

### Java Example

```java
Set<Integer> set1 = new HashSet<>(Arrays.asList(1, 2, 3));
Set<Integer> set2 = new HashSet<>(Arrays.asList(2, 3, 4));

// Union
Set<Integer> union = new HashSet<>(set1);
union.addAll(set2);

// Intersection
Set<Integer> intersection = new HashSet<>(set1);
intersection.retainAll(set2);

// Difference
Set<Integer> difference = new HashSet<>(set1);
difference.removeAll(set2);

System.out.println(union);        // [1, 2, 3, 4]
System.out.println(intersection); // [2, 3]
System.out.println(difference);   // [1]
```

Note: The order of elements in a HashSet is not guaranteed.

## 6. Handling Duplicate Elements

One important feature of a Set is that it stores only unique elements.

### Example

Input:

```text
[10, 20, 30, 20, 40, 10]
```

Insert each element into a HashSet:

```java
int[] numbers = {10, 20, 30, 20, 40, 10};

Set<Integer> uniqueNumbers = new HashSet<>();

for (int number : numbers) {
    uniqueNumbers.add(number);
}

System.out.println(uniqueNumbers);
```

Output (order may vary):

```text
[10, 20, 30, 40]
```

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

```java
Set<Integer> numbers = new HashSet<>();

numbers.add(5);
numbers.add(15);
numbers.add(25);
numbers.add(15);

numbers.remove(5);

System.out.println(numbers.contains(25));

numbers.add(35);
```

Answer these questions:

1. Which elements are present after all operations?
2. Does inserting 15 twice create a duplicate?
3. What is the result of `contains(25)`?
4. What happens if you remove an element that does not exist?

Now consider the following operations on a HashMap:

```java
Map<Integer, String> employees = new HashMap<>();

employees.put(101, "Ravi");
employees.put(102, "Priya");

employees.put(101, "Raj");

System.out.println(employees.get(102));

employees.remove(101);
```

5. What value is returned by `get(102)`?
6. What value is associated with key 101 before deletion?
7. Which entries remain after `remove(101)`?

## Completion Checklist

- [ ] Understand how to insert elements into a HashSet.
- [ ] Understand how to insert key-value pairs into a HashMap.
- [ ] Search for elements and retrieve values using keys.
- [ ] Delete elements and entries.
- [ ] Update values associated with keys.
- [ ] Explain Union, Intersection, and Difference.
- [ ] Use a HashSet to identify and remove duplicates.
- [ ] Understand the average and worst-case time complexity.
- [ ] Identify the appropriate Java API for common Hashing operations.

**Learning Outcome:** Understand common HashSet and HashMap operations, use their Java APIs, and identify when each structure is useful.

**Next Chapter:** Hash Functions and Collision Handling – Understand how keys are mapped to storage locations and how collisions are handled.
