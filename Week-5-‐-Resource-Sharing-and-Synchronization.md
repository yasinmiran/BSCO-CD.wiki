## 1. Deep Dive into Synchronization:

## Definition:

Synchronization is the coordination or control of multiple threads to ensure they work in a predictable and reliable manner when accessing shared resources. It's a mechanism that ensures that two or more concurrent processes or threads do not simultaneously execute some particular program segment known as a critical section.

## Why is Synchronization Needed?

- Data Inconsistency: In a multi-threaded environment, when multiple threads try to access and modify the same shared data concurrently, it can lead to data inconsistency.
- Atomicity: Some operations may need to be atomic, meaning they need to be executed fully without being interrupted, paused, or stopped in the middle. Synchronization ensures atomicity for critical sections.
- Visibility: Changes made by one thread to shared data may not immediately be visible to other threads. Synchronization ensures that a change made by one thread becomes visible to all other threads.

## Concurrency vs Parallelism:

- Concurrency: Deals with managing access to a shared resource (like a database or a variable) from multiple threads and ensuring data integrity.
- Parallelism: Focuses on executing multiple tasks or processes simultaneously, often to improve performance.

## Critical Section:

A critical section is a piece of code that accesses shared resources and must not be concurrently executed by more than one thread. The primary goal of synchronization is to protect the critical section.

## Locks:

A lock is a synchronization primitive that is used to enforce mutual exclusion in concurrent systems. When a thread acquires a lock, no other thread can acquire the same lock until the first thread releases it.

## Deadlocks, Livelocks, and Starvation:

- Deadlock: A situation where two or more threads are unable to proceed with their execution because each is waiting for the other to release a resource.

