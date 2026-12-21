# Fixed-Size Sliding Window – Hard Exercises

These problems combine fixed-size windows with more advanced data structures or state management. The window size remains fixed throughout each problem.

## 1. Sliding Window Median

**Problem:**

Given an integer array and a window size `K`, return the median of every contiguous window of size `K`. If the window size is even, the median is the average of the two middle values.

**Input:**
`arr = [1, 3, -1, -3, 5, 3, 6, 7], K = 3`

**Output:**
`[1, -1, -1, 3, 5, 6]`

**Constraints:**
- `1 <= K <= arr.length <= 10^5`
- `-2^31 <= arr[i] <= 2^31 - 1`

## 2. Maximum of Minimums for Every Window Size

**Problem:**

Given an integer array of length `N`, for every window size from 1 to `N`, find the maximum among the minimum values of all windows of that size.

**Input:**
`arr = [10, 20, 30, 50, 10, 70, 30]`

**Output:**
`[70, 30, 20, 10, 10, 10, 10]`

**Explanation:** For window size 1, the maximum minimum is the maximum array element, 70. For window size 2, the best window minimum is 30.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `-10^9 <= arr[i] <= 10^9`

## 3. Minimum Cost to Make Every Window Equal

**Problem:**

Given an integer array and a window size `K`, for each contiguous window, calculate the minimum number of unit increments or decrements needed to make all elements in that window equal. Return the minimum cost across all windows.

**Input:**
`arr = [1, 3, 2, 6, 4], K = 3`

**Output:**
`3`

**Explanation:** For the window `[1, 3, 2]`, changing all values to 2 costs 2. For `[3, 2, 6]`, changing all values to 3 costs 4. For `[2, 6, 4]`, changing all values to 4 costs 4. The minimum cost is 2.

**Constraints:**
- `1 <= K <= arr.length <= 10^5`
- `-10^9 <= arr[i] <= 10^9`

## 4. Count Subarrays of Size K with At Least P Equal Pairs

**Problem:**

Given an integer array and two integers `K` and `P`, count the contiguous windows of size `K` that contain at least `P` pairs of equal values. A pair is formed by two different indexes containing the same value.

**Input:**
`arr = [1, 1, 2, 2, 1], K = 3, P = 1`

**Output:**
`3`

**Explanation:** The windows are `[1,1,2]`, `[1,2,2]`, and `[2,2,1]`; each contains at least one equal-value pair.

**Constraints:**
- `1 <= K <= arr.length <= 10^5`
- `0 <= P <= K * (K - 1) / 2`

## 5. Maximum Sum of Three Non-Overlapping Subarrays

**Problem:**

Given an integer array and a positive integer `K`, select three non-overlapping contiguous subarrays, each of length `K`, such that their combined sum is maximized. Return the starting indexes of the three selected subarrays in increasing order. If multiple answers have the same sum, return the lexicographically smallest index list.

**Input:**
`arr = [1, 2, 1, 2, 6, 7, 5, 1], K = 2`

**Output:**
`[0, 3, 5]`

**Explanation:** The selected windows are `[1, 2]`, `[2, 6]`, and `[7, 5]`. Their total sum is 23.

**Constraints:**
- `1 <= arr.length <= 2 * 10^4`
- `1 <= K`
- `3 * K <= arr.length`
- `-10^4 <= arr[i] <= 10^4`

---

**Practice Goal:** Choose suitable structures to maintain the required window information efficiently. Explain the time and space complexity of each operation, not just the overall loop.
