# Computer Architecture — Interview Preparation

For **Advanced C++ / Quant Dev / HPC / Low-Latency Engineering**, computer architecture is especially important because interviewers often test whether you understand **what the CPU actually does**, not just how to write C++.

---

# 1. Core Architecture

### Q1. What is computer architecture?

**Answer:**
Computer architecture describes the organization and behavior of a computer system, including the **CPU, registers, cache, memory, buses, instruction execution, and I/O**.

At a practical level:

```text
Program
   ↓
Compiler
   ↓
Machine Instructions
   ↓
CPU
   ↓
Registers → ALU → Execution Units
   ↓
Cache
   ↓
RAM
```

---

### Q2. What are the major components of a CPU?

**Answer:**

* **Registers** — extremely fast storage inside CPU
* **ALU** — arithmetic and logical operations
* **Control Unit** — coordinates instruction execution
* **Execution Units** — perform integer, floating-point, vector, etc. operations
* **Cache** — stores frequently accessed data/instructions
* **Branch Prediction Unit** — predicts control-flow direction
* **Instruction Decoder** — converts machine instructions into internal operations

---

# 2. CPU Execution

### Q3. What happens when you execute:

```cpp
int c = a + b;
```

Conceptually:

```text
C++ Source
    ↓
Compiler
    ↓
Machine Code
    ↓
Instruction Fetch
    ↓
Instruction Decode
    ↓
Read Registers / Cache
    ↓
ALU Addition
    ↓
Write Result
    ↓
Register / Memory
```

The exact implementation depends on the compiler and CPU architecture.

---

### Q4. What is the CPU instruction cycle?

The classic model is:

```text
FETCH
  ↓
DECODE
  ↓
EXECUTE
  ↓
MEMORY ACCESS
  ↓
WRITE BACK
  ↓
FETCH NEXT INSTRUCTION
```

Modern out-of-order CPUs overlap many instructions, so this is a conceptual model rather than a literal one-instruction-at-a-time implementation.

---

# 3. Registers

### Q5. What is a CPU register?

A register is a very small, extremely fast storage location directly available to the CPU.

Examples on x86-64:

```text
RAX
RBX
RCX
RDX
RSP
RBP
RSI
RDI
RIP
RFLAGS
```

Registers are generally much faster to access than RAM.

---

### Q6. Register vs Cache vs RAM?

| Storage  | Approx. location | Capacity | Relative speed |
| -------- | ---------------- | -------: | -------------- |
| Register | CPU              |     Tiny | Fastest        |
| L1 Cache | CPU core         |    Small | Very fast      |
| L2 Cache | CPU/core         |   Larger | Fast           |
| L3 Cache | CPU/package      |   Larger | Slower         |
| RAM      | Main memory      |      GBs | Much slower    |

The important interview point is **latency hierarchy**, not memorizing one fixed nanosecond number.

---

# 4. Cache

### Q7. Why does CPU cache exist?

Because CPU execution can be dramatically faster than accessing main memory.

Instead of:

```text
CPU → RAM → Data
```

the system tries to achieve:

```text
CPU
 ↓
L1
 ↓
L2
 ↓
L3
 ↓
RAM
```

If the required data is already in cache → **cache hit**.

Otherwise → **cache miss**.

---

### Q8. What is cache locality?

Two major types:

### Temporal locality

Recently accessed data is likely to be accessed again.

```cpp
for (int i = 0; i < 1000; i++) {
    sum += values[i];
}
```

### Spatial locality

Data near recently accessed data is likely to be accessed soon.

This is why contiguous structures such as `std::vector` are often cache-friendly.

---

# 5. Cache Line

### Q9. What is a cache line?

CPU caches generally transfer data in fixed-size blocks called **cache lines**, commonly 64 bytes on modern x86 systems.

Suppose:

```cpp
int arr[16];
```

A contiguous access pattern can allow the CPU to efficiently fetch nearby elements together.

This is one reason:

```cpp
for (int i = 0; i < N; i++)
    sum += arr[i];
```

can be significantly more cache-friendly than a poor memory-access pattern.

