# Pattern 3: Fixed-Size Sliding Window

## 1. Pattern

Fixed-Size Sliding Window is used when a problem requires processing a contiguous section of an array or string with a predefined size `K`.

Instead of recalculating the result for every window, we reuse the previous window's result by removing the outgoing element and adding the incoming element.

**How does it work?**

1. Calculate the result for the first `K` elements.
2. Move the window one position to the right.
3. Remove the element leaving the window.
4. Add the new element entering the window.
5. Repeat until all possible windows are processed.

## 2. Solution: Maximum Sum Subarray of Size K

**Problem:** Given an integer array and a number `K`, find the maximum sum of any contiguous subarray of size `K`.

Consider this example:

**Input:** `arr = [2, 1, 5, 1, 3, 2], K = 3`

**Output:** `9`

**How do we calculate the maximum sum?**

| Window | Elements | Sum |
|---|---|---:|
| 1 | [2, 1, 5] | 8 |
| 2 | [1, 5, 1] | 7 |
| 3 | [5, 1, 3] | 9 |
| 4 | [1, 3, 2] | 6 |

The maximum sum is **9**, from the window `[5, 1, 3]`.

**Java Solution:**

```java
public int maxSumSubarray(int[] arr, int k) {
    if (arr == null || k <= 0 || k > arr.length) {
        return -1;
    }

    int windowSum = 0;

    for (int i = 0; i < k; i++) {
        windowSum += arr[i];
    }

    int maxSum = windowSum;

    for (int right = k; right < arr.length; right++) {
        windowSum += arr[right];
        windowSum -= arr[right - k];

        maxSum = Math.max(maxSum, windowSum);
    }

    return maxSum;
}
```

**How does the solution work?**

1. Calculate the sum of the first `K` elements.
2. Start moving the window from index `K`.
3. Add the new element entering the window.
4. Subtract the element leaving the window.
5. Update the maximum sum.
6. Continue until the end of the array.

**Complexity Analysis:**

- Time Complexity: `O(N)` — Each element is processed at most once.
- Space Complexity: `O(1)` — Only a few variables are maintained.

## 3. Exercises to Practice

1. **Maximum Average Subarray:** Find the maximum average of any contiguous subarray of size `K`.
2. **First Negative Number in Every Window:** Find the first negative number in every window of size `K`.
3. **Count Occurrences of Anagrams:** Count the number of occurrences of an anagram of a given pattern in a string.
4. **Maximum of All Subarrays of Size K:** Find the maximum element in every contiguous window of size `K`.
5. **Minimum Sum Subarray of Size K:** Find the minimum sum of any contiguous subarray of size `K`.
6. **Maximum Product Subarray of Size K:** Find the maximum product of any contiguous subarray of size `K`.
7. **Maximum Number of Vowels in a Substring of Length K:** Find the maximum number of vowels in any contiguous substring of length `K`.

## 4. Solutions to Practice Exercises

### 4.1 Maximum Average Subarray

```java
public double findMaxAverage(int[] arr, int k) {
    if (arr == null || k <= 0 || k > arr.length) {
        return 0.0;
    }

    int windowSum = 0;

    for (int i = 0; i < k; i++) {
        windowSum += arr[i];
    }

    int maxSum = windowSum;

    for (int right = k; right < arr.length; right++) {
        windowSum += arr[right] - arr[right - k];
        maxSum = Math.max(maxSum, windowSum);
    }

    return (double) maxSum / k;
}
```

### 4.2 First Negative Number in Every Window

```java
public List<Integer> firstNegative(int[] arr, int k) {
    List<Integer> result = new ArrayList<>();
    Queue<Integer> negatives = new LinkedList<>();

    for (int right = 0; right < arr.length; right++) {

        if (arr[right] < 0) {
            negatives.offer(right);
        }

        if (right >= k - 1) {

            while (!negatives.isEmpty()
                    && negatives.peek() <= right - k) {
                negatives.poll();
            }

            result.add(negatives.isEmpty()
                    ? 0 : arr[negatives.peek()]);
        }
    }

    return result;
}
```

### 4.3 Count Occurrences of Anagrams

