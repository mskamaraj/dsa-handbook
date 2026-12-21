# 2. Binary Search Implementation

The iterative implementation maintains two boundaries: `left` and `right`. The search continues while the range is valid.

## Iterative Implementation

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

- If the middle value equals the target, return its index.
- If the middle value is smaller, search the right half.
- If the middle value is larger, search the left half.
- If the range becomes empty, the target is not present.

## Recursive Implementation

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

Call it with:

```java
int index = binarySearch(arr, target, 0, arr.length - 1);
```

**Important:** The array must be sorted in ascending order for these implementations. The iterative version uses constant extra space, while the recursive version uses call stack space.
