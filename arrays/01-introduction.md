# 01 – Introduction to Arrays

Arrays are one of the fundamental data structures used to store and organize multiple elements of the same type.

They provide a simple way to access and manipulate data using indexes.

## 1. What Is an Array?

An Array is a collection of elements stored in contiguous memory locations. Each element can be accessed using its index.

Consider an example of storing the marks of five students.

```text
Marks = [85, 90, 75, 80, 95]
```

Instead of creating five separate variables, we can store all the values in a single Array.

### Array Representation

```text
Index:    0     1     2     3     4
       +-----+-----+-----+-----+-----+
Array: |  85 |  90 |  75 |  80 |  95 |
       +-----+-----+-----+-----+-----+
```

Each element has an index, starting from `0`.

For example:
- `marks[0]` → 85
- `marks[2]` → 75
- `marks[4]` → 95

## 2. How Are Arrays Stored in Memory?

Array elements are stored in contiguous memory locations.

This means elements are placed next to each other in memory.

Consider an integer Array where each element occupies 4 bytes.

```text
Index       Value       Memory Address

  0           10        1000 - 1003
  1           20        1004 - 1007
  2           30        1008 - 1011
  3           40        1012 - 1015
  4           50        1016 - 1019
```

Because elements are stored contiguously, the memory address of any element can be calculated directly.

**Address Calculation:**

`Address = Base Address + (Index × Element Size)`

Example:

- Base Address = 1000
- Index = 3
- Element Size = 4 bytes

`Address = 1000 + (3 × 4) = 1012`

This is why accessing an element using its index takes **O(1) time**.

## 3. Characteristics of Arrays

Arrays have the following characteristics:

| Characteristic | Description |
|---|---|
| Fixed Size | Traditional arrays have a fixed size once created. |
| Indexed Access | Elements can be accessed directly using their index. |
| Contiguous Memory | Elements are stored in consecutive memory locations. |
| Same Data Type | Elements in a conventional array have the same data type. |
| Ordered Collection | Elements maintain their positional order. |
| Duplicate Values | Arrays allow duplicate elements. |

## 4. Types of Arrays

Arrays can be classified based on their dimensions.

### 4.1 One-Dimensional Array

Stores elements in a single sequence.

```text
Index:    0     1     2     3     4
       +-----+-----+-----+-----+-----+
Array: |  10 |  20 |  30 |  40 |  50 |
       +-----+-----+-----+-----+-----+
```

**Applications:**
- Student marks.
- Product prices.
- Daily temperature records.

### 4.2 Two-Dimensional Array

Stores elements in rows and columns.

```text
       Column
          0     1     2
       +-----+-----+-----+
Row 0  |  10 |  20 |  30 |
       +-----+-----+-----+
Row 1  |  40 |  50 |  60 |
       +-----+-----+-----+
Row 2  |  70 |  80 |  90 |
       +-----+-----+-----+
```

Elements are accessed using two indexes:

`array[row][column]`

Example:

`array[1][2] = 60`

**Applications:**
- Matrices.
- Game boards.
- Spreadsheet data.

### 4.3 Multidimensional Array

An Array can have three or more dimensions.

For example, a three-dimensional Array can represent data across multiple layers, rows and columns.

**Applications:**
- 3D coordinate systems.
- Scientific simulations.
- Image and video processing.

## 5. Advantages and Limitations

### Advantages

- Fast element access using indexes.
- Simple data organization.
- Efficient memory access due to contiguous storage.
- Useful for implementing other data structures and algorithms.

### Limitations

- Traditional arrays have a fixed size.
- Insertion and deletion may require shifting elements.
- Searching an unsorted array requires traversal.
- Allocating a very large array can waste memory if many positions remain unused.

## 6. Array vs Linked List

Both Arrays and Linked Lists store collections of elements, but their memory organization and access methods differ.

| Characteristic | Array | Linked List |
|---|---|---|
| Memory | Contiguous | Non-contiguous nodes |
| Size | Fixed for traditional arrays | Dynamic |
| Access | O(1) by index | O(N) by position |
| Search | O(N) | O(N) |
| Insertion | O(N) in general | O(1) when the position/node reference is known |
| Deletion | O(N) in general | O(1) when the node and required references are known |

**Key Observation:** Arrays provide fast indexed access, while Linked Lists provide flexible node-based storage.

## 7. Real-World Applications

Arrays are used in many applications:

| Application | Usage |
|---|---|
| E-commerce | Store product prices and ratings |
| Banking | Store transaction records |
| Gaming | Represent game boards and player positions |
| Image Processing | Store pixel values |
| Analytics | Store and process numerical datasets |
| Databases | Represent rows, columns and internal data structures |

## 8. Hands-on Thinking

Consider the following Array:

```text
numbers = [12, 25, 36, 48, 59, 65]
```

Answer the following questions:

1. What is the index of element 36?
2. What is the value at index 4?
3. How many elements are present?
4. What is the last valid index?
5. What happens when you access index 6?
6. Calculate the memory address of index 4 if the base address is 2000 and each element occupies 4 bytes.
7. Why does accessing an element by index take O(1) time?

## Completion Checklist

- [ ] Understand what an Array is.
- [ ] Understand zero-based indexing.
- [ ] Understand contiguous memory allocation.
- [ ] Calculate the memory address of an element.
- [ ] Identify different types of Arrays.
- [ ] Understand the advantages and limitations of Arrays.
- [ ] Compare Arrays and Linked Lists.
- [ ] Identify real-world applications of Arrays.

**Learning Outcome:** Understand how Arrays organize elements in memory, access data using indexes, and support efficient data retrieval.

**Next Chapter:** Array Operations – Learn how to traverse, insert, delete, search and update elements in an Array.
