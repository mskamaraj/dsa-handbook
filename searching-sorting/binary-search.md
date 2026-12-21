# Binary Search

Binary Search is an efficient algorithm for finding an element in a **sorted search space**. Instead of checking every element, it repeatedly eliminates half of the remaining search space.

## 1. How Binary Search Works

For a sorted array `[10, 20, 30, 40, 50, 60, 70]`, search for `50`.

1. Set `left = 0` and `right = 6`. Calculate the middle index: `mid = 3`. The middle value is `40`.
2. Since `50 > 40`, discard the left half and continue with indices `4` to `6`.
3. Calculate `mid = 5`. The middle value is `60`.
4. Since `50 < 60`, continue with indices `4` to `4`.
5. The middle value is now `50`. The target is found at index `4`.

At each step, compare the middle value with the target and keep only the half that can contain the answer.

## 2. Sample Implementation

### Iterative Binary Search

```java
public static int binarySearch(int[] arr, int target) {
    int left = 0;
    int right = arr.length - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (arr[mid] == target) {
            return mid;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return -1;
}
```

The method returns the index of the target, or `-1` if it is not present. The expression `left + (right - left) / 2` calculates the middle index while avoiding potential integer overflow.

## 3. Time and Space Complexity

| Case | Time Complexity | Explanation |
|---|---|---|
| Best | O(1) | The target is at the middle in the first check. |
| Average | O(log N) | The search space is repeatedly halved. |
| Worst | O(log N) | The algorithm continues until the target is found or the range is empty. |

**Space Complexity**
- Iterative Binary Search: **O(1)** auxiliary space.
- Recursive Binary Search: **O(log N)** auxiliary space due to the call stack.

## 4. Applications and Problem-Solving Patterns

Binary Search is useful when the search space is sorted or when a problem has a **monotonic property** that lets us discard half of the possible answers.

Common patterns include:

| Pattern | Purpose |
|---|---|
| Exact Search | Find a target value in a sorted collection. |
| First Occurrence | Find the leftmost position of a target, including duplicates. |
| Last Occurrence | Find the rightmost position of a target, including duplicates. |
| Lower Bound | Find the first element greater than or equal to the target. |
| Upper Bound | Find the first element strictly greater than the target. |
| Floor and Ceiling | Find the closest values on either side of the target. |
| Closest Element | Find the value with the smallest distance from the target. |
| Binary Search on Answer | Find the smallest or largest feasible answer when feasibility changes monotonically. |

### Data Structures and Search Spaces

- **Sorted arrays and indexed sequences:** Suitable because an element can be accessed directly by index.
- **Sorted matrices:** Binary Search can be used when the matrix has an appropriate row-wise or globally sorted structure.
- **Linked lists:** Usually not efficient because reaching the middle requires traversal.
- **Hash-based structures:** Not suitable for Binary Search because they do not maintain sorted positional order.
- **Answer ranges:** Binary Search can be applied to a range of possible answers when a monotonic feasibility check is available.

**Remember:** Binary Search is an algorithm, not a data structure. A sorted collection is a common use case, but the key requirement is the ability to eliminate half of the remaining search space safely.

## 5. Practice Exercises

Practice the problems by difficulty:

- [Easy Problems](binary-search/exercises/easy.md)
- [Medium Problems](binary-search/exercises/medium.md)
- [Hard Problems](binary-search/exercises/hard.md)