```java
public int countAnagrams(String s, String pattern) {
    if (pattern.length() > s.length()) {
        return 0;
    }

    int[] patternFreq = new int[26];
    int[] windowFreq = new int[26];

    int k = pattern.length();

    for (int i = 0; i < k; i++) {
        patternFreq[pattern.charAt(i) - 'a']++;
        windowFreq[s.charAt(i) - 'a']++;
    }

    int count = 0;

    if (Arrays.equals(patternFreq, windowFreq)) {
        count++;
    }

    for (int right = k; right < s.length(); right++) {
        windowFreq[s.charAt(right) - 'a']++;
        windowFreq[s.charAt(right - k) - 'a']--;

        if (Arrays.equals(patternFreq, windowFreq)) {
            count++;
        }
    }

    return count;
}
```

### 4.4 Maximum of All Subarrays of Size K

```java
public List<Integer> maxOfSubarrays(int[] arr, int k) {
    List<Integer> result = new ArrayList<>();
    Deque<Integer> deque = new ArrayDeque<>();

    for (int right = 0; right < arr.length; right++) {

        while (!deque.isEmpty()
                && deque.peekFirst() <= right - k) {
            deque.pollFirst();
        }

        while (!deque.isEmpty()
                && arr[deque.peekLast()] <= arr[right]) {
            deque.pollLast();
        }

        deque.offerLast(right);

        if (right >= k - 1) {
            result.add(arr[deque.peekFirst()]);
        }
    }

    return result;
}
```

### 4.5 Minimum Sum Subarray of Size K

```java
public int minSumSubarray(int[] arr, int k) {
    if (arr == null || k <= 0 || k > arr.length) {
        return -1;
    }

    int windowSum = 0;

    for (int i = 0; i < k; i++) {
        windowSum += arr[i];
    }

    int minSum = windowSum;

    for (int right = k; right < arr.length; right++) {
        windowSum += arr[right] - arr[right - k];
        minSum = Math.min(minSum, windowSum);
    }

    return minSum;
}
```

### 4.6 Maximum Product Subarray of Size K

```java
public long maxProductSubarray(int[] arr, int k) {
    if (arr == null || k <= 0 || k > arr.length) {
        throw new IllegalArgumentException("Invalid window size");
    }

    long product = 1;
    int zeroCount = 0;

    for (int i = 0; i < k; i++) {
        if (arr[i] == 0) {
            zeroCount++;
        } else {
            product *= arr[i];
        }
    }

    long maxProduct = zeroCount > 0 ? 0 : product;

    for (int right = k; right < arr.length; right++) {
        int outgoing = arr[right - k];
        int incoming = arr[right];

        if (outgoing == 0) {
            zeroCount--;
        } else {
            product /= outgoing;
        }

        if (incoming == 0) {
            zeroCount++;
        } else {
            product *= incoming;
        }

        long currentProduct = zeroCount > 0 ? 0 : product;
        maxProduct = Math.max(maxProduct, currentProduct);
    }

    return maxProduct;
}
```

**Note:** This implementation assumes the product of the non-zero elements fits within the `long` range.

### 4.7 Maximum Number of Vowels in a Substring of Length K

```java
public int maxVowels(String s, int k) {
    int windowCount = 0;

    for (int i = 0; i < k; i++) {
        if (isVowel(s.charAt(i))) {
            windowCount++;
        }
    }

    int maxCount = windowCount;

    for (int right = k; right < s.length(); right++) {

        if (isVowel(s.charAt(right))) {
            windowCount++;
        }

        if (isVowel(s.charAt(right - k))) {
            windowCount--;
        }

        maxCount = Math.max(maxCount, windowCount);
    }

    return maxCount;
}

private boolean isVowel(char ch) {
    return "aeiouAEIOU".indexOf(ch) != -1;
}
```

## 5. Additional Problems to Practice

1. **Maximum Sum of Distinct Subarrays With Length K**
2. **Find All Anagrams in a String**
3. **Permutation in String**
4. **Maximum Number of Vowels in a Substring of Given Length**
5. **Grumpy Bookstore Owner**

---

**Learning Goal:** Understand how to maintain a fixed-size window efficiently by updating the result instead of recalculating it for every window.
