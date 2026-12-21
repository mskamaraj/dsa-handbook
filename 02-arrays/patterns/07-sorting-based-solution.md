# Pattern 7: Sorting-Based Techniques

## 1. Pattern

Sorting-Based Techniques use sorting to organize array elements and simplify problem-solving.

Sorting helps identify duplicates, find pairs or triplets, merge intervals, and make comparisons more efficient.

In many problems, sorting is combined with other techniques such as Two Pointers or Binary Search.

**Common use cases:**

- Finding pairs or triplets that satisfy a condition.
- Removing or identifying duplicates.
- Merging overlapping intervals.
- Finding the closest elements.
- Organizing elements based on specific conditions.

**How does it work?**

1. Sort the input array.
2. Identify the structure or relationship between sorted elements.
3. Apply Two Pointers, Binary Search, or a single traversal.
4. Handle duplicates where necessary.
5. Return the required result.

## 2. Solution: 3Sum

**Problem:** Given an integer array, find all unique triplets whose sum equals zero.

Consider this example:

**Input:**

`arr = [-1, 0, 1, 2, -1, -4]`

**Output:**

`[[-1, -1, 2], [-1, 0, 1]]`

**How do we solve this using sorting?**

First, sort the array:

`[-4, -1, -1, 0, 1, 2]`

Then:

1. Fix one element using the `i` pointer.
2. Initialize `left = i + 1`.
3. Initialize `right = n - 1`.
4. Calculate the sum of the three elements.
5. If the sum is zero, store the triplet and move both pointers.
6. If the sum is less than zero, move `left` forward.
7. If the sum is greater than zero, move `right` backward.
8. Skip duplicate elements to avoid duplicate triplets.

**Java Solution:**

```java
public List<List<Integer>> threeSum(int[] arr) {
    List<List<Integer>> result = new ArrayList<>();

    Arrays.sort(arr);

    for (int i = 0; i < arr.length - 2; i++) {

        if (i > 0 && arr[i] == arr[i - 1]) {
            continue;
        }

        int left = i + 1;
        int right = arr.length - 1;

        while (left < right) {
            int sum = arr[i] + arr[left] + arr[right];

            if (sum == 0) {
                result.add(Arrays.asList(
                    arr[i], arr[left], arr[right]
                ));

                left++;
                right--;

                while (left < right &&
                        arr[left] == arr[left - 1]) {
                    left++;
                }

                while (left < right &&
                        arr[right] == arr[right + 1]) {
                    right--;
                }

            } else if (sum < 0) {
                left++;
            } else {
                right--;
            }
        }
    }

    return result;
}
```

**How does the solution work?**

1. Sort the array to make pointer movement predictable.
2. Fix one element at a time.
3. Use two pointers to find the remaining two elements.
4. Move pointers based on whether the sum is smaller or larger than the target.
5. Skip duplicates to ensure unique triplets.

**Complexity Analysis:**

- Time Complexity: `O(N²)` — Sorting takes `O(N log N)` and the Two Pointer traversal takes `O(N²)`.
- Auxiliary Space Complexity: `O(1)` excluding sorting implementation details and result storage.

## 3. Exercises to Practice

1. **Two Sum:** Given an array and a target, find two elements whose sum equals the target.
2. **Remove Duplicates from Sorted Array:** Remove duplicate elements from a sorted array in place.
3. **Merge Intervals:** Merge all overlapping intervals.
4. **Meeting Rooms:** Determine whether a person can attend all scheduled meetings.
5. **Minimum Difference Between Two Elements:** Find the minimum absolute difference between any two elements.
6. **Find the Kth Largest Element:** Find the Kth largest element in an unsorted array.
7. **Largest Number:** Arrange non-negative integers to form the largest possible number.
8. **Closest Pair Sum:** Find the pair whose sum is closest to a given target.

## 4. Solutions to Practice Exercises

### 4.1 Two Sum

This approach sorts the elements while retaining their original indexes.

