# 04 – Stack Applications

A Stack is useful when the most recently added item needs to be processed first.

This chapter introduces two practical applications:

1. Function Call Stack – managing active method calls.
2. Expression Evaluation – processing mathematical expressions.

## 1. Function Call Stack

When a method calls another method, the program must remember where to return after the called method finishes.

The runtime manages this using a **call stack**. Each method call creates a stack frame containing information such as parameters, local variables and the return location.

The most recently called method completes first.

### Example

Consider this method call sequence:

```text
main() calls login()
login() calls validateUser()
```

When `validateUser()` is executing, the call stack looks like this:

```text
        TOP
+------------------+
| validateUser()   |
+------------------+
| login()          |
+------------------+
| main()           |
+------------------+
```

When `validateUser()` completes, its frame is removed and execution returns to `login()`. When `login()` completes, execution returns to `main()`.

**Where it is used:** Method execution, recursion, exception stack traces and debugging.

**Key idea:** A method call adds a frame to the call stack. Returning from the method removes that frame.

## 2. Expression Evaluation

Calculators and programming language tools need to process mathematical expressions while respecting operator precedence and parentheses.

A Stack can help store operators and operands until they need to be processed.

### Infix and Postfix Notation

- **Infix:** The operator appears between operands. Example: `2 + 3`
- **Postfix:** The operator appears after operands. Example: `2 3 +`

Postfix expressions can be evaluated using a Stack.

### Example

Consider the postfix expression:

`2 3 + 4 *`

1. Read `2` – push it onto the Stack.
2. Read `3` – push it onto the Stack.
3. Read `+` – pop 3 and 2, calculate 2 + 3, and push 5.
4. Read `4` – push it onto the Stack.
5. Read `*` – pop 4 and 5, calculate 5 × 4, and push 20.

**Final result: 20**

**Where it is used:** Expression processing in calculators, compilers and interpreters.

**Key idea:** When an operator is encountered, the most recently pushed operands are retrieved first.

## 3. Java Implementation – Print the Current Call Stack

Java provides `Thread.currentThread().getStackTrace()` to inspect the current thread's stack trace.

The following example calls `main()`, `login()`, `validateUser()` and finally prints the active call stack.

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

The exact output may contain additional runtime frames depending on the Java version and execution environment.

Notice that the stack trace is printed from the currently executing method towards its callers. The most recently called method appears first.

## 4. Hands-on Thinking

1. When `main()` calls `login()`, which method becomes the Top of the call stack?
2. Why is a method's stack frame removed when the method returns?
3. Evaluate the postfix expression `5 2 - 3 *` using a Stack. Show the Stack after each token.
4. What is the difference between infix and postfix notation?

## Completion Checklist

- [ ] Explain how a call stack manages active method calls.
- [ ] Understand how method calls are added to and removed from the call stack.
- [ ] Understand infix and postfix notation.
- [ ] Trace a simple postfix expression using a Stack.
- [ ] Run the Java program and inspect the call stack.

**Learning Outcome:** Understand how Stack supports method execution and expression evaluation, and observe the Java call stack using a stack trace.

**Next Chapter:** Stack Problem-Solving Patterns – Learn how to recognize common coding problems that can be solved efficiently using a Stack.
