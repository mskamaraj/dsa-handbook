# String Exercises – Hard

## 1. Minimum Window Substring

Given strings s and t, find the smallest substring of s that contains every character in t, including duplicate character requirements. Return an empty string if no such window exists.

**Input:** `s = "ADOBECODEBANC", t = "ABC"`  
**Output:** `"BANC"`

## 2. Longest Repeating Character Replacement

Given a string containing uppercase English letters and an integer k, find the length of the longest substring that can be made of one repeated character by replacing at most k characters.

**Input:** `s = "AABABBA", k = 1`  
**Output:** `4`

## 3. Find the Index of the First Occurrence

Given a text string and a pattern string, return the index of the first occurrence of the pattern in the text. Return -1 if the pattern does not occur.

**Input:** `text = "sadbutsad", pattern = "sad"`  
**Output:** `0`

## 4. KMP Pattern Matching

Implement the Knuth-Morris-Pratt algorithm to find the first occurrence of a pattern in a text. Build the longest proper prefix which is also a suffix (LPS) array.

**Input:** `text = "abxabcabcaby", pattern = "abcaby"`  
**Output:** `6`

## 5. Longest Valid Parentheses

Given a string containing only '(' and ')', find the length of the longest valid (well-formed) parentheses substring.

**Input:** `")()())"`  
**Output:** `4`

## 6. Distinct Subsequences

Given strings s and t, count how many distinct subsequences of s equal t. Characters must retain their original relative order.

**Input:** `s = "rabbbit", t = "rabbit"`  
**Output:** `3`

## 7. Edit Distance

Given two strings, find the minimum number of operations required to convert the first string into the second. Allowed operations are insertion, deletion and replacement of one character.

**Input:** `word1 = "horse", word2 = "ros"`  
**Output:** `3`

## 8. Palindrome Partitioning II

Given a string, find the minimum number of cuts needed to divide it into substrings such that every substring is a palindrome.

**Input:** `"aab"`  
**Output:** `1`

## 9. Word Break

Given a string and a dictionary of words, determine whether the string can be segmented into a sequence of one or more dictionary words. Dictionary words may be reused.

**Input:** `s = "leetcode", dictionary = ["leet", "code"]`  
**Output:** `true`

## 10. Regular Expression Matching

Given a string s and a pattern p containing '.' and '*', implement matching where '.' matches any single character and '*' means zero or more occurrences of the preceding element. The entire string must match.

**Input:** `s = "aab", p = "c*a*b"`  
**Output:** `true`
