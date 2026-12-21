# 03 – Understanding Hashing Techniques

Hashing is a technique used to store and retrieve data efficiently. It uses a **Hash Function** to convert a given key into an index, which determines where the data should be stored in a Hash Table.

Instead of searching through every record, Hashing calculates the storage location directly using the key.

## 1. How Does Hashing Work?

Consider an employee database containing thousands of employee records.

Each employee has a unique Employee ID. When we want to find an employee, we can use the Employee ID as the key.

Hashing follows three main steps:

1. **Input Key:** Take the key used to identify the data.
2. **Hash Function:** Apply a mathematical algorithm to calculate the hash value.
3. **Storage Location:** Use the calculated index to identify the bucket where the data is stored.

### Example

Suppose we have the following employee IDs:

`101, 102, 103, 104`

We use a simple hash function:

`hash(key) = key % 10`

The resulting storage locations are:

| Employee ID | Hash Calculation | Bucket Index |
|---|---|---:|
| 101 | 101 % 10 | 1 |
| 102 | 102 % 10 | 2 |
| 103 | 103 % 10 | 3 |
| 104 | 104 % 10 | 4 |

### Hashing Flow

```text
 Employee ID
     |
     v
 Hash Function
 hash(key) = key % 10
     |
     v
 Bucket Index
     |
     v
  Hash Table
     |
     v
 Employee Record
```

The hash function calculates the bucket index, and the corresponding employee record is stored in that bucket.

## 2. Understanding Hash Tables and Buckets

A Hash Table is an array of storage locations called **Buckets**.

Each bucket can store an element or one or more entries, depending on the collision-handling technique.

Consider a Hash Table with 10 buckets:

```text
Index       Hash Table
  0       +-----------+
          |           |
  1       +-----------+
          | Employee 101
  2       +-----------+
          | Employee 102
  3       +-----------+
          | Employee 103
  4       +-----------+
          | Employee 104
  5       +-----------+
          |           |
  6       +-----------+
          |           |
  7       +-----------+
          |           |
  8       +-----------+
          |           |
  9       +-----------+
          |           |
```

When we search for Employee ID 103:

1. Apply the hash function to 103.
2. Calculate the bucket index: `103 % 10 = 3`.
3. Go directly to bucket 3.
4. Retrieve the employee record.

This avoids scanning all employee records.

**Key Point:** A bucket is a storage location in the Hash Table. The Hash Function determines which bucket should be used.

## 3. Common Hashing Algorithms

A Hash Function uses a mathematical technique to convert a key into a hash value.

Some commonly discussed hashing methods are:

### 3.1 Division Method

This method calculates the remainder after dividing the key by the table size.

Formula:

`hash(key) = key % tableSize`

Example:

```text
Key = 123
Table Size = 10

hash(123) = 123 % 10
          = 3
```

The key is mapped to bucket 3.

This is one of the simplest methods used to explain Hashing.

### 3.2 Multiplication Method

This method multiplies the key by a constant and uses the fractional part of the result to calculate the bucket index.

A common formula is:

`hash(key) = floor(tableSize * fractionalPart(key * A))`

Here, `A` is a constant between 0 and 1.

The multiplication method can help distribute keys across buckets.

### 3.3 Mid-Square Method

This method squares the key and extracts selected middle digits to calculate the hash value.

Example:

```text
Key = 12

Square the key:

12 × 12 = 144

Extract the middle digit:

Hash Value = 4
```

The extracted value is used to determine the bucket.

### 3.4 Folding Method

This method divides the key into smaller parts and combines them to calculate the hash value.

Example:

```text
Key = 123456

Divide into parts:

12 + 34 + 56 = 102

Hash Value = 102
```

The result can be mapped to a valid bucket index using the table size.

**Note:** These are common methods for understanding hash-function design. Real-world Hash Tables may use more sophisticated hashing and index-calculation techniques.

## 4. Understanding Hash Collisions

A collision occurs when two or more different keys map to the same bucket.

Consider the division method:

`hash(key) = key % 10`

| Key | Hash Calculation | Bucket Index |
|---|---|---:|
| 101 | 101 % 10 | 1 |
| 111 | 111 % 10 | 1 |
| 121 | 121 % 10 | 1 |

All three keys map to bucket 1.

