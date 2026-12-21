# 1. Introduction to Binary Search

Binary Search is an efficient algorithm used to find an element in a **sorted search space**. Instead of checking every element, it repeatedly eliminates half of the remaining possibilities.

## How It Works

Consider the sorted array:

`[10, 20, 30, 40, 50, 60, 70]`

Target: `50`

1. Start with `left = 0` and `right = 6`. The middle index is `3`, and the middle value is `40`.
2. Since `50 > 40`, continue searching the right half.
3. The new middle index is `5`, and the middle value is `60`.
4. Since `50 < 60`, continue searching the left part of this range.
5. The remaining middle value is `50`. The target is found at index `4`.

At each step, Binary Search compares the target with the middle element and discards the half that cannot contain the answer.

## When Can We Use It?

- The data is sorted, so comparisons tell us which half can be discarded.
- Or the possible answers form a monotonic search space: once a condition changes from false to true (or true to false), it does not change back.

**Remember:** Binary Search is an algorithm, not a data structure. Its key idea is safely eliminating half of the remaining search space at each step.
