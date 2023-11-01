# **Week 4: In-Depth into Advanced Java Concurrency**

### Introduction

Concurrency in Java is a complex topic, and as we move into more advanced areas, it becomes crucial to understand the intricacies and the rationale behind each concept. This week, we'll delve deeper into thread pools, explore the power of the fork/join framework, and learn how to safely handle shared resources with atomic variables and concurrent collections. Each section will include detailed explanations and code snippets to ensure comprehensive understanding.

---

### Part 1: Mastery Over Thread Pools

1. **Understanding Thread Pools:**
    - When you create a thread in your program, the OS has to allocate memory for thread's stack, which includes both kernel and user stacks. This allocation is expensive in terms of time and system resources.
    - Creating and starting a thread also takes time, which might be longer than the time for which the thread executes for smaller tasks.
    - Active threads consume system resources, even when idle. If too many threads are active at the same time, the program becomes inefficient due to context switching and increased resource usage.
    - To mitigate these issues, Java provides thread pools that manage the lifecycle of threads for you.
2. **Working with Fixed Thread Pool:**
    - A fixed thread pool reuses a limited number of threads, cycling through tasks in a work queue.
    - Ideal for controlling the maximum number of concurrent threads executing.
    - If all threads are busy, new tasks wait in the queue.
    
    *Why and When to Use:*
    Use a fixed thread pool when you know the maximum number of threads you want running concurrently. This helps in resource management, ensuring your application doesn’t exhaust system resources, which can happen with unlimited threads.
    
    ```java
    ExecutorService fixedThreadPool = Executors.newFixedThreadPool(4);
    ```
    
3. **Exploring Cached Thread Pool:**
    - A cached thread pool has more elasticity – it can create threads as needed, but it will reuse previously constructed threads when they are available.
    - Ideal for short-lived asynchronous tasks.
    - Threads that have not been used for sixty seconds are terminated and removed from the cache.
    
    *Why and When to Use:*
    Ideal for many short-lived tasks that are independent of each other. It improves performance by reusing existing threads, avoiding thread creation overhead.
    
    ```java
    ExecutorService cachedThreadPool = Executors.newCachedThreadPool();
    ```
    
4. **Diving into Scheduled Thread Pool:**
    - This pool can schedule commands to run after a given delay or periodically.
    - Perfect for tasks that require regular intervals or delays.
    
    *Why and When to Use:*
    It's beneficial when you have tasks that need to be executed periodically or after a specific delay. It's like setting up a schedule for tasks.
    
    ```java
    ScheduledExecutorService scheduledThreadPool = Executors.newScheduledThreadPool(2);
    ```
    
5. **Work Stealing Pool Introduction:**
    - Introduced in Java 8, this pool creates a thread for each available processor in the system.
    - Threads can steal tasks from other threads' queues when they are idle, maximizing thread utilization.
    
    *Why and When to Use:*
    It's designed for tasks that spawn other tasks (tasks that require the fork/join framework).
    
    ```java
    ExecutorService workStealingPool = Executors.newWorkStealingPool();
    ```
    

*Code snippets illustrating basic usage are provided above, under each type of thread pool.*

---

### Part 2: The Power of Fork/Join Framework

1. **Understanding Fork/Join Framework:**
    - This is a parallel execution feature, solving a problem using a divide-and-conquer approach.
    - Tasks are broken down into finer grains (forking), and subsequently, the results of each are gathered (joining).
    - It uses a work-stealing algorithm, where worker threads that run out of things to do can steal tasks from other threads that are still busy.
