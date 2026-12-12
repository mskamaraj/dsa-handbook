# Understanding Program Execution: Process, Thread, Stack and Heap

Before learning recursion, understand how a program executes, how function calls are managed, and how memory is used.

## 1. Process and Thread

- **Process:** An instance of a running program created and managed by the Operating System.
- **Thread:** An independent path of execution within a process.
- **Main Thread:** The initial thread responsible for starting the program's execution.
- Each thread maintains its own call stack.

```text
          Operating System
                 |
                 v
              Process
                 |
                 v
              Program
                 |
                 v
              Thread
                 |
                 v
             Call Stack
```

## 2. What Happens When a Function Is Called?

Every function invocation creates a new **stack frame** on the current thread's call stack.

Consider this Java program:

```java
public class Main {

    public static void main(String[] args) {
        functionA();
    }

    public static void functionA() {
        functionB();
    }

    public static void functionB() {
        System.out.println("Inside functionB");
    }
}
```

### Function invocation flow

```text
main()
   |
   v
functionA()
   |
   v
functionB()
```

As functions are called, their frames are added to the stack.

### How the stack changes

**Step 1: main() starts**

```text
+-------------+
| main()      |
+-------------+
```

**Step 2: functionA() is called**

```text
+-------------+
| functionA() | <- Top
+-------------+
| main()      |
+-------------+
```

**Step 3: functionB() is called**

```text
+-------------+
| functionB() | <- Top
+-------------+
| functionA() |
+-------------+
| main()      |
+-------------+
```

**Step 4: functionB() completes**

```text
+-------------+
| functionA() | <- Execution resumes
+-------------+
| main()      |
+-------------+
```

**Step 5: functionA() completes**

```text
+-------------+
| main()      | <- Execution resumes
+-------------+
```

When a function completes:
- Its stack frame is removed.
- The calling function resumes execution from where it paused.

The call stack follows **LIFO (Last In, First Out)**.

## 3. How Are Variables Managed?

Every function invocation maintains its own execution state, including parameters and local variables.

### 3.1 Local Variables and Parameters

- Belong to a particular function invocation.
- Each invocation maintains its own values.
- Represented in the function's stack frame.
- Remain available while that invocation is active.

Consider:

```java
public static void calculate(int n) {
    int value = n * 2;
    int result = value + 10;

    System.out.println(result);
}
```

When `calculate(5)` is invoked, its stack frame conceptually contains:

```text
        Stack Frame
+-----------------------+
| calculate()           |
|-----------------------|
| Parameter             |
| n = 5                 |
|                       |
| Local Variables       |
| value = 10            |
| result = 20           |
+-----------------------+
```

Each invocation has its own local variable values.

### 3.2 Instance Variables

- Belong to an object.
- Stored as part of the object's state in heap memory.
- Can be accessed by multiple function invocations operating on the same object.

Consider:

```java
class Employee {

    int id;
    String name;

    void display() {
        int value = id * 2;

        System.out.println(value);
    }
}
```

When an object is created:

```java
Employee employee = new Employee();

employee.id = 101;
employee.name = "Alex";

employee.display();
```

The memory arrangement can be visualized as:

```text
          THREAD STACK
+--------------------------+
| main()                   |
|                          |
| employee --------------+ |
+------------------------|-+
                         |
                         v
                    HEAP MEMORY
              +---------------------+
              | Employee Object     |
              |---------------------|
              | id = 101            |
              | name = "Alex"       |
              +---------------------+
                         ^
                         |
              +----------|-----------+
              | display()             |
              |                       |
              | this -----------------+
              | value = 202            |
              +-----------------------+
```

Notice:
- `employee` is a local reference in the `main()` invocation.
- The Employee object is in heap memory.
- `id` and `name` are part of the object's state.
- `display()` has its own stack frame.
- `this` refers to the same Employee object.
- `value` is a local variable belonging to `display()`.

## 4. Stack vs Heap

| Stack | Heap |
|---|---|
| Manages function invocations | Stores objects and dynamically allocated data |
| Each thread has its own stack | Commonly shared within a process |
| Maintains local variables and parameters | Maintains object state |
| Frames are pushed and popped | Memory is managed by the runtime or memory allocator |

## 5. Connect This to Recursion

When a function calls itself, a new invocation frame is created for that function.

Consider:

```java
public static void calculate(int n) {

    if (n == 0) {
        return;
    }

    int value = n * 2;

    calculate(n - 1);

    System.out.println(value);
}
```

For `calculate(3)`, the stack conceptually looks like:

```text
+-----------------------+
| calculate(0)          |
| n = 0                 |
+-----------------------+
| calculate(1)          |
| n = 1, value = 2      |
+-----------------------+
| calculate(2)          |
| n = 2, value = 4      |
+-----------------------+
| calculate(3)          |
| n = 3, value = 6      |
+-----------------------+
```

Each invocation maintains its own parameters, local variables and execution state.

When the base condition is reached:

1. The current invocation completes.
2. Its stack frame is removed.
3. The previous invocation resumes.
4. It continues execution using its own local variables and the returned result.
5. This continues until all pending invocations complete.

Output:

```text
2
4
6
```

## Key Takeaways

1. A program executes within a process.
2. A process can have multiple threads.
3. Each thread maintains its own call stack.
4. Every function invocation gets its own stack frame.
5. Each invocation maintains its own local variables and parameters.
6. Objects and their instance state are maintained in heap memory.
7. When a function returns, its frame is removed and the caller resumes.
8. Recursion uses this same function invocation mechanism repeatedly.

**Remember:** Recursion is not a separate execution mechanism. It is the same function invocation process, where a function calls itself.
