# Binary Search – Medium Exercises

## 1. Find the Floor of a Number

Given a sorted array and a target, find the largest element that is less than or equal to the target. Return `-1` if no such element exists.

**Input:** `arr = [1, 2, 3, 5, 6, 8, 10], target = 4`  
**Output:** `3`

## 2. Find the Lower Bound

Given a sorted array and a target, return the index of the first element that is greater than or equal to the target. If no such element exists, return the array length.

**Input:** `arr = [1, 2, 4, 4, 6, 8], target = 4`  
**Output:** `2`

## 3. Find the Upper Bound

Given a sorted array and a target, return the index of the first element that is strictly greater than the target. If no such element exists, return the array length.

**Input:** `arr = [1, 2, 4, 4, 6, 8], target = 4`  
**Output:** `4`

## 4. Find the Ceiling of a Number

Given a sorted array and a target, find the smallest element that is greater than or equal to the target. Return `-1` if no such element exists.

**Input:** `arr = [1, 2, 3, 5, 6, 8, 10], target = 4`  
**Output:** `5`

## 5. Find Floor and Ceiling

Given a sorted array and a target, return the floor and ceiling values in that order. If either value does not exist, use `-1` for that value.

**Input:** `arr = [1, 2, 3, 5, 6, 8, 10], target = 4`  
**Output:** `[3, 5]`

### Constraints

- `0 <= arr.length <= 100,000`
- Array elements are sorted in non-decreasing order.
- Values and target are integers.
- Aim for **O(log N)** time complexity.
