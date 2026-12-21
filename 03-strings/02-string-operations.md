# 02 – String Operations

String problems often involve reading, comparing, searching, extracting or transforming text. Understanding the basic operations is the first step toward solving these problems.

## 1. Access a Character

Use `charAt(index)` to retrieve a character at a given index.

```java
String text = "JAVA";

System.out.println(text.charAt(0)); // J
System.out.println(text.charAt(2)); // V
```

**Time Complexity:** O(1)

An invalid index causes a `StringIndexOutOfBoundsException`.

## 2. Find the Length

Use `length()` to get the number of UTF-16 code units in a Java String.

```java
String text = "JAVA";
System.out.println(text.length()); // 4
```

**Time Complexity:** O(1)

## 3. Traverse a String

Traversal means visiting each character.

```java
String text = "JAVA";

for (int i = 0; i < text.length(); i++) {
    System.out.println(text.charAt(i));
}
```

**Time Complexity:** O(N), where N is the String length.

## 4. Compare Strings

Use `equals()` to compare String contents.

```java
String first = "java";
String second = "java";

System.out.println(first.equals(second)); // true
```

Use `equalsIgnoreCase()` when case should not matter.

```java
System.out.println("Java".equalsIgnoreCase("JAVA")); // true
```

Use `compareTo()` for lexicographical comparison.

```java
System.out.println("apple".compareTo("banana")); // negative value
```

**Important:** Do not use `==` when you want to compare String contents. It checks whether two references point to the same object.

## 5. Concatenate Strings

Concatenation combines strings.

```java
String first = "Data";
String second = "Structures";

String result = first + " " + second;
System.out.println(result); // Data Structures
```

Repeated concatenation inside a loop can create many temporary String objects. Use StringBuilder when building a String repeatedly.

## 6. Extract a Substring

Use `substring()` to extract part of a String.

```java
String text = "PROGRAMMING";

System.out.println(text.substring(0, 7)); // PROGRAM
System.out.println(text.substring(3));    // GRAMMING
```

The ending index is exclusive.

For a substring from index `start` to `end`, the length is `end - start`.

## 7. Search Within a String

Common methods include `contains()`, `indexOf()` and `lastIndexOf()`.

```java
String text = "programming";

System.out.println(text.contains("gram")); // true
System.out.println(text.indexOf("m"));     // 6
System.out.println(text.lastIndexOf("m")); // 7
```

These methods are convenient for common searches. Their exact performance can depend on the implementation and input.

## 8. Convert Case and Replace Characters

```java
String text = "Java Programming";

System.out.println(text.toUpperCase());          // JAVA PROGRAMMING
System.out.println(text.toLowerCase());          // java programming
System.out.println(text.replace('a', 'o'));      // Jovo Progromming
```

These methods return new String values because String is immutable.

## 9. Split a String

Use `split()` to divide a String based on a regular expression.

```java
String sentence = "Java is powerful";
String[] words = sentence.split(" ");

for (String word : words) {
    System.out.println(word);
}
```

## 10. String Operations – Summary

| Operation | Java Method / Syntax | Typical Complexity |
|---|---|---|
| Length | `length()` | O(1) |
| Access character | `charAt(index)` | O(1) |
| Traversal | Loop over characters | O(N) |
| Compare | `equals()` | O(N) worst case |
| Concatenate two strings | `+` / `concat()` | Depends on resulting length |
| Extract substring | `substring()` | O(K) to create/copy K units in common implementations |
| Search | `indexOf()` | Up to O(N × M) for a pattern of length M in a straightforward worst-case model |
| Convert case | `toUpperCase()` / `toLowerCase()` | O(N) |
| Replace | `replace()` | O(N) |
| Split | `split()` | Depends on input length and regular expression |

Complexities are typical guidance, not a guarantee for every Java version or implementation.

## Hands-on Thinking

For the String `"Data Structures"`:

1. Find its length.
2. Print the character at index 5.
3. Extract the word `Structures`.
4. Check whether it contains `Data`.
5. Convert it to uppercase.
6. Replace spaces with hyphens.
7. Split it into words.

**Next Chapter:** String Implementation – Implement common string operations using Java.
