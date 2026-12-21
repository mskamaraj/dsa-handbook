# Single Pass – Medium Exercises

These problems require maintaining more than one piece of information while traversing the array once. Avoid sorting or repeatedly scanning the array unless the problem explicitly requires it.

## 1. Majority Element

**Problem:**

Given an integer array, find the element that appears more than `N / 2` times. You may assume that such an element always exists.

**Input:**
`arr = [2, 2, 1, 1, 1, 2, 2]`

**Output:**
`2`

**Constraints:**
- `1 <= arr.length <= 10^5`
- A majority element is guaranteed to exist.

## 2. Maximum Difference with Larger Element After Smaller

**Problem:**

Given an integer array, find the maximum value of `arr[j] - arr[i]` where `j > i`. Return `-1` if no positive difference exists.

**Input:**
`arr = [7, 1, 5, 3, 6, 4]`

**Output:**
`5`

**Explanation:** The maximum difference is `6 - 1 = 5`.

**Constraints:**
- `2 <= arr.length <= 10^5`
- Array elements may be negative, zero, or positive.

## 3. Find Leaders in an Array

**Problem:**

An element is a leader if it is greater than or equal to every element to its right. The last element is always a leader. Return all leaders in their original relative order.

**Input:**
`arr = [16, 17, 4, 3, 5, 2]`

**Output:**
`[17, 5, 2]`

**Constraints:**
- `1 <= arr.length <= 10^5`

## 4. Maximum Consecutive Ones

**Problem:**

Given a binary array containing only 0s and 1s, find the maximum number of consecutive 1s.

**Input:**
`arr = [1, 1, 0, 1, 1, 1, 0, 1]`

**Output:**
`3`

**Constraints:**
- `1 <= arr.length <= 10^5`
- Each element is either 0 or 1.

## 5. Maximum Product of Three Numbers

**Problem:**

Given an integer array, find the maximum product that can be obtained by multiplying any three elements. The three elements must come from different indexes.

**Input:**
`arr = [-10, -10, 5, 2]`

**Output:**
`500`

**Explanation:** The maximum product is `-10 * -10 * 5 = 500`.

**Constraints:**
- `3 <= arr.length <= 10^5`
- Array elements may be negative, zero, or positive.
- Assume the result fits in a 64-bit signed integer.

---

**Practice Goal:** Aim for O(N) time and O(1) auxiliary space where possible. For the Leaders problem, the output list does not count as auxiliary working space.
