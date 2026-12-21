# Fixed-Size Sliding Window – Easy Exercises

For each problem, process consecutive elements using a window of exactly the required size. When the window moves, update the result using the element entering and the element leaving the window.

## 1. Count Distinct Elements in Every Window

**Problem:**

Given an integer array and a window size `K`, return the number of distinct elements in every contiguous window of size `K`.

**Input:**
`arr = [1, 2, 1, 3, 4, 2, 3], K = 4`

**Output:**
`[3, 4, 4, 3]`

**Explanation:** The first window is `[1, 2, 1, 3]`, which contains 3 distinct values.

**Constraints:**
- `1 <= K <= arr.length <= 10^5`
- Array elements may be negative, zero, or positive.

## 2. Count Even Numbers in Every Window

**Problem:**

Given an integer array and a window size `K`, return the number of even elements in each contiguous window of size `K`.

**Input:**
`arr = [2, 3, 4, 5, 6, 7], K = 3`

**Output:**
`[2, 1, 2, 1]`

**Constraints:**
- `1 <= K <= arr.length <= 10^5`

## 3. Count Windows with Sum Equal to Target

**Problem:**

Given an integer array, a window size `K`, and a target value `T`, count how many contiguous windows of size `K` have a sum equal to `T`.

**Input:**
`arr = [1, 2, 3, 1, 2, 3], K = 3, T = 6`

**Output:**
`2`

**Explanation:** The windows `[1, 2, 3]` and `[1, 2, 3]` both have sum 6.

**Constraints:**
- `1 <= K <= arr.length <= 10^5`
- `-10^4 <= arr[i], T <= 10^4`

## 4. Find the Maximum Element in Each Window

**Problem:**

Given an integer array and a window size `K`, return the maximum element in every contiguous window of size `K`.

**Input:**
`arr = [1, 3, -1, -3, 5, 3, 6, 7], K = 3`

**Output:**
`[3, 3, 5, 5, 6, 7]`

**Constraints:**
- `1 <= K <= arr.length <= 10^5`
- Array elements may be negative, zero, or positive.

## 5. Find the Minimum Element in Each Window

**Problem:**

Given an integer array and a window size `K`, return the minimum element in every contiguous window of size `K`.

**Input:**
`arr = [4, 2, 12, 3, 5, 1, 6], K = 3`

**Output:**
`[2, 2, 3, 1, 1]`

**Constraints:**
- `1 <= K <= arr.length <= 10^5`
- Array elements may be negative, zero, or positive.

---

**Practice Goal:** First solve using a straightforward window update. Then consider whether a frequency map or deque can make the updates more efficient. Target O(N) time where possible.
