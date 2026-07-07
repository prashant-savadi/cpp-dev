# Chapter 43 — OS Concepts (Process, Thread, Scheduling, Context Switch, Virtual Memory, Paging, Segmentation, Cache, NUMA)

> **Frequency:** ⭐⭐⭐ (Frequently Asked; ⭐⭐⭐⭐ at systems-heavy companies) | **Difficulty:** Medium | **Expected interview time:** 20–30 min | **Importance:** 8/10
>
> **Section:** S10 Operating System Concepts | **Week:** 6 | **Prerequisites:** Ch 38 (threads preview), memory layout (Ch 15). This chapter explains the machine under your C++ concurrency code.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Process vs Thread
   - 4.2 CPU Scheduling
   - 4.3 Context Switch
   - 4.4 Synchronization Primitives (OS view)
   - 4.5 Virtual Memory
   - 4.6 Paging
   - 4.7 Segmentation
   - 4.8 TLB and Page Faults
   - 4.9 Caches and Cache Coherence
   - 4.10 NUMA
5. [Visual Explanation (ASCII Diagrams)](#5-visual-explanation-ascii-diagrams)
6. [Syntax Reference](#6-syntax-reference)
7. [Worked Examples](#7-worked-examples-copyable-compilable)
8. [Step-by-Step Walkthrough](#8-step-by-step-walkthrough)
9. [Legacy C++ vs Modern C++](#9-legacy-c-vs-modern-c)
10. [Cross-Language Comparison](#10-cross-language-comparison)
11. [Compiler Behavior & Memory Implications](#11-compiler-behavior--memory-implications)
12. [Performance Considerations](#12-performance-considerations)
13. [Common Mistakes](#13-common-mistakes)
14. [Best Practices & Coding Standards](#14-best-practices--coding-standards)
15. [Interview Expectations & Real Industry Usage](#15-interview-expectations--real-industry-usage)
16. [FAQs](#16-faqs)
17. [Exercises](#17-exercises)
18. [Memory Tricks](#18-memory-tricks)
19. [Summary + Pointer-Based Recap](#19-summary--pointer-based-recap)
20. [Revision Notes + Cheat Sheet](#20-revision-notes--cheat-sheet)

---

## 1. Learning Objectives

By the end of this chapter you will be able to:

- Compare **processes** and **threads** at the OS level (address space, PCB/TCB, isolation).
- Explain **CPU scheduling** algorithms (FCFS, SJF, round-robin, priorities) and their trade-offs.
- Describe a **context switch** and why it costs microseconds.
- Explain **virtual memory**, **paging**, **segmentation**, and how they map to physical RAM.
- Walk through a **page fault** and the role of the **TLB**.
- Describe the **cache hierarchy** (L1/L2/L3) and **cache coherence** (MESI overview).
- Explain **NUMA** and why thread/memory placement matters for performance.
- Connect OS concepts to C++ concurrency behavior (mutex → futex, oversubscription, false sharing).

---

## 2. Prerequisites

- **Ch 15 — Memory layout:** stack, heap, addresses.
- **Ch 38 — Threads:** `std::thread` maps to OS threads inside one process.
- **Ch 41–42:** why atomics and mutexes exist (hardware reordering + caches).

Examples compile with:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread file.cpp -o file && ./file
```

> **Note:** Some examples demonstrate timing/cache effects — output varies by machine; the **pattern** is what matters.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Your C++ threads do not run on an abstract "CPU object." They run on a **real OS scheduler** atop **virtual address spaces**, **page tables**, **TLBs**, and **NUMA nodes**. Misunderstanding this layer leads to mysterious slowdowns: a mutex that "should be fast," a loop that slows when another thread writes nearby memory, a 32-thread pool on a 4-core laptop that thrashes.

### Analogy: office building

- **Process** = a company leasing a **whole floor** (private address space). Other companies cannot walk in.
- **Thread** = an **employee** on that floor sharing the filing cabinets (heap/globals) but with a **private desk** (stack).
- **Scheduler** = the floor manager assigning who uses the conference room (CPU core) and for how long.
- **Context switch** = swapping everything on the desk when a new employee sits down — papers, open books (registers), bookmark (PC).
- **Virtual memory** = each company sees **room numbers 1–1000** (virtual addresses); facilities maps them to **real building coordinates** (physical frames) via a **directory** (page table).
- **Cache** = sticky notes on each desk — fast to read, but each desk has its own copy; coherence protocols keep copies consistent.
- **NUMA** = two wings of the building — using a filing cabinet in **your wing** is fast; crossing wings is slow.

---

## 4. Complete Explanation (Theory)

### 4.1 Process vs Thread

**Process:** an instance of a running program. The OS maintains a **Process Control Block (PCB)** with PID, memory map, open file table, signal handlers, security context.

**Thread:** a schedulable unit **within** a process. **Thread Control Block (TCB)** holds thread id, stack pointer, registers, scheduling state. Threads of one process **share** the virtual address space and file descriptors; each has its **own stack** and register set.

| | Process | Thread |
|---|---------|--------|
| Address space | Private | Shared within process |
| Creation cost | High (`fork`/`exec`, VMA setup) | Lower (new stack + TCB) |
| Communication | IPC (pipes, sockets, shm) | Shared memory (race-prone) |
| Crash isolation | Strong | Weak — one thread UB can kill all |
| C++ mapping | `main()` + children via `fork` (rare in app code) | `std::thread` |

### 4.2 CPU Scheduling

The **scheduler** picks which **ready** thread runs on which **core**. Goals: fairness, throughput, latency, power.

**Algorithms (know for interviews):**

| Algorithm | Idea | Issue |
|-----------|------|-------|
| **FCFS** | First come, first served | Convoy effect |
| **SJF** | Shortest job first — optimal avg wait *if known* | Starvation of long jobs |
| **Round-Robin** | Time quantum, rotate queue | Quantum too small → switch overhead |
| **Priority** | Highest priority runs | Starvation → aging |
| **CFS** (Linux default) | Virtual runtime, red-black tree | Fair-ish, widely used |

**Preemptive vs cooperative:** Linux/macOS/Windows are **preemptive** — the OS interrupts threads after a quantum or I/O. Coroutines (Ch 37) are **cooperative** at language level.

**Multilevel feedback queue:** interactive jobs get preference; CPU-bound jobs demoted — combines RR + priority.

### 4.3 Context Switch

A **context switch** saves the **outgoing** thread's CPU state (registers, PC, stack pointer, SIMD, segment selectors) into its TCB, selects the **incoming** thread, restores its state, and resumes.

**Cost drivers:**
- Direct: register save/restore, kernel entry/exit.
- Indirect: **cache/TLB pollution** — the new thread's working set may evict the old thread's hot lines.

Typical magnitude: **1–10+ μs** depending on hardware and kernel. This is why **mutex contention** and **oversubscription** hurt: blocked threads still cause switches when waiters wake.

```text
Running T1 ──► timer interrupt / syscall block ──► scheduler picks T2
              save T1 regs → run T2 → (later) restore T1
```

### 4.4 Synchronization Primitives (OS view)

C++ `std::mutex` ultimately maps to OS primitives:

- **Linux:** futex — fast userspace atomic check; kernel sleep only on contention.
- **Windows:** critical sections / mutex kernel objects.
- **Condition variables:** kernel wait queues paired with mutex state.

**Semaphore, monitor, rwlock** — same family; C++ exposes `counting_semaphore` (C++20).

**Spinlock:** busy-wait in userspace — only for **very short** critical sections on **known** cores.

### 4.5 Virtual Memory

Each process sees a **contiguous virtual address space** (e.g., 48-bit user space on x86-64) independent of physical RAM layout. Benefits:

- **Isolation** — process A cannot read process B.
- **Sparse address space** — heap can grow without contiguous physical frames.
- **Overcommit** — more virtual than physical; pages brought in on demand.
- **File mapping** — `mmap` maps files into address space.

Components: **page tables** (per-process), **page directory**, hardware **MMU** translates on every access.

### 4.6 Paging

Memory divided into fixed-size **pages** (typically **4 KiB**; also 2 MiB/1 GiB **huge pages**). Physical memory in **frames** of the same size.

**Virtual address** split into **VPN | offset**. MMU uses **page table** to map VPN → **PFN** (physical frame number). Offset selects byte within frame.

**Multi-level page tables** (x86-64: 4 levels) — sparse tables: only allocate tables for used regions.

**Demand paging:** page not in RAM → **page fault** → OS loads from disk (swap or file), updates PTE, resumes faulting instruction.

### 4.7 Segmentation

Older/alternate model: variable-size **segments** (code, data, stack) with base + limit. x86 used both; modern x86-64 uses **paging primarily**; segmentation limited. Linux mostly ignores segments (flat model).

**Interview angle:** paging = fixed-size, no external fragmentation in address space; segmentation = logical units, external fragmentation issues. **Paging won** for general-purpose OSes.

### 4.8 TLB and Page Faults

**TLB (Translation Lookaside Buffer):** hardware cache of recent VPN→PFN translations. **TLB hit** → fast; **TLB miss** → walk page tables (costly).

**Page fault types:**
- **Minor:** page valid but not in RAM — load frame.
- **Major:** must read from disk (swap) — milliseconds.
- **Invalid:** bad address — SIGSEGV / access violation.

`std::thread` stack growth, `new` heap pages, first touch of mmap — can fault in pages lazily.

### 4.9 Caches and Cache Coherence

**Hierarchy:** registers → L1 (per-core, ~32 KiB, ~4 cycles) → L2 → L3 (shared) → RAM (~100+ ns).

**Temporal locality** — reuse recent data. **Spatial locality** — access nearby addresses (cache lines, typically **64 bytes**).

**False sharing (Ch 42):** two threads write different variables on the **same cache line** — coherence traffic kills performance. Fix: `alignas(64)` padding.

**Cache coherence (multicore):** protocols like **MESI** (Modified, Exclusive, Shared, Invalid) ensure all cores agree on memory. **Store buffers** and **reordering** are why C++ needs a memory model (Ch 41) — coherence ≠ sequential consistency for your program's ordering without atomics.

```text
MESI (simplified):
  Modified  — this core wrote; exclusive dirty copy
  Exclusive — clean, only this core has it
  Shared    — multiple cores have read-only copy
  Invalid   — stale; must refetch
```

### 4.10 NUMA

**Non-Uniform Memory Access:** multi-socket machines where each CPU socket has **local RAM** (fast) and **remote RAM** on another socket (slow, extra hop).

**Implications for C++:**
- Pin threads to cores near their data (`pthread_setaffinity_np`, `std::thread` + platform APIs).
- Allocate on the NUMA node where the consumer runs (`numa_alloc_onnode` on Linux).
- Measure with `numastat`, `lstopo`.

On a laptop you often have **UMA** (uniform); NUMA matters in servers and HFT boxes.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Virtual address translation (paging)

```text
  Virtual Address (64-bit user)
  ┌────────────────┬──────────────┐
  │ VPN (page #)   │ offset       │
  └───────┬────────┴──────┬───────┘
          │               │
          ▼               │
     ┌─────────┐          │
     │  TLB    │ hit ─────┼──► Physical Address
     └────┬────┘          │    ┌────────────┬────────┐
          │ miss          │    │ PFN        │ offset │
          ▼               │    └────────────┴────────┘
   Page table walk         │
   (4 levels on x86-64)   │
          │               │
          └───────────────┘
```

### 5.2 Process address space layout

```text
  High addresses
  ┌─────────────────────┐
  │      Stack          │  ▲ grows down (per-thread stacks)
  ├─────────────────────┤
  │        ↓            │
  │      (gap)          │
  │        ↑            │
  ├─────────────────────┤
  │       Heap          │  ▲ grows up (malloc/new)
  ├─────────────────────┤
  │   BSS (zero-init)   │
  ├─────────────────────┤
  │   Data (init globals)│
  ├─────────────────────┤
  │   Text (code, ro)   │
  └─────────────────────┘
  Low addresses
```

### 5.3 Round-robin scheduling

```text
  Ready queue:  [T1] [T2] [T3] [T4]
                 │    quantum = 10ms
                 ▼
  CPU: T1 runs 10ms → preempt → back of queue
  Ready queue:  [T2] [T3] [T4] [T1]
```

### 5.4 NUMA topology (dual-socket)

```text
  Socket 0                    Socket 1
  ┌─────────┐                ┌─────────┐
  │ Core0-7 │                │ Core8-15│
  │ Local   │◄── slow ──────►│ Local   │
  │ RAM 0   │    QPI/UPI     │ RAM 1   │
  └─────────┘                └─────────┘
  Fast: core on socket 0 → RAM 0
  Slow: core on socket 0 → RAM 1 (remote)
```

### 5.5 Context switch timeline

```text
  T1 running ──► interrupt ──► kernel saves T1 ──► schedule() ──► restore T2 ──► T2 running
                      │                              │
                      └── ~μs + cache cold ──────────┘
```

---

## 6. Syntax Reference

```cpp
#include <thread>
#include <iostream>

// Hardware concurrency hint
unsigned n = std::thread::hardware_concurrency();

// Page size (POSIX)
#include <unistd.h>
long ps = sysconf(_SC_PAGESIZE);  // often 4096

// Cache line padding (avoid false sharing)
struct alignas(64) PaddedCounter {
    std::atomic<int> value{0};
    char pad[64 - sizeof(std::atomic<int>)];
};

// Affinity (Linux-specific sketch)
#define _GNU_SOURCE
#include <pthread.h>
cpu_set_t cpuset;
CPU_ZERO(&cpuset);
CPU_SET(2, &cpuset);
pthread_setaffinity_np(pthread_self(), sizeof(cpuset), &cpuset);
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — `hardware_concurrency` and thread count

```cpp
// ex1_hw_concurrency.cpp
#include <iostream>
#include <thread>

int main() {
    unsigned hc = std::thread::hardware_concurrency();
    std::cout << "hardware_concurrency=" << hc << '\n';
    std::cout << "hint: worker threads ~= cores, not 10x cores\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex1_hw_concurrency.cpp -o ex1 && ./ex1
```

Expected (machine-dependent):

```text
hardware_concurrency=8
hint: worker threads ~= cores, not 10x cores
```

### Example 2 — Page size via POSIX

```cpp
// ex2_page_size.cpp
#include <iostream>
#include <unistd.h>

int main() {
    long ps = sysconf(_SC_PAGESIZE);
    std::cout << "page_size=" << ps << " bytes\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex2_page_size.cpp -o ex2 && ./ex2
```

Expected (typical Linux):

```text
page_size=4096 bytes
```

### Example 3 — False sharing vs padded atomics

```cpp
// ex3_false_sharing.cpp
#include <atomic>
#include <chrono>
#include <iostream>
#include <thread>

struct Packed {
    std::atomic<int> a{0};
    std::atomic<int> b{0};  // likely same cache line
};

struct alignas(64) Padded {
    std::atomic<int> a{0};
    char pad[64];
    std::atomic<int> b{0};
};

template <class S>
long long bench() {
    S s;
    auto t0 = std::chrono::steady_clock::now();
    std::thread t1([&] { for (int i = 0; i < 10'000'000; ++i) s.a.fetch_add(1, std::memory_order_relaxed); });
    std::thread t2([&] { for (int i = 0; i < 10'000'000; ++i) s.b.fetch_add(1, std::memory_order_relaxed); });
    t1.join(); t2.join();
    auto t1_end = std::chrono::steady_clock::now();
    return std::chrono::duration_cast<std::chrono::milliseconds>(t1_end - t0).count();
}

int main() {
    std::cout << "packed_ms=" << bench<Packed>() << '\n';
    std::cout << "padded_ms=" << bench<Padded>() << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex3_false_sharing.cpp -o ex3 && ./ex3
```

Expected pattern (exact ms vary):

```text
packed_ms=<larger>
padded_ms=<smaller>
```

### Example 4 — Lazy page fault on first touch (concept demo)

```cpp
// ex4_first_touch.cpp
#include <chrono>
#include <cstring>
#include <iostream>
#include <vector>

int main() {
    const std::size_t n = 256 * 1024 * 1024 / sizeof(int);  // ~256 MiB
    std::vector<int> v(n, 0);

    auto t0 = std::chrono::steady_clock::now();
    for (std::size_t i = 0; i < n; i += 4096 / sizeof(int))
        v[i] = 1;  // touch one int per page
    auto t1 = std::chrono::steady_clock::now();

    auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(t1 - t0).count();
    std::cout << "first_touch_pages_ms=" << ms << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex4_first_touch.cpp -o ex4 && ./ex4
```

Expected: prints a positive ms value (page faults on first access).

### Example 5 — Oversubscription slowdown sketch

```cpp
// ex5_oversubscribe.cpp
#include <atomic>
#include <chrono>
#include <iostream>
#include <thread>
#include <vector>

long long run(int num_threads) {
    std::atomic<int> done{0};
    auto t0 = std::chrono::steady_clock::now();
    std::vector<std::thread> ts;
    for (int i = 0; i < num_threads; ++i)
        ts.emplace_back([&] {
            volatile long long s = 0;
            for (long long j = 0; j < 5'000'000; ++j) s += j;
            done.fetch_add(1, std::memory_order_relaxed);
        });
    for (auto& th : ts) th.join();
    auto t1 = std::chrono::steady_clock::now();
    return std::chrono::duration_cast<std::chrono::milliseconds>(t1 - t0).count();
}

int main() {
    unsigned cores = std::thread::hardware_concurrency();
    std::cout << "cores=" << cores << " t=" << cores << " ms=" << run(static_cast<int>(cores)) << '\n';
    std::cout << "oversub t=" << cores * 8 << " ms=" << run(static_cast<int>(cores * 8)) << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex5_oversubscribe.cpp -o ex5 && ./ex5
```

Expected pattern: oversubscribed run often **slower** (more context switches).

---

## 8. Step-by-Step Walkthrough

**Page fault on first write** (Example 4, one page):

1. Process has virtual pages mapped (VMA exists) but **not** yet backed by physical frames (demand-zero or lazy).
2. CPU executes `v[i] = 1` for an untouched page → MMU finds PTE **not present**.
3. CPU traps to kernel **page fault handler**.
4. Kernel allocates a physical frame, zero-fills if needed, updates PTE with PFN + present bit.
5. Kernel returns to user space; faulting instruction **retries** and succeeds.
6. Subsequent accesses to that page are **hits** (until evicted).

**Link to C++:** large `vector` resize, `mmap`, thread stack growth — all trigger this path.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy | Modern |
|--------|--------|--------|
| Thread count guess | `pthread` + manual | `hardware_concurrency()` |
| Affinity | OS-specific only | Still OS-specific; std has no affinity |
| Memory model | Pre-C++11 data races UB but murky | Formal memory model (Ch 41) |
| Huge pages | `mmap(MAP_HUGETLB)` | Same; `std::allocator` unaware |
| Parallel algos | None in std | `std::execution::par` (C++17) |

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| OS thread | `std::thread` → pthread | `pthread_create` | JVM OS threads + virtual threads | `std::thread` | OS thread + GIL |
| Process fork | rare (`fork` unsafe with C++) | `fork/exec` | no fork model | `fork` rare | `os.fork` |
| Page size | `sysconf` / platform | same | `OperatingSystem` internals | `libc` | `mmap` module |
| NUMA aware | manual / libs | `libnuma` | JVM `-XX:UseNUMA` | crates | limited |
| False sharing | `alignas(64)` | manual padding | `@Contended` (JVM) | `#[repr(align(64))]` | GIL masks |

---

## 11. Compiler Behavior & Memory Implications

- Compiler does not know page tables — **virtual addresses** in generated code.
- **TLB misses** invisible to compiler; **layout** affects runtime (huge pages, alignment).
- **False sharing** invisible to compiler — you must pad.
- **NUMA:** allocator may place heap on wrong node unless you use specialized allocators.

---

## 12. Performance Considerations

- **Context switch** ~μs; **mutex contention** → sleeps → switches.
- **Page fault** to disk ~ms — avoid random access on cold data sets larger than RAM.
- **TLB pressure:** huge pages help TLB coverage for large arrays.
- **Cache-friendly:** sequential access, struct-of-arrays, alignment.
- **Thread count ≈ cores** for CPU-bound; more for I/O-bound blocking workloads.
- **NUMA:** first-touch policy places pages on the faulting core's node.

---

## 13. Common Mistakes

- **Oversubscribing CPU-bound threads** — context switch storm.
- **Ignoring false sharing** on per-thread counters in one struct.
- **Assuming `malloc` is NUMA-aware** on servers — it often isn't by default.
- **Confusing paging with swapping** — not every fault goes to disk.
- **Thinking cache coherence = sequential consistency** — still need atomics (Ch 41).
- **Using spinlocks on single-core or preemptive kernels** — wastes quantum.

---

## 14. Best Practices & Coding Standards

- Size thread pools to **workload type** (CPU vs I/O).
- Pad hot atomics to **cache line** (`alignas(64)`).
- Profile with `perf stat` (cache-misses, context-switches).
- On NUMA servers, use **affinity + local allocation** libraries.
- Consider **huge pages** for multi-GB ring buffers (ops tuning).

---

## 15. Interview Expectations & Real Industry Usage

**Expect:** process vs thread; virtual memory why; page fault path; TLB; RR vs priority; context switch cost; false sharing; NUMA one-liner.

**Industry:** JVM/Go runtimes hide much of this; C++ systems engineers live here for HFT, databases, game engines, kernels.

**Soundbite:** *"Threads share an address space; processes don't. Paging gives isolation and sparse heaps. Mutex contention ends up in the kernel scheduler — that's why I match thread count to cores for CPU work and pad shared atomics to avoid false sharing."*

---

## 16. FAQs

**Q: Is stack memory shared between threads?**
**A:** No — each thread has its own stack. Heap/globals are shared.

**Q: Why is context switch expensive?**
**A:** Register save/restore + kernel work + **cache/TLB cold** for the new thread.

**Q: Do page tables live in cache?**
**A:** Walks hit memory; **TLB** caches recent translations.

**Q: When does NUMA matter on my laptop?**
**A:** Often little (single socket). Matters on dual-socket servers.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. Threads in one process share:
   A) Stack B) Address space C) PCB only D) Nothing

2. Context switch saves:
   A) Only PC B) CPU register set + stack pointer C) Entire disk D) DNS cache

3. Virtual memory primary benefit:
   A) Faster than physical B) Isolation and sparse mapping C) No TLB D) No faults

4. Page size on typical Linux x86-64:
   A) 1 byte B) 4 KiB C) 1 MiB only D) 64 bytes

5. TLB is:
   A) Disk cache B) Translation cache C) TCP buffer D) Java heap

