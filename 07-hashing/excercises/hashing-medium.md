# Hashing – Exercises (Medium)

[← Back to Hashing Course](../../README.md)

## 1. Two Sum

**Difficulty:** Medium

**Problem Statement:** Given an array of integers and a target, return the indices of two distinct elements whose sum equals the target. Assume exactly one valid pair exists.

**Input:**
```text
nums = [2, 7, 11, 15]
target = 9
```

**Output:**
```text
[0, 1]
```

**Tasks:**
- Use a HashMap to store previously visited numbers and their indices.
- For each number, check whether its complement exists.
- Return the two indices.

## 2. Group Anagrams

**Difficulty:** Medium

**Problem Statement:** Given an array of strings, group words that are anagrams of each other. The order of groups and words does not matter.

**Input:**
```text
words = ["eat", "tea", "tan", "ate", "nat", "bat"]
```

**Output:**
```text
[["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]
```

**Tasks:**
- Use a HashMap where the key represents a canonical form of each word.
- Group words that produce the same key.
- Return all groups.

## 3. Longest Consecutive Sequence

**Difficulty:** Medium

**Problem Statement:** Given an unsorted array of integers, return the length of the longest sequence of consecutive values. The sequence does not need to appear in array order.

**Input:**
```text
nums = [100, 4, 200, 1, 3, 2]
```

**Output:**
```text
4
```

**Tasks:**
- Use a HashSet to store the numbers.
- Start counting only when the previous consecutive number is absent.
- Find the longest consecutive sequence.

## 4. Subarray Sum Equals K

**Difficulty:** Medium

**Problem Statement:** Given an integer array and an integer `k`, count the number of contiguous subarrays whose sum equals `k`. The array may contain positive, negative, and zero values.

**Input:**
```text
nums = [1, 1, 1]
k = 2
```

**Output:**
```text
2
```

**Tasks:**
- Use a HashMap to store prefix-sum frequencies.
- For each prefix sum, check how many earlier prefix sums equal `currentSum - k`.
- Return the total number of matching subarrays.

## 5. Top K Frequent Elements

**Difficulty:** Medium

**Problem Statement:** Given an integer array and an integer `k`, return the `k` most frequent elements. The answer may be returned in any order.

**Input:**
```text
nums = [1, 1, 1, 2, 2, 3]
k = 2
```

**Output:**
```text
[1, 2]
```

**Tasks:**
- Use a HashMap to count element frequencies.
- Identify the `k` elements with the highest frequencies.
- Consider using a heap or bucket-based approach after building the frequency map.

## 6. Longest Substring Without Repeating Characters

**Difficulty:** Medium

**Problem Statement:** Given a string, find the length of the longest substring that contains no repeated characters.

**Input:**
```text
s = "abcabcbb"
```

**Output:**
```text
3
```

**Tasks:**
- Use a HashSet or HashMap to track characters in the current window.
- Apply the sliding window technique to maintain a substring without duplicates.
- Return the maximum window length.

## 7. Isomorphic Strings

**Difficulty:** Medium

**Problem Statement:** Given two strings of equal length, determine whether characters in the first string can be consistently mapped to characters in the second string. Each character must map to exactly one character, and two different characters cannot map to the same character.

**Input:**
```text
s = "egg"
t = "add"
```

**Output:**
```text
true
```

**Tasks:**
- Use two HashMaps to track mappings in both directions, or equivalent tracking structures.
- Ensure mappings remain consistent.
- Return whether the strings are isomorphic.

## 8. Find All Pairs with a Given Sum

**Difficulty:** Medium

**Problem Statement:** Given an array of integers and a target sum, return all unique value pairs whose sum equals the target. Each pair should be reported once, even if the input contains duplicates.

**Input:**
```text
nums = [1, 5, 7, -1, 5]
target = 6
```

**Output:**
```text
[[-1, 7], [1, 5]]
```

**Tasks:**
- Use a HashSet or frequency HashMap to track numbers already encountered.
- Identify matching complements.
- Avoid reporting duplicate pairs.

## 9. Determine Whether an Array Is a Subset of Another

**Difficulty:** Medium

**Problem Statement:** Given two arrays, determine whether the second array is a subset of the first. Duplicate counts must be respected.

**Input:**
```text
arr1 = [1, 2, 2, 3, 4]
arr2 = [2, 2, 4]
```

**Output:**
```text
true
```

**Tasks:**
- Use a HashMap to count the frequency of each value in the first array.
- Check and reduce the required frequency for each value in the second array.
- Return `false` if any required occurrence is unavailable.

## 10. Count Distinct Elements in Every Window

**Difficulty:** Medium

**Problem Statement:** Given an array and a window size `k`, return the number of distinct elements in every contiguous window of size `k`.

**Input:**
```text
nums = [1, 2, 1, 3, 4, 2, 3]
k = 4
```

**Output:**
```text
[3, 4, 4, 3]
```

**Tasks:**
- Use a sliding window and a HashMap to maintain element frequencies.
- Add the next element and remove the element leaving the window.
- The number of keys with positive frequency is the distinct count for that window.

## Completion Checklist

- [ ] Solve Two Sum using a HashMap.
- [ ] Group values using a common key.
- [ ] Apply HashSet to consecutive-sequence problems.
- [ ] Use prefix sums with a frequency HashMap.
- [ ] Combine Hashing with heaps or bucket-based approaches.
- [ ] Combine Hashing with sliding window.
- [ ] Maintain consistent mappings between two collections.
- [ ] Handle duplicates and frequencies correctly.
