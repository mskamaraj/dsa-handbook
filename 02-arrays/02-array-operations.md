# 02 – Array Operations

Arrays allow us to perform different operations such as accessing, traversing, inserting, deleting, searching and updating elements.

In this chapter, we will understand how each operation works and how it affects the Array.

## 1. Access – Retrieve an Element

Accessing an element means retrieving its value using its index.

### Example

```text
Index:    0     1     2     3     4
       +-----+-----+-----+-----+-----+
Array: |  10 |  20 |  30 |  40 |  50 |
       +-----+-----+-----+-----+-----+

Access array[2]

Output: 30
```

Since arrays support direct index-based access, we don't need to traverse the elements.

**Time Complexity:** O(1)

## 2. Traversal – Visit Every Element

Traversal means visiting each element in an Array, usually to read, process or display its value.

### Example

```text
Array = [10, 20, 30, 40, 50]

Traversal:

10 → 20 → 30 → 40 → 50
```

Each element is visited once.

### Java Example

```java
int[] numbers = {10, 20, 30, 40, 50};

for (int i = 0; i < numbers.length; i++) {
    System.out.println(numbers[i]);
}
```

**Time Complexity:** O(N)

## 3. Insertion – Add an Element

Insertion means adding a new element at a specified position.

When inserting into an existing fixed-size Array, elements may need to be shifted to create space.

### Example

Insert `25` at index `2`.

**Before Insertion:**

```text
Index:    0     1     2     3     4
       +-----+-----+-----+-----+-----+
Array: |  10 |  20 |  30 |  40 |  50 |
       +-----+-----+-----+-----+-----+
```

**After Insertion:**

```text
Index:    0     1     2     3     4     5
       +-----+-----+-----+-----+-----+-----+
Array: |  10 |  20 |  25 |  30 |  40 |  50 |
       +-----+-----+-----+-----+-----+-----+
```

The elements from index 2 onwards are shifted one position to the right.

**Time Complexity:**
- At the end, if space is available: O(1).
- At the beginning or middle: O(N).

Note: A traditional Java array has a fixed size. Insertion requires an available position or a new array to hold the additional element.

## 4. Deletion – Remove an Element

Deletion means removing an element from a specified position.

After deletion, the remaining elements are shifted to fill the empty position.

### Example

Delete the element at index `2`.

**Before Deletion:**

```text
Index:    0     1     2     3     4
       +-----+-----+-----+-----+-----+
Array: |  10 |  20 |  30 |  40 |  50 |
       +-----+-----+-----+-----+-----+
```

**After Deletion:**

```text
Index:    0     1     2     3
       +-----+-----+-----+-----+
Array: |  10 |  20 |  40 |  50 |
       +-----+-----+-----+-----+
```

The elements after index 2 are shifted one position to the left.

**Time Complexity:**
- Deleting the last element: O(1), assuming the logical size is maintained.
- Deleting from the beginning or middle: O(N).

## 5. Searching – Find an Element

Searching means finding whether a particular element exists in an Array and identifying its index.

For an unsorted Array, we can use Linear Search.

### Example

Find `40` in the following Array:

```text
Array = [10, 20, 30, 40, 50]

Search 40:

10 → 20 → 30 → 40

Output: Index 3
```

### Java Example

```java
int[] numbers = {10, 20, 30, 40, 50};
int target = 40;

int index = -1;

for (int i = 0; i < numbers.length; i++) {
    if (numbers[i] == target) {
        index = i;
        break;
    }
}

System.out.println(index);
```

**Time Complexity:**
- Best Case: O(1)
- Average Case: O(N)
- Worst Case: O(N)

For a sorted Array, Binary Search can find an element in O(log N) time.

## 6. Update – Modify an Element

Updating means replacing an existing element with a new value at a given index.

### Example

Update the element at index `2` from `30` to `35`.

**Before Update:**

```text
Index:    0     1     2     3     4
       +-----+-----+-----+-----+-----+
Array: |  10 |  20 |  30 |  40 |  50 |
       +-----+-----+-----+-----+-----+
```

**After Update:**

```text
Index:    0     1     2     3     4
       +-----+-----+-----+-----+-----+
Array: |  10 |  20 |  35 |  40 |  50 |
       +-----+-----+-----+-----+-----+
```

### Java Example

```java
int[] numbers = {10, 20, 30, 40, 50};

numbers[2] = 35;

System.out.println(numbers[2]); // 35
```

**Time Complexity:** O(1)

## 7. Array Operations – Complexity Summary

| Operation | Time Complexity | Explanation |
|---|---:|---|
| Access | O(1) | Direct access using index |
| Traversal | O(N) | Visits every element |
| Insertion at end | O(1)* | When space is available |
| Insertion at beginning | O(N) | Shifts existing elements |
| Insertion in middle | O(N) | Shifts subsequent elements |
| Deletion at end | O(1)* | Reduces logical size |
| Deletion at beginning | O(N) | Shifts remaining elements |
| Deletion in middle | O(N) | Shifts subsequent elements |
| Linear Search | O(N) | Checks elements sequentially |
| Binary Search | O(log N) | Requires sorted data |
| Update | O(1) | Replaces value using index |

*Insertion and deletion at the end assume an available array position and a separately maintained logical size. A standard Java array does not dynamically resize.*

## 8. Hands-on Thinking

Consider the following Array:

```text
numbers = [10, 20, 30, 40, 50]
```

Answer the following questions:

1. What is the value at index 3?
2. Insert 25 at index 2. What is the resulting Array?
3. Delete the element at index 1. What is the resulting Array?
4. Update the element at index 2 to 35.
5. Find the index of element 50 using Linear Search.
6. What is the time complexity of accessing an element?
7. Why does insertion at the beginning take O(N)?
8. When can Binary Search be applied to an Array?

## Completion Checklist

- [ ] Understand how to access array elements.
- [ ] Perform array traversal.
- [ ] Understand insertion and element shifting.
- [ ] Understand deletion and element shifting.
- [ ] Implement Linear Search.
- [ ] Understand Binary Search requirements.
- [ ] Update elements using indexes.
- [ ] Analyze the time complexity of array operations.

**Learning Outcome:** Understand how to perform fundamental array operations, trace element movement, and analyze their time complexity.

**Next Chapter:** Array Implementation – Explore how to create, initialize and manipulate arrays using Java.
