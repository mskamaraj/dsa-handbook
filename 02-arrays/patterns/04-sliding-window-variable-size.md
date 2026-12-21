# Pattern 4: Variable-Size Sliding Window

## 1. Pattern

Variable-Size Sliding Window is used when a problem requires finding a contiguous subarray or substring whose size is not fixed.

The window expands or shrinks based on a given condition.

**How does it work?**

1. Initialize `left` and `right` pointers at the beginning.
2. Expand the window by moving `right`.
3. Maintain the current window's state (sum, frequency, or other required information).
4. When the window violates a condition, move `left` to shrink it.
5. Update the result whenever the window satisfies the required condition.
6. Continue until all elements are processed.

## 2. Solution: Longest Subarray with Sum Less Than or Equal to K

**Problem:** Given an array of positive integers and a number `K`, find the length of the longest contiguous subarray whose sum is less than or equal to `K`.

Consider this example:

**Input:** `arr = [2, 1, 5, 1, 3, 2], K = 7`

**Output:** `3`

**How do we find the longest subarray?**

| Window | Sum | Length |
|---|---:|---:|
| [2, 1] | 3 | 2 |
| [2, 1, 5] | 8 | Invalid |
| [1, 5, 1] | 7 | 3 |
| [5, 1] | 6 | 2 |
| [5, 1, 3] | 9 | Invalid |
| [1, 3, 2] | 6 | 3 |

The maximum length is **3**.

**Java Solution:**

```java
public int longestSubarray(int[] arr, int k) {
    int left = 0;
    int windowSum = 0;
    int maxLength = 0;

    for (int right = 0; right < arr.length; right++) {

        windowSum += arr[right];

        while (windowSum > k) {
            windowSum -= arr[left];
            left++;
        }

        maxLength = Math.max(maxLength, right - left + 1);
    }

    return maxLength;
}
```

**How does the solution work?**

1. Expand the window by moving `right`.
2. Add the current element to `windowSum`.
3. If the sum exceeds `K`, shrink the window by moving `left`.
4. Continue shrinking until the sum becomes valid.
5. Calculate the current window length.
6. Update the maximum length.

**Complexity Analysis:**

- Time Complexity: `O(N)` — Each pointer moves across the array at most once.
- Space Complexity: `O(1)` — Only a few variables are maintained.

**Important:** This approach assumes all array elements are positive (or non-negative). With negative numbers, shrinking the window does not reliably restore the sum condition.

## 3. Exercises to Practice

1. **Smallest Subarray with Sum Greater Than or Equal to K:** Find the minimum length of a contiguous subarray whose sum is at least `K`.
2. **Longest Substring Without Repeating Characters:** Find the length of the longest substring without duplicate characters.
3. **Longest Substring with At Most K Distinct Characters:** Find the longest substring containing at most `K` distinct characters.
4. **Minimum Size Subarray Sum:** Find the minimum length of a contiguous subarray whose sum is greater than or equal to a target.
5. **Max Consecutive Ones III:** Find the maximum consecutive ones after flipping at most `K` zeros.
6. **Fruit Into Baskets:** Find the maximum number of fruits collected from a contiguous section containing at most two types.
7. **Longest Repeating Character Replacement:** Find the longest substring that can be made of the same character by replacing at most `K` characters.

## 4. Solutions to Practice Exercises

### 4.1 Smallest Subarray with Sum Greater Than or Equal to K

```java
public int minSubArrayLen(int target, int[] arr) {
    int left = 0;
    int windowSum = 0;
    int minLength = Integer.MAX_VALUE;

    for (int right = 0; right < arr.length; right++) {

        windowSum += arr[right];

        while (windowSum >= target) {
            minLength = Math.min(minLength, right - left + 1);
            windowSum -= arr[left];
            left++;
        }
    }

    return minLength == Integer.MAX_VALUE ? 0 : minLength;
}
```

### 4.2 Longest Substring Without Repeating Characters

