# 04 – Stack Applications

A Stack is useful when the most recently added item needs to be processed first.

This chapter focuses on three practical applications where Stack is used directly:

1. Function Call Stack – managing active method calls.
2. Expression Evaluation – processing operators and operands.
3. Depth-First Search (DFS) – managing the next nodes to explore.

## 1. Function Call Stack

When a program calls a method, the runtime needs to remember where to return after that method finishes.

A **call stack** keeps track of active method calls. Each call creates a stack frame containing information such as parameters, local variables and the return location.

The most recently called method completes first.

### Example

Consider this sequence:

```text
main() calls login()
login() calls validateUser()
validateUser() completes
login() completes
main() completes
```

As methods call other methods, new frames are added to the call stack:

```text
Step 1: main()

+------------------+
| main()           | <- Top
+------------------+

Step 2: login() is called

+------------------+
| login()          | <- Top
+------------------+
| main()           |
+------------------+

Step 3: validateUser() is called

+------------------+
| validateUser()   | <- Top
+------------------+
| login()          |
+------------------+
| main()           |
+------------------+
```

When `validateUser()` completes, its frame is removed. Execution returns to `login()`. Then `login()` completes and execution returns to `main()`.

### Java Example – Print the Current Call Stack

Java provides `Thread.currentThread().getStackTrace()` to inspect the current thread's stack trace.

```java
public class CallStackExample {

    public static void main(String[] args) {
        System.out.println("Inside main()");
        login();
    }

    public static void login() {
        System.out.println("Inside login()");
        validateUser();
    }

    public static void validateUser() {
        System.out.println("Inside validateUser()");
        printCallStack();
    }

    public static void printCallStack() {
        StackTraceElement[] stack =
            Thread.currentThread().getStackTrace();

        System.out.println("\nCurrent Function Call Stack:");

        for (StackTraceElement frame : stack) {
            System.out.println(
                frame.getClassName() + "." + frame.getMethodName()
            );
        }
    }
}
```

### Expected Output (simplified)

```text
Inside main()
Inside login()
Inside validateUser()

Current Function Call Stack:
java.lang.Thread.getStackTrace
CallStackExample.printCallStack
CallStackExample.validateUser
CallStackExample.login
CallStackExample.main
```

The exact output may include additional runtime frames depending on the Java version and execution environment.

Notice that the stack trace is printed from the currently executing method towards its callers. The most recently called method appears first.

**Where it is used:** Method execution, recursion, exception stack traces and debugging.

**Key idea:** A method call adds a frame; when the method returns, its frame is removed.

## 2. Expression Evaluation

Calculators and programming language tools need to process mathematical expressions while respecting operator order and parentheses.

Stacks can be used to manage operators and operands.

### Infix and Postfix Notation

In an **infix expression**, the operator appears between operands:

`2 + 3`

In a **postfix expression**, the operator appears after its operands:

`2 3 +`

Postfix expressions can be evaluated using a single Stack.

### How Postfix Evaluation Works

Consider:

`2 3 + 4 *`

Follow these steps:

| Token | Operation | Stack (Bottom → Top) |
|---|---|---|
| 2 | Push 2 | 2 |
| 3 | Push 3 | 2, 3 |
| + | Pop 3 and 2; calculate 2 + 3; push 5 | 5 |
| 4 | Push 4 | 5, 4 |
| * | Pop 4 and 5; calculate 5 × 4; push 20 | 20 |

Final result: **20**

### Java Implementation – Evaluate a Postfix Expression

This example expects space-separated integer operands and the operators `+`, `-`, `*` and `/`.

```java
import java.util.Stack;

public class PostfixEvaluation {

    public static int evaluate(String expression) {
        Stack<Integer> stack = new Stack<>();

        for (String token : expression.split(" ")) {
            if (token.matches("-?\\d+")) {
                stack.push(Integer.parseInt(token));
            } else {
                int right = stack.pop();
                int left = stack.pop();

                switch (token) {
                    case "+":
                        stack.push(left + right);
                        break;
                    case "-":
                        stack.push(left - right);
                        break;
                    case "*":
                        stack.push(left * right);
                        break;
                    case "/":
                        stack.push(left / right);
                        break;
                    default:
                        throw new IllegalArgumentException(
                            "Unsupported operator: " + token
                        );
                }
            }
        }

        if (stack.size() != 1) {
            throw new IllegalArgumentException("Invalid expression");
        }

        return stack.pop();
    }

    public static void main(String[] args) {
        String expression = "2 3 + 4 *";
        System.out.println(evaluate(expression)); // 20
    }
}
```

