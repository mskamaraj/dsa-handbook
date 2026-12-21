# Prefix Sum – Medium Exercises

These problems use prefix sums with additional information such as a hash map, remainder tracking, or two-dimensional cumulative sums.

## 1. Contiguous Array

**Problem:**

Given a binary array containing only 0s and 1s, find the maximum length of a contiguous subarray that contains an equal number of 0s and 1s.

**Input:**
`arr = [0, 1, 0]`

**Output:**
`2`

**Explanation:** The subarray `[0, 1]` contains one 0 and one 1.

**Constraints:**
- `1 <= arr.length <= 10^5`
- Each element is either 0 or 1.

## 2. Subarray Sum Divisible by K

**Problem:**

Given an integer array and an integer `K`, count the number of non-empty contiguous subarrays whose sum is divisible by `K`.

**Input:**
`arr = [4, 5, 0, -2, -3, 1], K = 5`

**Output:**
`7`

**Constraints:**
- `1 <= arr.length <= 3 * 10^4`
- `2 <= K <= 10^4`
- `-10^4 <= arr[i] <= 10^4`

## 3. Maximum Length Subarray with Sum Equal to K

**Problem:**

Given an integer array and a target value `K`, find the maximum length of a non-empty contiguous subarray whose sum is exactly `K`. Return 0 if no such subarray exists.

**Input:**
`arr = [1, -1, 5, -2, 3], K = 3`

**Output:**
`4`

**Explanation:** The subarray `[1, -1, 5, -2]` has sum 3 and length 4.

**Constraints:**
- `1 <= arr.length <= 2 * 10^5`
- `-10^4 <= arr[i] <= 10^4`
- `-10^9 <= K <= 10^9`

## 4. Continuous Subarray Sum

**Problem:**

Given an integer array and an integer `K`, determine whether the array contains a contiguous subarray of length at least 2 whose sum is a multiple of `K`.

**Input:**
`arr = [23, 2, 4, 6, 7], K = 6`

**Output:**
`true`

**Explanation:** The subarray `[2, 4]` has sum 6, which is a multiple of 6.

**Constraints:**
- `2 <= arr.length <= 10^5`
- `0 <= arr[i] <= 10^9`
- `1 <= K <= 2^31 - 1`

## 5. Range Sum Query 2D – Immutable Matrix

**Problem:**

Given a matrix, preprocess it so that you can answer multiple queries for the sum of elements inside an inclusive rectangular region. Each query is `[r1, c1, r2, c2]`.

**Input:**
`matrix = [[3, 0, 1], [5, 6, 3], [1, 2, 0]]`
`query = [0, 1, 2, 2]`

**Output:**
`12`

**Explanation:** The selected region is `[[0, 1], [6, 3], [2, 0]]`, whose sum is 12.

**Constraints:**
- `1 <= rows, columns <= 200`
- `1 <= queries.length <= 10^4`
- `-10^4 <= matrix[r][c] <= 10^4`

---

**Practice Goal:** Understand when a prefix sum alone is enough and when you need a map to remember earlier prefix sums or remainders.