![Deadlock](https://devopedia.org/images/article/269/6898.1589437284.png)

- Livelock: A situation where two or more threads continuously change their state in response to the state of the other threads, preventing progress.
- Starvation: A situation where a thread is perpetually denied access to resources and thus is unable to proceed with its work.

## Performance Implications:

While synchronization ensures thread safety, it can also introduce overhead and can potentially degrade performance. Over-synchronization, where unnecessary locks are used, can lead to contention where multiple threads are waiting for a lock, leading to performance bottlenecks.

Example:

```java
public synchronized void synchronizedMethod() {
    // critical section
}
```

## 2. Object and Class-level Locking:

## The Essence of Locking:
At the heart of synchronization in Java is the concept of the intrinsic lock or monitor lock. Every object in Java has an intrinsic lock associated with it. By convention, a thread that needs exclusive and consistent access to an object's fields has to acquire the object's intrinsic lock before accessing them and then release the intrinsic lock when it's done with them.

## Object-level Locking:

- Definition: Object-level locking is the synchronization of a non-static method or block of code using the instance (or another instance) of the class's intrinsic lock.
- Purpose: It ensures that only one thread can execute a synchronized method or block on a given instance of the class. Other threads attempting to execute the method or block on the same instance will be blocked until the lock is released.
- Usage: Often used when you want to protect the state of the object. If two threads are working on two different instances, they won't block each other.

## Class-level Locking:

- Definition: Class-level locking is the synchronization of a static method or block of code using the Class object's intrinsic lock.
- Purpose: It ensures that only one thread can execute a synchronized static method or block across all instances of the class. This is because the lock is associated with the class itself, not individual instances.
- Usage: Typically used for protecting static fields or ensuring global actions across all instances.

## Synchronized Blocks vs. Synchronized Methods:

- Synchronized Blocks: Allow more granular control over what part of the method needs synchronization. It's possible to lock on different objects within different synchronized blocks.
- Synchronized Methods: The entire method is synchronized, and the lock is either on the current instance (for non-static methods) or on the Class object (for static methods).

## Potential Issues with Locking:

- Deadlocks: Can occur if two or more threads wait forever for a lock or locks that the other threads are holding.
- Increased Latency: Over-synchronization can lead to performance issues, as threads may spend more time waiting to acquire locks than doing actual work.
- Reduced Throughput: When many threads are contending for the same lock, it can reduce the overall throughput of the application.

## Best Practices:

- Minimize Lock Contention: The time for which a lock is held should be minimized to reduce the chances of contention.
- Avoid Nested Locks: Acquiring multiple locks can increase the chances of deadlocks.
- Consistency in Lock Acquisition Order: Always acquire locks in a consistent order to avoid deadlocks.
- Use Separate Locks: If possible, use separate locks for separate independent variables to increase concurrency.

Example:

```java
// Object-level Locking
public class Counter {
    private int count = 0;
    private final Object lock = new Object();

    public void increment() {
        synchronized(lock) {
            count++;
        }
    }
}

// Class-level Locking
public class SharedResource {
    private static int data = 0;

    public static synchronized void modifyData() {
        data++;
    }
}
```

### More Examples:

In Java, the synchronized keyword is used to create a critical section, ensuring that only one thread can execute that section of code at a given time. When you synchronise with an object, you're essentially using that object's monitor (or intrinsic lock) to ensure synchronization.

The difference between synchronized(this) and synchronized(A.class) lies in the object whose monitor is being used for synchronization:

#### `synchronized(this)`:

- This synchronizes on the current instance of the object.
- If two threads are operating on two different instances of the class, they can both enter the synchronized block simultaneously because they're locking on different objects (different instances).
- It's useful when you want to synchronize instance-level data or operations.

#### `synchronized(A.class)`:

- This synchronizes on the Class object associated with the class A.
- This means that even if two threads are operating on two different instances of the class, they cannot enter the synchronized block simultaneously. This is because there's only one Class object per JVM per class.
- It's useful when you want to synchronize static data or operations, or when you want to ensure that a particular block of code is synchronized across all instances of the class.

Here's a brief example to illustrate:

```java
public class A {

    public void instanceMethod() {
        synchronized (this) {
            // Only one thread per instance of A can execute this block at a time
        }
    }

    public void staticMethod() {
        synchronized (A.class) {
            // Only one thread across all instances of A can execute this block at a time
        }
    }
}
```

So, in summary:

- `synchronized(this)` is instance-level synchronization.
- `synchronized(A.class)` is class-level (or static-level) synchronization.

## 3. Synchronized Methods and Blocks:

## Intrinsic Locks and Synchronization:
In Java, every object has an intrinsic lock (or monitor lock). When a thread acquires the intrinsic lock for an object, no other thread can enter a synchronized method or block for that object. This provides a mechanism to prevent concurrent access to critical sections of code.

## Synchronized Methods:

- Definition: Methods that are declared with the synchronized keyword. The method's code is the critical section.
- Lock Acquisition:
    - For instance (non-static) methods: The lock associated with the instance (i.e., this) is acquired.
    - For static methods: The lock associated with the class's Class object is acquired.
- Purpose: To ensure that only one thread can execute the method at a time for a given instance (or for the class, in the case of static methods).

## Synchronized Blocks:

- Definition: A block of code that's wrapped with the synchronized keyword and specifies the lock object explicitly.
- Flexibility: Synchronized blocks provide more granular control over synchronization. Instead of synchronizing the entire method, only a particular section of the method or a specific code block can be synchronized.
- Usage: Useful in scenarios where:
    - Only a part of the method needs synchronization.
    - Different parts of the method need to be synchronized on different locks.

## Performance Considerations:

- Granularity: Synchronized blocks can offer better performance than synchronized methods if used judiciously, as they can reduce the scope and duration of the lock.
- Overhead: Synchronization introduces overhead. Over-synchronizing (unnecessarily synchronizing sections of code) can lead to performance bottlenecks.

## Reentrancy:
Java's synchronization is reentrant. If a thread acquires a lock and then attempts to acquire it again (either because a synchronized method calls another synchronized method or because of recursive calls), it can do so without blocking. This prevents a thread from deadlocking with itself.

## Visibility Guarantees:
Synchronization ensures that changes made by one thread to shared data are visible to other threads once the lock is released. This addresses the issue of thread caching and ensures memory consistency.

## Potential Issues:

- Deadlocks: If two threads attempt to acquire two locks in a different order, they can end up waiting on each other indefinitely.
- Starvation: If one thread holds a lock for an extended period or if certain threads are continually acquiring and releasing a lock, other threads might be perpetually denied access.

## Best Practices:

- Limit Scope: Only synchronize what's necessary. The smaller the synchronized block, the shorter the duration other threads might be blocked.
- Avoid Long Operations: Within synchronized methods or blocks, avoid operations like I/O that can block for a long time.
- Consistent Lock Ordering: Always acquire locks in a consistent order to reduce the risk of deadlocks.

**Examples:**

```java
// Synchronized Method
public synchronized void syncMethod() {
    // critical section
}

// Synchronized Block
public void method() {
    synchronized(this) {
        // critical section
    }
}
```

## 4. Reentrant Locks and Conditions:

### Reentrant Locks:

- Definition: The ReentrantLock class in Java provides the capabilities of a standard mutual exclusion lock with extended features like fairness, ability to interrupt lock waiting threads, and more.
- Reentrancy: As the name suggests, ReentrantLock is reentrant, meaning a thread can acquire the same lock multiple times without blocking on itself. This is useful in scenarios where a lock needs to be acquired in nested or recursive calls.
- Flexibility Over synchronized: Unlike intrinsic locks (the locks acquired using synchronized keyword), ReentrantLock provides more granular control, such as the ability to interrupt a thread that's waiting for a lock or to attempt to acquire a lock with a timeout.
- Fairness: A ReentrantLock can be constructed to be "fair", meaning the lock will favor granting access to the longest-waiting thread. However, fairness comes with reduced throughput and performance.

### Conditions:

- Definition: The Condition interface, often used with ReentrantLock, provides a way for threads to wait for certain conditions to become true. It's a more flexible alternative to the traditional Object.wait(), Object.notify(), and Object.notifyAll() methods.
- Multiple Conditions: With ReentrantLock, you can have multiple Condition objects, allowing you to have more than one condition variable per monitor. This is a significant advantage over the traditional methods, where the intrinsic lock can only have one condition (the object itself).
- Usage: Common methods include await() (similar to wait()), signal() (similar to notify()), and signalAll() (similar to notifyAll()).

### Advantages Over Intrinsic Locks:

- Timeouts: ReentrantLock allows threads to attempt to acquire the lock for a certain period, after which they can give up.
- Interruptibility: Threads waiting to acquire a ReentrantLock can be interrupted, which isn't possible with intrinsic locks.
- Polling: Threads can poll for locks, checking periodically if the lock is available.

### Potential Pitfalls:

- Manual Lock Management: Unlike the synchronized keyword, where the lock management is implicit, with ReentrantLock, you have to manually acquire and release the lock. This can lead to potential issues if a programmer forgets to release the lock.
- Deadlocks: Just like with intrinsic locks, incorrect usage can lead to deadlocks.

### Best Practices:

- Always Release Lock: Locks should always be released in a finally block to ensure they are released even if an exception occurs.
- Fairness Consideration: While fairness might seem like a good idea, it often comes with performance overhead. Use it only when necessary.
- Use Conditions Judiciously: While conditions provide powerful capabilities, they also introduce complexity. Ensure you understand their semantics and use them where appropriate.

Reentrant Locks and Conditions offer a powerful and flexible mechanism for synchronization in Java, providing capabilities beyond the traditional synchronized methods and blocks. However, with this power comes the responsibility of using them correctly and efficiently. Proper understanding and judicious use are key to leveraging their benefits while avoiding potential pitfalls.


**Examples:**

```java
// ReentrantLock
ReentrantLock lock = new ReentrantLock();
lock.lock();
try {
    // critical section
} finally {
    lock.unlock();
}

// Conditions
ReentrantLock lock = new ReentrantLock();
Condition condition = lock.newCondition();

lock.lock();
try {
    while (/* condition not met */) {
        condition.await();
    }
    // critical section
    condition.signalAll();
} finally {
    lock.unlock();
}
```

## 5. Strategies for Deadlock Prevention and Avoidance:

### Understanding Deadlocks:

- Definition: A deadlock is a situation where two or more threads are unable to proceed with their execution because each is waiting for the other to release a resource.
- Four Necessary Conditions: For a deadlock to occur, four conditions must be met simultaneously:
1. Mutual Exclusion: At least one resource must be held in a non-shareable mode. Only one process can use the resource at a given time.
2. Hold and Wait: A process holding at least one resource and waiting to acquire additional resources that are currently held by other processes.
3. No Preemption: Resources cannot be forcibly taken from a process. They must be released voluntarily.
4. Circular Wait: A set of processes exists such that each process in the set is waiting for another process in the set.

### Deadlock Prevention:
By ensuring that at least one of the four necessary conditions cannot hold, deadlocks can be prevented. Here are strategies corresponding to each condition:

1. Break Mutual Exclusion: Make resources shareable where possible. However, this isn't always feasible, especially for resources like printers or databases.
2. Eliminate Hold and Wait: Ensure that a process requests all the required resources at once, and if any are not available, it releases any resources it currently holds. This can lead to low resource utilization.
3. Introduce Preemption: If a process that has some resources requests another resource that cannot be immediately allocated, then all its currently held resources are released.
4. Avoid Circular Wait: Assign a unique priority number to each resource. Ensure that processes request resources in increasing order of enumeration or priority.

### Deadlock Avoidance:

Instead of preventing deadlocks by constraining how requests can be made, the system can allow concurrent competing requests under the constraint that a deadlock will never be allowed to occur. Common methods include:

- Resource Allocation Graph: Used to determine the allocation state of resources. If the graph has no cycles, then no process in the system is deadlocked.
- Banker's Algorithm: An avoidance algorithm that pretends to be a "bank", deciding whether to grant a resource to a process based on a hypothetical allocation and ensuring the system remains in a safe state.

### Deadlock Detection and Recovery:
If neither prevention nor avoidance strategies are used, then there's a risk of deadlock, and the system must provide:

1. An algorithm that examines the state of the system to determine if a deadlock has occurred.
2. A method to recover from the deadlock. Recovery methods include:
- Killing processes until the circular wait condition is broken.
- Backing up processes to some safe state, allowing them to recompute and potentially break the deadlock.

### Practical Considerations:

- Trade-offs: There's often a trade-off between the simplicity of deadlock prevention and the flexibility and higher resource utilization of deadlock avoidance.
- Frequency: In many systems, deadlocks occur infrequently. As a result, it might be more cost-effective to let them occur and then take action rather than incurring the overhead of prevention or avoidance.

**Example:**

```java
Object resource1 = new Object();
Object resource2 = new Object();

Thread t1 = new Thread(() -> {
    synchronized(resource1) {
        // ...
        synchronized(resource2) {
            // ...
        }
    }
});

Thread t2 = new Thread(() -> {
    synchronized(resource2) {
        // ...
        synchronized(resource1) {
            // ...
        }
    }
});

t1.start();
t2.start();
```

## 6. Case Studies: Problems When Sharing Resources:

### Race Conditions:

- Definition: A race condition occurs when multiple threads access shared data and try to change it at the same time. The outcome of the process depends on the particular order in which access and changes to the data are executed.
- Example: Consider a simple counter increment scenario. If two threads read a value simultaneously, increment it, and then write it back, the final value of the counter may only be incremented once instead of twice.
- Solution: Use synchronization mechanisms to ensure that only one thread can access the shared resource at a time.

### Deadlocks:

- Scenario: A common problem in database systems where multiple transactions are waiting for each other to release locks on resources.
- Example: Two threads, each holding a lock on a different resource and each trying to acquire a lock on the resource held by the other.
- Solution: Implement deadlock prevention or detection strategies, such as ordering resource requests or using timeouts.

### Livelocks:

- Definition: A situation where two or more threads are not blocked (like in a deadlock), but they are still unable to proceed because they keep responding to each other's actions.
- Example: Two threads trying to pass through a single-lane bridge. Each thread steps back to give way to the other, but they end up doing this simultaneously and repeatedly.
- Solution: Introduce random delays or prioritize the threads to break the symmetry.

### Starvation:

- Definition: Occurs when a thread is perpetually denied access to resources or the processor. While there is no deadlock, certain threads may never get to execute.
- Example: A low-priority thread may never get CPU time because higher-priority threads keep using the CPU.
- Solution: Implement fair locking mechanisms or adjust thread priorities.

### Priority Inversion:

- Definition: A scenario where a higher-priority thread is waiting for a lock held by a lower-priority thread.
- Example: A low-priority thread holds a lock needed by a high-priority thread. If the low-priority thread is preempted by a medium-priority thread, the high-priority thread may be blocked indefinitely.
- Solution: Use priority inheritance where the lower-priority thread temporarily inherits the higher priority.

### False Sharing:

- Definition: Occurs in multi-core systems when threads on different processors modify variables that reside on the same cache line. This leads to unnecessary cache invalidations and reduced performance.
- Example: Two threads modifying two different variables that, unbeknownst to the programmer, are close enough in memory to be on the same cache line.
- Solution: Pad data structures to ensure that shared variables do not end up on the same cache line.

### Thread Interference:

- Scenario: When the outcome of multiple threads executing is different from what would occur if the threads were executed sequentially.
- Example: Two threads incrementing a shared counter without proper synchronization can lead to missed increments.
- Solution: Use atomic operations or synchronization mechanisms to ensure the integrity of shared data.

- Shared Resource Conflicts: Real-world scenarios where multiple threads access shared resources leading to issues.

Example:

```java
public class SharedResource {
    private int value = 0;

    public synchronized void increment() {
        value++;
    }

    public synchronized int getValue() {
        return value;
    }
}
```

# Dining Philosophers

Five silent philosophers sit at a round table with bowls of spaghetti. Forks are placed between each pair of adjacent philosophers. Each philosopher must alternately think and eat. However, a philosopher can only eat spaghetti when they have both left and right forks. A fork can be held by only one philosopher and so a philosopher can use the fork only if it's not being used by another philosopher. After an individual philosopher finishes eating, they need to put down both forks so that the forks become available to others. A philosopher can take the fork on their right or the one on their left as they become available, but can't start eating before getting both forks.

![Dining Philosophers](https://upload.wikimedia.org/wikipedia/commons/7/7b/An_illustration_of_the_dining_philosophers_problem.png)

The challenge is to design a protocol that allows the philosophers to eat without any deadlock (a state where everyone is waiting and no one is eating).

### Potential Issues:

1. Deadlock: All philosophers pick up their left fork at the same time. No one can pick up a right fork, so no one eats.
2. Starvation: Philosophers could be polite and always give up their forks for others, leading to a situation where one or more philosophers never get to eat.

```java
class Philosopher extends Thread {
    private final Object leftFork;
    private final Object rightFork;

    Philosopher(Object leftFork, Object rightFork) {
        this.leftFork = leftFork;
        this.rightFork = rightFork;
    }

    void eat() {
        synchronized (leftFork) {
            synchronized (rightFork) {
                System.out.println(Thread.currentThread().getName() + " is eating...");
            }
        }
    }

    @Override
    public void run() {
        while (true) {
            eat();
        }
    }
}

public class DiningPhilosophers {
    public static void main(String[] args) {
        final Object fork1 = new Object();
        final Object fork2 = new Object();
        final Object fork3 = new Object();
        final Object fork4 = new Object();
        final Object fork5 = new Object();

        Philosopher p1 = new Philosopher(fork1, fork2);
        Philosopher p2 = new Philosopher(fork2, fork3);
        Philosopher p3 = new Philosopher(fork3, fork4);
        Philosopher p4 = new Philosopher(fork4, fork5);
        Philosopher p5 = new Philosopher(fork5, fork1);

        p1.start();
        p2.start();
        p3.start();
        p4.start();
        p5.start();
    }
}
```

### The solution to Avoid Deadlock:

One common solution to avoid deadlock is to introduce some asymmetry. For instance:

1. Odd-Even Solution: Philosophers are numbered from 1 to 5. Odd-numbered philosophers pick up their left fork first, then their right, while even-numbered philosophers pick up their right fork first, then their left. This ensures that at least one philosopher (the one with both an odd and even neighbour) can eat.

2. Waiter Solution: Introduce a waiter at the table. Philosophers must ask the waiter's permission before picking up their forks. The waiter gives permission to only one philosopher at a time, ensuring that a maximum of two philosophers sitting next to each other can eat at the same time.

3. Resource Hierarchy Solution: Number the forks and always pick up the lower-numbered fork first. If a philosopher can't pick up both forks, they release any fork they have picked up. This ensures that a philosopher can't prevent their neighbours from eating.


