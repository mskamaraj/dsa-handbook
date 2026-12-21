# Kadane's Algorithm – Easy Exercises

Kadane's Algorithm finds the maximum sum of a contiguous subarray by tracking the best sum ending at the current position and the best sum found so far.

## 1. Minimum Sum Subarray

**Problem:**

Given an integer array, find the minimum sum of any non-empty contiguous subarray.

**Input:**
`arr = [3, -4, 2, -3, -1, 7, -5]`

**Output:**
`-6`

**Explanation:** The subarray `[-4, 2, -3, -1]` has sum -6.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `-10^4 <= arr[i] <= 10^4`

## 2. Maximum Sum of a Subarray Containing Only Positive Values

**Problem:**

Given an integer array, find the maximum sum of a non-empty contiguous subarray in which every element is strictly positive. Return 0 if the array contains no positive element.

**Input:**
`arr = [-2, 3, 4, -1, 2, 5, -3]`

**Output:**
`9`

**Explanation:** The subarray `[2, 5]` has sum 7, while `[3, 4]` has sum 7. The maximum sum is 7.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `-10^4 <= arr[i] <= 10^4`

## 3. Maximum Sum After Deleting One Element

**Problem:**

Given an integer array, find the maximum sum of a non-empty contiguous subarray after optionally deleting at most one element from that subarray. The resulting subarray must contain at least one element.

**Input:**
`arr = [1, -2, 0, 3]`

**Output:**
`4`

**Explanation:** Delete -2 and choose `[1, 0, 3]`, whose sum is 4.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `-10^4 <= arr[i] <= 10^4`

## 4. Maximum Sum of a Subarray with Alternating Signs

**Problem:**

Given an integer array, find the maximum sum of a non-empty contiguous subarray in which positive and negative values alternate. Zero breaks an alternating sequence. A subarray containing one element is valid.

**Input:**
`arr = [1, -2, 3, -4, -5, 6]`

**Output:**
`4`

**Explanation:** The subarray `[1, -2, 3, -4, -5, 6]` is not fully alternating. The best valid subarray is `[3, -4, -5]`? This is not alternating either. The maximum valid choice is `[6]`, with sum 6.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `-10^4 <= arr[i] <= 10^4`

## 5. Maximum Sum of a Subarray with Length at Most K

**Problem:**

Given an integer array and a positive integer `K`, find the maximum sum of a non-empty contiguous subarray whose length is at most `K`.

**Input:**
`arr = [2, -1, 2, 3, -4, 2], K = 3`

**Output:**
`4`

**Explanation:** The subarray `[2, -1, 2, 3]` has length 4 and is not allowed. The subarray `[2, 3]` has sum 5 and length 2, so the answer is 5.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `1 <= K <= arr.length`
- `-10^4 <= arr[i] <= 10^4`

---

**Practice Goal:** Handle arrays containing all negative values correctly. Do not assume that an empty subarray is allowed.
