# Two Pointer – Medium Exercises

These problems require coordinating two indexes to compare, match, partition, or process elements efficiently.

## 1. Sort Array by Parity II

**Problem:**

Given an array containing equal numbers of even and odd integers, rearrange it so that every even index contains an even number and every odd index contains an odd number. Return any valid arrangement.

**Input:**
`arr = [4, 2, 5, 7]`

**Output:**
One valid output: `[4, 5, 2, 7]`

**Constraints:**
- `2 <= arr.length <= 2 * 10^5`
- `arr.length` is even.
- Exactly half of the elements are even and half are odd.

## 2. Boats to Save People

**Problem:**

Each person has a weight, and each boat can carry at most two people with a combined weight no greater than the boat limit. Given the weights and the limit, return the minimum number of boats required.

**Input:**
`people = [3, 2, 2, 1], limit = 3`

**Output:**
`3`

**Explanation:** One boat carries weights 1 and 2. The remaining two people each need a separate boat.

**Constraints:**
- `1 <= people.length <= 5 * 10^4`
- `1 <= people[i] <= limit <= 3 * 10^4`

## 3. Compare Version Numbers

**Problem:**

Given two version strings made of numeric components separated by dots, compare them. Return `-1` if the first version is smaller, `1` if it is greater, and `0` if they are equal. Missing components should be treated as zero.

**Input:**
`version1 = "1.01", version2 = "1.001"`

**Output:**
`0`

**Explanation:** Leading zeros do not change a numeric component.

**Constraints:**
- `1 <= version1.length, version2.length <= 500`
- Each component contains only digits.
- Version strings contain at least one component.

## 4. Valid Palindrome II

**Problem:**

Given a string, determine whether it can become a palindrome by removing at most one character.

**Input:**
`s = "abca"`

**Output:**
`true`

**Explanation:** Removing either `'b'` or `'c'` produces a palindrome.

**Constraints:**
- `1 <= s.length <= 10^5`
- The string contains lowercase English letters.

## 5. Minimum Length of String After Deleting Similar Ends

**Problem:**

Given a string, repeatedly remove matching characters from both ends. In each operation, the first and last characters must be equal; remove the largest possible matching group of that character from both ends. Return the minimum length of the remaining string.

**Input:**
`s = "cabaabac"`

**Output:**
`0`

**Explanation:** Remove matching groups from both ends until the string becomes empty.

**Constraints:**
- `1 <= s.length <= 10^5`
- The string contains lowercase English letters.

---

**Practice Goal:** Identify what each pointer represents and define the condition for moving it. Aim for O(N) time after any required preprocessing.
