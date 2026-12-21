# 05 – String Complexity Analysis

String complexity depends on the number of characters processed and whether an operation creates a new String or uses additional data structures.

Let N represent the length of the input String. Let K represent the length of a second String or search pattern where applicable.

## 1. Common String Operations

| Operation | Typical Time Complexity | Explanation |
|---|---|---|
| Get length | O(1) | Java String stores its length. |
| Access a character | O(1) | Uses an index. |
| Traverse | O(N) | Visits each character. |
| Compare two strings | O(min(N, K)) best/common prefix; O(max(N, K)) upper bound | Comparison may stop at the first mismatch or after matching the shorter String. |
| Concatenate two strings | O(N + K) | A new combined String is produced. |
| Copy a String | O(N) | Copies the character data in common implementation models. |
| Reverse a String | O(N) | Each character is processed. |
| Build with StringBuilder | O(N) total for appending N characters, amortized | Capacity growth may occasionally copy the existing contents. |
| Frequency count | O(N) average | Each character is processed and a frequency structure is updated. |

These are useful algorithm-analysis models. Exact implementation details can vary by Java version.

## 2. Single Loop – O(N)

```java
for (int i = 0; i < text.length(); i++) {
    System.out.println(text.charAt(i));
}
```

Each character is visited once.

**Time Complexity: O(N)**

## 3. Nested Loops – O(N²)

```java
for (int i = 0; i < text.length(); i++) {
    for (int j = 0; j < text.length(); j++) {
        System.out.println(text.charAt(i) + " " + text.charAt(j));
    }
}
```

For each of N characters, the inner loop visits N characters.

**Time Complexity: O(N²)**

## 4. Two Pointer – O(N)

```java
int left = 0;
int right = text.length() - 1;

while (left < right) {
    // Compare or swap characters
    left++;
    right--;
}
```

Both pointers move toward the middle. Together, they process at most N positions.

**Time Complexity: O(N)**

## 5. Sliding Window – O(N) Average

A typical sliding-window algorithm moves the right pointer forward through the String and moves the left pointer forward when needed.

If each pointer only moves forward and each character enters and leaves the window at most once, the total work is O(N) average, assuming constant-time window updates.

## 6. Frequency Counting – O(N)

```java
int[] frequency = new int[26];

for (int i = 0; i < text.length(); i++) {
    char ch = text.charAt(i);
    frequency[ch - 'a']++;
}
```

This example assumes every character is a lowercase English letter from 'a' to 'z'.

**Time Complexity:** O(N)  
**Auxiliary Space:** O(1), because the frequency array has a fixed size of 26.

For a general character set, a HashMap may be used. Its space complexity is O(U), where U is the number of distinct characters.

## 7. Space Complexity

| Approach | Auxiliary Space | Explanation |
|---|---|---|
| Read-only traversal | O(1) | Uses a fixed number of variables. |
| Two-pointer palindrome check | O(1) | Uses two indexes. |
| Character frequency array | O(1) | Fixed 26-element array for lowercase English letters. |
| HashMap frequency count | O(U) | Stores distinct characters. |
| Create a reversed character array | O(N) | Stores N characters. |
| Build a new String | O(N) | Stores the resulting characters. |

## 8. Key Takeaways

- Accessing a character by index takes O(1).
- Traversing a String takes O(N).
- Two-pointer solutions often take O(N) time.
- Sliding-window solutions can often be implemented in O(N) time.
- Nested loops over the String commonly result in O(N²).
- Consider both time complexity and the memory used to create new strings or data structures.

**Learning Goal:** Analyze the cost of common string operations and choose an approach that scales with input size.
