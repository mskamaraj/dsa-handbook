# Prefix Sum – Easy Exercises

Prefix sums help answer range-sum questions efficiently by storing cumulative totals. These exercises practise building and using prefix information.

## 1. Left and Right Sum Differences

**Problem:**

Given an integer array, create a new array where each element is the absolute difference between the sum of all elements to its left and the sum of all elements to its right. Elements on the left or right do not include the current index.

**Input:**
`arr = [10, 4, 8, 3]`

**Output:**
`[15, 1, 11, 22]`

**Explanation:** At index 1, the left sum is 10 and the right sum is 11. The absolute difference is 1.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `-10^4 <= arr[i] <= 10^4`

## 2. Find the Highest Altitude

**Problem:**

A cyclist starts at altitude 0. Given an array where each value represents the net altitude change between two points, return the highest altitude reached.

**Input:**
`gain = [-5, 1, 5, 0, -7]`

**Output:**
`1`

**Explanation:** The prefix altitudes are `-5, -4, 1, 1, -6`. The highest altitude, including the starting altitude 0, is 1.

**Constraints:**
- `1 <= gain.length <= 10^5`
- `-10^4 <= gain[i] <= 10^4`

## 3. Sum of All Odd-Length Subarrays

**Problem:**

Given an integer array, calculate the sum of every possible contiguous subarray whose length is odd. Count each subarray separately, even if two subarrays have the same values.

**Input:**
`arr = [1, 4, 2, 5, 3]`

**Output:**
`58`

**Constraints:**
- `1 <= arr.length <= 100`
- `1 <= arr[i] <= 1000`

## 4. Find the Sum of Elements at Even Indexes in a Range

**Problem:**

Given an integer array and multiple queries, return the sum of elements at even indexes within each inclusive range `[L, R]`. Indexing is zero-based.

**Input:**
`arr = [3, 2, 5, 7, 1, 4]`
`queries = [[0, 3], [1, 5], [2, 4]]`

**Output:**
`[8, 6, 6]`

**Explanation:** For the range `[0, 3]`, the even indexes are 0 and 2, so the sum is `3 + 5 = 8`.

**Constraints:**
- `1 <= arr.length <= 10^5`
- `1 <= queries.length <= 10^5`
- `0 <= L <= R < arr.length`

## 5. Find the Sum of a Range in a Binary Matrix

**Problem:**

Given a binary matrix, answer queries asking for the sum of all values inside a rectangular region. Each query is represented by `[r1, c1, r2, c2]`, where the top-left and bottom-right coordinates are inclusive.

**Input:**
`matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]`
`query = [0, 1, 1, 2]`

**Output:**
`16`

**Explanation:** The selected region is `[[2, 3], [5, 6]]`, whose sum is 16.

**Constraints:**
- `1 <= rows, columns <= 500`
- `1 <= queries.length <= 10^5`
- `-10^4 <= matrix[r][c] <= 10^4`

---

**Practice Goal:** Build prefix information once, then use it to answer each range query without summing the range from the beginning.