6. Minor page fault:
   A) Invalid address B) Page not in RAM yet, valid mapping C) TCP reset D) Deadlock

7. Round-robin needs:
   A) Time quantum B) DNS C) TLS cert D) `volatile`

8. False sharing caused by:
   A) Same cache line, different variables B) Different processes C) UDP D) `constexpr`

9. NUMA means:
   A) Uniform memory speed B) Non-uniform access cost by location C) No paging D) Single core

10. MESI relates to:
    A) TCP B) Cache coherence C) HTTP D) Segmentation only

11. `hardware_concurrency()` returns:
    A) RAM bytes B) Logical processor count hint C) Page size D) PID

12. Segmentation vs paging — modern x86-64 primarily uses:
    A) Segmentation only B) Paging C) Neither D) UDP

13. Preemptive scheduler:
    A) Thread yields only voluntarily B) OS can interrupt threads C) No context switch D) Single-threaded

14. Process communication default isolation needs:
    A) Shared stack B) IPC C) Same TCB D) `goto`

15. Huge pages help:
    A) TLB coverage B) DNS C) TLS handshake D) Starvation only

16. First-touch policy affects:
    A) TCP B) NUMA page placement C) Compiler errors D) `volatile`

17. Spinlock best when:
    A) Long critical section B) Very short, low contention C) NUMA remote D) Page fault