---

# 6. Pipeline

### Q10. What is instruction pipelining?

Instead of waiting for one instruction to completely finish before starting another, the CPU overlaps stages.

```text
Instruction → Fetch → Decode → Execute → Write

I1           F       D        E        W
I2                   F        D        E        W
I3                            F        D        E        W
I4                                     F        D        E        W
```

This increases **instruction throughput**.

---

# 7. Branch Prediction

### Q11. What is branch prediction?

Modern CPUs predict which direction a conditional branch will take.

```cpp
if (price > threshold) {
    buy();
} else {
    sell();
}
```

The CPU predicts the likely path and starts executing it speculatively.

If the prediction is wrong:

```text
Prediction
    ↓
Wrong Path
    ↓
Discard Speculative Work
    ↓
Correct Path
```

This can hurt performance.

---

# 8. Out-of-Order Execution

### Q12. What is out-of-order execution?

A modern CPU can execute independent instructions in an order different from their original program order, while preserving the required architectural result.

Example:

```cpp
a = b + c;
x = y * z;
```

These operations are independent, so the processor can potentially execute them concurrently.

---

# 9. Superscalar CPU

### Q13. What is a superscalar processor?

A superscalar processor can issue/execute **multiple instructions per cycle**, subject to available execution resources and dependencies.

Conceptually:

```text
              CPU
               │
       ┌───────┼────────┐
       ↓       ↓        ↓
     ALU     FP Unit   Load/Store
       ↓       ↓        ↓
   Integer   Floating   Memory
```

---

# 10. SIMD

### Q14. What is SIMD?

**SIMD = Single Instruction, Multiple Data.**

One instruction operates on multiple data elements.

Instead of:

```text
a1 + b1
a2 + b2
a3 + b3
a4 + b4
```

a vector instruction can conceptually perform:

```text
[a1 a2 a3 a4]
+
[b1 b2 b3 b4]
        ↓
[c1 c2 c3 c4]
```

Technologies include:

* SSE
* AVX
* AVX2
* AVX-512
* ARM NEON

For HPC and quantitative development, SIMD is highly relevant.

---

# 11. Virtual Memory

### Q15. What is virtual memory?

Virtual memory gives each process its own virtual address space.

```text
Application
    ↓
Virtual Address
    ↓
MMU
    ↓
Page Tables
    ↓
Physical Address
    ↓
RAM
```

Benefits:

* Process isolation
* Memory protection
* Address-space abstraction
* Efficient memory management

---

# 12. TLB

### Q16. What is a TLB?

**TLB = Translation Lookaside Buffer.**

It caches recent virtual-to-physical address translations.

Without a TLB:

```text
Virtual Address
      ↓
Page Table Lookup
      ↓
Physical Address
```

With a TLB hit:

```text
Virtual Address
      ↓
TLB HIT
      ↓
Physical Address
```

A TLB miss can introduce additional memory-translation overhead.

---

# 13. NUMA

### Q17. What is NUMA?

**NUMA = Non-Uniform Memory Access.**

In multi-socket systems, memory access latency can depend on which CPU socket owns the memory.

```text
CPU 0 ─── Local RAM 0
  │
  └────── Remote RAM 1
              │
CPU 1 ───── Local RAM 1
```

For HPC and low-latency systems, **CPU affinity and memory locality** can matter significantly.

---

# 14. False Sharing

### Q18. What is false sharing?

Two threads modify different variables that happen to occupy the same cache line.

```text
Cache Line
┌──────────────────────────────┐
│ counterA │ counterB │ ...    │
└──────────────────────────────┘
      ↑            ↑
   Thread 1     Thread 2
```

Although the variables are logically independent, cache-coherence traffic can cause performance degradation.

Common mitigation:

```cpp
struct alignas(64) Counter {
    std::atomic<long> value;
};
```

The exact alignment should be chosen according to the target architecture rather than blindly assuming 64 bytes everywhere.

---

# 15. Cache Coherence

### Q19. Why is cache coherence required?

Multiple CPU cores can have cached copies of the same memory.

