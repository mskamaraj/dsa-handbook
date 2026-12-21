# Hashing – Exercises (Hard)

[← Back to Hashing Course](../../README.md)

## 1. Minimum Window Substring

**Difficulty:** Hard

**Problem Statement:** Given two strings `s` and `t`, find the smallest substring of `s` that contains every character in `t), including duplicate character counts. Return an empty string if no such window exists.

**Input:**
```text
s = "ADOBECODEBANC"
t = "ABC"
```

**Output:**
```text
"BANC"
```

**Tasks:**
- Use a HashMap to track required and current character frequencies.
- Apply a sliding window to expand and shrink the candidate substring.
- Return the smallest valid window.

## 2. Longest Substring with At Most K Distinct Characters

**Difficulty:** Hard

**Problem Statement:** Given a string and an integer `k`, find the length of the longest substring containing at most `k` distinct characters.

**Input:**
```text
s = "eceba"
k = 2
```

**Output:**
```text
3
```

**Tasks:**
- Use a HashMap to maintain character frequencies in the current window.
- Expand the window to include new characters.
- Shrink the window when it contains more than `k` distinct characters.
- Track the maximum valid window length.

## 3. Four Sum II

**Difficulty:** Hard

**Problem Statement:** Given four integer arrays, count the number of tuples `(i, j, k, l)` such that `A[i] + B[j] + C[k] + D[l] = 0).

**Input:**
```text
A = [1, 2]
B = [-2, -1]
C = [-1, 2]
D = [0, 2]
```

**Output:**
```text
2
```

**Tasks:**
- Use a HashMap to store the frequencies of all pair sums from the first two arrays.
- Iterate through pair sums from the remaining two arrays.
- Look up the frequency of the required complement and add it to the answer.

## 4. Count Subarrays with XOR Equal to K

**Difficulty:** Hard

**Problem Statement:** Given an integer array and a target `k`, count the number of contiguous subarrays whose bitwise XOR equals `k`.

**Input:**
```text
nums = [4, 2, 2, 6, 4]
k = 6
```

**Output:**
```text
4
```

**Tasks:**
- Maintain a running prefix XOR.
- Use a HashMap to store the frequency of previously seen prefix XOR values.
- For each position, count earlier prefix XORs equal to `currentXor ^ k`.

## 5. Longest Subarray with Sum Equal to K

**Difficulty:** Hard

**Problem Statement:** Given an integer array that may contain positive, negative, and zero values, find the length of the longest contiguous subarray whose sum equals `k`.

**Input:**
```text
nums = [10, 5, 2, 7, 1, 9]
k = 15
```

**Output:**
```text
4
```

**Tasks:**
- Use a HashMap to store the earliest index at which each prefix sum occurs.
- For each position, check whether the prefix sum minus `k` has been seen.
- Track the maximum subarray length.

## 6. Substring Concatenation of All Words

**Difficulty:** Hard

**Problem Statement:** Given a string `s` and an array of words of equal length, find all starting indices where a substring is formed by the concatenation of every word exactly once, in any order.

**Input:**
```text
s = "barfoothefoobarman"
words = ["foo", "bar"]
```

**Output:**
```text
[0, 9]
```

**Tasks:**
- Use a HashMap to store the required frequency of each word.
- Use sliding windows aligned to the word length.
- Track the words in each window and ensure their frequencies match the required counts.

## 7. Repeated DNA Sequences

**Difficulty:** Hard

**Problem Statement:** Given a DNA string containing characters `A`, `C`, `G`, and `T`, return all 10-character-long sequences that occur more than once. Return each repeated sequence only once.

**Input:**
```text
s = "AAAAACCCCCAAAAACCCCCCAAAAAGGGTTT"
```

**Output:**
```text
["AAAAACCCCC", "CCCCCAAAAA"]
```

**Tasks:**
- Use a HashSet to track sequences already encountered.
- Use another Set to track sequences identified as repeated.
- Return each repeated sequence once.

## 8. Maximum Points on a Line

**Difficulty:** Hard

**Problem Statement:** Given an array of points on a two-dimensional plane, find the maximum number of points that lie on the same straight line. Handle duplicate points.

**Input:**
```text
points = [[1,1], [2,2], [3,3], [3,4]]
```

**Output:**
```text
3
```

**Tasks:**
- For each anchor point, use a HashMap to count points by normalized slope.
- Normalize slope values using integer differences and their greatest common divisor.
- Handle vertical lines, horizontal lines, and duplicate points separately.
- Track the maximum number of collinear points.

## 9. Design an Insert, Delete, and GetRandom Structure

**Difficulty:** Hard

**Problem Statement:** Design a data structure that supports inserting a value, removing a value, and returning a random stored value. Each operation should run in average O(1) time. Assume values are unique.

**Input:**
```text
insert(10) -> true
insert(20) -> true
remove(10) -> true
getRandom() -> 20
```

**Output:**
```text
All operations complete in average O(1) time.
```

**Tasks:**
- Use an ArrayList to store values.
- Use a HashMap to map each value to its index in the ArrayList.
- Implement removal by replacing the removed element with the last element.
- Update the index mapping after each modification.
- Implement random selection from the ArrayList.

## 10. Find All Anagrams in a String

**Difficulty:** Hard

**Problem Statement:** Given strings `s` and `p`, return all starting indices in `s` where a substring of length `p.length()` is an anagram of `p`.

**Input:**
```text
s = "cbaebabacd"
p = "abc"
```

**Output:**
```text
[0, 6]
```

**Tasks:**
- Use frequency counting to represent the required characters.
- Apply a fixed-size sliding window over `s`.
- Update character frequencies as the window moves.
- Return the starting index whenever the window matches the required character counts.

## Completion Checklist

- [ ] Combine HashMap with variable-size sliding windows.
- [ ] Use pair-sum frequency maps to reduce nested loops.
- [ ] Apply prefix sums or prefix XOR with HashMap.
- [ ] Store earliest prefix positions to find longest subarrays.
- [ ] Track repeated sequences using Sets.
- [ ] Group geometric relationships using normalized keys.
- [ ] Design average O(1) operations using a HashMap and an array.
- [ ] Combine frequency counting with fixed-size sliding windows.
