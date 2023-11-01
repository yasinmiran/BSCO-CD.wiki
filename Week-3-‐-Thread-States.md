# **Week 3: Deep Dive into Thread States, Synchronization, and Exception Handling**

### Part 1: Detailed Exploration of Thread States

- **NEW:** A thread that has not yet started is in this state.
- **RUNNABLE:** A thread executing in the Java virtual machine is in this state.
- **BLOCKED:** A thread that is blocked waiting for a monitor lock is in this state.
- **WAITING:** A thread that is waiting indefinitely for another thread to perform a particular action is in this state.
- **TIMED_WAITING:** A thread that is waiting for another thread to perform an action for up to a specified waiting time is in this state.
- **TERMINATED:** A thread that has exited is in this state.

![Thread States](https://prod-files-secure.s3.us-west-2.amazonaws.com/d53c1c02-0586-4afe-af7a-70596feabf9c/73d06da4-4813-4018-82b7-7ae6c5b1c796/Untitled.png)

```java
public class ThreadStates {
    public static void main(String[] args) throws InterruptedException {
        // Thread in NEW state
        Thread t1 = new Thread(() -> {
            System.out.println("Thread is running.");
        });
        System.out.println("State of thread t1 after creating it: " + t1.getState()); // NEW

        // Thread in RUNNABLE state
        t1.start();
        System.out.println("State of thread t1 after calling start(): " + t1.getState()); // RUNNABLE

        // Thread in TERMINATED state
        t1.join();
        System.out.println("State of thread t1 after its termination: " + t1.getState()); // TERMINATED
    }
}
```

---

### Part 2: Thread Coordination and Synchronization

- **The `sleep` method:** Pauses the execution of the current thread for a specified period.
- **The `join` method:** Causes the current thread to pause execution until the thread it joins with completes its task.
- **The `interrupt` method:** Interrupts the thread's execution.

*Example: Using **`sleep`**, **`join`**, and **`interrupt`***

```java
javaCopy code
public class ThreadCoordination {
    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                System.out.println("Thread is processing - count: " + i);
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    System.out.println("Thread was interrupted.");
                }
            }
        });

        t1.start();

        System.out.println("Main thread will wait for t1 to complete");
        t1.join(); // Main thread waits for t1 to complete

        System.out.println("Main thread resumes");

        Thread t2 = new Thread(() -> {
            // ... some operations
        });

        t2.start();
        Thread.sleep(2000); // Main thread sleeps
        t2.interrupt(); // t2 is interrupted
        System.out.println("Main thread interrupted thread t2");
    }
}

```

---

### Part 3: Exception Handling in Threads

- Understanding the impact of unchecked exceptions on other threads.
- Using UncaughtExceptionHandler to handle exceptions within threads.

*Example: Handling Uncaught Exceptions in Threads*

```java
javaCopy code
public class ThreadExceptionHandling {
    public static void main(String[] args) {
        Thread.UncaughtExceptionHandler handler = (thread, e) -> System.out.println(thread.getName() + " has thrown exception " + e);

        Thread t1 = new Thread(() -> {
            throw new RuntimeException("Intentional Exception");
        });

        t1.setUncaughtExceptionHandler(handler); // Set an uncaught exception handler for thread t1
        t1.start();
    }
}

```

---

### Part 4: Comprehensive Code Examples and Exercises

- Create a multi-threaded application demonstrating various thread states.
- Implement a program with multiple threads that need to be coordinated using **`sleep`**, **`join`**, and **`interrupt`** methods.
- Write a program where each thread should handle its own exceptions using the UncaughtExceptionHandler.

*Hands-on Exercise:*
Students are tasked with modifying the provided examples by introducing new scenarios or changing existing behavior, analyzing the outcomes, and discussing them in groups or presenting their findings.

---

### Summary

- A deep understanding of thread states is crucial for managing thread execution effectively.
- Proper thread coordination ensures smooth execution flow and data consistency.
- Robust exception handling within threads is necessary to prevent the application from failing unexpectedly.

---

### Review and Discussion Questions

1. How would you handle a situation where a thread gets stuck in the WAITING state indefinitely?
2. Discuss the implications of not catching unchecked exceptions in a thread.
3. How does thread interruption work in Java? What happens if a thread doesn't handle the interruption?