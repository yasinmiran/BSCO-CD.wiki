# Understanding Parallel Algorithms

**Definition and Importance:**
- Parallel algorithms process multiple calculations or tasks simultaneously.
- Crucial for optimizing performance in multi-core and distributed computing environments.

**Key Concepts:**
- Concurrency vs. Parallelism: Concurrency involves multiple tasks making progress together, while parallelism involves simultaneous task execution.

**Benefits and Challenges:**
- Benefits include faster processing and efficiency.
- Challenges include complexity in synchronization, data splitting, and combining results.

**Applications:**
- Used in machine learning, big data, scientific computing, and more.

# Executor Framework - Simplifying Thread Management

**Overview:**
Part of java.util.concurrent, abstracts thread management.

**Executor vs. ExecutorService:**
- Executor is a basic interface for executing tasks.
- ExecutorService is a more complete interface, allowing for lifecycle management of tasks and executor itself.

**Common Implementations:**
- `Executors.newFixedThreadPool()`: Manages a fixed number of threads.
- `Executors.newCachedThreadPool()`: Dynamically allocates and reuses threads.

**Code Example:**

```java
ExecutorService executor = Executors.newFixedThreadPool(4);
executor.execute(() -> System.out.println("Task executed"));
executor.shutdown();
```

# Future and Callable - Handling Asynchronous Tasks

**Callable Interface:**
Returns a value and can throw exceptions. More versatile than Runnable.

**Future Interface:**
Represents the result of an asynchronous computation. Methods like `get()` block until the result is available.

**Code Example:**
```java
Callable<String> callableTask = () -> {
    Thread.sleep(2000);
    return "Task completed";
};
Future<String> future = executor.submit(callableTask);
String result = future.get(); // Blocks until the callable completes
```

# Divide and Conquer Algorithms

**Concept:**
Breaks a problem into sub-problems, solves them independently, and combines results.

**Parallelism Suitability:**
Ideal for parallel processing as sub-problems can be solved concurrently.

**Example: QuickSort Algorithm**
```java
public static void quickSort(int[] array, int start, int end) {
    if (start < end) {
        int partitionIndex = partition(array, start, end);
        quickSort(array, start, partitionIndex - 1); // Sort left part
        quickSort(array, partitionIndex + 1, end);   // Sort right part
    }
}
```

# Fork/Join Framework in Java

**Introduction:**
Designed for tasks that can be broken down into smaller pieces recursively.

**Working Mechanism:**
Uses ForkJoinPool to manage a pool of worker threads.

**RecursiveTask Example:**
A task that returns a result and can be subdivided.

**Code Example:**

`THRESHOLD` could be any value you like. 

```java
class RecursiveSumTask extends RecursiveTask<Long> {
    private final long[] array;
    private final int start, end;

    RecursiveSumTask(long[] array, int start, int end) {
        this.array = array;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Long compute() {
        if (end - start <= THRESHOLD) { // Base case
            return computeDirectly();
        } else { // Recursive case
            int mid = start + (end - start) / 2;
            RecursiveSumTask left = new RecursiveSumTask(array, start, mid);
            RecursiveSumTask right = new RecursiveSumTask(array, mid, end);
            left.fork();
            return right.compute() + left.join();
        }
    }

    private long computeDirectly() {
        long sum = 0;
        for (int i = start; i < end; i++) {
            sum += array[i];
        }
        return sum;
    }
}
```

# Work Stealing in Fork/Join

**Concept:**
A strategy to dynamically redistribute tasks among worker threads.

**How it Works:**
Threads with fewer tasks can 'steal' from those with more.

**Benefits:**
Enhances CPU utilization and overall efficiency.

**Illustration:**

