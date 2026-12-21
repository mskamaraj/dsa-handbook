# Hashing – Exercises (Easy)

[← Back to Hashing Course](../../README.md)

## 1. Contains Duplicate

**Difficulty:** Easy

**Problem Statement:** Given an array of integers, determine whether any value appears at least twice.

**Input:**
```text
nums = [1, 2, 3, 1]
```

**Output:**
```text
true
```

**Tasks:**
- Use a HashSet to track previously seen numbers.
- Return `true` when a duplicate is found; otherwise, return `false`.

## 2. Remove Duplicates from an Array

**Difficulty:** Easy

**Problem Statement:** Given an array of integers, return the unique elements.

**Input:**
```text
nums = [4, 2, 4, 3, 2, 1]
```

**Output:**
```text
[1, 2, 3, 4]
```

**Tasks:**
- Use a HashSet to store unique elements.
- Return the unique elements. The output order does not need to match the input order.

## 3. Check Whether an Element Exists

**Difficulty:** Easy

**Problem Statement:** Given an array and a target value, determine whether the target exists in the array.

**Input:**
```text
nums = [5, 10, 15, 20]
target = 15
```

**Output:**
```text
true
```

**Tasks:**
- Store the array elements in a HashSet.
- Check whether the target exists using the Set.

## 4. Count Element Frequency

**Difficulty:** Easy

**Problem Statement:** Given an array of integers, count the frequency of each distinct number.

**Input:**
```text
nums = [1, 2, 2, 3, 1, 2]
```

**Output:**
```text
1 -> 2
2 -> 3
3 -> 1
```

**Tasks:**
- Use a HashMap to store each number and its frequency.
- Return or display the frequency of every distinct number.

## 5. First Repeating Element

**Difficulty:** Easy

**Problem Statement:** Given an array of integers, find the first element whose value appears more than once while scanning from left to right.

**Input:**
```text
nums = [5, 3, 4, 3, 5, 6]
```

**Output:**
```text
3
```

**Tasks:**
- Use a HashSet to track elements already visited.
- Return the first element encountered for the second time.
- Return an appropriate result when no element repeats.

## 6. Intersection of Two Arrays

**Difficulty:** Easy

**Problem Statement:** Given two integer arrays, return the distinct elements that appear in both arrays.

**Input:**
```text
nums1 = [1, 2, 2, 3]
nums2 = [2, 2, 4]
```

**Output:**
```text
[2]
```

**Tasks:**
- Use a HashSet to store elements from one array.
- Find the common elements in the second array.
- Include each common value only once.

## 7. Check Whether Two Strings Are Anagrams

**Difficulty:** Easy

**Problem Statement:** Given two strings containing lowercase English letters, determine whether they are anagrams of each other.

**Input:**
```text
s1 = "listen"
s2 = "silent"
```

**Output:**
```text
true
```

**Tasks:**
- Use a HashMap to count character frequencies.
- Compare the character frequencies of both strings.
- Return `true` only when all frequencies match.

## 8. Find the Missing Number

**Difficulty:** Easy

**Problem Statement:** Given an array containing distinct numbers from the range `0` to `n`, with one number missing, find the missing number.

**Input:**
```text
nums = [3, 0, 1]
```

**Output:**
```text
2
```

**Tasks:**
- Use a HashSet to store the numbers present in the array.
- Check the range from `0` to `n) to identify the missing value.

## 9. Find the First Non-Repeating Character

**Difficulty:** Easy

**Problem Statement:** Given a string, find the first character that appears exactly once. Return its index.

**Input:**
```text
s = "swiss"
```

**Output:**
```text
1
```

**Tasks:**
- Use a HashMap to count character frequencies.
- Scan the string again to find the first character with frequency one.
- Return `-1` if no such character exists.

## 10. Find Common Elements in Three Arrays

**Difficulty:** Easy

**Problem Statement:** Given three sorted arrays, return the distinct elements that appear in all three arrays.

**Input:**
```text
arr1 = [1, 2, 3, 4, 5]
arr2 = [2, 3, 5, 6]
arr3 = [3, 5, 7]
```

**Output:**
```text
[3, 5]
```

**Tasks:**
- Use HashSets to track elements from the arrays.
- Return only the distinct elements present in all three arrays.

## Completion Checklist

- [ ] Detect duplicates using a HashSet.
- [ ] Remove duplicate elements.
- [ ] Perform membership checks.
- [ ] Count element and character frequencies using a HashMap.
- [ ] Find repeating and non-repeating elements.
- [ ] Find intersections and common elements using Sets.
- [ ] Use Hashing to identify missing elements.