18. SJF weakness:
    A) Too fair B) Starvation of long jobs C) No quantum D) Requires TLS

19. Page table walk on TLB miss is:
    A) Free B) Costly C) Impossible D) UDP

20. Oversubscribing CPU threads usually:
    A) Speeds CPU work B) Increases context switches C) Eliminates caches D) Fixes races

### 17.2 Output Prediction (10)

1. `sysconf(_SC_PAGESIZE)` on Linux x86-64 → typically?
   A) 4096 B) 64 C) 1 D) UB

2. Two threads, false-sharing packed atomics vs padded — which faster?
   A) Packed B) Padded C) Same always D) UB

3. `hardware_concurrency()==0` means?
   A) No threads possible B) Not well defined / unknown hint C) Infinite cores D) UB

4. First touch of lazy-allocated page causes?
   A) Minor fault B) TCP SYN C) Deadlock D) Compile error

5. Remote NUMA access is usually:
   A) Faster than local B) Slower than local C) Same D) Undefined

6. RR quantum → 0 approaches:
   A) Infinite throughput B) Switch overhead dominates C) No scheduling D) Paging off

7. Process has own page table?
   A) Yes B) No, shared with all C) Only kernel D) Only Java

8. Thread stack in same address space as heap?
   A) Yes B) No separate spaces C) Only UDP D) Only Rust

