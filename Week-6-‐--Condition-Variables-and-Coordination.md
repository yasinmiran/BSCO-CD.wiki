# Introduction to Condition Variables

- Definition: A condition variable is a synchronization construct that allows threads to wait until a particular condition becomes true.
Associated with Locks: Typically used with a mutual exclusion lock (mutex) to synchronize the execution of multiple threads.
- Key Methods: `await()`, `signal()`, and `signalAll()` in Java's Condition interface.

#### Theory:
Condition variables are used in concurrent programming to block a thread until a specific condition is met.
They are typically associated with a lock (like a ReentrantLock in Java) to provide synchronization.

#### Key Concepts:
Locks vs. Condition Variables: While locks prevent simultaneous access to shared resources, condition variables allow threads to wait for some condition to be true.

# The Role of Condition Variables

1. Waiting for Conditions: Threads can release the lock and suspend execution until a condition is met.
2. Signaling Conditions: Other threads can signal one or more waiting threads to wake up when the condition changes.
3. Avoiding Busy Waiting: More efficient than continuously checking a condition (busy waiting).

#### Theory:
Condition variables help manage thread execution order based on certain states or conditions.
They are crucial for avoiding busy waiting, where a thread consumes CPU cycles repeatedly checking a condition.

#### Example:
A thread waiting for an item to be added to a queue can be put to sleep using a condition variable instead of continuously checking the queue.

# Java's Condition Interface

## Creating a Condition Variable:

```java
ReentrantLock lock = new ReentrantLock();
Condition condition = lock.newCondition();
```

## Important Methods:

- await(): Causes the current thread to wait until it is signalled or interrupted.
- signal(): Wakes up one waiting thread.
- signalAll(): Wakes up all waiting threads.

# Using await()

### Syntax & Usage:

```java
lock.lock();
try {
    while (!conditionMet) {
        condition.await();
    }
    // Perform action appropriate to condition
} finally {
    lock.unlock();
}
```

### Key Points:

- Always call `await()` within a loop checking the condition.
- Ensure the lock is acquired before calling `await()`.


# Using signal() and signalAll()

### Signaling a Condition:

```java
lock.lock();
try {
    // Update condition
    condition.signal(); // or condition.signalAll();
} finally {
    lock.unlock();
}
```

### Choosing Between signal() and signalAll():
- Use `signal()` when only one thread needs to be awakened.
- Use `signalAll()` when multiple threads may be waiting for the condition.

# Producer-Consumer Problem

- Problem Statement: Managing a shared buffer between producer and consumer threads.
- Using Condition Variables:
  - Two conditions: notEmpty and notFull.
  - Producers `await()` on notFull and `signal()` on notEmpty.
  - Consumers `await()` on notEmpty and `signal()` on notFull.

# Producer-Consumer Code Example

### Producer Implementation:

```java
public void put(int value) throws InterruptedException {
    lock.lock();
    try {
        while (buffer.isFull()) {
            notFull.await();
        }
        buffer.add(value);
        notEmpty.signal();
    } finally {
        lock.unlock();
    }
}
```

### Consumer Implementation:

```java
public int take() throws InterruptedException {
    lock.lock();
    try {
        while (buffer.isEmpty()) {
            notEmpty.await();
        }
        int value = buffer.remove();
        notFull.signal();
        return value;
    } finally {
        lock.unlock();
    }
}
```

# Dining Philosophers Revisited

### Applying Condition Variables:
Philosophers wait on conditions like leftForkFree and rightForkFree.
When a philosopher puts down a fork, they signal() the corresponding condition.

# Pipelining in Concurrent Programming

- Definition: A model where data is processed in stages, and each stage is handled by a different thread.
- Benefits: Improves throughput and efficiency in processing.
- Condition Variables: Can be used to synchronize the flow of data between stages.

# Thread Topologies

### Different Topologies:

- Linear Pipeline: Data flows in one direction through a series of stages.
- Worker Pool: A set of worker threads that process tasks from a shared queue.
- Synchronization Challenges: Ensuring data integrity and proper sequencing of operations.

