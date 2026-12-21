# Kadane's Algorithm – Hard Exercises

These problems combine maximum-subarray reasoning with dynamic programming or additional constraints.

## 1. Maximum Sum of a Subarray with At Most K Deletions

**Problem:**

Given an integer array and a non-negative integer `K`, find the maximum possible sum of a non-empty contiguous section after deleting at most `K` elements from that section. The remaining elements must preserve their original order and form a non-empty sequence; deleted elements may be between retained elements.

**Input:**
`arr = [1, -2, 0, 3], K = 1`

**Output:**
`4`

**Explanation:** Delete -2 and retain `[1, 0, 3]`, whose sum is 4.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `0 <= K <= arr.length - 1`
- `-10^4 <= arr[i] <= 10^4`

## 2. Maximum Sum of a Subarray with Length at Least K

**Problem:**

Given an integer array and a positive integer `K`, find the maximum sum among all contiguous subarrays whose length is at least `K`. Your solution should run in O(N) time.

**Input:**
`arr = [1, 2, 3, -10, 4, 5], K = 2`

**Output:**
`9`

**Explanation:** The subarray `[4, 5]` has length 2 and sum 9.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `1 <= K <= arr.length`
- `-10^4 <= arr[i] <= 10^4`

## 3. Maximum Sum of a Subarray with K Concatenations

**Problem:**

Given an integer array and a positive integer `K`, concatenate the array with itself `K` times and find the maximum sum of a non-empty contiguous subarray. The conceptual concatenated array may be too large to construct explicitly.

**Input:**
`arr = [1, -2, 1], K = 5`

**Output:**
`2`

**Constraints:**
- `1 <= arr.length <= 10^5`
- `1 <= K <= 10^5`
- `-10^4 <= arr[i] <= 10^4`

## 4. Maximum Sum Rectangle in a Matrix

**Problem:**

Given a matrix of positive and negative integers, find the maximum possible sum of any non-empty rectangular region.

**Input:**
`matrix = [[1, 2, -1], [-3, 4, 5], [2, -1, 3]]`

**Output:**
`12`

**Constraints:**
- `1 <= rows, columns <= 100`
- `-10^4 <= matrix[r][c] <= 10^4`

## 5. Maximum Sum Circular Subarray with One Deletion

**Problem:**

Given a circular integer array, find the maximum sum of a non-empty contiguous subarray after optionally deleting at most one element. A circular subarray may wrap from the end of the array to the beginning. At least one element must remain.

**Input:**
`arr = [5, -3, 5]`

**Output:**
`10`

**Explanation:** The circular subarray containing the last and first elements is `[5, 5]`, with sum 10. No deletion is needed.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `-10^4 <= arr[i] <= 10^4`

---

**Practice Goal:** Define the dynamic programming states and transitions before coding. Pay special attention to edge cases where every element is negative or the best result uses the circular boundary.