9. Major page fault (swap) latency order?
   A) ns B) μs C) ms D) hours

10. `alignas(64)` purpose here?
    A) DNS B) Avoid false sharing C) TLS D) HTTP

### 17.3 Debugging (10)

1. 32 threads CPU-bound on 4 cores — slow. Diagnose/fix?
2. Per-thread counters in one struct — scalability cliff. Fix?
3. Random access 100GB file mapped — thrashing. Ideas?
4. Server dual-socket, half cores slow on memory workload. NUMA?
5. Mutex "fast" but profile shows `futex` time. Meaning?
6. Growing stack overflow despite "small" frames. Cause?
7. TLB shootdown storms when forking many threads. Context?
8. Scheduler latency spikes under load. RR quantum relation?
9. Page faults in steady-state hot loop — why?
10. `mlock`/`mlockall` used in HFT — why?

### 17.4 Coding (10)

1. Print `hardware_concurrency` and page size.
2. Benchmark false sharing vs padded (Example 3 pattern).
3. Touch every page in large vector; time it.
4. Compare runtime: `threads=c` vs `threads=8*c` CPU work.
5. `alignas(64)` array of atomics — one per line.
6. Document virtual address layout diagram in comments for a sample program.
7. Split struct fields into hot/cold to improve cache (SoA vs AoS sketch).
8. Measure context switches via `/proc/self/status` voluntary/nonvoluntary (Linux).
9. Pin thread to core 0 (Linux affinity) — guarded by `#ifdef __linux__`.
10. Explain in code comments the page fault path for `new int[1<<20]`.

