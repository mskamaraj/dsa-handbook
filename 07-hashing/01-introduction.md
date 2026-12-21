# 01 Introduction to Hashing

In the previous chapters, we learned about linear data structures such
as **Arrays, Linked Lists, Stacks, and Queues**. These structures store
and organize data sequentially, with each providing a specific way to
access elements through indexes, references, or a defined order of
operations.

However, finding a specific record may require traversing multiple
elements. This can make searching less efficient, especially when
dealing with large amounts of data.

Non-linear data structures such as **Hash Tables, Hash Sets, and
Dictionaries** address this limitation by using **Hashing**, a technique
that organizes and retrieves data efficiently using keys.

## 02 What Is Hashing?

Hashing is a technique used to store and retrieve data efficiently using
a **Key**.

It uses a **Hash Function** to convert a given key into a hash value.
This hash value helps determine the storage location, or bucket, in a
Hash Table.

When we need to retrieve the data, the same key is processed by the hash
function to locate the corresponding entry.

Hashing enables efficient insertion, lookup, and deletion, with an
average time complexity of **O(1)**.

![Hashing](diagrams/hashset.png)

## 03 Problem Statement: Searching for Data

Consider an application that stores information about thousands of
employees.

Each employee has a unique Employee ID.

``` text
Employee ID     Employee Name
-----------------------------
101             Ravi
102             Priya
103             Kumar
104             Arun
105             Suresh
... 
10000           John
```

Now, consider this requirement:

**Find the employee details for Employee ID 8500.**

How can we retrieve this information efficiently?

### Approach 1: Linear Search

Start from the first employee and compare each Employee ID until we find
8500.

``` text
101 → 102 → 103 → 104 → ... → 8500
                                      |
                                      v
                                Employee Found
```

-   **Best case: O(1)** -- The element is found at the beginning.
-   **Average case: O(N)** -- On average, multiple elements must be
    checked.
-   **Worst case: O(N)** -- The element is at the end or does not exist.

As the number of employees increases, the number of comparisons can also
increase.

Can we retrieve the employee details without checking every record?

### Approach 2: Using Hashing

Hashing helps locate data using a key.

Instead of searching through all employee records, a hash function
processes the Employee ID to determine a storage location.

``` text
       Employee ID: 8500
               |
               v
         Hash Function
               |
               v
       Hash Value / Index
               |
               v
           Hash Table
               |
               v
       Employee Details
```

The Hash Table uses the calculated location to find the corresponding
entry. If multiple keys map to the same location, the table uses a
collision-handling technique to identify the correct entry.

**Average lookup complexity: O(1)**

This means the expected lookup time remains approximately constant as
the number of stored elements grows, assuming a suitable hash function
and effective collision handling.

## 04 Understanding Hash Functions

A **Hash Function** takes a key as input and generates a hash value. The
hash value is then used to determine the initial storage location, or
bucket, in a Hash Table.

For example, consider this simple hash function:

`hash(key) = key % 10`

For the following keys:

``` text
Key:          101   102   103   104
                |     |     |     |
                v     v     v     v
Hash Value:     1     2     3     4
```

In this simplified example, the hash values also represent the bucket
indexes.

A good hash function distributes keys across the available buckets to
reduce collisions. In practical implementations, additional processing
may be used to convert a hash value into a valid bucket index.

## 05 What Is a Hash Collision?

A **Hash Collision** occurs when two different keys generate the same
hash value or map to the same bucket.

For example, using the same hash function:

``` text
hash(101) = 1
hash(111) = 1
```

Both keys map to the same location.

``` text
Key 101 ──┐
          ├──> Hash Location 1
Key 111 ──┘
```

Hash Tables use collision-handling techniques to store and retrieve both
entries correctly.

We will explore collision-handling techniques in a later chapter.

## 06 Set and Hash Table/Map/Dictionary

Hashing is commonly used in two types of data structures: **Set** and **Hash Table/Map/Dictionary**.

### Set

A Set stores only unique elements. Duplicate elements are not allowed.

Example:

```text
Input: [10, 20, 30, 20, 40, 10]

Set:   [10, 20, 30, 40]
```

**Use cases:**
- Removing duplicates.
- Finding unique elements.
- Checking whether an element exists.

### Hash Table/Map/Dictionary

A Hash Table/Map/Dictionary stores data as **Key-Value pairs**. The key is used to locate the corresponding value efficiently.

Example:

```text
Employee ID → Employee Details
Product ID  → Product Details
User ID     → User Details
```

**Use cases:**
- Fast data lookup.
- Frequency counting.
- Mapping keys to values.

**Key Difference:**

- **Set:** Stores unique elements.
- **Hash Table:** Stores key-value pairs.

## 07 – Time Complexity of Hashing

One of the main advantages of Hashing is efficient data access.

| Operation | Average Case | Worst Case |
|---|---:|---:|
| Insert | O(1) | O(N) |
| Search | O(1) | O(N) |
| Delete | O(1) | O(N) |

**Important:** O(1) is the average expected time complexity, not a guarantee for every operation. Poor hash distribution and collisions can increase the time required. Worst-case behavior also depends on the Hash Table implementation and its collision-handling strategy.

## 08 – Where Is Hashing Used?

| Use Case | Example |
|---|---|
| Database Indexing | Locate records using indexed keys |
| Caching | Retrieve previously stored results using a key |
| Duplicate Detection | Identify repeated transaction IDs |
| Frequency Counting | Count occurrences of words or numbers |
| Membership Checking | Verify whether an element exists |
| Graph Traversal | Track visited nodes |
| Data Mapping | Map employee IDs to employee details |

## 09 Hands-on Thinking

1.  Why can Linear Search become inefficient for large datasets?
2.  What problem does Hashing solve?
3.  What is a Hash Table?
4.  What is the role of a hash function?
5.  How does a Hash Table locate data using a key?
6.  What is a Hash Collision?
7.  Why is Hashing lookup considered O(1) on average?
8.  What is the difference between a Set and a Hash Table?
9.  Can two different keys generate the same hash value?
10. Why should a hash function distribute keys across available buckets?

## Completion Checklist

-   [ ] Understand why efficient data retrieval is important.
-   [ ] Understand the limitations of Linear Search.
-   [ ] Explain what Hashing and a Hash Table are.
-   [ ] Understand how a hash function maps keys to hash values and
    buckets.
-   [ ] Explain how Hashing supports average O(1) lookup.
-   [ ] Understand Hash Collisions.
-   [ ] Differentiate between Set, HashSet, Hash Table, and HashMap.
-   [ ] Identify real-world Hashing use cases.

**Learning Outcome:** Understand Hashing as a data retrieval technique,
explain how hash-based data structures use keys and hash functions to
locate data efficiently, and recognize when Hashing is appropriate.

**Next Chapter:** Hashing Operations and Implementation -- Explore
insertion, lookup, deletion, Set operations, Java implementations, and
collision-handling techniques.
