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

#### Example:

We'll set up a basic pipeline where data flows through a series of stages, each handled by a different thread. We'll use a scenario where each stage of the pipeline processes a string by appending some text to it.

First, let's define a Buffer class that will be used to pass data between stages:

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public class Buffer {
    private final BlockingQueue<String> queue = new ArrayBlockingQueue<>(10);

    public void put(String data) throws InterruptedException {
        queue.put(data);
    }

    public String take() throws InterruptedException {
        return queue.take();
    }
}
```

This Buffer class uses a BlockingQueue to hold the data. The put method adds data to the queue, and the take method retrieves it. The blocking nature of the queue ensures that the data flow is properly managed between different stages.

Now, let's create a PipelineStage class that represents each stage in the pipeline:

```java
public class PipelineStage implements Runnable {
    private Buffer inputBuffer;
    private Buffer outputBuffer;
    private String stageName;

    public PipelineStage(Buffer inputBuffer, Buffer outputBuffer, String stageName) {
        this.inputBuffer = inputBuffer;
        this.outputBuffer = outputBuffer;
        this.stageName = stageName;
    }

    @Override
    public void run() {
        try {
            while (true) {
                String data = inputBuffer.take();
                String processedData = process(data);
                outputBuffer.put(processedData);
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    private String process(String data) {
        // Simulate data processing by appending stageName
        return data + " processed by " + stageName + "; ";
    }
}
```

Each PipelineStage takes input from its inputBuffer, processes the data, and then puts it into its outputBuffer.

Finally, let's set up the pipeline in the main method:

```java
public class PipelineDemo {
    public static void main(String[] args) throws InterruptedException {
        // Create buffers
        Buffer buffer1 = new Buffer();
        Buffer buffer2 = new Buffer();
        Buffer buffer3 = new Buffer();

        // Set up pipeline stages
        Thread stage1 = new Thread(new PipelineStage(new Buffer(), buffer1, "Stage1"));
        Thread stage2 = new Thread(new PipelineStage(buffer1, buffer2, "Stage2"));
        Thread stage3 = new Thread(new PipelineStage(buffer2, buffer3, "Stage3"));

        // Start pipeline stages
        stage1.start();
        stage2.start();
        stage3.start();

        // Input data into the pipeline
        buffer1.put("Data");

        // Retrieve the processed data
        String finalData = buffer3.take();
        System.out.println("Final Output: " + finalData);

        // Stop the pipeline (in a real scenario, you'd have a more graceful shutdown mechanism)
        stage1.interrupt();
        stage2.interrupt();
        stage3.interrupt();
    }
}
```

In this setup:

- We have three stages in the pipeline, each appending its stage name to the input string.
- Data flows from Stage1 to Stage2 to Stage3.
- We start by putting "Data" into the first buffer and end by taking the final processed data from the last buffer.

# Thread Topologies

### Different Topologies:

- Linear Pipeline: Data flows in one direction through a series of stages.
- Worker Pool: A set of worker threads that process tasks from a shared queue.
- Synchronization Challenges: Ensuring data integrity and proper sequencing of operations.