### 17.5 Advanced Coding (5)

1. NUMA-aware allocator sketch (allocate on current node).
2. Huge page `mmap` demo (Linux `MAP_HUGETLB` with fallback note).
3. Seqlock read path annotated with cache effects.
4. Scheduler simulator: RR queue with quantum input.
5. Page table multi-level diagram generator (print ASCII for 2-level toy).

### 17.6 Scenario-Based & Company Questions

1. **(Google)** "Explain virtual memory to a junior." *Expected: isolation, mapping, faults, TLB.*
2. **(Amazon)** "Why is our 100-thread pool slow on 8 vCPU?" *Expected: oversubscription, lock contention, context switches.*
3. **(Intel)** "False sharing in perf counters array." *Expected: cache line, padding, MESI traffic.*
4. **(NVIDIA)** "NUMA on dual-socket training node." *Expected: affinity, first-touch, remote penalty.*
5. **(Bloomberg)** "Page fault latency in mmap'd market data file." *Expected: minor vs major, `mlock`, huge pages.*

### 17.7 Answer Key

**MCQ:** 1-B, 2-B, 3-B, 4-B, 5-B, 6-B, 7-A, 8-A, 9-B, 10-B, 11-B, 12-B, 13-B, 14-B, 15-A, 16-B, 17-B, 18-B, 19-B, 20-B.

