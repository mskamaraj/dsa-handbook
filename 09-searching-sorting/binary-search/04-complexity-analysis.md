# 4. Binary Search Complexity Analysis

Binary Search works on a **sorted search space**. At every step, it compares the target with the middle element and eliminates approximately half of the remaining search space.

## 1. How Do We Calculate the Time Complexity?

Suppose the input contains N elements. After each iteration, the search space is reduced by half:

```text
N → N/2 → N/4 → N/8 → ... → 1
```

Let K be the number of iterations. After K reductions:

```text
N / 2^K = 1
N = 2^K
K = log₂ N
```

Therefore, the number of iterations grows logarithmically with the input size.

**Time Complexity: O(log N)**

The base of the logarithm is omitted in Big O notation because changing the base introduces only a constant factor.

### Example: Search Space of 16 Elements

| Iteration | Remaining Search Space |
|---:|---:|
| Start | 16 |
| 1 | 8 |
| 2 | 4 |
| 3 | 2 |
| 4 | 1 |

So, log₂ 16 = 4. It takes approximately four reductions to reduce a search space of 16 elements to one.

### How the Number of Steps Grows

| Input Size (N) | Approximate Maximum Reductions |
|---:|---:|
| 8 | 3 |
| 16 | 4 |
| 32 | 5 |
| 1,024 | 10 |
| 1,000,000 | 20 |

Even when the input size becomes very large, the number of iterations increases slowly.

## 2. Time Complexity

| Case | Complexity | Explanation |
|---|---|---|
| Best Case | O(1) | The target is found at the middle in the first comparison. |
| Average Case | O(log N) | The search space is repeatedly reduced by half. |
| Worst Case | O(log N) | The algorithm continues until the target is found or the search range becomes empty. |

### Best Case – O(1)

If the target is the middle element, Binary Search finds it in the first comparison. Only one comparison is required.

### Average Case – O(log N)

The target may be found after multiple iterations. Each iteration eliminates approximately half of the remaining elements, so the number of comparisons grows logarithmically with N.

### Worst Case – O(log N)

The target may be found near the end of the search process, or it may not exist in the array. The algorithm continues reducing the search range until it finds the target or the range becomes empty. The maximum number of iterations is proportional to log₂ N.

## 3. Space Complexity

Space complexity describes the extra memory used by the algorithm.

| Implementation | Auxiliary Space | Explanation |
|---|---|---|
| Iterative | O(1) | Uses a fixed number of variables such as left, right and mid. |
| Recursive | O(log N) | Recursive calls use the call stack. The maximum recursion depth is logarithmic. |

## 4. Key Takeaways

- Binary Search requires a sorted search space or a suitable monotonic condition.
- It eliminates approximately half of the remaining search space in every iteration.
- Best-case time complexity is O(1).
- Average- and worst-case time complexity are O(log N).
- Iterative Binary Search uses O(1) auxiliary space.
- Recursive Binary Search uses O(log N) auxiliary space because of the call stack.

**Remember:** Binary Search is more scalable than Linear Search for large sorted arrays. Linear Search takes O(N) time in the worst case, while Binary Search takes O(log N).
