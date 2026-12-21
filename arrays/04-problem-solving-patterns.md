# Array Problem-Solving Patterns

Array problems become easier when you recognize the type of operation or optimization required. Start by identifying the expected output, input characteristics and constraints, then choose a suitable problem-solving pattern.

## 1. Identify the Right Pattern

| Look for these clues in the problem | Pattern | Typical Problems |
|---|---|---|
| You can solve the problem by processing each element once while maintaining a running result. | [Single Pass](patterns/01-single-pass.md) | Best Time to Buy and Sell Stock, Find Maximum and Minimum |
| You need to compare elements from opposite ends or maintain two positions. | [Two Pointer](patterns/02-two-pointer.md) | Two Sum (Sorted Array), Remove Duplicates, Container With Most Water |
| You need to process a contiguous section with a predefined window length. | [Fixed-Size Sliding Window](patterns/03-sliding-window-fixed-size.md) | Maximum Sum Subarray of Size K, Maximum Number of Vowels |
| The window needs to expand or shrink based on a condition. | [Variable-Size Sliding Window](patterns/04-sliding-window-variable-size.md) | Longest Substring Without Repeating Characters, Minimum Size Subarray Sum |
| You need cumulative sums to answer range queries or solve subarray problems. | [Prefix Sum](patterns/05-prefix-sum.md) | Running Sum, Range Sum Query, Equilibrium Index |
| You need to find the maximum sum of a contiguous subarray. | [Kadane's Algorithm](patterns/06-kadanes-algorithm.md) | Maximum Subarray |
| You need to arrange elements or use their sorted order to simplify comparisons. | [Sorting-Based Techniques](patterns/07-sorting-based-solution.md) | 3Sum, Merge Intervals, Find Duplicates |

These clues suggest a starting approach; they are not strict rules. A problem may fit more than one pattern. Check the input, expected output and constraints before choosing.

## 2. Learn the Patterns

Each guide explains the core idea, walks through an example in Java, analyzes complexity and provides exercises to practise.

1. [Single Pass](patterns/01-single-pass.md)
2. [Two Pointer](patterns/02-two-pointer.md)
3. [Fixed-Size Sliding Window](patterns/03-sliding-window-fixed-size.md)
4. [Variable-Size Sliding Window](patterns/04-sliding-window-variable-size.md)
5. [Prefix Sum](patterns/05-prefix-sum.md)
6. [Kadane's Algorithm](patterns/06-kadanes-algorithm.md)
7. [Sorting-Based Techniques](patterns/07-sorting-based-solution.md)

## 3. Practice Problems

Each pattern has 15 dedicated practice problems: 5 Easy, 5 Medium and 5 Hard. Try solving the problems independently before checking discussions or solutions.

| Pattern | 🟢 Easy | 🟡 Medium | 🔴 Hard |
|---|---|---|---|
| Single Pass | [Practice](exercises/single-pass/easy.md) | [Practice](exercises/single-pass/medium.md) | [Practice](exercises/single-pass/hard.md) |
| Two Pointer | [Practice](exercises/two-pointer/easy.md) | [Practice](exercises/two-pointer/medium.md) | [Practice](exercises/two-pointer/hard.md) |
| Fixed-Size Sliding Window | [Practice](exercises/fixed-size-sliding-window/easy.md) | [Practice](exercises/fixed-size-sliding-window/medium.md) | [Practice](exercises/fixed-size-sliding-window/hard.md) |
| Variable-Size Sliding Window | [Practice](exercises/variable-size-sliding-window/easy.md) | [Practice](exercises/variable-size-sliding-window/medium.md) | [Practice](exercises/variable-size-sliding-window/hard.md) |
| Prefix Sum | [Practice](exercises/prefix-sum/easy.md) | [Practice](exercises/prefix-sum/medium.md) | [Practice](exercises/prefix-sum/hard.md) |
| Kadane's Algorithm | [Practice](exercises/kadanes-algorithm/easy.md) | [Practice](exercises/kadanes-algorithm/medium.md) | [Practice](exercises/kadanes-algorithm/hard.md) |
| Sorting-Based Techniques | [Practice](exercises/sorting-based/easy.md) | [Practice](exercises/sorting-based/medium.md) | [Practice](exercises/sorting-based/hard.md) |

## 4. Practice Approach

For each pattern:

1. Understand the core idea.
2. Identify the problem characteristics that suggest the pattern.
3. Trace the worked example manually.
4. Try the exercises without looking at the solutions.
5. Compare brute-force and optimized approaches.
6. Analyze time and space complexity.

**Learning Goal:** Recognize common Array problem-solving patterns, select an appropriate approach, and independently solve unfamiliar coding interview problems.
