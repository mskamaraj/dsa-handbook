# Two Pointer – Easy Exercises

Use two indexes to move through the array or sequence. Decide whether the pointers should move toward each other or in the same direction based on the problem.

## 1. Check Whether Two Arrays Are Equal

**Problem:**

Given two integer arrays, determine whether they contain the same elements in the same order.

**Input:**
`arr1 = [1, 2, 3, 4], arr2 = [1, 2, 3, 4]`

**Output:**
`true`

**Input:**
`arr1 = [1, 2, 3], arr2 = [1, 3, 2]`

**Output:**
`false`

**Constraints:**
- `0 <= arr1.length, arr2.length <= 10^5`

## 2. Compare Strings with Backspaces

**Problem:**

Given two strings where `#` represents a backspace, determine whether the strings are equal after applying all backspaces. A backspace removes the previous character if one exists.

**Input:**
`s = "ab#c", t = "ad#c"`

**Output:**
`true`

**Explanation:** Both strings become `"ac"`.

**Constraints:**
- `1 <= s.length, t.length <= 10^5`
- Each string contains lowercase English letters and `#`.

## 3. Merge Two Sorted Arrays

**Problem:**

Given two arrays sorted in non-decreasing order, merge them into one sorted array.

**Input:**
`arr1 = [1, 3, 5], arr2 = [2, 4, 6]`

**Output:**
`[1, 2, 3, 4, 5, 6]`

**Constraints:**
- `0 <= arr1.length, arr2.length <= 10^5`
- Both input arrays are sorted in non-decreasing order.

## 4. Find a Pair with a Given Difference

**Problem:**

Given an integer array and a non-negative integer `K`, determine whether there are two distinct elements whose absolute difference is exactly `K`.

**Input:**
`arr = [5, 20, 3, 2, 50, 80], K = 78`

**Output:**
`true`

**Explanation:** The pair `2` and `80` has an absolute difference of 78.

**Constraints:**
- `2 <= arr.length <= 10^5`
- `0 <= K <= 10^9`

## 5. Separate Even and Odd Numbers

**Problem:**

Rearrange an integer array so that all even numbers appear before all odd numbers. The relative order within the even and odd groups does not need to be preserved.

**Input:**
`arr = [3, 1, 2, 4, 7, 6]`

**Output:**
One valid output: `[6, 4, 2, 1, 7, 3]`

**Constraints:**
- `0 <= arr.length <= 10^5`
- Array elements may be negative, zero, or positive.

---

**Practice Goal:** Try to solve each problem in O(N) time. For problems that require sorting first, include the sorting cost in your complexity analysis.
