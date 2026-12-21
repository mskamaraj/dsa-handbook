# 3. Binary Search Problem-Solving Patterns

Binary Search can solve more than exact lookup. The same boundary technique can find positions, ranges and answers.

| Pattern | What It Finds |
|---|---|
| Exact Search | Index of a target in sorted data |
| First Occurrence | Leftmost index where the target appears |
| Last Occurrence | Rightmost index where the target appears |
| Lower Bound | First element greater than or equal to the target |
| Upper Bound | First element strictly greater than the target |
| Floor | Largest element less than or equal to the target |
| Ceiling | Smallest element greater than or equal to the target |
| Closest Element | Element with the smallest distance from the target |
| Binary Search on Answer | Minimum or maximum feasible answer in a monotonic search space |

## Data Structures and Search Spaces

- **Sorted arrays and indexed sequences:** Suitable because elements can be accessed directly by index.
- **Sorted matrices:** Can use Binary Search when the matrix has a suitable row-wise or globally sorted structure.
- **Linked lists:** Usually not efficient because reaching the middle requires traversal.
- **Hash-based structures:** Not suitable for Binary Search because they do not maintain sorted positional order.
- **Answer ranges:** Can use Binary Search when a feasibility check changes monotonically across the range.

## A Useful Way to Recognize the Pattern

Ask these questions:

1. Is the input sorted, or can I define an ordered range of possible answers?
2. Can a comparison or condition tell me which half to discard?
3. Does the remaining search space preserve the possibility of finding the answer?

If the answer is yes, Binary Search may be a suitable approach.

## Practice

- [Easy Problems](exercises/easy.md)
- [Medium Problems](exercises/medium.md)
- [Hard Problems](exercises/hard.md)
