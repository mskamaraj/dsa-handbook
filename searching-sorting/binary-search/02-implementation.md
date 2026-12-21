# Chapter – Binary Search Implementation

## 1. Implementing Binary Search

Binary Search can be implemented using two approaches:

1. Iterative approach
2. Recursive approach

Both approaches search a sorted array by repeatedly reducing the search space by half.

### 1.1. How does Binary Search work?

Binary Search maintains two pointers:

- `left`: Starting index of the search range.
- `right`: Ending index of the search range.
- `mid`: Middle index of the search range.

At every iteration:

1. Calculate the middle index.
2. Compare the middle element with the target.
3. If both are equal, return the middle index.
4. If the target is greater, search the right half.
5. If the target is smaller, search the left half.
6. Continue until the target is found or the search range becomes empty.

### 1.2. Iterative Implementation

The iterative approach uses a `while` loop to repeat the search process.

**Java Implementation:**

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

**Understanding the implementation:**

| Condition | Action |
|---|---|
| `arr[mid] == target` | Target found. Return `mid`. |
| `arr[mid] < target` | Search the right half by updating `left = mid + 1`. |
| `arr[mid] > target` | Search the left half by updating `right = mid - 1`. |
| `left > right` | Search range is empty. Return `-1`. |

### 1.3. Dry Run – Iterative Approach

Find the target value `9` in the following sorted array:

```text
Array:  [1, 3, 5, 7, 9, 11, 13]
Target: 9
```

| Step | Left | Right | Mid | arr[mid] | Action |
|---:|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 3 | 7 | Search right half |
| 2 | 4 | 6 | 5 | 11 | Search left half |
| 3 | 4 | 4 | 4 | 9 | Target found |

**Output:** `4`

The target value `9` is found at index `4`.

### 1.4. Recursive Implementation

The recursive approach solves the problem by calling the same function with a smaller search range.

**Java Implementation:**

```java
public static int binarySearch(int[] arr, int target, int left, int right) {
    if (left > right) {
        return -1;
    }

    int mid = left + (right - left) / 2;

    if (arr[mid] == target) {
        return mid;
    }

    if (arr[mid] < target) {
        return binarySearch(arr, target, mid + 1, right);
    }

    return binarySearch(arr, target, left, mid - 1);
}
```

**How to call the recursive method:**

```java
int index = binarySearch(arr, target, 0, arr.length - 1);
```

**Understanding the implementation:**

1. Check whether the search range is empty. If `left > right`, return `-1`.
2. Calculate the middle index.
3. If the middle element matches the target, return its index.
4. If the target is greater, recursively search the right half.
5. Otherwise, recursively search the left half.

### 1.5. Iterative vs Recursive Approach

| Aspect | Iterative | Recursive |
|---|---|---|
| Technique | Uses a loop | Uses function calls |
| Stopping condition | `left > right` in the loop condition | Base case: `left > right` |
| Extra space | O(1) | O(log N) call stack |
| Performance | Avoids recursive call overhead | Has recursive call overhead |
| Readability | Uses loop and boundary updates | Expresses the divide-and-conquer approach directly |

**Important Points:**

- The input array must be sorted in ascending order for these implementations.
- The returned index is zero-based.
- If the target is not present, the method returns `-1`.
- If duplicate values exist, these implementations may return any matching occurrence.
- Use `left + (right - left) / 2` to calculate the middle index safely and avoid potential integer overflow.

---

## 2. Examples and Practice

### 2.1. Practice Exercise 1

Consider the following sorted array:

```text
Array:  [4, 8, 12, 16, 20, 24, 28]
Target: 20
```

**Questions:**

1. What are the initial values of `left` and `right`?
2. What is the middle index in the first iteration?
3. Which half should be searched next?
4. How many iterations are required to find the target?
5. What index is returned?

### 2.2. Practice Exercise 2

Consider the following sorted array:

```text
Array:  [3, 6, 9, 12, 15, 18, 21, 24]
Target: 14
```

**Questions:**

1. What are the initial values of `left` and `right`?
2. What is the middle element in the first iteration?
3. How does the search range change after each comparison?
4. When does the loop stop?
5. What value is returned when the target is not present?

### 2.3. Practice Exercise 3

Consider the following sorted array with duplicate values:

```text
Array:  [2, 4, 4, 4, 6, 8, 10]
Target: 4
```

**Questions:**

1. What is the middle index in the first iteration?
2. Does the implementation always return the first occurrence?
3. Can it return a different matching index?
4. What changes would be needed to find the first occurrence?

---

## 3. Quick Revision

| Concept | Remember |
|---|---|
| `left` | Starting index of the search range |
| `right` | Ending index of the search range |
| `mid` | Middle index of the current search range |
| Search right | Update `left = mid + 1` |
| Search left | Update `right = mid - 1` |
| Target not found | Return `-1` |
| Iterative space complexity | O(1) |
| Recursive space complexity | O(log N) |

**Challenge:** Implement Binary Search using both iterative and recursive approaches. Dry-run each implementation with a target that exists and another target that does not exist.
