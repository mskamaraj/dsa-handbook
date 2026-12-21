# Pattern 1: Single Pass

## 1. Pattern

The Single Pass pattern is used when a problem can be solved by traversing an array once while maintaining the required information.

Instead of repeatedly scanning the array or sorting it, we process each element and update the result as we go.

This approach is useful for finding minimum, maximum, second-largest elements, and solving problems that require tracking values during a single traversal.

## 2. Solution: Find the Second-Largest Element

**Problem:** Given an array of integers, find the second-largest distinct element.

Consider this example:

```text
arr = [2, 4, 5, 6, 7, 10, 11]

Output: 10
```

**How do we find the second-largest element?**

We maintain two variables:

- `largest`: Stores the largest element found so far.
- `secondLargest`: Stores the second-largest distinct element found so far.

Initially, largest variable assigned with first element.

We traverse the array and update these variables based on the current element.

**Java Solution:**

```java
public int findSecondLargest(int[] arr) {
    if (arr == null || arr.length < 2) {
        return -1;
    }

    int largest = arr[0];
    int secondLargest = Integer.MIN_VALUE;

    for (int i = 1; i < arr.length; i++) {
        if (arr[i] > largest) {
            secondLargest = largest;
            largest = arr[i];
        } else if (arr[i] > secondLargest && arr[i] != largest) {
            secondLargest = arr[i];
        }
    }

    return secondLargest == Integer.MIN_VALUE ? -1 : secondLargest;
}
```

**How does the solution work?**

1. Initialize `largest` with the first element.
2. Initialize `secondLargest` with the smallest possible integer.
3. Traverse the array from the second element.
4. When the current element is greater than `largest`, move the previous largest into `secondLargest`.
5. Otherwise, update `secondLargest` when the current element is smaller than `largest` but greater than `secondLargest`.
6. Return the second-largest distinct element.

**Complexity Analysis:**

- Time Complexity: `O(N)` — We traverse the array once.
- Space Complexity: `O(1)` — We use only two variables.

## 3. Exercises to Practice

1. **Find Maximum:** Find the largest element in an array.
2. **Find Minimum:** Find the smallest element in an array.
3. **Find Second Smallest:** Find the second-smallest distinct element.
4. **Find Sum:** Calculate the sum of all elements in an array.
5. **Count Even and Odd:** Count the number of even and odd elements.
6. **Check Sorted Array:** Determine whether an array is sorted in ascending order.

## 4. Solutions to Practice Exercises

### 4.1 Find Minimum and Maximum

```java
public int[] findMinMax(int[] arr) {
    if (arr == null || arr.length == 0) {
        return new int[0];
    }

    int min = arr[0];
    int max = arr[0];

    for (int i = 1; i < arr.length; i++) {
        if (arr[i] < min) {
            min = arr[i];
        }

        if (arr[i] > max) {
            max = arr[i];
        }
    }

    return new int[]{min, max};
}
```

### 4.2 Find Sum

```java
public int findSum(int[] arr) {
    int sum = 0;

    for (int num : arr) {
        sum += num;
    }

    return sum;
}
```

### 4.3 Count Even and Odd Elements

```java
public int[] countEvenOdd(int[] arr) {
    int even = 0;
    int odd = 0;

    for (int num : arr) {
        if (num % 2 == 0) {
            even++;
        } else {
            odd++;
        }
    }

    return new int[]{even, odd};
}
```

### 4.4 Check Whether an Array Is Sorted

```java
public boolean isSorted(int[] arr) {
    for (int i = 1; i < arr.length; i++) {
        if (arr[i] < arr[i - 1]) {
            return false;
        }
    }

    return true;
}
```

## 5. Additional Problems to Practice from GeeksforGeeks

1. **Second Largest Element in an Array** - https://www.geeksforgeeks.org/problems/second-largest3735/1
2. **Largest Element in Array** - https://www.geeksforgeeks.org/problems/largest-element-in-array4009/1
3. **Check if Array Is Sorted** - https://www.geeksforgeeks.org/problems/check-if-an-array-is-sorted0701/1
