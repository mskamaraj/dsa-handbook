# Pattern 2: Two Pointer

## 1. Pattern

The Two Pointer technique uses two indexes to traverse an array and solve problems efficiently.

Depending on the problem, both pointers can move in the same direction or in opposite directions.

Common use cases include:
- Moving elements within an array.
- Removing duplicates from a sorted array.
- Finding pairs that satisfy a condition.
- Reversing an array.
- Partitioning elements based on a condition.

## 2. Solution: Move Zeros from Right to Left

**Problem:** Given an integer array, move all zeros to the beginning of the array while maintaining the relative order of non-zero elements.

Consider this example:

**Input:** `[5, 0, 6, 7, 0, 8, 9, 10]`

**Output:** `[0, 0, 5, 6, 7, 8, 9, 10]`

**How do we solve this using Two Pointers?**

- Initialize both `left` and `right` at the last index.
- Use `right` to traverse the array from right to left.
- When a non-zero element is found, move it to the position indicated by `left`.
- Decrement `left` after placing the element.
- Continue until `right` reaches the beginning.

**Java Solution:**

```java
public void moveZerosToLeft(int[] arr) {
    int left = arr.length - 1;
    int right = arr.length - 1;

    while (right >= 0) {
        if (arr[right] != 0) {
            int temp = arr[left];
            arr[left] = arr[right];
            arr[right] = temp;

            left--;
        }

        right--;
    }
}
```

**How does the solution work?**

1. Both pointers start at the last index.
2. The `right` pointer scans the array from right to left.
3. When a non-zero element is found, swap it with the element at `left`.
4. Move `left` one position backward.
5. Continue until all elements are processed.

**Complexity Analysis:**

- Time Complexity: `O(N)` — Each element is visited once.
- Space Complexity: `O(1)` — The array is modified in place.

## 3. Exercises to Practice

1. **Move Zeros to the End:** Move all zeros to the end while maintaining the relative order of non-zero elements.
2. **Remove Duplicates from a Sorted Array:** Remove duplicates in place and return the number of unique elements.
3. **Reverse an Array:** Reverse an array in place using two pointers.
4. **Two Sum in a Sorted Array:** Find two elements whose sum equals a given target.
5. **Move Negative Numbers:** Move all negative numbers to one side of the array.
6. **Check Palindrome:** Determine whether an array reads the same from both directions.

## 4. Solutions to Practice Exercises

### 4.1 Move Zeros to the End

```java
public void moveZerosToEnd(int[] arr) {
    int left = 0;

    for (int right = 0; right < arr.length; right++) {
        if (arr[right] != 0) {
            int temp = arr[left];
            arr[left] = arr[right];
            arr[right] = temp;

            left++;
        }
    }
}
```

### 4.2 Remove Duplicates from a Sorted Array

```java
public int removeDuplicates(int[] arr) {
    if (arr.length == 0) {
        return 0;
    }

    int left = 0;

    for (int right = 1; right < arr.length; right++) {
        if (arr[right] != arr[left]) {
            left++;
            arr[left] = arr[right];
        }
    }

    return left + 1;
}
```

### 4.3 Reverse an Array

```java
public void reverseArray(int[] arr) {
    int left = 0;
    int right = arr.length - 1;

    while (left < right) {
        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;

        left++;
        right--;
    }
}
```

### 4.4 Two Sum in a Sorted Array

```java
public int[] twoSum(int[] arr, int target) {
    int left = 0;
    int right = arr.length - 1;

    while (left < right) {
        int sum = arr[left] + arr[right];

        if (sum == target) {
            return new int[]{left, right};
        } else if (sum < target) {
            left++;
        } else {
            right--;
        }
    }

    return new int[]{-1, -1};
}
```
