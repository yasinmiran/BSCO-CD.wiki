# Week 1: Introduction to Concurrent Programming

## Table of Contents

- Objectives
- What is Concurrency?
- Why Concurrency?
- Challenges of Concurrency
- Processes vs Threads
- Java and Concurrency
- The Thread Class and the Runnable Interface
- Thread Lifecycle
- Complications Introduced by Concurrency
- Real-world Examples of Concurrency
- Summary
- Questions and Interactive Session

---

## Objectives:

- Define concurrent programming and its necessity in modern computing
- Understand the basic differences between processes and threads
- Identify the challenges and complications introduced by concurrent programming
- Explore how concurrency is handled in Java

---

## What is Concurrency?

- Concurrency is the execution of multiple instruction sequences at the same time.
- It occurs in the context of a single operating system instance, within one process or across multiple processes.
- With the advent of multi-core processors, concurrent programming has become increasingly important for software efficiency.

---

## Why Concurrency?

- **Performance Improvement:**
    - Tasks can be completed faster by performing several operations simultaneously.
- **Resource Sharing:**
    - Threads share resources of the process they belong to, making for an efficient use of available resources.
- **User Responsiveness:**
    - In user interface programming, concurrency enables the program to remain responsive to user input while other tasks are executing.
- **Maintenance and Modularity:**
    - Separation of concerns can be achieved by having different threads handle different responsibilities.

---

## Challenges of Concurrency

- **Complexity:**
    - Concurrency introduces significant complexity to software design and development.
- **Non-determinism:**
    - The timing of threads' execution depends on the system scheduler, leading to non-deterministic behaviour.
- **Synchronization:**
    - Correctly synchronizing operations between threads to prevent race conditions and deadlocks.
- **Testing and Debugging:**
    - Concurrency bugs are often subtle and difficult to reproduce, making testing and debugging more challenging.

---

## Processes vs Threads

- **Process:**
    - An independent unit of execution with its own memory space.
    - Processes don't share memory space and use inter-process communication methods.
- **Threads:**
    - Exist within a process and share the process's resources, including memory and open files.
    - Allows for parallel execution paths within a process, improving performance especially on multi-core processors.
- **Multi-threading:**
    - The ability of a CPU, or a single process, to execute multiple threads concurrently.

---

## Java and Concurrency

- Java has built-in support for concurrent programming.
- Key concurrency features are found in the `java.lang` and `java.util.concurrent` packages.
- Java threads can be created by:
    - Extending the `Thread` class.
    - Implementing the `Runnable` interface.

---

## The Thread Class and the Runnable Interface

- **The Thread class:**
    - Provides constructors and methods to create and perform operations on threads.
    - Threads created by extending the `Thread` class must override the `run()` method to specify the thread's behaviour.
- **The Runnable interface:**
    - Represents a task that can be executed by either a thread or a `ThreadPool`.
    - Classes that implement `Runnable` must implement the `run()` method.

```java
class MyThread extends Thread {
    public void run() {
        // code to execute in parallel
    }
}

class MyRunnable implements Runnable {
    public void run() {
        // code to execute in parallel
    }
}
```

## Thread Lifecycle

- New (new instance)
- Runnable (after start() is called)
- Running (when the thread scheduler selects it)
- Non-Runnable (Blocked) (when sleep(), wait(), or suspend() is called)
- Terminated (completes execution or stop() is called)

---

## Complications Introduced by Concurrency

- Race Conditions: Occur due to non-deterministic behaviour when threads access shared data.
- Deadlocks: Two or more threads block forever, each waiting for the other.
- Resource Starvation: Threads are unable to gain regular access to shared resources and cannot make progress.
- Live Locks: Threads aren't blocked, but are unable to make progress because they keep responding to each other.

---

## Real-world Examples of Concurrency

- Modern web browsers allow multiple tabs and background processes.
- Online gaming with multiple players interacting in real time.
- Video editing software renders previews while the user edits.

---

## Summary

- Concurrency allows multiple threads to execute simultaneously for better resource utilization and performance.
- It introduces complexities like race conditions, deadlocks, and more.
- Java provides comprehensive support for multithreading through the Thread class and Runnable interface.
- Understanding and managing the complications introduced by concurrency is critical in developing efficient, bug-free software.