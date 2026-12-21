# Fixed-Size Sliding Window – Medium Exercises

These problems require maintaining additional information about the elements inside a window of exactly size `K`.

## 1. Maximum Sum Subarray of Size K with All Distinct Elements

**Problem:**

Given an integer array and a positive integer `K`, find the maximum sum among all contiguous subarrays of size `K` in which every element is distinct. Return `0` if no such window exists.

**Input:**
`arr = [1, 5, 4, 2, 9, 9, 9], K = 3`

**Output:**
`15`

**Explanation:** The window `[5, 4, 2]` contains distinct elements and has the maximum valid sum of 11. The window `[4, 2, 9]` has sum 15 and all elements are distinct, so the answer is 15.

**Constraints:**
- `1 <= K <= arr.length <= 10^5`
- `-10^9 <= arr[i] <= 10^9`

## 2. K-Radius Subarray Averages

**Problem:**

Given an integer array and an integer `K`, calculate the average of the subarray of radius `K` around each index. The window for index `i` includes the elements from `i-K` through `i+K`. If the complete window does not fit inside the array, return `-1` for that index.

**Input:**
`arr = [7, 4, 3, 9, 1, 8, 5, 2, 6], K = 3`

**Output:**
`[-1, -1, -1, 5, 4, -1, -1, -1, -1]`

**Explanation:** For index 3, the window is `[7, 4, 3, 9, 1, 8, 5]`; its integer average is 5.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `0 <= K <= 10^5`
- `-10^5 <= arr[i] <= 10^5`

## 3. Maximum Sum of Two Non-Overlapping Subarrays

**Problem:**

Given an integer array and two positive lengths `L` and `M`, find the maximum total sum of two non-overlapping contiguous subarrays, one of length `L` and the other of length `M`. Either subarray may appear first.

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

## 4. Count Windows with At Least K Occurrences of a Value

**Problem:**

Given an integer array, a window size `W`, a value `X`, and an integer `K`, count how many contiguous windows of size `W` contain at least `K` occurrences of `X`.

**Input:**
`arr = [1, 2, 1, 1, 3, 1, 2], W = 3, X = 1, K = 2`

**Output:**
`3`

**Explanation:** The first, second, and third windows each contain at least two occurrences of 1.

**Constraints:**
- `1 <= W <= arr.length <= 10^5`
- `1 <= K <= W`

## 5. Maximum Number of Different Values in a Window

**Problem:**

Given an integer array and a window size `K`, return the maximum number of distinct values present in any contiguous window of size `K`.

**Input:**
`arr = [1, 2, 1, 3, 4, 2, 3], K = 4`

**Output:**
`4`

**Explanation:** The window `[2, 1, 3, 4]` contains four distinct values.

**Constraints:**
- `1 <= K <= arr.length <= 10^5`
- Array elements may be negative, zero, or positive.

---

**Practice Goal:** Maintain the window state as elements enter and leave. Avoid recalculating the full window from scratch after every move.
