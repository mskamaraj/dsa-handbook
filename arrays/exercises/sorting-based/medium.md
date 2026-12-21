# Sorting-Based Techniques – Medium Exercises

These problems use sorting to arrange values before applying greedy choices, comparisons, or structured traversal.

## 1. Sort Characters by Frequency

**Problem:**

Given a string, sort its characters in decreasing order of frequency. If multiple characters have the same frequency, any order among them is acceptable.

**Input:**
`s = "tree"`

**Output:**
One valid output: `"eert"`

**Constraints:**
- `1 <= s.length <= 5 * 10^5`
- The string contains English letters, digits, and common symbols.

## 2. Wiggle Sort

**Problem:**

Given an integer array, reorder it so that `arr[0] <= arr[1] >= arr[2] <= arr[3]...`. Return any arrangement that satisfies the condition.

**Input:**
`arr = [3, 5, 2, 1, 6, 4]`

**Output:**
One valid output: `[3, 5, 1, 6, 2, 4]`

**Constraints:**
- `1 <= arr.length <= 5 * 10^4`
- `0 <= arr[i] <= 10^4`

## 3. Largest Divisible Subset

**Problem:**

Given a set of distinct positive integers, find the largest subset such that for every pair of elements `(a, b)`, either `a % b == 0` or `b % a == 0`. Return any valid largest subset.

**Input:**
`arr = [1, 2, 3]`

**Output:**
One valid output: `[1, 2]`

**Constraints:**
- `1 <= arr.length <= 1000`
- `1 <= arr[i] <= 2 * 10^9`
- All elements are distinct.

## 4. Minimum Number of Platforms

**Problem:**

Given arrival and departure times of trains at a station, find the minimum number of platforms required so that no train has to wait. If one train departs at the same time another arrives, a platform can be reused.

**Input:**
`arrival = [900, 940, 950, 1100, 1500, 1800]`
`departure = [910, 1200, 1120, 1130, 1900, 2000]`

**Output:**
`3`

**Constraints:**
- `1 <= arrival.length = departure.length <= 10^5`
- Times are valid HHMM values.
- Each departure time is later than its corresponding arrival time.

## 5. Array of Doubled Pairs

**Problem:**

Given an integer array, determine whether it is possible to reorder the array so that it can be partitioned into pairs where one element in each pair is twice the other.

**Input:**
`arr = [4, -2, 2, -4]`

**Output:**
`true`

**Explanation:** The pairs can be `(-2, -4)` and `(2, 4)`, where each pair contains a value and its double.

**Constraints:**
- `1 <= arr.length <= 3 * 10^5`
- `arr.length` is even.
- `-10^5 <= arr[i] <= 10^5`

---

**Practice Goal:** Explain why sorting creates the order needed by the solution. Include the sorting cost in the overall time complexity.
