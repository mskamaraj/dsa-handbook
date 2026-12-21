# Binary Search – Hard Exercises

## 1. Find the Closest Element

Given a sorted array and a target, return the element with the smallest absolute difference from the target. If two elements have the same difference, return the smaller element. Assume the array is non-empty.

**Input:** `arr = [1, 3, 6, 8, 10], target = 7`  
**Output:** `6`

## 2. Search in a Rotated Sorted Array

A sorted array of distinct integers has been rotated at an unknown pivot. Given the rotated array and a target, return the target's index, or `-1` if it is not present.

**Input:** `arr = [4, 5, 6, 7, 0, 1, 2], target = 0`  
**Output:** `4`

## 3. Find the Minimum in a Rotated Sorted Array

A sorted array of distinct integers has been rotated at an unknown pivot. Return the minimum element.

**Input:** `arr = [4, 5, 6, 7, 0, 1, 2]`  
**Output:** `0`

## 4. Find a Peak Element

A peak element is an element that is strictly greater than its neighbours. Given an array where adjacent elements are not equal, return the index of any peak element. Treat elements outside the array as negative infinity.

**Input:** `arr = [1, 2, 3, 1]`  
**Output:** `2`

## 5. Koko Eating Bananas

Koko has several piles of bananas and must finish eating within `h` hours. In one hour, she chooses one pile and eats up to `k` bananas from it. Find the minimum integer eating speed `k` that allows her to finish all piles within `h` hours.

**Input:** `piles = [3, 6, 7, 11], h = 8`  
**Output:** `4`

### Constraints

- For array-based problems, assume the input satisfies the conditions stated in each problem.
- Array sizes may be up to `100,000`, unless stated otherwise.
- Aim for **O(log N)** time for standard search problems.
- For Binary Search on Answer problems, aim for an efficient feasibility check combined with Binary Search.
