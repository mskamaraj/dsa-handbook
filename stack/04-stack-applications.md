# 04 – Stack Applications

A Stack is useful when the most recently added item needs to be processed first.

In software applications, this behavior appears in function execution, navigation history, undo operations, expression processing and nested structures.

This chapter explores how Stack helps solve these problems.

## 1. Function Call Stack

When a program calls a function, the runtime needs to remember where to return after that function finishes.

A **call stack** keeps track of active function calls. Each function call creates a stack frame containing information such as local variables, parameters and the return location.

The most recently called function completes first.

### Example

Consider this sequence:

```text
main() calls login()
login() calls validateUser()
validateUser() completes
login() completes
main() completes
```

The call stack grows as functions call other functions:

```text
Step 1: main()

+----------------+
| main()         | <- Top
+----------------+

Step 2: login() is called

+----------------+
| login()        | <- Top
+----------------+
| main()         |
+----------------+

Step 3: validateUser() is called

+----------------+
| validateUser() | <- Top
+----------------+
| login()        |
+----------------+
| main()         |
+----------------+
```

When `validateUser()` completes, its stack frame is removed. Execution returns to `login()`. Then `login()` completes and execution returns to `main()`.

**Where it is used:** Function execution, method calls and recursion.

**Key idea:** The most recent function call must finish before the program resumes its caller.

## 2. Browser Back and Forward Navigation

Browser navigation can be explained using two stacks:

- **Back Stack:** Stores pages the user has navigated away from.
- **Forward Stack:** Stores pages the user moves forward from after pressing Back.

### Example

Suppose the user visits:

`Home → Products → Product Details`

The current page is Product Details.

When the user clicks Back:
1. Move Product Details to the Forward Stack.
2. Pop Products from the Back Stack and make it the current page.

When the user clicks Forward:
1. Move Products to the Back Stack.
2. Pop Product Details from the Forward Stack and make it the current page.

### Conceptual representation

```text
After visiting Home → Products → Product Details

Back Stack                 Current Page
+----------+
| Home     |                Product Details
+----------+

After clicking Back

Back Stack                 Current Page       Forward Stack
+----------+                                  +-----------------+
| Home     |                Products          | Product Details |
+----------+                                  +-----------------+
```

**Key idea:** Two stacks can help model backward and forward navigation.

Note: Real browsers maintain richer session history, including navigation entries and other metadata. The two-stack model is a simplified way to understand the behavior.

## 3. Undo and Redo Operations

Applications such as text editors, drawing tools and design software allow users to undo and redo recent actions.

A common way to model this behavior is with two stacks:

- **Undo Stack:** Stores actions that can be undone.
- **Redo Stack:** Stores actions that have been undone and can be redone.

### Example

A user performs these actions:

1. Type "Hello".
2. Make the text bold.
3. Change the text color.

The Undo Stack contains the actions in the order they were performed.

When the user selects Undo:
- Pop the latest action from the Undo Stack.
- Reverse that action.
- Push it onto the Redo Stack.

When the user selects Redo:
- Pop the latest action from the Redo Stack.
- Apply that action again.
- Push it back onto the Undo Stack.

**Key idea:** The latest action is undone first. A new action after Undo usually clears the Redo history because the previous redo path is no longer valid.

## 4. Bracket Matching

Compilers, interpreters and code editors need to check whether brackets are correctly nested.

Examples of brackets:
- Parentheses: `()`
- Curly braces: `{}`
- Square brackets: `[]`

A Stack helps remember opening brackets until their matching closing brackets are found.

### Example

Input:

```text
{ [ ( ) ] }
```

Processing:
1. Read `{` → Push it.
2. Read `[` → Push it.
3. Read `(` → Push it.
4. Read `)` → Match and Pop `(`.
5. Read `]` → Match and Pop `[`.
6. Read `}` → Match and Pop `{`.

At the end, the Stack is empty. The brackets are balanced.

