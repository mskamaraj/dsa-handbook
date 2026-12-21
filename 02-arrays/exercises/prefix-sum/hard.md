# Prefix Sum – Hard Exercises

These problems combine prefix sums with ordered data structures, coordinate compression, or two-dimensional aggregation.

## 1. Count of Range Sum

**Problem:**

Given an integer array and two integers `lower` and `upper`, count the number of non-empty contiguous subarrays whose sum lies in the inclusive range `[lower, upper]`.

**Input:**
`arr = [-2, 5, -1], lower = -2, upper = 2`

**Output:**
`3`

**Explanation:** The valid subarrays are `[-2]`, `[5, -1, -2]` is not contiguous in this order, and `[-1]`? Count all ranges whose sums are within the given limits.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `-2^31 <= arr[i] <= 2^31 - 1`
- `-10^5 <= lower <= upper <= 10^5`

## 2. Number of Submatrices That Sum to Target

**Problem:**

Given a matrix of integers and a target value, return the number of non-empty rectangular submatrices whose elements sum to the target.

**Input:**
`matrix = [[0, 1, 0], [1, 1, 1], [0, 1, 0]], target = 0`

**Output:**
`4`

**Constraints:**
- `1 <= rows, columns <= 100`
- `-1000 <= matrix[r][c] <= 1000`
- `-10^8 <= target <= 10^8`

## 3. Count Subarrays with XOR Equal to K

**Problem:**

Given an integer array and a value `K`, count the number of non-empty contiguous subarrays whose bitwise XOR is equal to `K`.

**Input:**
`arr = [4, 2, 2, 6, 4], K = 6`

**Output:**
`4`

**Constraints:**
- `1 <= arr.length <= 2 * 10^5`
- `0 <= arr[i], K <= 10^9`

## 4. Maximum Sum of Three Non-Overlapping Subarrays

**Problem:**

Given an integer array and a positive integer `K`, select three non-overlapping contiguous subarrays, each of length `K`, so that their combined sum is maximum. Return the starting indexes in increasing order. If multiple answers have the same sum, return the lexicographically smallest list.

**Input:**
`arr = [1, 2, 1, 2, 6, 7, 5, 1], K = 2`

**Output:**
`[0, 3, 5]`

**Constraints:**
- `1 <= arr.length <= 2 * 10^4`
- `1 <= K`
- `3 * K <= arr.length`

## 5. Maximum Sum Rectangle in a Matrix

**Problem:**

Given a matrix of positive and negative integers, find the maximum possible sum of any non-empty rectangular region.

**Input:**
`matrix = [[1, 2, -1], [-3, 4, 5], [2, -1, 3]]`

**Output:**
`12`

**Explanation:** The rectangle containing `[4, 5, -1, 3]` has sum 11; determine the maximum-sum rectangle across all possible row and column boundaries.

**Constraints:**
- `1 <= rows, columns <= 100`
- `-10^4 <= matrix[r][c] <= 10^4`

---

**Practice Goal:** Consider how prefix sums can reduce repeated range calculations. For harder problems, combine them with hashing, sorting, or dynamic programming when necessary.
