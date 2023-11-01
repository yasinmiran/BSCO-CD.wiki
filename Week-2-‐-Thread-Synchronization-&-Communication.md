# Week 2: Deep Dive into Synchronization and Thread Communication

## Table of Contents

- Objectives
- Recap of Week 1
- Understanding Synchronization
- Synchronized Methods
- Synchronized Statements
- Inter-thread Communication
- Deadlocks, Starvation, and Livelocks
- Concurrency Utilities in Java
- Practical Examples and Case Studies
- Summary
- Questions and Hands-on Exercises

---

## Objectives:

- Understand the importance and operation of synchronization in concurrent programming.
- Learn about synchronized methods and statements in Java.
- Explore inter-thread communication in Java.
- Discuss the potential problems in concurrent programming like deadlocks, starvation, and livelocks.
- Introduction to concurrency utilities provided by Java.

---

## Recap of Week 1:

- Quick recap of the previous lecture:
    - What is concurrency?
    - Processes vs Threads.
    - The Thread Class and the Runnable Interface.
    - Complications introduced by concurrency.

---

## Understanding Synchronization:

- Synchronization is about controlling the access of multiple threads to shared resources.
- Without synchronization, one thread could read and modify data while another thread is in the process of using or updating that same data.

---

## Synchronized Methods:

- In Java, the `synchronized` keyword can be used to mark a method as synchronized.
- A synchronized method locks on the object if the method is an instance method, or on the class if the method is static.

```java
public synchronized void showDetails() {
    // synchronized instance method
}
public static synchronized void staticShowDetails() {
    // synchronized static method
}
```

## **Synchronized Statements:**

- Apart from synchronized methods, Java also allows blocks of code to be synchronized by using synchronized statements.
- This is useful when trying to protect critical sections of the code without having to synchronize the entire method.

```java
public void exampleMethod() {
    synchronized(this) {
        // critical section code
    }
}
```

## **Inter-thread Communication:**

- In Java, inter-thread communication is accomplished using **`wait()`**, **`notify()`**, and **`notifyAll()`** methods.
- The **`wait()`** method causes the current thread to wait until another thread invokes **`notify()`** or **`notifyAll()`**.
- **`notify()`** wakes up a single thread, while **`notifyAll()`** wakes up all the threads waiting on the object.

```java
javaCopy code
synchronized(obj) {
    obj.wait();
    // ...
    obj.notify();
    // ...
    obj.notifyAll();
}
```

## **Deadlocks, Starvation, and Livelocks:**

- **Deadlock:** Two or more threads wait forever for a lock that another member of the deadlock holds.
- **Starvation:** A thread is perpetually denied necessary resources and cannot proceed with its work.
- **Livelock:** A situation where a thread keeps retrying an operation that will always fail.

---

## **Concurrency Utilities in Java:**

- **java.util.concurrent package:**
    - Executors, ThreadPool, Fork/Join, etc.
- **Lock Objects:**
    - ReentrantLock, ReadWriteLock, etc.
- **Synchronizers:**
    - CountDownLatch, CyclicBarrier, Semaphore, etc.
- **Concurrent Collections:**
    - ConcurrentHashMap, CopyOnWriteArrayList, etc.

---

## **Practical Examples and Case Studies:**

- Case study 1: Using thread pools for handling server request processing.
- Case study 2: Implementing producer-consumer problem with **`wait()`** and **`notify()`**.
- Case study 3: Handling deadlocks in a multi-threaded environment.

---

## **Summary:**

- Synchronization is crucial for data integrity during concurrent execution.
- Synchronized methods and blocks provide mechanisms to ensure that only one thread can execute certain sections of the code at a time.
- Proper use of synchronization is crucial to avoid deadlocks, starvation, and livelocks.
- Java provides a rich set of concurrency utilities to simplify concurrent programming.

---

## **Questions and Hands-on Exercises:**

- Open floor for student questions.
- Code along: Implement a small program utilizing synchronized blocks.
- Problem-solving exercise: Identify potential deadlocks in given code snippets.