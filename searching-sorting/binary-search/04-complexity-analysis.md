# 4. Binary Search Complexity Analysis

Binary Search reduces the search space by approximately half after every comparison.

For an input of size `N`, the search space reduces as follows:

`N → N/2 → N/4 → N/8 → ... → 1`

The number of steps is proportional to `log₂ N`.

## Time Complexity

| Case | Complexity | Explanation |
|---|---|---|
| Best Case | O(1) | The target is found at the middle in the first comparison. |
| Average Case | O(log N) | The search space is repeatedly reduced by half. |
| Worst Case | O(log N) | The algorithm continues until the target is found or the range becomes empty. |

## Space Complexity

| Implementation | Auxiliary Space | Explanation |
|---|---|---|
| Iterative | O(1) | Uses a fixed number of variables. |
| Recursive | O(log N) | Recursive calls use the call stack. |

**Key takeaway:** Binary Search provides logarithmic search time when the search space can be halved efficiently. The iterative implementation uses constant extra space.
