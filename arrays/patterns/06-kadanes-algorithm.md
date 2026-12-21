# Pattern 6: Kadane's Algorithm

## 1. Pattern

Kadane's Algorithm is used to find the maximum sum of a contiguous subarray within an array.

Instead of generating all possible subarrays and calculating their sums, we maintain a running sum and decide whether to:

- Extend the existing subarray.
- Start a new subarray from the current element.

**How does it work?**

1. Initialize `currentSum` and `maxSum` with the first element.
2. Traverse the array from the second element.
3. Decide whether to extend the current subarray or start a new one.
4. Update the maximum sum whenever a larger sum is found.
5. Continue until all elements are processed.

**Formula:**

`currentSum = Math.max(arr[i], currentSum + arr[i])`

`maxSum = Math.max(maxSum, currentSum)`

## 2. Solution: Maximum Subarray Sum

**Problem:** Given an integer array, find the contiguous subarray with the largest sum and return its sum.

Consider this example:

**Input:** `[-2, 1, -3, 4, -1, 2, 1, -5, 4]`

**Output:** `6`

The maximum-sum subarray is `[4, -1, 2, 1]`.

Its sum is:

`4 + (-1) + 2 + 1 = 6`

**How does Kadane's Algorithm work?**

| Element | Current Sum | Maximum Sum | Decision |
|---:|---:|---:|---|
| -2 | -2 | -2 | Start |
| 1 | 1 | 1 | Start new subarray |
| -3 | -2 | 1 | Extend |
| 4 | 4 | 4 | Start new subarray |
| -1 | 3 | 4 | Extend |
| 2 | 5 | 5 | Extend |
| 1 | 6 | 6 | Extend |
| -5 | 1 | 6 | Extend |
| 4 | 5 | 6 | Extend |

The maximum subarray sum is **6**.

**Java Solution:**

```java
public int maxSubArray(int[] arr) {
    int currentSum = arr[0];
    int maxSum = arr[0];

    for (int i = 1; i < arr.length; i++) {

        currentSum = Math.max(
            arr[i],
            currentSum + arr[i]
        );

        maxSum = Math.max(maxSum, currentSum);
    }

    return maxSum;
}
```

**How does the solution work?**

1. Initialize both sums with the first element.
2. Traverse the remaining elements.
3. Compare the current element with the sum of the current element and previous subarray.
4. Choose the larger value as `currentSum`.
5. Update `maxSum` whenever a larger sum is found.
6. Return the maximum sum.

**Complexity Analysis:**

- Time Complexity: `O(N)` — Each element is processed once.
- Space Complexity: `O(1)` — Only two variables are maintained.

## 3. Exercises to Practice

1. **Maximum Subarray Sum:** Find the maximum sum of a contiguous subarray.
2. **Maximum Product Subarray:** Find the contiguous subarray with the largest product.
3. **Maximum Sum Circular Subarray:** Find the maximum sum of a non-empty circular subarray.
4. **Maximum Absolute Sum of Any Subarray:** Find the maximum absolute value of the sum of any contiguous subarray.
5. **Maximum Alternating Subarray Sum:** Find the maximum alternating sum of a subsequence.
6. **Maximum Sum Rectangle in a 2D Matrix:** Find the rectangular region with the maximum sum.

## 4. Solutions to Practice Exercises

### 4.1 Maximum Subarray Sum

```java
public int maxSubArray(int[] arr) {
    int currentSum = arr[0];
    int maxSum = arr[0];

    for (int i = 1; i < arr.length; i++) {
        currentSum = Math.max(
            arr[i],
            currentSum + arr[i]
        );

        maxSum = Math.max(maxSum, currentSum);
    }

    return maxSum;
}
```

### 4.2 Maximum Product Subarray

Unlike maximum sum, a negative number can turn the minimum product into the maximum product. Therefore, maintain both maximum and minimum products.

```java
public int maxProduct(int[] arr) {
    int maxProduct = arr[0];
    int minProduct = arr[0];
    int result = arr[0];

    for (int i = 1; i < arr.length; i++) {

        if (arr[i] < 0) {
            int temp = maxProduct;
            maxProduct = minProduct;
            minProduct = temp;
        }

        maxProduct = Math.max(
            arr[i],
            maxProduct * arr[i]
        );

        minProduct = Math.min(
            arr[i],
            minProduct * arr[i]
        );

        result = Math.max(result, maxProduct);
    }

    return result;
}
```

### 4.3 Maximum Sum Circular Subarray

For a circular array, the maximum subarray can either be:

- A normal contiguous subarray.
- A subarray that wraps around the end and beginning.

```java
public int maxSubarraySumCircular(int[] arr) {
    int totalSum = 0;

    int currentMax = 0;
    int maxSum = arr[0];

    int currentMin = 0;
    int minSum = arr[0];

    for (int num : arr) {

        currentMax = Math.max(num, currentMax + num);
        maxSum = Math.max(maxSum, currentMax);

        currentMin = Math.min(num, currentMin + num);
        minSum = Math.min(minSum, currentMin);

        totalSum += num;
    }

    if (maxSum < 0) {
        return maxSum;
    }

    return Math.max(maxSum, totalSum - minSum);
}
```

### 4.4 Maximum Absolute Sum of Any Subarray

```java
public int maxAbsoluteSum(int[] arr) {
    int currentMax = 0;
    int currentMin = 0;

    int maxSum = 0;
    int minSum = 0;

    for (int num : arr) {

        currentMax = Math.max(num, currentMax + num);
        maxSum = Math.max(maxSum, currentMax);

        currentMin = Math.min(num, currentMin + num);
        minSum = Math.min(minSum, currentMin);
    }

    return Math.max(maxSum, Math.abs(minSum));
}
```

### 4.5 Maximum Alternating Subarray Sum

For this problem, we find the maximum alternating sum of a subsequence, where selected elements are added and subtracted alternately.

```java
public long maxAlternatingSum(int[] arr) {
    long even = 0;
    long odd = 0;

    for (int num : arr) {
        long newEven = Math.max(even, odd + num);
        long newOdd = Math.max(odd, even - num);

        even = newEven;
        odd = newOdd;
    }

    return even;
}
```

### 4.6 Maximum Sum Rectangle in a 2D Matrix

This problem extends Kadane's Algorithm to two dimensions.

```java
public int maxSumRectangle(int[][] matrix) {
    int rows = matrix.length;
    int cols = matrix[0].length;

    int maxSum = Integer.MIN_VALUE;

    for (int left = 0; left < cols; left++) {

        int[] temp = new int[rows];

        for (int right = left; right < cols; right++) {

            for (int i = 0; i < rows; i++) {
                temp[i] += matrix[i][right];
            }

            int currentSum = temp[0];
            int currentMax = temp[0];

            for (int i = 1; i < rows; i++) {
                currentSum = Math.max(
                    temp[i],
                    currentSum + temp[i]
                );

                currentMax = Math.max(currentMax, currentSum);
            }

            maxSum = Math.max(maxSum, currentMax);
        }
    }

    return maxSum;
}
```

## 5. Additional Problems to Practice


---

**Learning Goal:** Understand how to maintain a running sum, decide when to extend or restart a subarray, and solve maximum and minimum subarray problems efficiently.