This is a teaching example for valid postfix expressions with integer arithmetic. A production implementation should also validate operand counts and handle division by zero.

**Time Complexity:** O(N), where N is the number of tokens.

**Space Complexity:** O(N) in the worst case, for the Stack.

**Key idea:** When an operator is encountered, the most recently pushed operands are the first ones retrieved.

## 3. Depth-First Search (DFS)

Depth-First Search explores one path as deeply as possible before returning to explore another path.

An iterative DFS implementation uses a Stack to keep track of nodes that still need to be explored.

### Example Graph

```text
        A
       / \
      B   C
     / \
    D   E
```

Starting from node A, one possible DFS traversal is:

`A → B → D → E → C`

The exact traversal order depends on the order in which neighboring nodes are added to the Stack.

### Iterative DFS Approach

1. Push the starting node onto the Stack.
2. Pop a node from the Stack.
3. If it has not been visited, mark it as visited.
4. Push its unvisited neighbors onto the Stack.
5. Repeat until the Stack is empty.

### Java Implementation

```java
import java.util.*;

public class IterativeDFS {

    public static void dfs(
        Map<String, List<String>> graph,
        String start
    ) {
        Stack<String> stack = new Stack<>();
        Set<String> visited = new HashSet<>();

        stack.push(start);

        while (!stack.isEmpty()) {
            String node = stack.pop();

            if (visited.contains(node)) {
                continue;
            }

            visited.add(node);
            System.out.print(node + " ");

            List<String> neighbors = graph.get(node);

            // Reverse the order so traversal follows the
            // original neighbor order when popping.
            for (int i = neighbors.size() - 1; i >= 0; i--) {
                String neighbor = neighbors.get(i);

                if (!visited.contains(neighbor)) {
                    stack.push(neighbor);
                }
            }
        }
    }

    public static void main(String[] args) {
        Map<String, List<String>> graph = new HashMap<>();

        graph.put("A", Arrays.asList("B", "C"));
        graph.put("B", Arrays.asList("D", "E"));
        graph.put("C", Collections.emptyList());
        graph.put("D", Collections.emptyList());
        graph.put("E", Collections.emptyList());

        dfs(graph, "A");
    }
}
```

Output:

```text
A B D E C
```

**Time Complexity:** O(V + E), where V is the number of vertices and E is the number of edges, using an adjacency-list representation.

**Space Complexity:** O(V) for the Stack and visited set.

**Key idea:** The Stack stores nodes waiting to be explored. The most recently added node is explored first.

## 4. Summary – Stack Applications

| Application | Why a Stack is useful |
|---|---|
| Function Call Stack | Tracks active method calls and return locations |
| Expression Evaluation | Processes operands and operators in the required order |
| Depth-First Search | Tracks nodes waiting to be explored |

## 5. Hands-on Thinking

1. When `main()` calls `login()`, which method is at the top of the call stack?
2. Why does a method's stack frame get removed when the method returns?
3. Convert the infix expression `(2 + 3) * 4` into postfix notation.
4. Evaluate the postfix expression `5 2 - 3 *` using a Stack. Show the Stack after each token.
5. In postfix evaluation, why must the second popped value be treated as the left operand?
6. In iterative DFS, why do we use a Stack instead of a Queue?
7. What is the role of the visited set in graph traversal?

## Completion Checklist

- [ ] Explain how a call stack manages active method calls.
- [ ] Print and interpret a Java stack trace.
- [ ] Understand infix and postfix notation.
- [ ] Trace postfix expression evaluation using a Stack.
- [ ] Implement postfix evaluation.
- [ ] Explain how Stack is used in iterative DFS.
- [ ] Implement iterative DFS using a Stack.

**Learning Outcome:** Understand how Stack is used in method execution, expression evaluation and graph traversal, and implement these applications using Java.

**Next Chapter:** Stack Problem-Solving Patterns – Learn how to recognize common coding problems that can be solved efficiently using a Stack.
