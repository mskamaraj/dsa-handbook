# 03 – String Implementation

In this chapter, we will implement common String operations using Java. We will also understand when to use StringBuilder and character arrays.

## 1. Create a String

```java
String first = "Hello";
String second = new String("World");

System.out.println(first);
System.out.println(second);
```

String literals can be reused through the String pool. Using `new String()` explicitly creates a new String object.

## 2. Traverse a String

```java
String text = "HELLO";

for (int i = 0; i < text.length(); i++) {
    System.out.println(text.charAt(i));
}
```

**Time Complexity:** O(N)

## 3. Reverse a String

Use two pointers on a character array to reverse the characters.

```java
String text = "hello";
char[] chars = text.toCharArray();

int left = 0;
int right = chars.length - 1;

while (left < right) {
    char temp = chars[left];
    chars[left] = chars[right];
    chars[right] = temp;

    left++;
    right--;
}

String reversed = new String(chars);
System.out.println(reversed); // olleh
```

**Time Complexity:** O(N)  
**Auxiliary Space:** O(N) for the character array.

## 4. Check Whether a String Is a Palindrome

A palindrome reads the same from left to right and right to left.

```java
public static boolean isPalindrome(String text) {
    int left = 0;
    int right = text.length() - 1;

    while (left < right) {
        if (text.charAt(left) != text.charAt(right)) {
            return false;
        }

        left++;
        right--;
    }

    return true;
}
```

Example: `"level"` returns `true`.

**Time Complexity:** O(N)  
**Auxiliary Space:** O(1)

This implementation is case-sensitive and considers spaces and punctuation.

## 5. Count Character Frequency

Use a HashMap to count how many times each character occurs.

```java
Map<Character, Integer> frequency = new HashMap<>();
String text = "banana";

for (int i = 0; i < text.length(); i++) {
    char ch = text.charAt(i);
    frequency.put(ch, frequency.getOrDefault(ch, 0) + 1);
}

System.out.println(frequency);
```

**Expected counts:** b → 1, a → 3, n → 2.

**Time Complexity:** O(N) average  
**Auxiliary Space:** O(U), where U is the number of distinct characters.

Imports:

```java
import java.util.HashMap;
import java.util.Map;
```

## 6. Build a String Using StringBuilder

String is immutable. Repeated concatenation can create intermediate objects. StringBuilder provides a mutable sequence of characters.

```java
StringBuilder result = new StringBuilder();

result.append("Data");
result.append(" ");
result.append("Structures");

System.out.println(result.toString()); // Data Structures
```

### Reverse Using StringBuilder

```java
String text = "hello";
String reversed = new StringBuilder(text).reverse().toString();

System.out.println(reversed); // olleh
```

## 7. String vs StringBuilder vs StringBuffer

| Type | Mutable? | Thread Safety | Common Use |
|---|---|---|---|
| String | No | Safe to share because it is immutable | Fixed text values |
| StringBuilder | Yes | Not synchronized | Repeated modifications in a single thread |
| StringBuffer | Yes | Synchronized methods | Shared mutable text when synchronization is required |

Prefer StringBuilder for most single-threaded string-building tasks.

## 8. Hands-on Implementation

Write Java methods to:

1. Count vowels and consonants.
2. Reverse a String without using the built-in reverse method.
3. Check whether a String is a palindrome.
4. Count the frequency of each character.
5. Remove all spaces from a String.
6. Find the first non-repeating character.

**Next Chapter:** Problem-Solving Patterns – Learn how to identify reusable techniques for string problems.
