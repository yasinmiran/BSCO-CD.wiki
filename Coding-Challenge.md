# Concurrent Web Server Log Analyzer

### Overview:
The application will analyze web server logs to provide insights such as the number of visits, unique IP addresses, and frequency of specific endpoints being hit. It will utilize concurrent programming techniques for efficient processing of large log files.

### Key Features:
Log Parsing and Analysis: Concurrently process log entries to extract and analyze data.
Data Aggregation: Use concurrent collections to aggregate data like IP addresses, endpoint hits, etc.
Real-time Analysis: Continuously process incoming log data in real-time.

### Implementation Details:

#### Thread Creation and Management (Weeks 1, 3, 4):
- Use ExecutorService to manage a pool of threads for parsing log files.
- Utilize Callable and Future for tasks that return processed log data.

#### Synchronization and Thread Safety (Week 2, 5):
- Apply synchronized blocks or methods to ensure thread-safe updates to shared data structures.
- Use volatile keywords and intrinsic locks for visibility and atomicity where needed.

#### Concurrent Collections and Atomic Operations (Weeks 4, 11):
- Employ ConcurrentHashMap for storing aggregated data like IP address counts.
- Use AtomicInteger for counting metrics like total requests.

#### Condition Variables and Coordination (Week 6):
- Implement Producer-Consumer pattern for real-time log processing using condition variables.

#### Functional Programming with Streams (Week 10):
- Apply Streams API for filtering and transforming log data efficiently.
- Use parallel streams for processing large log files.

#### Lock-Free Structures (Week 11):
- Utilize lock-free data structures like ConcurrentLinkedQueue for handling incoming log data.

#### Error Handling and Potential Pitfalls (Week 10, 11):
- Handle potential concurrency issues like deadlocks, race conditions, and memory consistency errors.

### Development Steps:

- Setup Basic Structure: Create classes for log processing, data aggregation, and main application control.
- Thread Pool Initialization: Set up an ExecutorService to manage worker threads.
- Log Parsing Logic: Implement log parsing using Callable tasks that process log entries and return results.
- Data Aggregation: Aggregate results in thread-safe collections.
- Real-Time Processing Simulation: Simulate real-time log entry processing using a Producer-Consumer model.
- Integration and Testing: Integrate all components and test for correctness and efficiency.

### Expected Outcomes:
- Demonstration of concurrent data processing in a real-world scenario.
- Application of various concurrency tools and techniques in a unified project.
- Insights into the challenges and benefits of multi-threaded programming.

### Log Generator Application (Client)

- [Access the repository here](https://github.com/yasinmiran/cd-challenge-client)
