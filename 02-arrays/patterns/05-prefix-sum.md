# Pattern 5: Prefix Sum

## 1. What Is Prefix Sum?

Prefix Sum is a problem-solving pattern used to efficiently solve problems involving cumulative sums and sum calculations over ranges or subarrays.

Instead of repeatedly traversing an array to calculate sums, we precompute cumulative sums and reuse them to reduce redundant calculations.

In simple words, we create a second array where every element stores the sum of all elements before it, including the current element.

For example, consider this original array:

`arr = [2, 4, 1, 3, 5]`

We calculate the running total from left to right:

| Index | Original Value | Calculation | Prefix Sum |
|---:|---:|---|---:|
| 0 | 2 | 2 | 2 |
| 1 | 4 | 2 + 4 | 6 |
| 2 | 1 | 2 + 4 + 1 | 7 |
| 3 | 3 | 2 + 4 + 1 + 3 | 10 |
| 4 | 5 | 2 + 4 + 1 + 3 + 5 | 15 |

So, we get:

- **Original Array:** `[2, 4, 1, 3, 5]`
- **Prefix Sum Array:** `[2, 6, 7, 10, 15]`

Each position in the prefix sum array tells us the sum from index `0` up to that position.

For example:
- `prefix[2] = 7` means the sum of `arr[0] + arr[1] + arr[2]` is `7`.
- `prefix[4] = 15` means the sum of the entire array is `15`.

The formula to build the prefix sum array is:

`prefix[i] = prefix[i - 1] + arr[i]`

For the first element:

`prefix[0] = arr[0]`

## 2. What Kind of Problems Does Prefix Sum Solve?

Prefix Sum is useful when a problem asks us to calculate the sum of a range of elements multiple times.

For example, given:

`arr = [2, 4, 1, 3, 5]`

Suppose we need to answer these queries:

- What is the sum from index `1` to index `3`?
- What is the sum from index `0` to index `2`?
- What is the sum from index `2` to index `4`?

A simple approach is to traverse the requested part of the original array for every query. This repeats work when there are many queries.

With a prefix sum array, we can calculate each range sum using just one subtraction.

For an inclusive range from index `L` to index `R`:

`sum(L, R) = prefix[R] - prefix[L - 1]`

Why does this work?

`prefix[R]` contains the sum from index `0` through `R`. Subtracting `prefix[L - 1]` removes the elements before `L`, leaving only the required range.

When `L = 0`, there are no earlier elements to remove:

`sum(0, R) = prefix[R]`

**In short:** Prefix Sum helps answer repeated range-sum queries efficiently. It is also useful for problems involving running totals, subarray sums, and finding positions where left and right sums are equal.

## 3. Solution: Range Sum Query

**Problem:** Given an array and multiple queries `[L, R]`, return the sum of elements from index `L` to `R` (inclusive).

**Input:**

`arr = [2, 4, 1, 3, 5]`

`queries = [[1, 3], [0, 2], [2, 4]]`

**Output:**

`[8, 7, 9]`

First, build the prefix sum array:

- Original Array: `[2, 4, 1, 3, 5]`
- Prefix Sum: `[2, 6, 7, 10, 15]`

Now answer each query:

| Query | Calculation | Result |
|---|---|---:|
| `[1, 3]` | `prefix[3] - prefix[0] = 10 - 2` | 8 |
| `[0, 2]` | `prefix[2] = 7` | 7 |
| `[2, 4]` | `prefix[4] - prefix[1] = 15 - 6` | 9 |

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
2. Traverse the original array once to calculate cumulative sums.
3. Iterate through the queries.
4. If the left index is zero, use `prefix[right]`.
5. Otherwise, subtract `prefix[left - 1]` from `prefix[right]`.

**Complexity Analysis:**

- Time Complexity: `O(N + Q)` — Build the prefix array in `O(N)` and answer each of the `Q` queries in `O(1)`.
- Space Complexity: `O(N)` — Store the prefix sum array.

## 4. Exercises to Practice

1. **Running Sum of an Array:** Given an array, return an array where each element is the sum of all elements from index `0` to that index.

   **Input:** `[2, 4, 1, 3, 5]`

   **Output:** `[2, 6, 7, 10, 15]`

2. **Range Sum Query:** Given an array and multiple queries `[L, R]`, return the sum of elements from index `L` to index `R` (inclusive).

   **Input:** `arr = [2, 4, 1, 3, 5]`

   `queries = [[1, 3], [0, 2], [2, 4]]`

   **Output:** `[8, 7, 9]`

3. **Equilibrium Index:** Find the first index where the sum of elements to its left equals the sum of elements to its right. Return `-1` if no such index exists.

   **Input:** `[1, 3, 5, 2, 2]`

   **Output:** `2`

## 5. Solutions to Practice Exercises

### 5.1 Running Sum of an Array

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
| New Array | `O(N)` | `O(N)` |
| In-Place | `O(N)` | `O(1)` |

### 5.2 Range Sum Query

The prefix sum solution is covered in Section 3.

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

- Brute Force: `O(Q × N)` in the worst case.
- Prefix Sum: `O(N + Q)`.

### 5.3 Equilibrium Index

**Approach: Using Left Sum and Right Sum**

An equilibrium index is an index where the sum of elements on its left is equal to the sum of elements on its right.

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

## 6. Additional Problems to Practice

---

**Learning Goal:** Understand cumulative sums, optimize repeated range-sum calculations, and identify equilibrium positions using prefix sum techniques.
