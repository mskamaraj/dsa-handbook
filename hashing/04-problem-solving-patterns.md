# 04 Problem-Solving Patterns

Hashing is widely used to solve problems that require fast lookup, duplicate detection, frequency counting, and key-value mapping.

In this chapter, we will explore common applications and problem-solving patterns using HashSet and HashMap.

## 1. Common Applications of Hashing

| Application | How Hashing Helps | Example |
|---|---|---|
| Duplicate Detection | Identifies repeated elements efficiently. | Find duplicate transaction IDs. |
| Frequency Counting | Maintains the occurrence count of elements. | Count word or character frequency. |
| Fast Lookup | Retrieves data using a key. | Find employee details using Employee ID. |
| Membership Checking | Checks whether an element exists. | Check whether a user has already visited a page. |
| Grouping | Groups elements based on a common property. | Group words that are anagrams. |
| Caching | Retrieves previously stored results using a key. | Store API responses using request IDs. |
| Graph Traversal | Tracks visited nodes. | Avoid processing a node multiple times. |

## 2. Pattern 1 – Duplicate Detection

**Problem:** Identify whether an array contains duplicate elements.

**Approach:**

1. Create a HashSet.
2. Iterate through the array.
3. Check whether the current element already exists.
4. If it exists, a duplicate is found.
5. Otherwise, add the element to the Set.

### Java Example

```java
public boolean containsDuplicate(int[] nums) {
    Set<Integer> seen = new HashSet<>();

    for (int num : nums) {
        if (!seen.add(num)) {
            return true;
        }
    }

    return false;
}
```

**Time Complexity:** O(N) average  
**Space Complexity:** O(N)

**Interview Problem:** Contains Duplicate.

## 3. Pattern 2 – Frequency Counting

**Problem:** Count how many times each element appears in an array.

**Approach:**

1. Create a HashMap.
2. Iterate through the array.
3. Use the element as the key.
4. Increase its frequency whenever it appears again.

### Java Example

```java
public Map<Integer, Integer> countFrequency(int[] nums) {
    Map<Integer, Integer> frequency = new HashMap<>();

    for (int num : nums) {
        frequency.put(num, frequency.getOrDefault(num, 0) + 1);
    }

    return frequency;
}
```

**Example:**

Input: `[1, 2, 2, 3, 1, 2]`

Output:

```text
1 → 2
2 → 3
3 → 1
```

**Time Complexity:** O(N) average  
**Space Complexity:** O(N)

**Interview Problem:** Majority Element.

## 4. Pattern 3 – Fast Lookup

**Problem:** Find two numbers in an array whose sum equals a target.

**Approach:**

1. Create a HashMap to store previously visited numbers and their indexes.
2. For each number, calculate the required complement.
3. Check whether the complement exists in the HashMap.
4. If it exists, return both indexes.
5. Otherwise, store the current number and its index.

### Java Example

```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();

    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];

        if (seen.containsKey(complement)) {
            return new int[]{seen.get(complement), i};
        }

        seen.put(nums[i], i);
    }

    return new int[]{};
}
```

**Time Complexity:** O(N) average  
**Space Complexity:** O(N)

**Interview Problem:** Two Sum.

## 5. Pattern 4 – Grouping Elements

**Problem:** Group words that contain the same characters in a different order.

For example:

Input:

```text
["eat", "tea", "tan", "ate", "nat", "bat"]
```

Expected groups:

```text
["eat", "tea", "ate"]
["tan", "nat"]
["bat"]
```

**Approach:**

1. Create a HashMap where the key represents a common character pattern.
2. Sort each word's characters to generate the key.
3. Add the original word to the corresponding group.
4. Return all groups.

**Time Complexity:** O(N × K log K), where N is the number of words and K is the maximum word length.

**Space Complexity:** O(N × K) for storing the grouped words and keys.

**Interview Problem:** Group Anagrams.

## 6. Pattern 5 – Tracking Unique Elements

**Problem:** Find the longest consecutive sequence in an unsorted array.

**Approach:**

1. Store all elements in a HashSet.
2. Iterate through the Set.
3. Start counting only when the previous consecutive number does not exist.
4. Continue checking the next consecutive numbers.
5. Track the longest sequence.

**Example:**

Input:

```text
[100, 4, 200, 1, 3, 2]
```

Output:

```text
Longest Consecutive Sequence = 4

Sequence: 1, 2, 3, 4
```

**Time Complexity:** O(N) average  
**Space Complexity:** O(N)

**Interview Problem:** Longest Consecutive Sequence.

## 7. Choosing Between HashSet and HashMap

| Requirement | Data Structure | Reason |
|---|---|---|
| Check whether an element exists | HashSet | Stores unique elements. |
| Remove duplicates | HashSet | Prevents duplicate entries. |
| Count element frequency | HashMap | Stores element-frequency pairs. |
| Find an element's index | HashMap | Stores element-index pairs. |
| Group related elements | HashMap | Maps a key to a collection of values. |
| Track visited elements | HashSet | Maintains unique visited elements. |

## 8. Hands-on Thinking

Try identifying the appropriate Hashing pattern for each problem.

1. Find whether an array contains duplicate numbers.
2. Count the frequency of each character in a string.
3. Find two numbers whose sum equals a target.
4. Group words that are anagrams.
5. Find the longest consecutive sequence in an array.
6. Find the intersection of two arrays.
7. Find the first non-repeating character in a string.
8. Find the number of subarrays whose sum equals a target.

For each problem, identify:

- Which data structure would you use: HashSet or HashMap?
- What information would you store?
- How would Hashing improve the solution?

## Completion Checklist

- [ ] Understand common real-world applications of Hashing.
- [ ] Use HashSet for duplicate detection.
- [ ] Use HashMap for frequency counting.
- [ ] Apply Hashing for fast lookup.
- [ ] Understand grouping using HashMap.
- [ ] Identify when to use HashSet versus HashMap.
- [ ] Recognize common Hashing patterns in coding problems.

**Learning Outcome:** Recognize Hashing patterns, choose the appropriate data structure, and apply HashSet and HashMap to solve common coding interview problems.

**Next Chapter:** Hashing Complexity Analysis – Understand the time and space complexity of Hash-based operations and problem-solving patterns.