**Output:** 1-A, 2-B, 3-B, 4-A, 5-B, 6-B, 7-A, 8-A, 9-C, 10-B.

**Debugging (brief):**
1. Reduce to ~cores; profile locks.
2. `alignas(64)` per counter or thread-local accumulate.
3. Sequential scan, chunking, RAM budget, `madvise`.
4. `numactl --membind`, affinity, interleave policy.
5. Mutex contended → kernel sleeps threads.
6. Stack overflow — deep recursion or large stack frames.
7. `fork` + threads = fragile; use `exec` or posix spawn patterns.
8. Quantum too small increases switches; tune or use CFS defaults.
9. New mappings, guard pages, stack growth, lazy alloc.
10. Pin memory — avoid fault/swap latency in trading path.

**Coding:** See Examples 1–5; affinity guarded `#ifdef __linux__`; proc parse optional.

**Advanced/Scenario:** Rubric in 17.6; simulator prints queue each tick.

---

## 18. Memory Tricks

- **PCB vs TCB:** **P**rocess = **P**rivate floor; **T**hread = **T**eammate sharing pantry.
- **TLB:** "**T**ranslation **L**ookaside **B**uffer" — sticky note for page numbers.
- **MESI:** "**M**y edit, **E**xclusive, **S**hared read, **I**nvalid stale."
- **NUMA:** "**N**ear = fast, **U**nfar = slow."

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A **process** is an isolated program instance with its own virtual address space; **threads** are schedulable units sharing that space but with private stacks. The **scheduler** (RR, priority, CFS) picks runnable threads; a **context switch** saves/restores CPU state at microsecond cost plus cache coldness. **Virtual memory** maps virtual pages to physical **frames** via **page tables**; the **TLB** caches translations; **page faults** bring pages in on demand. **Paging** (fixed-size) dominates modern systems; **segmentation** is legacy flavor. **Caches** exploit locality; **false sharing** on one cache line hurts; **MESI** keeps coherent copies. **NUMA** makes remote memory slower — affinity and placement matter for C++ server performance.

