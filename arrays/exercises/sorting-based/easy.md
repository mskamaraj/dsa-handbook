# Sorting-Based Techniques – Easy Exercises

Sorting can reveal ordering, adjacency, and grouping relationships that are difficult to identify in an unsorted array.

## 1. Sort Array by Increasing Frequency

**Problem:**

Given an integer array, sort its elements by increasing frequency. If two values have the same frequency, place the larger value first.

**Input:**
`arr = [1, 1, 2, 2, 2, 3]`

**Output:**
`[3, 1, 1, 2, 2, 2]`

**Constraints:**
- `1 <= arr.length <= 100`
- `-100 <= arr[i] <= 100`

## 2. Relative Sort Array

**Problem:**

Given two arrays, `arr1` and `arr2`, sort `arr1` so that elements appearing in `arr2` come first in the same relative order as `arr2`. Elements not present in `arr2` should appear afterward in ascending order.

**Input:**
`arr1 = [2, 3, 1, 3, 2, 4, 6, 7, 9, 2, 19]`
`arr2 = [2, 1, 4, 3, 9, 6]`

**Output:**
`[2, 2, 2, 1, 4, 3, 3, 9, 6, 7, 19]`

**Constraints:**
- `1 <= arr1.length <= 1000`
- `1 <= arr2.length <= 1000`
- `arr2` contains distinct values.
- Every value in `arr2` appears in `arr1`.

## 3. Find the Missing Number After Sorting

**Problem:**

An array contains `N` distinct numbers chosen from the range `0` to `N`, with exactly one number missing. Find the missing number.

**Input:**
`arr = [3, 0, 1]`

**Output:**
`2`

**Constraints:**
- `1 <= arr.length <= 10^5`
- `0 <= arr[i] <= arr.length`
- All values are distinct.

## 4. Maximum Product of Two Elements

**Problem:**

Given an integer array, find the maximum value of `(arr[i] - 1) * (arr[j] - 1)` for two different indexes `i` and `j`.

**Input:**
`arr = [3, 4, 5, 2]`

**Output:**
`12`

**Explanation:** Choose 4 and 5: `(4 - 1) * (5 - 1) = 12`.

**Constraints:**
- `2 <= arr.length <= 500`
- `1 <= arr[i] <= 1000`

## 5. Minimum Absolute Difference

**Problem:**

Given an integer array, find all pairs of elements with the minimum absolute difference. Return each pair in ascending order, and return the pairs sorted by their first element.

**Input:**
`arr = [4, 2, 1, 3]`

**Output:**
`[[1, 2], [2, 3], [3, 4]]`

**Constraints:**
- `2 <= arr.length <= 10^5`
- `-10^6 <= arr[i] <= 10^6`

---

**Practice Goal:** Sort the data first, then identify what becomes easier to solve because the elements are ordered.
