# 09 – Real-World Applications of Recursion

## 1. Why Do We Use Recursion in Real-World Applications?

Recursion is useful when a problem contains smaller versions of the same problem.

In software applications, this often happens when:
- Data is organized in nested structures.
- An operation must be repeated across multiple levels.
- A problem can be divided into smaller subproblems.
- We need to explore different possible choices.

Let's explore some practical applications.

## 2. File System Traversal

A file system contains directories and files. A directory can contain files as well as other directories.

The same operation—listing the contents—must be repeated for every nested directory.

**Example:**

```text
Documents/
├── Reports/
│   ├── Annual.pdf
│   └── Monthly.pdf
├── Projects/
│   ├── ProjectA/
│   │   └── Requirements.docx
│   └── ProjectB/
└── Notes.txt
```

To list all files:
1. Start with the root directory.
2. Read its contents.
3. If an entry is a file, process it.
4. If an entry is a directory, repeat the same operation inside it.

**Java example:**

```java
void listFiles(File directory) {
    File[] entries = directory.listFiles();

    if (entries == null) {
        return;
    }

    for (File entry : entries) {
        if (entry.isDirectory()) {
            listFiles(entry);
        } else {
            System.out.println(entry.getName());
        }
    }
}
```

**Where is it used?**
- File explorers
- Searching files inside directories
- Directory size calculation
- Backup and synchronization tools

## 3. Processing Nested JSON

Applications frequently exchange data using JSON. JSON objects can contain nested objects and arrays.

Consider:

```json
{
  "employee": {
    "name": "John",
    "department": {
      "name": "Engineering",
      "manager": {
        "name": "David"
      }
    }
  }
}
```

Suppose we need to process every value in a nested JSON structure.

The same processing logic can be applied to each nested object or array.

**General approach:**
1. Check the current value's type.
2. If it is a primitive value, process it.
3. If it is an object, process each property.
4. If it is an array, process each element.
5. Apply the same logic to nested values.

**Where is it used?**
- JSON parsing and transformation
- Configuration processing
- API response processing
- Data validation

## 4. HTML DOM Processing

An HTML document is represented internally as a Document Object Model (DOM).

Elements can contain other elements, creating nested structures.

**Example:**

```html
<div>
    <section>
        <h1>Welcome</h1>
        <p>Introduction</p>
    </section>
    <section>
        <h2>Products</h2>
    </section>
</div>
```

Suppose we want to process every element in the document.

We can:
1. Start with the root element.
2. Process the current element.
3. Visit each child element.
4. Apply the same operation to every child.

**Where is it used?**
- DOM traversal
- UI rendering
- HTML transformation
- Browser automation and element inspection

## 5. Divide and Conquer Algorithms

Some problems can be divided into smaller independent subproblems. We solve those subproblems and combine their results.

Recursion provides a natural way to express this approach.

### Example: Merge Sort

Merge Sort divides an array into smaller parts until each part contains one element. It then combines the sorted parts.

```text
             [8, 4, 6, 2]
              /       \
          [8, 4]     [6, 2]
           /  \       /  \
         [8]  [4]   [6]  [2]
           \  /       \  /
          [4, 8]     [2, 6]
              \       /
             [2, 4, 6, 8]
```

**High-level steps:**
1. Divide the array into two halves.
2. Recursively sort each half.
3. Merge the two sorted halves.
4. Stop dividing when the subarray has one element.

**Where is it used?**
- Sorting large datasets
- External sorting
- Parallel data processing

## 6. Backtracking and Exploring Possibilities

Some problems require exploring multiple possible choices to find a valid solution.

Backtracking uses recursion to:
1. Make a choice.
2. Explore the resulting possibility.
3. Undo the choice.
4. Try another possibility.

### Example: Generating String Permutations

For the string `"ABC"`, possible permutations include:

```text
ABC
ACB
BAC
BCA
CAB
CBA
```

At each position, we select one available character and recursively generate the remaining arrangement.

**Where is it used?**
- Generating permutations and combinations
- Puzzle solving
- Constraint satisfaction
- Scheduling and configuration problems

## 7. Comparing Real-World Applications

| Application | Why Recursion Fits |
|---|---|
| File system | Directories contain nested directories |
| Nested JSON | Objects and arrays can contain nested values |
| HTML DOM | Elements contain child elements |
| Merge Sort | A problem is divided into smaller subproblems |
| Backtracking | Multiple choices must be explored |
| Configuration processing | Nested configurations need repeated processing |

## 8. How to Identify Recursion in a Problem

When analyzing a problem, ask yourself:

1. Does the data contain nested structures?
2. Can the problem be reduced to a smaller version of itself?
3. Do I need to repeat the same operation at multiple levels?
4. Does solving the problem require exploring multiple choices?
5. Is there a clear condition where processing can stop?

If the answer to one or more of these questions is yes, recursion may be a suitable approach.

However, recursion is not always the best solution. Consider iterative approaches when they provide simpler logic or avoid excessive call-stack usage.

## 9. Hands-on Thinking

For each scenario, think about whether recursion can be used and identify the base condition and recursive operation.

1. Calculate the total size of all files inside a directory, including nested directories.
2. Count the number of values in a nested JSON object.
3. Find all files with a particular extension inside a directory.
4. Generate all possible arrangements of a given set of characters.
5. Sort a large array using Divide and Conquer.
6. Explore all possible paths through a maze.

For each problem, answer:
- What is the smaller version of the problem?
- What operation should be repeated?
- What is the base condition?
- What information must be passed to the recursive call?

## 10. Completion Checklist

- [ ] Understand how recursion helps process nested structures.
- [ ] Explain recursive file system traversal.
- [ ] Understand recursive processing of nested JSON.
- [ ] Explain how recursion can be used in DOM processing.
- [ ] Understand recursion in Divide and Conquer algorithms.
- [ ] Explain the Choose, Explore and Undo approach.
- [ ] Identify opportunities to apply recursion in real-world problems.

## Learning Outcome

You should now be able to recognize situations where recursion is useful in real-world software applications and explain how recursive problem-solving applies to nested data, Divide and Conquer, and backtracking.

## Next Chapter

**Continue Practicing Recursion**

Apply the concepts from this course by solving the Easy, Medium and Hard recursion exercises.
