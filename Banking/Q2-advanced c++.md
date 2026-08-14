# Advanced C++ Roadmap (2026)

## Phase 1: Modern C++ Fundamentals

* C++11, C++14, C++17, C++20, C++23
* `auto`
* `constexpr`
* `consteval`
* `constinit`
* `nullptr`
* Range-based for loops
* Structured bindings
* Attributes
* Modules (C++20)

---

## Phase 2: Memory Management

* Stack vs Heap
* Memory Layout
* `new` / `delete`
* Smart Pointers

  * `std::unique_ptr`
  * `std::shared_ptr`
  * `std::weak_ptr`
* Custom Allocators
* Memory Pools
* Object Lifetime
* RAII (Resource Acquisition Is Initialization)

---

## Phase 3: Object-Oriented Programming

* Inheritance
* Polymorphism
* Virtual Functions
* Abstract Classes
* Multiple Inheritance
* Diamond Problem
* Virtual Destructors
* Rule of Three/Five/Zero

---

## Phase 4: Templates

* Function Templates
* Class Templates
* Template Specialization
* Partial Specialization
* Variadic Templates
* Fold Expressions
* CRTP (Curiously Recurring Template Pattern)

---

## Phase 5: STL (Standard Template Library)

### Containers

* `vector`
* `deque`
* `list`
* `forward_list`
* `array`
* `set`
* `multiset`
* `map`
* `unordered_map`
* `unordered_set`
* `priority_queue`

### Algorithms

* `sort`
* `stable_sort`
* `binary_search`
* `lower_bound`
* `upper_bound`
* `partition`
* `transform`
* `accumulate`

### Iterators

* Input
* Output
* Forward
* Bidirectional
* Random Access

---

## Phase 6: Move Semantics

* Lvalues
* Rvalues
* Move Constructor
* Move Assignment
* Perfect Forwarding
* `std::move`
* `std::forward`

---

## Phase 7: Concurrency

* Threads
* Mutex
* Recursive Mutex
* Shared Mutex
* Lock Guard
* Unique Lock
* Condition Variables
* Futures
* Promises
* Async Programming
* Atomic Variables
* Lock-Free Programming

---

## Phase 8: Low-Level Programming

* Pointers
* References
* Pointer Arithmetic
* Alignment
* Padding
* Bit Manipulation
* Endianness
* Cache Locality
* SIMD Concepts

---

## Phase 9: Performance Optimization

* Profiling
* Compiler Optimizations (`-O2`, `-O3`)
* Copy Elision
* Inline Functions
* Branch Prediction
* Cache Optimization
* False Sharing
* Memory Fragmentation

---

## Phase 10: Design Patterns

* Singleton
* Factory
* Builder
* Strategy
* Observer
* Command
* State
* Adapter
* Decorator
* Visitor

---

## Phase 11: Networking

* BSD Sockets
* TCP
* UDP
* Non-blocking I/O
* Epoll (Linux)
* Select/Poll
* Asynchronous Networking

---

## Phase 12: Quant & HFT Topics

* Low-Latency Programming
* Lock-Free Queues
* Ring Buffers
* Memory-Mapped Files
* Custom Memory Allocators
* Zero-Copy Techniques
* High-Resolution Timers
* Order Book Data Structures

---

## Phase 13: Build Systems

* CMake
* Makefiles
* Conan
* vcpkg
* Static Libraries
* Shared Libraries

---

## Phase 14: Debugging & Testing

* GDB
* LLDB
* AddressSanitizer
* ThreadSanitizer
* Valgrind
* Google Test
* Benchmarking

---

# Advanced Projects

1. Custom `vector` implementation
2. Custom `shared_ptr`
3. Thread Pool
4. Lock-Free Queue
5. Memory Allocator
6. HTTP Server
7. TCP Chat Server
8. FIX Protocol Engine
9. Order Book Matching Engine
10. Trading Exchange Simulator
11. Risk Engine
12. High-Performance Logger

---

# Learning Order

1. Modern C++ (C++11–23)
2. Memory Management
3. STL
4. OOP
5. Templates
6. Move Semantics
7. Concurrency
8. Low-Level Programming
9. Performance Optimization
10. Networking
11. Build Systems
12. Quant/HFT Techniques
13. Advanced Projects

This roadmap is aligned with the skills expected for **quantitative developer**, **high-frequency trading (HFT)**, **game engine**, **embedded systems**, and **high-performance backend** roles.


# Phase 7: Concurrency (Multithreading) in Advanced C++

Concurrency allows multiple tasks to execute at the same time. It is essential for **HFT systems, trading engines, game engines, robotics, databases, browsers, and operating systems**.

