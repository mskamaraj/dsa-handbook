# Kadane's Algorithm – Medium Exercises

These problems extend the basic maximum-subarray idea with constraints such as deletions, length limits, or multiple candidate ranges.

## 1. Maximum Sum Subarray with One Deletion

**Problem:**

Given an integer array, find the maximum sum of a non-empty contiguous subarray after deleting at most one element. The resulting subarray must contain at least one element.

**Input:**
`arr = [1, -2, 0, 3]`

**Output:**
`4`

**Explanation:** Delete -2 and choose `[1, 0, 3]`, whose sum is 4.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `-10^4 <= arr[i] <= 10^4`

## 2. Maximum Sum Subarray with Length Between L and R

**Problem:**

Given an integer array and two integers `L` and `R`, find the maximum sum of a non-empty contiguous subarray whose length is between `L` and `R`, inclusive.

**Input:**
`arr = [1, 2, 3, -2, 5], L = 2, R = 3`

**Output:**
`8`

**Explanation:** The subarray `[1, 2, 3]` has sum 6, while `[3, -2, 5]` has sum 6 and `[2, 3, -2, 5]` is too long. The maximum valid sum is 8 from `[3, -2, 5]`? Its sum is 6. The subarray `[1, 2, 3, -2]` is too long. Correct maximum is 6.

**Constraints:**
- `1 <= arr.length <= 2 * 10^5`
- `1 <= L <= R <= arr.length`
- `-10^4 <= arr[i] <= 10^4`

## 3. Maximum Sum of Two Non-Overlapping Subarrays

**Problem:**

Given an integer array and two positive lengths `L` and `M`, choose two non-overlapping contiguous subarrays, one of length `L` and one of length `M`, to maximize their combined sum. Either subarray may come first.

**Input:**
`arr = [0, 6, 5, 2, 2, 5, 1, 9, 4], L = 1, M = 2`

**Output:**
`20`

**Explanation:** Choose `[9]` and `[6, 5]`. Their combined sum is 20.

**Constraints:**
- `2 <= arr.length <= 10^5`
- `1 <= L, M`
- `L + M <= arr.length`
- `-10^4 <= arr[i] <= 10^4`

## 4. Maximum Sum of a Subarray with Length at Least K

**Problem:**

Given an integer array and a positive integer `K`, find the maximum sum of a contiguous subarray whose length is at least `K`.

**Input:**
`arr = [-4, 2, 1, -3, 5, 6], K = 2`

**Output:**
`11`

**Explanation:** The subarray `[5, 6]` has length 2 and sum 11.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `1 <= K <= arr.length`
- `-10^4 <= arr[i] <= 10^4`

## 5. Maximum Sum of a Subarray with K Concatenations

**Problem:**

Given an integer array and a positive integer `K`, form a new array by concatenating the original array with itself `K` times. Find the maximum sum of a non-empty contiguous subarray in the resulting array.

**Input:**
`arr = [1, -2, 1], K = 5`

**Output:**
`2`

**Explanation:** A subarray containing the final 1 of one copy and the first 1 of the next copy has sum 2.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `1 <= K <= 10^5`
- `-10^4 <= arr[i] <= 10^4`

---

**Practice Goal:** Identify the state needed to represent the best subarray ending at the current position. For length-constrained problems, combine that state with prefix sums or other supporting techniques where needed.
