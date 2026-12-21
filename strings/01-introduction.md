# 01 – Introduction to Strings

A String is a sequence of characters used to represent text. Strings are commonly used to store names, messages, identifiers, descriptions and other textual data.

## 1. What Is a String?

Consider the following String:

```text
"HELLO"
```

It contains five characters arranged in a specific order.

Each character has a position called an index. In Java, String indexes start from zero.

```text
String:   H   E   L   L   O
Index:    0   1   2   3   4
```

Examples:

- Character at index 0: `H`
- Character at index 2: `L`
- Length of the String: 5

## 2. How Are Strings Represented?

A String can be viewed as an ordered sequence of character values.

For example:

```text
"JAVA"
  |
  +-- J
  +-- A
  +-- V
  +-- A
```

In Java, strings are represented by the `String` class. Java uses UTF-16 code units internally. A character that is outside the Basic Multilingual Plane can require two `char` values, so a Java `char` index is not always the same as a user-perceived character.

## 3. Important Characteristics

| Characteristic | Description |
|---|---|
| Ordered | Characters maintain their sequence. |
| Indexed | Characters can be accessed by index. |
| Immutable | A Java String object cannot be changed after it is created. |
| Allows duplicates | The same character can appear more than once. |
| Has a length | The number of UTF-16 code units is returned by Java's `length()` method. |

## 4. String Immutability

In Java, a String is immutable. Once a String object is created, its contents cannot be modified.

```java
String name = "Java";
name.concat(" Programming");

System.out.println(name); // Java
```

The `concat()` operation creates and returns a new String. It does not modify the original object.

To keep the new value:

```java
name = name.concat(" Programming");
System.out.println(name); // Java Programming
```

**Why does immutability matter?**

- String values can be safely shared.
- String literals can be reused through the String pool.
- Hash-based collections can rely on a String's value remaining unchanged.
- Repeated modifications can create many temporary String objects.

## 5. String vs Character Array

| Characteristic | String | Character Array |
|---|---|---|
| Java type | `String` | `char[]` |
| Mutability | Immutable | Mutable |
| Access | `charAt(index)` | `array[index]` |
| Update a character | Create a new String | Update the array position |
| Common use | Text values | Character-level modification |

Example:

```java
String text = "CODE";
char[] characters = {'C', 'O', 'D', 'E'};

characters[0] = 'N';

System.out.println(characters); // NODE
System.out.println(text);       // CODE
```

## 6. Real-World Applications

| Application | String Usage |
|---|---|
| User Accounts | Names, email addresses and usernames |
| Search | Search queries and keywords |
| Messaging | Messages and chat content |
| E-commerce | Product names and descriptions |
| Logging | Application logs and error messages |
| Data Validation | Checking formats and identifiers |

## 7. Hands-on Thinking

Consider:

```text
text = "PROGRAMMING"
```

Answer the following:

1. What is the length of the String?
2. What character is present at index 0?
3. What character is present at index 5?
4. What is the last valid index?
5. Does the String contain duplicate characters?
6. Why does assigning a new value to a String variable not modify the original String object?

## Completion Checklist

- [ ] Understand what a String is.
- [ ] Understand indexing and length.
- [ ] Understand String immutability.
- [ ] Compare String and character array.
- [ ] Identify real-world applications of Strings.

**Next Chapter:** String Operations – Learn how to access, compare, search and manipulate strings.