```text
          RAM
           │
      ┌────┴────┐
      ↓         ↓
   Core 0     Core 1
    Cache      Cache
```

If Core 0 modifies data, other cores must not continue using an invalid stale copy.

Protocols such as **MESI-family protocols** help maintain coherence.

---

# 16. Memory Ordering

### Q20. Why isn't `atomic` simply "a faster mutex"?

Because atomic operations and mutexes solve different problems.

An atomic operation can provide synchronization for specific memory operations without requiring a traditional lock.

C++ provides memory-order options such as:

```cpp
std::memory_order_relaxed
std::memory_order_acquire
std::memory_order_release
std::memory_order_acq_rel
std::memory_order_seq_cst
```

Understanding these is essential before writing serious lock-free code.

---

# 17. Important Interview Misconceptions

## Misconception 1: "CPU GHz determines performance."

❌ Not necessarily.

Two CPUs with the same clock frequency can have very different performance because of:

* IPC
* pipeline design
* cache
* branch prediction
* execution units
* SIMD
* memory subsystem

**Better mental model:**

```text
Performance ≈ Work per cycle × Cycles per second
```

---

## Misconception 2: "L1 cache is just a smaller RAM."

❌ Incorrect.

CPU cache is part of a highly optimized memory hierarchy with different access mechanisms, latency characteristics, coherence behavior, and hardware management.

---

## Misconception 3: "More threads always make a program faster."

❌ False.

Performance can degrade because of:

* synchronization
* lock contention
* context switching
* cache contention
* false sharing
* memory bandwidth saturation
* limited parallelism

---

## Misconception 4: "`volatile` makes variables thread-safe."

❌ **False in standard C++.**

`volatile` is primarily about preventing certain compiler optimizations around accesses; it does **not** provide the atomicity or synchronization guarantees required for ordinary multithreaded communication.

Use:

```cpp
std::atomic<int>
```

when atomic synchronization is required.

---

## Misconception 5: "Cache hit means the data is in RAM."

❌ Not necessarily.

A cache hit means the requested data was found in the relevant cache level.

```text
CPU
 ↓
L1 hit
 ↓
No RAM access required
```

A miss may cause lookup in lower cache levels and eventually RAM.

---

## Misconception 6: "Out-of-order execution changes the meaning of the program."

❌ Normally no.

The processor can execute independent operations internally out of order while maintaining the required architectural behavior and dependencies.

---

## Misconception 7: "More cache automatically means a faster CPU."

❌ Not necessarily.

Cache capacity matters, but so do:

* cache latency
* associativity
* bandwidth
* cache hierarchy
* workload locality
* CPU execution resources

---

# Interview-Level Architecture Flow

```text
                    APPLICATION
                         │
                         ▼
                   C++ / Python
                         │
                         ▼
                    COMPILER
                         │
                         ▼
                  MACHINE CODE
                         │
                         ▼
                ┌─────────────────┐
                │       CPU       │
                │                 │
                │  Fetch          │
                │    ↓            │
                │  Decode         │
                │    ↓            │
                │  Schedule       │
                │    ↓            │
                │  Execute        │
                └────────┬────────┘
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
          Registers    L1/L2      Branch
                       Cache     Predictor
                         │
                         ▼
                       L3
                         │
                         ▼
                       RAM
                         │
                         ▼
                     Storage
```

# What You Should Master for Quant Dev / HPC

Prioritize these in order:

1. **CPU pipeline**
2. **Cache hierarchy**
3. **Cache lines**
4. **Memory locality**
5. **Branch prediction**
6. **Out-of-order execution**
7. **Superscalar execution**
8. **SIMD / AVX**
9. **Virtual memory + TLB**
10. **Cache coherence**
11. **False sharing**
12. **NUMA**
13. **Atomics + memory ordering**
14. **CPU profiling with `perf`**
15. **Hardware-aware C++ optimization**

The key transition from **ordinary C++ developer → performance/quant developer** is learning to reason from **C++ code → compiler → assembly → CPU → cache/memory → measured latency/throughput**.
