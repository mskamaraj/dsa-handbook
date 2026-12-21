# Variable-Size Sliding Window – Medium Exercises

These problems require maintaining a condition while the window size changes. Some require counting valid windows rather than finding only the longest or shortest one.

## 1. Subarrays with Exactly K Odd Numbers

**Problem:**

Given an integer array and an integer `K`, count the number of contiguous subarrays that contain exactly `K` odd numbers.

**Input:**
`arr = [1, 1, 2, 1, 1], K = 3`

**Output:**
`2`

**Explanation:** The two valid subarrays are `[1, 1, 2, 1]` and `[1, 2, 1, 1]`.

**Constraints:**
- `1 <= arr.length <= 5 * 10^4`
- `1 <= K <= arr.length`
- `0 <= arr[i] <= 10^5`

## 2. Longest Subarray with Absolute Difference Within Limit

**Problem:**

Given an integer array and a non-negative integer `limit`, find the length of the longest contiguous subarray in which the absolute difference between the maximum and minimum elements is less than or equal to `limit`.

**Input:**
`arr = [8, 2, 4, 7], limit = 4`

**Output:**
`2`

**Explanation:** The subarray `[2, 4]` has a maximum-minus-minimum difference of 2. No valid subarray of length 3 exists.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `0 <= limit <= 10^9`
- `-10^9 <= arr[i] <= 10^9`

## 3. Minimum Operations to Reduce X to Zero

**Problem:**

Given an integer array and a value `X`, one operation removes either the leftmost or rightmost element and subtracts its value from `X`. Return the minimum number of operations required to reduce `X` exactly to zero. Return `-1` if it is impossible.

**Input:**
`arr = [1, 1, 4, 2, 3], X = 5`

**Output:**
`2`

**Explanation:** Remove 2 and 3 from the right. Their sum is 5.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `1 <= arr[i] <= 10^4`
- `0 <= X <= 10^9`

## 4. Count Subarrays with Bounded Maximum

**Problem:**

Given an integer array and two integers `left` and `right`, count the number of non-empty contiguous subarrays whose maximum element is between `left` and `right`, inclusive.

**Input:**
`arr = [2, 1, 4, 3], left = 2, right = 3`

**Output:**
`3`

**Explanation:** The valid subarrays are `[2]`, `[2, 1]`, and `[3]`.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `0 <= arr[i], left, right <= 10^9`
- `left <= right`

## 5. Longest Substring with At Least K Repeating Characters

**Problem:**

Given a string containing lowercase English letters and an integer `K`, find the length of the longest substring in which every distinct character appears at least `K` times.

**Input:**
`s = "aaabb", K = 3`

**Output:**
`3`

**Explanation:** The substring `"aaa"` has one distinct character, and it appears three times.

**Constraints:**
- `1 <= s.length <= 10^4`
- `1 <= K <= s.length`
- The string contains lowercase English letters.

---

**Practice Goal:** For counting problems, determine how many valid windows end at each right boundary. For longest or shortest problems, maintain the required window invariant.