**Pointer-based recap:**
- → **Process** = isolated VMA; **thread** = shared VMA, own stack.
- → **Context switch** = register save + schedule + cache/TLB effects.
- → **Virtual memory** = VPN → PFN via page tables + TLB.
- → **Page fault** = present bit clear → kernel maps frame.
- → **False sharing** = same 64B line → pad with `alignas(64)`.
- → **NUMA** = local fast, remote slow → pin threads + memory.
- → **Threads ≈ cores** for CPU-bound; profile `futex`/switches if slow.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────── OS CONCEPTS CHEAT SHEET ────────────────────────┐
│ PROCESS: own address space, PCB | THREAD: shared space, own stack, TCB    │
│ SCHED: FCFS, SJF (starvation), RR (quantum), Priority (+ aging), CFS    │
│ CONTEXT SWITCH: save regs → pick next → restore (~μs + cache cold)        │
│ VIRTUAL MEM: isolation, sparse heap, overcommit, mmap                     │
│ PAGING: VPN|offset → PTE → PFN; 4KiB pages; multi-level tables            │
│ TLB: translation cache | MISS → page table walk                           │
│ PAGE FAULT: minor (load frame) | major (disk/swap, ms) | invalid (SIGSEGV)│
│ FALSE SHARING: same cache line → alignas(64) pad hot atomics              │
│ MESI: Modified/Exclusive/Shared/Invalid — coherence not seq_cst!          │
│ NUMA: local RAM fast, remote slow — affinity + first-touch placement      │
│ C++: hardware_concurrency(); avoid oversubscribe; perf cache-misses       │
└───────────────────────────────────────────────────────────────────────────┘
```
