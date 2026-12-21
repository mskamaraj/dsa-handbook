# Variable-Size Sliding Window – Hard Exercises

These problems involve more complex window conditions, including negative values, subsequence constraints, or multiple frequency requirements.

## 1. Minimum Window Subsequence

**Problem:**

Given two strings `s` and `t`, find the shortest contiguous substring of `s` in which `t` appears as a subsequence. The characters of `t` must appear in order, but they do not need to be adjacent. If multiple shortest windows exist, return the one with the smallest starting index. Return an empty string if no valid window exists.

**Input:**
`s = "abcdebdde", t = "bde"`

**Output:**
`"bcde"`

**Constraints:**
- `1 <= s.length, t.length <= 2 * 10^4`
- Both strings contain English letters.

## 2. Subarrays with K Different Integers

**Problem:**

Given an integer array and an integer `K`, count the number of contiguous subarrays that contain exactly `K` distinct integers.

**Input:**
`arr = [1, 2, 1, 2, 3], K = 2`

**Output:**
`7`

**Constraints:**
- `1 <= arr.length <= 2 * 10^4`
- `1 <= arr[i] <= arr.length`
- `1 <= K <= arr.length`

## 3. Shortest Subarray with Sum at Least K

**Problem:**

Given an integer array that may contain positive, zero, and negative values, and an integer `K`, find the length of the shortest non-empty contiguous subarray whose sum is at least `K`. Return `-1` if no such subarray exists.

**Input:**
`arr = [2, -1, 2], K = 3`

**Output:**
`3`

**Constraints:**
- `1 <= arr.length <= 10^5`
- `-10^5 <= arr[i] <= 10^5`
- `-10^9 <= K <= 10^9`

## 4. Longest Substring with Two Characters Appearing at Most K Times Each

**Problem:**

Given a string and a positive integer `K`, find the length of the longest substring that contains at most two distinct characters, with each character appearing no more than `K` times.

**Input:**
`s = "aabbcc", K = 2`

**Output:**
`4`

**Explanation:** The substring `"aabb"` contains two distinct characters, each appearing twice.

**Constraints:**
- `1 <= s.length <= 10^5`
- `1 <= K <= s.length`
- The string contains lowercase English letters.

## 5. Longest Subarray with Sum Divisible by K

**Problem:**

Given an integer array and a positive integer `K`, find the length of the longest non-empty contiguous subarray whose sum is divisible by `K`.

**Input:**
`arr = [2, 7, 6, 1, 4, 5], K = 3`

**Output:**
`4`

**Explanation:** The subarray `[7, 6, 1, 4]` has sum 18, which is divisible by 3.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `1 <= K <= 10^5`
- `-10^4 <= arr[i] <= 10^4`

---

**Practice Goal:** Check whether the standard expand-and-shrink window approach is valid for the problem. Negative numbers or subsequence requirements may require additional techniques beyond a basic sliding window.