---

# 1. Processes vs Threads

| Process             | Thread                                |
| ------------------- | ------------------------------------- |
| Independent program | Small execution unit inside a process |
| Own memory          | Shares process memory                 |
| Heavyweight         | Lightweight                           |
| Slow to create      | Fast to create                        |

Example:

* Chrome → Process
* Each browser tab → Thread

---

# 2. Creating Threads

```cpp
#include <iostream>
#include <thread>

void work() {
    std::cout << "Worker thread\n";
}

int main() {
    std::thread t(work);

    t.join();
}
```

Learn:

* `std::thread`
* `join()`
* `detach()`
* Thread lifecycle

---

# 3. Race Condition

Occurs when multiple threads modify the same data simultaneously.

```cpp
counter++;
```

Two threads may produce incorrect results.

Solution:

* Mutex
* Atomic
* Locks

---

# 4. Mutex

Allows only one thread to access a resource at a time.

```cpp
std::mutex m;

m.lock();
counter++;
m.unlock();
```

---

# 5. Lock Guard (Preferred)

Automatically unlocks the mutex when the scope ends.

```cpp
std::lock_guard<std::mutex> lock(m);
counter++;
```

Safer than calling `lock()` and `unlock()` manually.

---

# 6. Unique Lock

More flexible than `lock_guard`.

Features:

* Lock later
* Unlock temporarily
* Move ownership

```cpp
std::unique_lock<std::mutex> lock(m);
```

---

# 7. Recursive Mutex

Allows the same thread to lock the mutex multiple times.

```cpp
std::recursive_mutex rm;
```

Use sparingly, as it can hide design problems.

---

# 8. Shared Mutex (Reader-Writer Lock)

* Many readers can access simultaneously.
* Only one writer can modify.

Ideal for caches and market data.

```cpp
std::shared_mutex sm;
```

---

# 9. Deadlock

Two threads wait on each other's locks indefinitely.

Avoid by:

* Locking resources in the same order.
* Using `std::scoped_lock`.

---

# 10. Condition Variable

One thread waits until another signals it.

Example:

* Producer–Consumer
* Job Queue

```cpp
std::condition_variable cv;
```

Functions:

* `wait()`
* `notify_one()`
* `notify_all()`

---

# 11. Producer–Consumer Problem

Producer adds work.

Consumer processes work.

Uses:

* Queue
* Mutex
* Condition Variable

Applications:

* Trading systems
* Messaging systems
* Logging

---

# 12. Futures

Retrieve a value produced by another thread.

```cpp
std::future<int>
```

---

# 13. Promise

Used to send a value from one thread to another.

```cpp
std::promise<int>
```

---

# 14. Async

Runs a function asynchronously.

```cpp
auto f = std::async(std::launch::async, calculate);
```

---

# 15. Atomic Variables

Avoid mutexes for simple operations.

```cpp
std::atomic<int> counter;
counter++;
```

Benefits:

* Faster
* Lock-free in many cases
* Thread-safe

---

# 16. Lock-Free Programming

Threads operate without blocking each other.

Common structures:

* Lock-free queue
* Ring buffer
* Atomic counters

Used in:

* HFT
* Trading engines
* Databases
* Real-time systems

---

# 17. Thread Pool

Instead of creating a new thread for every task, maintain a pool of worker threads.

Benefits:

* Lower overhead
* Better CPU utilization
* Faster execution

---

# 18. Parallel Algorithms (C++17)

```cpp
std::sort(std::execution::par, v.begin(), v.end());
```

Policies:

* `seq`
* `par`
* `par_unseq`

---

# 19. Memory Ordering (Advanced)

Understand atomic memory models:

* Relaxed
* Acquire
* Release
* Acquire-Release
* Sequentially Consistent

This is crucial for lock-free algorithms.

---

# 20. Projects to Practice

1. Multi-threaded File Downloader
2. Producer–Consumer Queue
3. Thread Pool
4. Chat Server
5. Parallel Matrix Multiplication
6. Parallel Merge Sort
7. Multi-threaded Web Crawler
8. Lock-Free Queue
9. Real-Time Logger
10. Market Data Processing Engine

## Interview Topics

* Thread vs Process
* Race Conditions
* Mutex vs Semaphore (Semaphore is available from C++20 as `std::counting_semaphore`)
* `lock_guard` vs `unique_lock`
* Deadlocks and prevention
* Producer–Consumer problem
* Atomic operations
* Memory ordering
* Thread Pool design
* Lock-free programming

Mastering these topics provides a strong foundation for high-performance C++ applications used in quantitative finance, trading systems, game engines, databases, and robotics.
