# Single Pass – Easy Exercises

Practice solving each problem with a single traversal of the array. Maintain only the information needed as you process each element.

## 1. Count Elements Greater Than Previous

**Problem:**

Given an integer array, count how many elements are strictly greater than the element immediately before them.

**Input:**
`arr = [1, 3, 2, 4, 6, 5]`

**Output:**
`3`

**Explanation:** The elements `3`, `4`, and `6` are greater than their immediate previous elements.

**Constraints:**
- `1 <= arr.length <= 10^5`
- Array elements may be negative, zero, or positive.

## 2. Find the First Repeating Element

**Problem:**

Given an integer array, return the first element in array order that occurs more than once. If no element repeats, return `-1`.

**Input:**
`arr = [4, 2, 7, 2, 5, 4]`

**Output:**
`4`

**Explanation:** The first element, in the original array order, that has a later duplicate is `4`.

**Constraints:**
- `1 <= arr.length <= 10^5`
- Array elements may be negative, zero, or positive.

## 3. Count Positive, Negative and Zero

**Problem:**

Given an integer array, count the number of positive elements, negative elements, and zeros. Return the counts in the order: positive, negative, zero.

**Input:**
`arr = [0, -2, 5, 7, -1, 0, 3]`

**Output:**
`[3, 2, 2]`

**Explanation:** There are 3 positive numbers, 2 negative numbers, and 2 zeros.

**Constraints:**
- `0 <= arr.length <= 10^5`

## 4. Find the Last Occurrence

**Problem:**

Given an integer array and a target value, return the index of the target's last occurrence. Return `-1` if the target is not present.

**Input:**
`arr = [3, 5, 2, 5, 8, 5], target = 5`

**Output:**
`5`

**Constraints:**
- `0 <= arr.length <= 10^5`
- Array elements and target may be negative, zero, or positive.

## 5. Longest Consecutive Increasing Run

**Problem:**

Given an integer array, find the length of the longest contiguous section in which every element is strictly greater than the element immediately before it. A single element counts as a run of length 1. Return `0` for an empty array.

**Input:**
`arr = [1, 2, 4, 3, 5, 6, 7, 2]`

**Output:**
`4`

**Explanation:** The longest increasing contiguous run is `[3, 5, 6, 7]`.

**Constraints:**
- `0 <= arr.length <= 10^5`

---

**Practice Goal:** Solve each problem in O(N) time. Try to use O(1) extra space unless the problem requires otherwise.
