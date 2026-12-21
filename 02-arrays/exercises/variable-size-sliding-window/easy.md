# Variable-Size Sliding Window – Easy Exercises

In these problems, the window grows or shrinks depending on a condition. Expand the right boundary to include elements and move the left boundary when the window no longer satisfies the required condition.

## 1. Longest Subarray with At Most Two Distinct Values

**Problem:**

Given an integer array, find the length of the longest contiguous subarray that contains at most two distinct values.

**Input:**
`arr = [1, 2, 1, 2, 3]`

**Output:**
`4`

**Explanation:** The subarray `[1, 2, 1, 2]` contains only two distinct values and has length 4.

**Constraints:**
- `1 <= arr.length <= 10^5`
- Array elements may be negative, zero, or positive.

## 2. Longest Subarray with At Most K Zeros

**Problem:**

Given a binary array and an integer `K`, find the length of the longest contiguous subarray that contains at most `K` zeros.

**Input:**
`arr = [1, 1, 0, 1, 0, 1, 1, 1], K = 1`

**Output:**
`5`

**Explanation:** The subarray `[1, 0, 1, 1, 1]` contains one zero and has length 5.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `0 <= K <= arr.length`
- Each element is either 0 or 1.

## 3. Count Subarrays with Product Less Than K

**Problem:**

Given an array of positive integers and a positive integer `K`, count the number of contiguous subarrays whose product is strictly less than `K`.

**Input:**
`arr = [10, 5, 2, 6], K = 100`

**Output:**
`8`

**Explanation:** There are 8 contiguous subarrays whose product is less than 100.

**Constraints:**
- `1 <= arr.length <= 3 * 10^4`
- `1 <= arr[i] <= 1000`
- `0 <= K <= 10^6`

## 4. Longest Substring with At Most K Vowels

**Problem:**

Given a lowercase English string and an integer `K`, find the length of the longest substring that contains at most `K` vowels. The vowels are `a, e, i, o, u`.

**Input:**
`s = "abecid", K = 2`

**Output:**
`4`

**Explanation:** The substring `"abec"` contains two vowels and has length 4.

**Constraints:**
- `1 <= s.length <= 10^5`
- `0 <= K <= s.length`
- The string contains lowercase English letters.

## 5. Longest Subarray with At Most K Different Numbers

**Problem:**

Given an integer array and an integer `K`, find the length of the longest contiguous subarray containing at most `K` distinct numbers. Return `0` when `K = 0`.

**Input:**
`arr = [1, 2, 1, 3, 4, 2, 3], K = 2`

**Output:**
`3`

**Explanation:** A longest valid subarray is `[1, 2, 1]`.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `0 <= K <= arr.length`

---

**Practice Goal:** Clearly define the condition that makes a window valid. Expand and shrink the window without restarting the scan.