```text
       101
         |
       111
         | 
       121
         |
         v
    Hash Function
         |
         v
      Bucket 1
```

This is a collision.

Collisions are expected in Hash Tables because the number of possible keys can be much larger than the number of available buckets.

## 5. How Are Collisions Handled?

Hash Tables use collision-handling techniques to store multiple keys that map to the same bucket.

Two common techniques are:

### 5.1 Separate Chaining

In Separate Chaining, each bucket maintains a collection of entries that map to that bucket.

Example:

```text
Bucket 1 ──> 101 ──> 111 ──> 121

Bucket 2 ──> 102

Bucket 3 ──> 103
```

When multiple keys map to bucket 1, they are stored together.

### 5.2 Open Addressing

In Open Addressing, all entries are stored within the Hash Table itself.

When a collision occurs, the Hash Table searches for another available bucket.

Example using Linear Probing:

```text
Key 101 → Bucket 1

Key 111 → Bucket 1 (Collision)

Next available bucket → Bucket 2

Bucket 1 → 101
Bucket 2 → 111
```

Other Open Addressing techniques include:

- Linear Probing
- Quadratic Probing
- Double Hashing

## 6. Load Factor and Resizing

As more elements are added, the number of occupied buckets increases. This can lead to more collisions and affect performance.

The **Load Factor** measures how full a Hash Table is.

Formula:

`Load Factor = Number of Entries / Number of Buckets`

Example:

```text
Number of Entries = 7
Number of Buckets = 10

Load Factor = 7 / 10 = 0.7
```

When the Load Factor crosses a predefined threshold, some Hash Table implementations resize the table and redistribute the entries.

This process is called **Rehashing**.

Rehashing helps maintain efficient data access as the collection grows.

## 7. How Does Hashing Enable Fast Data Retrieval?

Let's compare searching with and without Hashing.

Consider a collection containing 1,000 employee records.

**Without Hashing – Linear Search**

1. Start from the first employee record.
2. Compare the Employee ID.
3. Continue until the required record is found.

In the worst case, we may examine all 1,000 records.

**With Hashing**

1. Take the Employee ID.
2. Apply the Hash Function.
3. Calculate the bucket index.
4. Access the corresponding bucket.
5. Retrieve the record after checking entries in that bucket if necessary.

| Approach | Average Search Complexity |
|---|---:|
| Linear Search | O(N) |
| Hash Table | O(1) |

Hash Table lookup is O(1) on average, assuming a good hash distribution and controlled load factor. Collisions can require additional comparisons.

## 8. Key Takeaways

- Hashing is a technique used to calculate storage locations using keys.
- A Hash Function converts a key into a hash value.
- A Hash Table stores data in buckets.
- Different keys can map to the same bucket, causing collisions.
- Separate Chaining and Open Addressing are common collision-handling techniques.
- Load Factor measures how full a Hash Table is.
- Rehashing helps maintain performance as the Hash Table grows.
- Hashing provides O(1) average-time lookup under suitable conditions.

## 9. Hands-on Thinking

Consider the following hash function:

`hash(key) = key % 7`

Answer these questions:

1. Calculate the bucket index for keys 10, 17, 24, 31, and 38.
2. Identify the keys that cause collisions.
3. Draw a Hash Table with seven buckets and place these keys.
4. How would Separate Chaining store the colliding keys?
5. How would Linear Probing store the colliding keys?
6. If the Hash Table contains 5 entries and 10 buckets, calculate its Load Factor.
7. Why might a Hash Table need resizing?

## Completion Checklist

- [ ] Explain how Hashing stores data using keys.
- [ ] Explain the role of a Hash Function.
- [ ] Understand Hash Tables and Buckets.
- [ ] Calculate bucket indexes using the Division Method.
- [ ] Understand Multiplication, Mid-Square, and Folding methods.
- [ ] Explain why collisions occur.
- [ ] Understand Separate Chaining and Open Addressing.
- [ ] Explain Load Factor and Rehashing.
- [ ] Explain why Hashing enables efficient data retrieval.

**Learning Outcome:** Understand how Hashing converts keys into storage locations, distributes data across buckets, handles collisions, and enables efficient data retrieval.

**Next Chapter:** Hashing Applications and Problem-Solving Patterns.