```java
public int lengthOfLongestSubstring(String s) {
    Set<Character> set = new HashSet<>();

    int left = 0;
    int maxLength = 0;

    for (int right = 0; right < s.length(); right++) {

        while (set.contains(s.charAt(right))) {
            set.remove(s.charAt(left));
            left++;
        }

        set.add(s.charAt(right));

        maxLength = Math.max(maxLength, right - left + 1);
    }

    return maxLength;
}
```

### 4.3 Longest Substring with At Most K Distinct Characters

```java
public int longestSubstringKDistinct(String s, int k) {
    if (k <= 0) {
        return 0;
    }

    Map<Character, Integer> frequency = new HashMap<>();

    int left = 0;
    int maxLength = 0;

    for (int right = 0; right < s.length(); right++) {

        char current = s.charAt(right);
        frequency.put(current, frequency.getOrDefault(current, 0) + 1);

        while (frequency.size() > k) {
            char removed = s.charAt(left);

            frequency.put(removed, frequency.get(removed) - 1);

            if (frequency.get(removed) == 0) {
                frequency.remove(removed);
            }

            left++;
        }

        maxLength = Math.max(maxLength, right - left + 1);
    }

    return maxLength;
}
```

### 4.4 Minimum Size Subarray Sum

This problem uses the same approach as Exercise 4.1.

```java
public int minSubArrayLen(int target, int[] arr) {
    int left = 0;
    int sum = 0;
    int minLength = Integer.MAX_VALUE;

    for (int right = 0; right < arr.length; right++) {

        sum += arr[right];

        while (sum >= target) {
            minLength = Math.min(minLength, right - left + 1);
            sum -= arr[left];
            left++;
        }
    }

    return minLength == Integer.MAX_VALUE ? 0 : minLength;
}
```

### 4.5 Max Consecutive Ones III

```java
public int longestOnes(int[] arr, int k) {
    int left = 0;
    int zeroCount = 0;
    int maxLength = 0;

    for (int right = 0; right < arr.length; right++) {

        if (arr[right] == 0) {
            zeroCount++;
        }

        while (zeroCount > k) {
            if (arr[left] == 0) {
                zeroCount--;
            }

            left++;
        }

        maxLength = Math.max(maxLength, right - left + 1);
    }

    return maxLength;
}
```

### 4.6 Fruit Into Baskets

```java
public int totalFruit(int[] fruits) {
    Map<Integer, Integer> frequency = new HashMap<>();

    int left = 0;
    int maxLength = 0;

    for (int right = 0; right < fruits.length; right++) {

        frequency.put(
            fruits[right],
            frequency.getOrDefault(fruits[right], 0) + 1
        );

        while (frequency.size() > 2) {
            int removed = fruits[left];

            frequency.put(removed, frequency.get(removed) - 1);

            if (frequency.get(removed) == 0) {
                frequency.remove(removed);
            }

            left++;
        }

        maxLength = Math.max(maxLength, right - left + 1);
    }

    return maxLength;
}
```

### 4.7 Longest Repeating Character Replacement

```java
public int characterReplacement(String s, int k) {
    int[] frequency = new int[26];

    int left = 0;
    int maxFrequency = 0;
    int maxLength = 0;

    for (int right = 0; right < s.length(); right++) {

        char current = s.charAt(right);
        frequency[current - 'A']++;

        maxFrequency = Math.max(
            maxFrequency,
            frequency[current - 'A']
        );

        int windowLength = right - left + 1;

        while (windowLength - maxFrequency > k) {
            frequency[s.charAt(left) - 'A']--;
            left++;

            windowLength = right - left + 1;
        }

        maxLength = Math.max(maxLength, windowLength);
    }

    return maxLength;
}
```

## 5. Additional Problems to Practice

---

**Learning Goal:** Understand how to dynamically expand and shrink a window based on conditions and solve contiguous subarray and substring problems efficiently.