```java
public int[] twoSum(int[] arr, int target) {
    int[][] values = new int[arr.length][2];

    for (int i = 0; i < arr.length; i++) {
        values[i][0] = arr[i];
        values[i][1] = i;
    }

    Arrays.sort(values, (a, b) ->
        Integer.compare(a[0], b[0])
    );

    int left = 0;
    int right = values.length - 1;

    while (left < right) {
        int sum = values[left][0] + values[right][0];

        if (sum == target) {
            return new int[]{
                values[left][1],
                values[right][1]
            };
        } else if (sum < target) {
            left++;
        } else {
            right--;
        }
    }

    return new int[]{-1, -1};
}
```

### 4.2 Remove Duplicates from Sorted Array

```java
public int removeDuplicates(int[] arr) {
    if (arr.length == 0) {
        return 0;
    }

    int left = 0;

    for (int right = 1; right < arr.length; right++) {
        if (arr[right] != arr[left]) {
            left++;
            arr[left] = arr[right];
        }
    }

    return left + 1;
}
```

### 4.3 Merge Intervals

```java
public int[][] merge(int[][] intervals) {
    if (intervals.length == 0) {
        return new int[0][0];
    }

    Arrays.sort(intervals,
        (a, b) -> Integer.compare(a[0], b[0]));

    List<int[]> result = new ArrayList<>();

    int[] current = intervals[0];

    for (int i = 1; i < intervals.length; i++) {

        if (intervals[i][0] <= current[1]) {
            current[1] = Math.max(
                current[1],
                intervals[i][1]
            );
        } else {
            result.add(current);
            current = intervals[i];
        }
    }

    result.add(current);

    return result.toArray(new int[result.size()][]);
}
```

### 4.4 Meeting Rooms

```java
public boolean canAttendMeetings(int[][] intervals) {
    Arrays.sort(intervals,
        (a, b) -> Integer.compare(a[0], b[0]));

    for (int i = 1; i < intervals.length; i++) {
        if (intervals[i][0] < intervals[i - 1][1]) {
            return false;
        }
    }

    return true;
}
```

### 4.5 Minimum Difference Between Two Elements

```java
public int minDifference(int[] arr) {
    if (arr.length < 2) {
        return -1;
    }

    Arrays.sort(arr);

    int minDifference = Integer.MAX_VALUE;

    for (int i = 1; i < arr.length; i++) {
        minDifference = Math.min(
            minDifference,
            arr[i] - arr[i - 1]
        );
    }

    return minDifference;
}
```

### 4.6 Find the Kth Largest Element

```java
public int findKthLargest(int[] arr, int k) {
    if (k <= 0 || k > arr.length) {
        throw new IllegalArgumentException("Invalid k");
    }

    Arrays.sort(arr);

    return arr[arr.length - k];
}
```

### 4.7 Largest Number

```java
public String largestNumber(int[] nums) {
    String[] values = new String[nums.length];

    for (int i = 0; i < nums.length; i++) {
        values[i] = String.valueOf(nums[i]);
    }

    Arrays.sort(values, (a, b) ->
        (b + a).compareTo(a + b)
    );

    if (values.length > 0 && values[0].equals("0")) {
        return "0";
    }

    return String.join("", values);
}
```

### 4.8 Closest Pair Sum

```java
public int[] closestPairSum(int[] arr, int target) {
    if (arr.length < 2) {
        return new int[0];
    }

    Arrays.sort(arr);

    int left = 0;
    int right = arr.length - 1;

    int minDifference = Integer.MAX_VALUE;
    int[] result = new int[2];

    while (left < right) {
        int sum = arr[left] + arr[right];
        int difference = Math.abs(sum - target);

        if (difference < minDifference) {
            minDifference = difference;
            result[0] = arr[left];
            result[1] = arr[right];
        }

        if (sum < target) {
            left++;
        } else if (sum > target) {
            right--;
        } else {
            break;
        }
    }

    return result;
}
```

## 5. Additional Problems to Practice

1. **4Sum**
2. **3Sum Closest**
3. **Insert Interval**
4. **Non-overlapping Intervals**
5. **Sort Colors**
6. **Minimum Number of Arrows to Burst Balloons**
7. **Find K Closest Elements**

---

**Learning Goal:** Understand how sorting simplifies array problems and learn to combine sorting with Two Pointers and other techniques to develop efficient solutions.
