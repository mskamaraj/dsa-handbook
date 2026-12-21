# Array Problem-Solving Patterns

Array problems become easier when you recognize the type of operation or optimization required. Start by identifying the expected output, input characteristics and constraints, then choose a suitable problem-solving pattern.

## 1. Identify the Right Pattern

| Look for these clues in the problem | Pattern | Typical Problems |
|---|---|---|
| You can solve the problem by processing each element once while maintaining a running result. | [Single Pass](patterns/single-pass.md) | Best Time to Buy and Sell Stock, Find Maximum and Minimum |
| You need to compare elements from opposite ends or maintain two positions. | [Two Pointer](patterns/two-pointer.md) | Two Sum (Sorted Array), Remove Duplicates, Container With Most Water |
| You need to process contiguous elements or find a subarray satisfying a condition. | [Sliding Window](patterns/sliding-window.md) | Maximum Sum Subarray, Longest Substring, Minimum Window |
| You need cumulative sums to answer range queries or solve subarray sum problems. | [Prefix Sum](patterns/prefix-sum.md) | Range Sum Query, Subarray Sum Equals K |
| You need to find the maximum sum of a contiguous subarray. | [Kadane's Algorithm](patterns/kadanes-algorithm.md) | Maximum Subarray |
| You need to arrange elements or use their sorted order to simplify comparisons. | [Sorting-Based Techniques](patterns/sorting-based-techniques.md) | 3Sum, Merge Intervals, Find Duplicates |

These clues suggest a starting approach; they are not strict rules. A problem may fit more than one pattern. Check the input, expected output and constraints before choosing.

## 2. Learn the Patterns

Each guide explains the core idea, walks through an example in Java, analyzes complexity and provides exercises to practise.

1. [Single Pass](patterns/single-pass.md)
2. [Two Pointer](patterns/two-pointer.md)
3. [Sliding Window](patterns/sliding-window.md)
4. [Prefix Sum](patterns/prefix-sum.md)
5. [Kadane's Algorithm](patterns/kadanes-algorithm.md)
6. [Sorting-Based Techniques](patterns/sorting-based-techniques.md)

## 3. Practice Approach

For each pattern:

1. Understand the core idea.
2. Identify the problem characteristics that suggest the pattern.
3. Trace the worked example manually.
4. Try the exercises without looking at the solutions.
5. Compare brute-force and optimized approaches.
6. Analyze time and space complexity.

**Learning Goal:** Recognize common Array problem-solving patterns, select an appropriate approach, and independently solve unfamiliar coding interview problems.
