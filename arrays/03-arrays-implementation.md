# 03 – Array Implementation

Programming languages provides built-in support for arrays. An Array stores elements of the same data type and allows direct access using indexes.

In this chapter, we will learn how to create, initialize and manipulate arrays using Java.

## 1. Array Declaration

An Array can be declared by specifying its data type and variable name.

### Syntax

```java
dataType[] arrayName;
```

### Example

```java
int[] numbers;
String[] names;
double[] prices;
```

At this stage, we have declared the array variables but have not created the arrays.

## 2. Array Initialization

Arrays can be initialized by specifying their size or by providing values directly.

### Method 1: Initialize with Size

```java
int[] numbers = new int[5];
```

This creates an integer array with five elements.

Java assigns default values based on the data type.

| Data Type | Default Value |
|---|---|
| int | 0 |
| double | 0.0 |
| boolean | false |
| char | '\u0000' |
| Object references | null |

### Method 2: Initialize with Values

```java
int[] numbers = {10, 20, 30, 40, 50};
```

The array size is automatically determined from the number of provided elements.

## 3. Access and Update Elements

Use the index to access or modify an element.

```java
int[] numbers = {10, 20, 30, 40, 50};

// Access
System.out.println(numbers[2]); // 30

// Update
numbers[2] = 35;

System.out.println(numbers[2]); // 35
```

Remember that Java arrays use zero-based indexing.

Accessing an invalid index results in an `ArrayIndexOutOfBoundsException`.

## 4. Traverse an Array

There are two common ways to iterate through an Array.

### Method 1: Traditional For Loop

Use this when you need the index or want to modify elements.

```java
int[] numbers = {10, 20, 30, 40, 50};

for (int i = 0; i < numbers.length; i++) {
    System.out.println(numbers[i]);
}
```

### Method 2: Enhanced For Loop

Use this when you only need to access each element.

```java
int[] numbers = {10, 20, 30, 40, 50};

for (int number : numbers) {
    System.out.println(number);
}
```

## 5. Common Array Operations

Let's implement some fundamental operations using Java.

### 5.1 Find the Maximum Element

```java
int[] numbers = {10, 50, 20, 80, 30};

int max = numbers[0];

for (int number : numbers) {
    if (number > max) {
        max = number;
    }
}

System.out.println(max); // 80
```

**Time Complexity:** O(N)

### 5.2 Find the Minimum Element

```java
int[] numbers = {10, 50, 20, 80, 30};

int min = numbers[0];

for (int number : numbers) {
    if (number < min) {
        min = number;
    }
}

System.out.println(min); // 10
```

**Time Complexity:** O(N)

### 5.3 Calculate the Sum

```java
int[] numbers = {10, 20, 30, 40, 50};

int sum = 0;

for (int number : numbers) {
    sum += number;
}

System.out.println(sum); // 150
```

**Time Complexity:** O(N)

### 5.4 Reverse an Array

Use two pointers to swap elements from opposite ends.

```java
int[] numbers = {10, 20, 30, 40, 50};

int left = 0;
int right = numbers.length - 1;

while (left < right) {
    int temp = numbers[left];
    numbers[left] = numbers[right];
    numbers[right] = temp;

    left++;
    right--;
}

System.out.println(Arrays.toString(numbers));
```

Output:

```text
[50, 40, 30, 20, 10]
```

**Time Complexity:** O(N)  
**Space Complexity:** O(1)

## 6. Useful Java Array Utilities

Java provides the `Arrays` utility class to perform common array operations.

Import:

```java
import java.util.Arrays;
```

| Method | Purpose | Example |
|---|---|---|
| `Arrays.toString()` | Convert an array into a readable string | `Arrays.toString(numbers)` |
| `Arrays.sort()` | Sort an array | `Arrays.sort(numbers)` |
| `Arrays.copyOf()` | Create a copy of an array | `Arrays.copyOf(numbers, 5)` |
| `Arrays.equals()` | Compare array contents | `Arrays.equals(a, b)` |
| `Arrays.fill()` | Fill an array with a value | `Arrays.fill(numbers, 0)` |
| `Arrays.binarySearch()` | Search a sorted array | `Arrays.binarySearch(numbers, 30)` |

**Important:** `Arrays.binarySearch()` expects the array to be sorted before searching.

## 7. Two-Dimensional Array Implementation

A two-dimensional array stores elements in rows and columns.

### Declaration and Initialization

```java
int[][] matrix = {
    {10, 20, 30},
    {40, 50, 60},
    {70, 80, 90}
};
```

### Traversal

Use nested loops to access each element.

```java
for (int i = 0; i < matrix.length; i++) {
    for (int j = 0; j < matrix[i].length; j++) {
        System.out.print(matrix[i][j] + " ");
    }
    System.out.println();
}
```

Output:

```text
10 20 30
40 50 60
70 80 90
```

**Time Complexity:** O(R × C)

Where R is the number of rows and C is the number of columns.

## 8. Array vs ArrayList in Java

Java provides both arrays and ArrayList for storing collections of elements.

| Characteristic | Array | ArrayList |
|---|---|---|
| Size | Fixed | Dynamic |
| Data Type | Primitive and Objects | Objects (primitives use wrapper classes) |
| Access | O(1) | O(1) |
| Insertion | Requires shifting or a new array | Supports dynamic insertion |
| Deletion | Requires shifting or a new array | Supports removal with shifting |
| Memory | Less overhead | Additional object and capacity overhead |

Use an Array when the size is known and fixed. Use an ArrayList when the collection needs to grow or shrink dynamically.

## 9. Hands-on Thinking

Write Java programs to solve the following:

1. Create an integer array containing five elements and print all values.
2. Find the maximum and minimum elements.
3. Calculate the sum and average of all elements.
4. Reverse an array without using another array.
5. Count the number of even and odd elements.
6. Search for a given element and return its index.
7. Copy the contents of one array into another.
8. Sort an array in ascending order.
9. Find the second-largest element.
10. Traverse a two-dimensional array using nested loops.

## Completion Checklist

- [ ] Declare and initialize arrays in Java.
- [ ] Understand default values.
- [ ] Access and update elements using indexes.
- [ ] Traverse arrays using both types of loops.
- [ ] Implement basic array operations.
- [ ] Use the Java Arrays utility class.
- [ ] Create and traverse two-dimensional arrays.
- [ ] Understand the difference between Array and ArrayList.

**Learning Outcome:** Develop the ability to create, manipulate and process arrays using Java, and become comfortable implementing basic array operations.

**Next Chapter:** Array Problem-Solving Patterns – Learn how to recognize and apply common patterns to solve array coding problems efficiently.