### Java Implementation

```java
import java.util.Stack;

class BracketMatcher {
    public static boolean isBalanced(String input) {
        Stack<Character> stack = new Stack<>();

        for (char ch : input.toCharArray()) {
            if (ch == '(' || ch == '{' || ch == '[') {
                stack.push(ch);
            } else if (ch == ')' || ch == '}' || ch == ']') {
                if (stack.isEmpty()) {
                    return false;
                }

                char opening = stack.pop();

                if ((ch == ')' && opening != '(') ||
                    (ch == '}' && opening != '{') ||
                    (ch == ']' && opening != '[')) {
                    return false;
                }
            }
        }

        return stack.isEmpty();
    }
}
```

**Time Complexity:** O(N), where N is the length of the input.

**Space Complexity:** O(N) in the worst case, when all characters are opening brackets.

## 5. Expression Evaluation

Calculators and programming language tools process mathematical expressions. Stacks can help manage operators and operands.

For example:

`(2 + 3) * 4`

A stack-based expression evaluation approach can:
- Store operators while handling precedence and parentheses.
- Store operands while evaluating an expression.
- Apply operators in the correct order.

One common representation is **Postfix notation**.

In postfix notation, the operator comes after its operands.

Infix expression:

`2 + 3`

Postfix expression:

`2 3 +`

To evaluate the postfix expression:
1. Push each operand onto the Stack.
2. When an operator appears, pop the required operands.
3. Apply the operator.
4. Push the result back onto the Stack.

Example:

```text
Expression: 2 3 +

Read 2  -> Push 2
Read 3  -> Push 3
Read +  -> Pop 3 and 2, calculate 2 + 3
           Push 5

Final result: 5
```

**Key idea:** A Stack helps process operators and operands in the required order.

## 6. Depth-First Search (DFS)

Depth-First Search explores one path as deeply as possible before returning to explore another path.

An iterative DFS implementation uses a Stack to remember which node to visit next.

High-level approach:
1. Push the starting node onto the Stack.
2. Pop a node and process it.
3. Push its unvisited neighboring nodes.
4. Continue until the Stack is empty.

**Where it is used:** Graph traversal, tree traversal, path exploration and backtracking.

We will explore DFS and other Stack-based problem-solving techniques in later chapters.

## 7. Summary – Where Stacks Are Used

| Application | Why a Stack is useful |
|---|---|
| Function Call Stack | Most recently called function completes first |
| Browser Navigation | Helps model Back and Forward history |
| Undo / Redo | Most recent action is reversed or reapplied first |
| Bracket Matching | Tracks opening brackets until they are closed |
| Expression Evaluation | Processes operators and operands in the required order |
| Depth-First Search | Tracks nodes to explore next |

## 8. Hands-on Thinking

1. Why does a function call stack remove the most recently called function first?
2. In browser navigation, why can two stacks be useful?
3. What should happen to the Redo Stack when a user performs a new action after Undo?
4. Why do we push opening brackets onto a Stack?
5. What should the algorithm do if it finds a closing bracket while the Stack is empty?
6. How can a Stack help evaluate the postfix expression `4 5 +`?
7. In iterative DFS, why do we push neighboring nodes onto a Stack?

## Completion Checklist

- [ ] Explain how a call stack manages function calls.
- [ ] Model browser Back and Forward navigation using two stacks.
- [ ] Explain Undo and Redo using two stacks.
- [ ] Understand how Stack helps with bracket matching.
- [ ] Understand the basic idea of expression evaluation.
- [ ] Explain how Stack is used in iterative DFS.
- [ ] Identify applications where LIFO behavior is useful.

**Learning Outcome:** Recognize how Stack is used in real software scenarios and explain how LIFO behavior helps solve each problem.

**Next Chapter:** Stack Problem-Solving Patterns – Learn how to recognize common coding problems that can be solved efficiently using a Stack.
