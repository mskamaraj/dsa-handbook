# 03 – Queue Applications

A Queue is useful when items need to be processed in the same order in which they arrive.

This chapter explores practical situations where FIFO behavior is useful.

## 1. Task Scheduling

Applications and operating systems often have tasks waiting to be processed.

For example, consider three tasks arriving in this order:

1. Generate a report.
2. Send an email.
3. Process a payment.

A simple FIFO task queue processes the pending tasks in arrival order.

```text
             New tasks
                ↓
             Enqueue
                ↓
Front → [Report] → [Email] → [Payment] ← Rear
   ↓
Process next task
```

**Key idea:** The next task is selected from the Front, while new tasks are added at the Rear.

Note: Real operating-system schedulers may use priorities and more complex scheduling policies. A simple FIFO Queue illustrates only arrival-order processing.

## 2. Printer Queue

When multiple users send documents to a shared printer, the print jobs can wait in a Queue.

Example:

- User A submits Document A.
- User B submits Document B.
- User C submits Document C.

The printer processes the jobs in the order they were submitted.

**Key idea:** A Queue prevents later jobs from automatically jumping ahead of earlier jobs in a FIFO workflow.

## 3. Request Processing and Message Buffering

A service may receive requests faster than it can process them.

A Queue can temporarily hold pending work:

```text
Incoming Requests
       ↓
    Producer
       ↓
+----------------------+
| Request Queue        |
| R1 → R2 → R3 → R4    |
+----------------------+
       ↓
    Consumer
       ↓
 Process requests
```

- The producer adds new requests.
- The Queue stores pending requests.
- The consumer removes and processes requests.

**Where it is used:** Background jobs, message processing and asynchronous workflows.

**Key idea:** A Queue separates the arrival of work from the processing of work.

### How the Queue Helps

1. Add the starting node `A` to the Queue.
2. Remove the Front node and visit it.
3. Add its unvisited children to the Rear.
4. Continue until the Queue becomes empty.

**Key idea:** Nodes discovered earlier are processed earlier, allowing traversal level by level.

## 4. Breadth-First Search (BFS)

Breadth-First Search is a graph traversal technique that explores nodes level by level.

A Queue helps process the nodes in the order they are discovered.

Consider this tree:

```text
          A
        /   \
       B     C
      / \   / \
     D   E F   G
```

BFS visits the nodes in this order:

```text
A → B → C → D → E → F → G
```

### How the Queue Helps

1. Add the starting node `A` to the Queue.
2. Remove the Front node and visit it.
3. Add its unvisited children to the Rear.
4. Continue until the Queue becomes empty.

**Key idea:** Nodes discovered earlier are processed earlier, allowing traversal level by level.

## 5. Hands-on Thinking

1. Why is a Queue suitable for processing print jobs?
2. In a request-processing system, what is the role of the producer and consumer?
3. If tasks arrive as A, B and C, which task is processed first in a FIFO Queue?
4. Why does BFS use a Queue instead of a Stack?
5. For the tree shown above, what is the Queue after visiting node A and adding its children?
6. What could happen if requests arrive faster than a consumer can process them?

## Completion Checklist

- [ ] Explain how a Queue supports task scheduling.
- [ ] Understand how print jobs can be processed in FIFO order.
- [ ] Explain producer and consumer roles in request processing.
- [ ] Trace a Queue while performing level-order traversal.

**Learning Outcome:** Identify practical applications of Queues and explain how FIFO processing supports scheduling, buffering and breadth-first traversal.

**Next Chapter:** Queue Problem-Solving Patterns – Learn how to recognize common coding problems that can be solved using a Queue or Deque.
