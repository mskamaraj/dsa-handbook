# Two Pointer – Hard Exercises

These problems require careful pointer movement, often after sorting or while maintaining a condition across a range.

## 1. Trapping Rain Water

**Problem:**

Given an array where each value represents the height of a vertical bar, calculate how much rainwater can be trapped between the bars after raining.

**Input:**
`height = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]`

**Output:**
`6`

**Constraints:**
- `1 <= height.length <= 2 * 10^5`
- `0 <= height[i] <= 10^5`

## 2. Count Pairs with Sum Less Than Target

**Problem:**

Given an integer array and a target value, count the number of index pairs `(i, j)` such that `i < j` and `arr[i] + arr[j] < target`.

**Input:**
`arr = [-1, 1, 2, 3, 1], target = 3`

**Output:**
`4`

**Explanation:** The valid pairs by index are `(-1, 1)`, `(-1, 2)`, `(-1, 3)`, and `(-1, 1)` using the final element.

**Constraints:**
- `2 <= arr.length <= 10^5`
- `-10^9 <= arr[i], target <= 10^9`

## 3. Minimum Swaps to Group All Ones Together

**Problem:**

Given a binary array, find the minimum number of swaps required to group all the 1s together in one contiguous section. A swap can exchange any two elements.

**Input:**
`arr = [1, 0, 1, 0, 1]`

**Output:**
`1`

**Explanation:** There are three 1s. A window of length three containing two 1s needs one swap to contain all three.

**Constraints:**
- `1 <= arr.length <= 10^5`
- Each element is either 0 or 1.

## 4. Valid Triangle Number

**Problem:**

Given an array of positive integers representing side lengths, count the number of index triplets that can form a valid triangle. A triplet is valid when the sum of any two sides is greater than the third side.

**Input:**
`arr = [2, 2, 3, 4]`

**Output:**
`3`

**Explanation:** The valid triplets by index are `(2, 3, 4)`, `(2, 3, 4)`, and `(2, 2, 3)`.

**Constraints:**
- `1 <= arr.length <= 1000`
- `1 <= arr[i] <= 10^3`

## 5. Minimum Difference Between Two Pairs Across Sorted Arrays

**Problem:**

Given two arrays sorted in non-decreasing order, find the minimum absolute difference between one element from the first array and one element from the second array.

**Input:**
`arr1 = [1, 4, 7, 10], arr2 = [2, 5, 8, 11]`

**Output:**
`1`

**Explanation:** The minimum absolute difference is 1, for example between 1 and 2.

**Constraints:**
- `1 <= arr1.length, arr2.length <= 10^5`
- Both arrays are sorted in non-decreasing order.
- Array elements may be negative, zero, or positive.

---

**Practice Goal:** Explain why moving a particular pointer cannot skip a better answer. Aim for O(N) time after sorting where sorting is required.
