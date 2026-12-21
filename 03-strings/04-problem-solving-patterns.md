# 04 – String Problem-Solving Patterns

String problems often become easier when you recognize a reusable pattern. First understand the input, expected output and constraints. Then select a suitable approach.

## 1. Frequency Counting / Hashing

**When to use:** When a problem asks about character counts, duplicates, anagrams or the number of occurrences.

**Example problems:**
- Valid Anagram
- First Unique Character
- Ransom Note
- Group Anagrams

**Approach:** Store character frequencies in an array or HashMap. For a known, limited character set such as lowercase English letters, a fixed-size frequency array can be used.

## 2. Two Pointer

**When to use:** When comparing characters from opposite ends or processing a String from two positions.

**Example problems:**
- Valid Palindrome
- Reverse String
- Is Subsequence

**Approach:** Start pointers at the required positions and move them toward each other or through the String based on the problem.

## 3. Sliding Window

**When to use:** When a problem asks about a contiguous substring, such as the longest or shortest substring satisfying a condition.

**Example problems:**
- Longest Substring Without Repeating Characters
- Minimum Window Substring
- Find All Anagrams in a String

**Approach:** Maintain a window using left and right pointers. Expand the window and shrink it when the condition requires.

## 4. Sorting-Based Technique

**When to use:** When the original order does not matter and sorting characters makes comparison easier.

**Example problems:**
- Valid Anagram
- Group Anagrams

**Approach:** Convert strings to character arrays, sort them and compare the sorted results. Consider the sorting cost when analyzing complexity.

## 5. Substring Search

**When to use:** When a problem asks whether a pattern occurs in a larger text or asks for its position.

**Example problems:**
- Find the Index of the First Occurrence in a String
- Repeated String Match

**Approach:** Start with a straightforward character-by-character comparison. For more advanced cases, learn algorithms such as KMP (Knuth-Morris-Pratt).

## 6. Prefix and Suffix

**When to use:** When the solution depends on common beginnings or endings of strings.

**Example problems:**
- Longest Common Prefix
- Prefix and Suffix Matching

**Approach:** Compare characters from the beginning or end, or precompute useful prefix/suffix information.

## 7. Pattern Identification Guide

| Problem Clue | Possible Pattern |
|---|---|
| Count characters or detect duplicates | Frequency Counting / Hashing |
| Compare or reverse from both ends | Two Pointer |
| Longest or shortest valid contiguous substring | Sliding Window |
| Order does not matter and sorted characters help | Sorting-Based Technique |
| Find one string inside another | Substring Search |
| Find shared beginnings or endings | Prefix and Suffix |

A problem may support more than one approach. Start with a straightforward solution, then evaluate whether another pattern improves its complexity.

## 8. Practice

- [Easy String Exercises](exercises/easy.md)
- [Medium String Exercises](exercises/medium.md)
- [Hard String Exercises](exercises/hard.md)

**Learning Goal:** Identify a suitable pattern for a string problem and explain why that approach works.
