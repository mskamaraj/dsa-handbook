# Pattern 5: Prefix Sum

## 1. Pattern

Prefix Sum is a technique used to calculate cumulative sums and answer range-sum queries efficiently.

Instead of repeatedly traversing an array to calculate the sum of a subarray, we maintain an array containing cumulative sums.

**How does it work?**

1. Create a prefix sum array.
2. Calculate the cumulative sum while traversing the original array.
3. Use the prefix sum array to calculate the sum of any range.
4. Avoid repeatedly traversing the original array.

**Formula:**

`prefix[i] = prefix[i - 1] + arr[i]`

To calculate the sum between indices `L` and `R`:

`sum(L, R) = prefix[R] - prefix[L - 1]`

When `L = 0`:

`sum(0, R) = prefix[R]`

## 2. Solution: Range Sum Query

**Problem:** Given an array and multiple queries `[L, R]`, return the sum of elements from index `L` to `R` (inclusive).

Consider this example:

**Input:**

`arr = [2, 4, 1, 3, 5]`

`queries = [[1, 3], [0, 2], [2, 4]]`

**Output:**

`[8, 7, 9]`

**How do we calculate the prefix sum?**

Original Array:

`[2, 4, 1, 3, 5]`

Prefix Sum:

`[2, 6, 7, 10, 15]`

For each query:

| Query | Calculation | Result |
|---|---|---:|
| [1, 3] | 10 - 2 | 8 |
| [0, 2] | 7 | 7 |
| [2, 4] | 15 - 6 | 9 |

**Java Solution:**

```java
public int[] rangeSumQueries(int[] arr, int[][] queries) {
    int n = arr.length;
    int[] prefix = new int[n];

    if (n == 0) {
        return new int[queries.length];
    }

    prefix[0] = arr[0];

    for (int i = 1; i < n; i++) {
        prefix[i] = prefix[i - 1] + arr[i];
    }

    int[] result = new int[queries.length];

    for (int i = 0; i < queries.length; i++) {
        int left = queries[i][0];
        int right = queries[i][1];

        if (left == 0) {
            result[i] = prefix[right];
        } else {
            result[i] = prefix[right] - prefix[left - 1];
        }
    }

    return result;
}
```

**How does the solution work?**

1. Create a prefix sum array.
2. Calculate cumulative sums for all elements.
3. Iterate through the queries.
4. If the left index is zero, return the prefix sum at the right index.
5. Otherwise, subtract the prefix sum before the left index from the prefix sum at the right index.

**Complexity Analysis:**

- Time Complexity: `O(N + Q)` — Build the prefix array in O(N) and process Q queries in O(1) each.
- Space Complexity: `O(N)` — Store the prefix sum array.

## 3. Exercises to Practice

1. **Running Sum of an Array:** Given an array, return an array where each element is the sum of all elements from index `0` to that index.

   **Input:** `[2, 4, 1, 3, 5]`

   **Output:** `[2, 6, 7, 10, 15]`

2. **Range Sum Query:** Given an array and multiple queries `[L, R]`, return the sum of elements from index `L` to `R` (inclusive).

   **Input:** `arr = [2, 4, 1, 3, 5]`

   `queries = [[1, 3], [0, 2], [2, 4]]`

   **Output:** `[8, 7, 9]`

3. **Equilibrium Index:** Find the first index where the sum of elements to its left equals the sum of elements to its right. Return `-1` if no such index exists.

   **Input:** `[1, 3, 5, 2, 2]`

   **Output:** `2`

## 4. Solutions to Practice Exercises

### 4.1 Running Sum of an Array

**Approach 1: Using a New Array**

```java
public int[] runningSum(int[] arr) {
    int n = arr.length;

    if (n == 0) {
        return new int[0];
    }

    int[] result = new int[n];
    result[0] = arr[0];

    for (int i = 1; i < n; i++) {
        result[i] = result[i - 1] + arr[i];
    }

    return result;
}
```

**Approach 2: In-Place Modification**

```java
public int[] runningSumInPlace(int[] arr) {
    for (int i = 1; i < arr.length; i++) {
        arr[i] = arr[i - 1] + arr[i];
    }

    return arr;
}
```

**Complexity Analysis:**

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| New Array | O(N) | O(N) |
| In-Place | O(N) | O(1) |

### 4.2 Range Sum Query

The solution is covered in Section 2.

**Brute Force Approach:**

```java
public int[] rangeSumBruteForce(int[] arr, int[][] queries) {
    int[] result = new int[queries.length];

    for (int i = 0; i < queries.length; i++) {
        int sum = 0;

        int left = queries[i][0];
        int right = queries[i][1];

        for (int j = left; j <= right; j++) {
            sum += arr[j];
        }

        result[i] = sum;
    }

    return result;
}
```

**Complexity Analysis:**

- Brute Force: O(Q × N) in the worst case.
- Prefix Sum: O(N + Q).

### 4.3 Equilibrium Index

**Approach: Using Left Sum and Right Sum**

An equilibrium index is an index where:

`Left Sum = Right Sum`

Consider:

`arr = [1, 3, 5, 2, 2]`

At index `2`:

- Left Sum = `1 + 3 = 4`
- Right Sum = `2 + 2 = 4`

Therefore, the equilibrium index is **2**.

**Java Solution:**

```java
public int equilibriumIndex(int[] arr) {
    int totalSum = 0;

    for (int num : arr) {
        totalSum += num;
    }

    int leftSum = 0;

    for (int i = 0; i < arr.length; i++) {
        int rightSum = totalSum - leftSum - arr[i];

        if (leftSum == rightSum) {
            return i;
        }

        leftSum += arr[i];
    }

    return -1;
}
```

**How does the solution work?**

1. Calculate the total sum of the array.
2. Initialize `leftSum` to zero.
3. Calculate `rightSum` by subtracting the left sum and current element from the total sum.
4. Compare the left and right sums.
5. If they are equal, return the current index.
6. Otherwise, add the current element to `leftSum` and continue.

**Complexity Analysis:**

- Time Complexity: `O(N)` — Two traversals of the array.
- Space Complexity: `O(1)` — Only variables are maintained.

## 5. Additional Problems to Practice


---

**Learning Goal:** Understand cumulative sums, optimize repeated range-sum calculations, and identify equilibrium positions using prefix sum techniques.