![work-steal](https://github.com/yasinmiran/BSCO-CD/assets/25561152/625eedb8-e52c-4934-a518-25916681a7ac)

# Case Study - Parallelizing Sorting Algorithms

**Objective:**
Explore parallel versions of sorting algorithms.

**Parallel MergeSort:**
Divide the array and sort halves in parallel.

**Performance Considerations:**
Ideal for large datasets.

**Code Example:**

Implementing a parallel version of the MergeSort algorithm in Java can be efficiently done using the Fork/Join framework. This framework is particularly well-suited for recursive tasks like MergeSort. 

```java
import java.util.Arrays;
import java.util.concurrent.RecursiveAction;
import java.util.concurrent.ForkJoinPool;

public class ParallelMergeSort {

    public static void main(String[] args) {
        int[] array = {12, 34, 10, 6, 40, -2, 15, 45};
        ForkJoinPool forkJoinPool = new ForkJoinPool();
        forkJoinPool.invoke(new MergeSortTask(array));
        System.out.println("Sorted Array: " + Arrays.toString(array));
    }

    private static class MergeSortTask extends RecursiveAction {
        private final int[] array;
        private final int left;
        private final int right;

        MergeSortTask(int[] array) {
            this(array, 0, array.length - 1);
        }

        MergeSortTask(int[] array, int left, int right) {
            this.array = array;
            this.left = left;
            this.right = right;
        }

        @Override
        protected void compute() {
            if (left < right) {
                int middle = (left + right) / 2;

                // Divide the array into two halves and recursively sort them
                MergeSortTask leftSorter = new MergeSortTask(array, left, middle);
                MergeSortTask rightSorter = new MergeSortTask(array, middle + 1, right);

                invokeAll(leftSorter, rightSorter);

                // Merge the sorted halves
                merge(left, middle, right);
            }
        }

        private void merge(int left, int middle, int right) {
            int[] leftArray = Arrays.copyOfRange(array, left, middle + 1);
            int[] rightArray = Arrays.copyOfRange(array, middle + 1, right + 1);

            int i = 0, j = 0, k = left;
            while (i < leftArray.length && j < rightArray.length) {
                if (leftArray[i] <= rightArray[j]) {
                    array[k++] = leftArray[i++];
                } else {
                    array[k++] = rightArray[j++];
                }
            }

            // Copy remaining elements
            while (i < leftArray.length) {
                array[k++] = leftArray[i++];
            }

            while (j < rightArray.length) {
                array[k++] = rightArray[j++];
            }
        }
    }
}
```

**In this implementation:**

- The `MergeSortTask` class extends `RecursiveAction`, a type of task used with the Fork/Join framework that does not return a value.
The `compute()` method contains the main logic for the MergeSort algorithm. It splits the array into two halves, sorts them recursively, and then merges them.
- The `merge()` method combines two sorted halves into a single sorted array.
- The `ForkJoinPool` is used to execute the MergeSortTask.

When you run this program, it will sort the provided array in parallel, taking advantage of multiple processors to speed up the sorting process. This is particularly effective for large arrays.

---

### Notes 💡

In the context of the Fork/Join framework and parallel algorithms like MergeSort, the THRESHOLD is a constant that determines the size of a task that is small enough to be executed sequentially rather than divided further into parallel tasks. It's a critical part of optimizing the performance of parallel algorithms.

**Purpose of the THRESHOLD:**

- Manage Task Granularity: The THRESHOLD helps in managing the granularity of the tasks. If the size of the task (like an array segment in MergeSort) is below the THRESHOLD, it's processed directly without further subdivision.
- Performance Optimization: Too small tasks can lead to an overhead due to excessive task creation and context switching. The THRESHOLD helps to balance the overhead of parallelization with the benefits of processing tasks in parallel.

**Determining the THRESHOLD Value:**

- Depends on the Task and System: The optimal THRESHOLD value can vary depending on the nature of the task and the characteristics of the system (like the number of processors and system load).
- Empirical Testing: Often, the THRESHOLD is determined through empirical testing and performance benchmarking.

**Example in MergeSort:**

In a parallel MergeSort implementation, if the size of the current segment of the array is less than or equal to the THRESHOLD, the segment would be sorted using a sequential sorting algorithm (like a regular MergeSort or even a simpler algorithm like Insertion Sort) instead of dividing it further.

**Implementation Note:**

- The THRESHOLD is not a fixed value and might need tuning based on specific use cases. It's common to start with a heuristic value and adjust it based on observed performance.
- In the provided MergeSort example, you would define THRESHOLD as a static final variable, and its value would be used in the compute() method to decide whether to further split the task or process it directly. For instance:

```java
private static final int THRESHOLD = 1000; // Example value

protected void compute() {
    if (end - start <= THRESHOLD) {
        // Perform a sequential sort
    } else {
        // Split the task further
    }
}
```

This approach helps in achieving a good balance between parallel efficiency and the overhead of managing too many small tasks.



