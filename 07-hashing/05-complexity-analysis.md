# 05 – Hashing Complexity Analysis

Hashing provides efficient data access by using keys to locate stored elements. Most HashSet and HashMap operations take **O(1) average time**.

However, collisions, resizing, and the number of stored elements can affect performance.

## 1. Time Complexity of HashSet Operations

| Operation | Average Case | Worst Case |
|---|---:|---:|
| Add | O(1) | O(N) |
| Search (`contains`) | O(1) | O(N) |
| Delete (`remove`) | O(1) | O(N) |
| Size | O(1) | O(1) |

## 2. Time Complexity of HashMap Operations

| Operation | Average Case | Worst Case |
|---|---:|---:|
| Insert (`put`) | O(1) | O(N) |
| Lookup (`get`) | O(1) | O(N) |
| Search Key (`containsKey`) | O(1) | O(N) |
| Delete (`remove`) | O(1) | O(N) |
| Update (`put`) | O(1) | O(N) |

**Note:** Java HashMap can use balanced trees for heavily-collided buckets under certain conditions, improving some worst-case operations to O(log N). The O(N) worst-case entries above represent a general Hash Table model.

## 3. Why Can Hashing Operations Become O(N)?

Hashing operations are O(1) on average because the hash function helps locate the bucket directly.

However, multiple keys may map to the same bucket.

Consider:

```text
hash(key) = key % 10

101 → Bucket 1
111 → Bucket 1
121 → Bucket 1
131 → Bucket 1
```

With Separate Chaining, these entries may be stored together:

```text
Bucket 1 → 101 → 111 → 121 → 131
```

If many keys map to the same bucket, searching may require checking multiple entries.

In the worst case, the operation can take O(N).

## 4. Load Factor and Performance

Load Factor measures how full a Hash Table is.

Formula:

`Load Factor = Number of Entries / Number of Buckets`

Example:

```text
Entries = 7
Buckets = 10

Load Factor = 7 / 10 = 0.7
```

As the Load Factor increases, collisions may become more frequent.

Hash Tables can resize when a predefined threshold is reached. Resizing requires redistributing entries, which takes additional time.

Although an individual resize can be expensive, insertion operations generally remain O(1) amortized over a sequence of operations.


## 5. Hashing vs Linear Search

Hashing is especially useful when we need repeated lookups.

| Operation | Linear Search | Hashing |
|---|---:|---:|
| Search | O(N) | O(1) average |
| Insert | O(1) if appending | O(1) average |
| Delete | O(N) in an array | O(1) average |

The exact complexity depends on the underlying data structure and operation.

## 6. Hands-on Thinking

Answer the following questions:

1. Why does HashSet provide O(1) average lookup?
2. What causes a Hash Collision?
3. Why can HashMap lookup become O(N) in a general Hash Table?
4. What happens when the Load Factor increases?
5. What is the difference between average and worst-case complexity?
6. Why is Two Sum O(N) using HashMap instead of O(N²) using nested loops?
7. What is amortized time complexity, and why is it relevant to Hash Table resizing?

## Completion Checklist

- [ ] Understand HashSet operation complexity.
- [ ] Understand HashMap operation complexity.
- [ ] Explain why collisions affect performance.
- [ ] Understand Load Factor.
- [ ] Understand resizing and amortized complexity.
- [ ] Analyze the time and space complexity of common Hashing patterns.
- [ ] Compare Hashing with Linear Search.

**Learning Outcome:** Analyze the time and space complexity of Hash-based operations and understand the factors that influence their performance.

**Next Step:** Practise Hashing problems across Easy, Medium, and Hard difficulty levels.