2. **Using RecursiveAction and RecursiveTask:**
    - The fork/join framework uses **`RecursiveTask<V>`** when you want to return a result. For a task that doesn’t return a value, use **`RecursiveAction`**. For **RecursiveAction**, https://www.yasint.dev/java-fork-join
    
    *How It Works:*
    
    - You define the task in a **`compute()`** method. If the task is small enough, compute it directly. If not, divide (fork) it into smaller tasks and call **`compute()`** recursively, possibly further forking, and so on. Finally, join the results of the subtasks.
    
    *Example with RecursiveTask:*
    Below is a sample code to demonstrate how to use **`RecursiveTask<V>`** to compute the sum of an array of long integers.
    
    ```java
    import java.util.concurrent.RecursiveTask;
    
    // A recursive result-bearing ForkJoinTask
    class ArraySum extends RecursiveTask<Long> {
        private final long[] numbers;
        private final int start;
        private final int end;
        public static final long THRESHOLD = 1_000;
    
        public ArraySum(long[] numbers, int start, int end) {
            this.numbers = numbers;
            this.start = start;
            this.end = end;
        }
    
        protected Long compute() {
            int length = end - start;
            if (length <= THRESHOLD) {
                return add();
            }
    
            ArraySum firstTask = new ArraySum(numbers, start, start + length / 2);
            firstTask.fork(); // asynchronously execute the newly created subtask using another thread
    
            ArraySum secondTask = new ArraySum(numbers, start + length / 2, end);
            Long secondTaskResult = secondTask.compute(); // synchronously execute the second subtask using the current thread
            Long firstTaskResult = firstTask.join(); // wait for the first task's asynchronous processing to complete
    
            return firstTaskResult + secondTaskResult;
        }
    
        private Long add() {
            long sum = 0;
            for (int i = start; i < end; i++) {
                sum += numbers[i];
            }
            return sum;
        }
    }
    ```
    
    - Note the use of **`fork()`** to split tasks and **`join()`** to wait for the results.
3. **Work Stealing:**
    - Threads in the pool attempt to find and execute tasks submitted to the pool by other threads when idle. This design lets the threads manage their own task scheduling, reducing contention and overhead associated with global queues.

---

### Part 3: Safeguarding Data with Atomic Variables and Concurrent Collections

1. **The Need for Atomic Variables:**
    - In multithreading, traditional variables face issues like race conditions and memory inconsistency errors.
    - Atomic variables hold a single variable, similar to a volatile variable, but also provide atomic operations directly on the variable.
    - They are used in cases where multiple threads can read and write the same variable and you want to ensure the variable's operations are atomic, guaranteeing the latest value is read and written without a need for synchronization.
    
    *Example with AtomicInteger:*
    
    ```java
    import java.util.concurrent.atomic.AtomicInteger;
    
    class Counter {
        private AtomicInteger value = new AtomicInteger();
    
        public void increment() {
            value.incrementAndGet(); // Atomic operation
        }
    
        public int getValue() {
            return value.get(); // Fetches the current value
        }
    }
    ```
    
    - **`incrementAndGet()`** is an atomic operation, ensuring the increment operation completes without interference from other threads.
2. **Utilizing Concurrent Collections:**
    - Standard collections are not thread-safe, meaning that multiple threads modifying a collection could lead to concurrency issues.
    - Java provides thread-safe versions known as concurrent collections, like **`ConcurrentHashMap`**, **`CopyOnWriteArrayList`**, and **`ConcurrentLinkedQueue`**, among others.
    
    *Why and When to Use:*
    When multiple threads are expected to access a common collection, concurrent collections help to maintain thread safety without facing performance hits associated with **`synchronized`** collections. They're crucial in high-concurrency scenarios because they allow concurrent modifications from several threads without the need to block them during reads or writes.
    
    *Example with ConcurrentHashMap:*
    
    ```java
    import java.util.concurrent.ConcurrentHashMap;
    
    class ConcurrentHashMapExample {
        public static void main(String[] args) {
            ConcurrentHashMap<String, String> concurrentHashMap = new ConcurrentHashMap<>();
    
            concurrentHashMap.put("Key", "Value"); // safely add key-value pair
            String value = concurrentHashMap.get("Key"); // safely fetch value associated with key
        }
    }
    ```
    
    - These structures use segmentation and finer-grained locking or lock-free mechanisms, which increases throughput and performance in concurrent applications.

---

### Conclusion

Understanding advanced Java concurrency is vital for writing scalable, high-performance applications. By mastering thread pools, you gain control over thread management and resource consumption. The fork/join framework empowers your applications to achieve parallelism efficiently. Safeguarding data with atomic variables and concurrent collections ensures data integrity and thread safety in high-concurrency environments.

---

### Exercises

1. **Thread Pools:**
    - Implement a simple server task that listens for requests and uses a fixed thread pool to handle incoming requests.
2. **Fork/Join Framework:**
    - Create a mini-application that uses the fork/join framework to process images in parallel (e.g., applying filters or resizing).
3. **Atomic Variables and Concurrent Collections:**
    - Write a program that simulates a real-time data aggregator from multiple sources using concurrent collections and atomic variables.