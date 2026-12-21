# Sorting-Based Techniques – Hard Exercises

These problems combine sorting with dynamic programming, greedy selection, heaps, or counting techniques.

## 1. Russian Doll Envelopes

**Problem:**

You are given a list of envelopes, where each envelope is represented by its width and height. One envelope can fit inside another only if both its width and height are strictly smaller. Find the maximum number of envelopes that can be nested.

**Input:**
`envelopes = [[5, 4], [6, 4], [6, 7], [2, 3]]`

**Output:**
`3`

**Explanation:** The envelopes `[2, 3]`, `[5, 4]`, and `[6, 7]` can be nested.

**Constraints:**
- `1 <= envelopes.length <= 10^5`
- `1 <= width, height <= 10^5`

## 2. Maximum Performance of a Team

**Problem:**

There are `N` engineers. Each engineer has a speed and an efficiency. Select at most `K` engineers to maximize team performance, defined as the sum of their speeds multiplied by the minimum efficiency among selected engineers. Return the result modulo `10^9 + 7`.

**Input:**
`speed = [2, 10, 3, 1, 5, 8]`
`efficiency = [5, 4, 3, 9, 7, 2]`
`K = 2`

**Output:**
`60`

**Constraints:**
- `1 <= N <= 10^5`
- `1 <= K <= N`
- `1 <= speed[i], efficiency[i] <= 10^5`

## 3. Count of Smaller Numbers After Self

**Problem:**

Given an integer array, return an array where each position contains the number of elements to the right of that position that are strictly smaller than the current element.

**Input:**
`arr = [5, 2, 6, 1]`

**Output:**
`[2, 1, 1, 0]`

**Constraints:**
- `1 <= arr.length <= 10^5`
- `-10^4 <= arr[i] <= 10^4`

## 4. Reverse Pairs

**Problem:**

Given an integer array, count the number of important reverse pairs `(i, j)` such that `i < j` and `arr[i] > 2 * arr[j]`.

**Input:**
`arr = [1, 3, 2, 3, 1]`

**Output:**
`2`

**Constraints:**
- `1 <= arr.length <= 5 * 10^4`
- `-2^31 <= arr[i] <= 2^31 - 1`

## 5. Maximum Number of Events That Can Be Attended

**Problem:**

You are given events, where each event is represented by a start day and an end day, both inclusive. You can attend at most one event per day. Return the maximum number of events you can attend.

**Input:**
`events = [[1, 2], [2, 3], [3, 4]]`

**Output:**
`3`

**Explanation:** Attend the first event on day 1, the second on day 2, and the third on day 3.

**Constraints:**
- `1 <= events.length <= 10^5`
- `1 <= startDay <= endDay <= 10^5`

---

**Practice Goal:** Sorting is often only the first step. Identify the additional technique required and explain how the sorted order supports it.
