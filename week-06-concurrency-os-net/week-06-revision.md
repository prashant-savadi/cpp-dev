# Week 6 — Revision Sheet · Formula Sheet · Cheat Sheet · Flash Cards · Common Mistakes · Top 50 Q&A · Top Coding Questions · Mock Interview

> **Covers:** Ch 38–44 (Concurrency, OS & Networking) · Sections S9 (Concurrency) + S10 (OS) + S11 (Networking)
>
> **How to use:** Read the Revision Sheet top-to-bottom the night before; drill Flash Cards and Top-50 the morning of; do the Mock Interview aloud with a timer. Compile with `g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread file.cpp -o file`.

---

## Table of Contents
1. [Revision Sheet (chapter-by-chapter)](#1-revision-sheet-chapter-by-chapter)
2. [Formula Sheet (rules & mechanics)](#2-formula-sheet-rules--mechanics)
3. [One-Page Cheat Sheet](#3-one-page-cheat-sheet)
4. [Flash Cards (Q → A)](#4-flash-cards-q--a)
5. [Common Mistakes (whole week)](#5-common-mistakes-whole-week)
6. [Top 50 Interview Questions (with brief answers)](#6-top-50-interview-questions-with-brief-answers)
7. [Top Coding Questions (with solutions)](#7-top-coding-questions-with-solutions)
8. [Mock Interview — Week 6](#8-mock-interview--week-6)
9. [Self-Assessment Checklist](#9-self-assessment-checklist)

---

## 1. Revision Sheet (chapter-by-chapter)

### Ch 38 — Threads & `std::thread` / `std::jthread`
- **Concurrency** = tasks in progress (structure); **parallelism** = simultaneous execution (needs multiple cores).
- **Process** = isolated address space; **thread** = shared heap/globals, **own stack**.
- `std::thread` is **move-only**, **joinable** until joined/detached; **must** join or detach before destroy.
- **`join()`** waits; **`detach()`** abandons handle (risky if thread outlives resources).
- Arguments **copied** by default; pass by reference with **`std::ref`**; watch dangling refs to locals.
- **`std::jthread`** (C++20): RAII join + **`std::stop_token`** cooperative cancellation.
- **`hardware_concurrency()`** hints logical cores; **`thread_local`** per-thread storage.
- Exceptions in threads: `std::terminate` if uncaught at thread exit (unless `promise` path, Ch 40).

### Ch 39 — Mutexes, Locks & Condition Variables
- **Data race** = same location, ≥1 write, unsynchronized non-atomic → **UB**.
- **Critical section** protected by **mutex** (mutual exclusion).
- **RAII locks:** `scoped_lock` (default, multi-mutex), `lock_guard` (single), `unique_lock` (flexible, for cv).
- **`shared_mutex`**: many readers (`shared_lock`), one writer (`unique_lock`).
- **`call_once`** / function-local statics for one-time init.
- **Condition variable pattern:** `unique_lock` + **`wait(lk, pred)`** + mutate under lock + **`notify_one`/`notify_all`**.
- Predicate defeats **spurious** and **lost** wakeups.
- **`scoped_lock(m1,m2)`** prevents lock-order deadlock.

### Ch 40 — Futures, Promises & `async`
- **`future`** = get result once; **`promise`** = set once; shared state behind both.
- **`async(launch::async|deferred, f)`** runs now or on `get()`; **destructor of `async` future blocks** (joins).
- Keep futures in a **container** for real concurrency — temporaries serialize.
- **`packaged_task`** wraps callable + future; **move-only**, `reset()` reusable.
- Exceptions: stored as `exception_ptr`, **re-thrown at `get()`**.
- **`shared_future`**: copyable, multiple `get()` from many threads.
- **`wait_for`/`wait_until`** → `future_status::{ready,timeout,deferred}`.

### Ch 41 — Atomics & the C++ Memory Model
- Compilers/CPUs **reorder**; caches make writes visible at different times → need a **memory model**.
- **`std::atomic<T>`** = atomicity, no tearing (for lock-free sizes).
- Orderings: **`relaxed`** (atomicity only), **`acquire`/`release`** (hand-off), **`acq_rel`**, **`seq_cst`** (default, strongest).
- **`happens-before`**, **`synchronizes-with`**, **`sequenced-before`** chain visibility.
- **Release/acquire message passing:** write data → `store(release)` flag; `load(acquire)` flag → read data safe.
- **`compare_exchange_weak/strong`**; weak may spuriously fail; **ABA** on pointers.
- **`volatile` ≠ atomic** — do not use `volatile` for thread sync.

### Ch 42 — Races, Deadlocks & Lock-Free Overview
- **Race condition** (logic) vs **data race** (UB).
- **Deadlock:** Coffman ×4 — mutual exclusion, hold-wait, no preemption, **circular wait**.
- Fix: **global lock order**, **`scoped_lock`**, **`try_lock` + backoff**.
- **Livelock** (retry, no progress), **starvation**, **priority inversion**.
- **Lock-free** = system-wide progress; **wait-free** = per-thread bounded steps.
- **ABA** + reclamation (hazard pointers / epochs) — overview.
- **Bounded queue:** mutex + `notFull`/`notEmpty` + predicate wait + `close()` → `notify_all`.

### Ch 43 — OS Concepts
- **PCB/TCB**, scheduling (FCFS, SJF, RR, priority, **CFS**), **context switch** (~μs + cache cold).
- **Virtual memory:** isolation, sparse heap, demand paging.
- **Paging:** VPN|offset → PTE → PFN; **4 KiB** pages; **TLB** caches translations.
- **Page faults:** minor (load frame), major (disk), invalid (SIGSEGV).
- **Caches:** L1/L2/L3, 64B lines; **false sharing** → `alignas(64)` pad.
- **MESI** coherence — not sequential consistency for your program without atomics.
- **NUMA:** local fast, remote slow — affinity + first-touch placement.

### Ch 44 — Networking Basics
- Stack: **Application (HTTP)** → **Transport (TCP/UDP)** → **IP** → Link.
- **TCP:** reliable stream; **3-way handshake** SYN→SYN-ACK→ACK; **teardown** FIN/ACK.
- **UDP:** datagrams, best-effort; DNS, VoIP, QUIC.
- **Sockets:** `socket`→`bind`→`listen`→`accept` (server); `socket`→`connect` (client).
- **`getaddrinfo`** (not `gethostbyname`); **`htons`** network byte order.
- **DNS:** A/AAAA, recursive resolver, **TTL** cache.
- **HTTP/1.1:** request line, headers, body; verbs + status codes.
- **HTTPS** = HTTP + **TLS** (encrypt, integrity, cert auth) on 443.
- **REST:** stateless resources, URIs, representations (JSON).

---

## 2. Formula Sheet (rules & mechanics)

**Data race (C++):**
```
UB iff: same memory location L
        AND at least one access is a write
        AND accesses are not synchronized (not atomic, no happens-before)
```

**Coffman deadlock (all four required):**
```
Mutual exclusion + Hold-and-wait + No preemption + Circular wait
Break ANY one → deadlock impossible (in that design)
```

**Condition variable canonical pattern:**
```
std::unique_lock lk(m);
cv.wait(lk, [&]{ return predicate; });  // predicate = real condition
// mutate shared state under lk
cv.notify_one();  // or notify_all on shutdown
```

**Release/acquire hand-off:**
```
Producer: write data; ready.store(true, memory_order_release);
Consumer: if (ready.load(memory_order_acquire)) { read data; }
// acquire-load synchronizes-with release-store → data visible
```

**Memory ordering cheat:**
```
relaxed   : atomicity/counts only
acquire   : consumer / lock-side read
release   : producer / unlock-side write
acq_rel   : RMW both sides
seq_cst   : total order (default — use unless profiling says otherwise)
```

**Bounded queue predicates:**
```
notFull.wait  : q.size() < cap || closed
notEmpty.wait : !q.empty() || closed
pop on empty+closed → nullopt
```

**TCP handshake:**
```
Client → SYN(seq=x)
Server → SYN-ACK(seq=y, ack=x+1)
Client → ACK(ack=y+1)  → ESTABLISHED
```

**Socket server startup:**
```
fd = socket(AF_INET, SOCK_STREAM, 0)
setsockopt(SO_REUSEADDR)
bind(fd, addr) → listen(fd, backlog) → accept(fd) → read/write → close
```

**Thread pool sizing:**
```
CPU-bound workers ≈ hardware_concurrency()
I/O-bound workers can exceed cores (blocked on I/O, not CPU)
```

**False sharing fix:**
```
alignas(64) std::atomic<int> counter;  // pad to cache line
```

---

## 3. One-Page Cheat Sheet

```text
┌──────────────────────── WEEK 6 MASTER CHEAT SHEET ────────────────────────┐
│ THREAD: move-only; join|detach before dtor; args copied—use std::ref       │
│ jthread: RAII join + stop_token cancellation                                │
│ DATA RACE: same loc, ≥1 write, unsync non-atomic → UB                       │
│ MUTEX RAII: scoped_lock (multi), lock_guard (single), unique_lock (cv)      │
│ CV: wait(lk,pred); notify after state change; notify_all on close           │
│ FUTURE/PROMISE: set once, get once; async future dtor BLOCKS                │
│ async gotcha: store futures in vector for concurrency                        │
│ ATOMIC: relaxed/acquire/release/acq_rel/seq_cst; volatile≠atomic            │
│ HAND-OFF: write data; release-store flag; acquire-load flag; read data      │
│ DEADLOCK: Coffman×4; fix=lock order | scoped_lock | try_lock backoff        │
│ LOCK-FREE: system progress; WAIT-FREE: each thread bounded                  │
│ BOUNDED QUEUE: mutex+2cv+predicate+close→notify_all (Week 6 milestone)      │
│ OS: process=isolated VMA; thread=shared VMA+own stack; ctx switch ~μs       │
│ VM: VPN→PTE→PFN; TLB; page fault minor/major; 4KiB pages                    │
│ CACHE: 64B lines; false sharing→alignas(64); MESI coherence                 │
│ NUMA: local fast remote slow; affinity+first-touch                          │
│ TCP: reliable stream; SYN→SYN-ACK→ACK; UDP datagrams                        │
│ HTTP: METHOD path HTTP/1.1; Host; headers; body | HTTPS=HTTP+TLS:443        │
│ DNS: A/AAAA; TTL cache | REST: stateless resources+verbs+status             │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread file.cpp -o file    │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Flash Cards (Q → A)

1. **Q:** Concurrency vs parallelism? **A:** Concurrent = overlapping in time; parallel = simultaneous on multiple cores.
2. **Q:** `join` vs `detach`? **A:** Join waits for completion; detach abandons handle — thread may outlive resources.
3. **Q:** Why `std::ref`? **A:** Thread args copy by default; `ref` wraps for reference passing.
4. **Q:** Data race definition? **A:** Same location, ≥1 write, unsynchronized non-atomic → UB.
5. **Q:** Why `wait(lk, pred)`? **A:** Handles spurious wakeups and lost-wakeup races.
6. **Q:** `notify_one` vs `notify_all`? **A:** One waiter vs all; use `all` on shutdown/broadcast state change.
7. **Q:** `scoped_lock` vs `lock_guard`? **A:** `scoped_lock` locks multiple mutexes deadlock-free; `lock_guard` single.
8. **Q:** `async` destructor behavior? **A:** Blocks until task completes (like join).
9. **Q:** `deferred` policy? **A:** Runs on `get()`/`wait()` in calling thread.
10. **Q:** `shared_future` purpose? **A:** Multiple threads can wait on same result (`get` returns const ref).
11. **Q:** Default memory order? **A:** `seq_cst` — strongest, simplest.
12. **Q:** Release/acquire pair does what? **A:** Publishes prior writes across threads (happens-before).
13. **Q:** `compare_exchange_weak` vs `strong`? **A:** Weak may fail spuriously; use in loops.
14. **Q:** ABA problem? **A:** CAS succeeds on same pointer value after structure changed underneath.
15. **Q:** Coffman conditions? **A:** Mutual exclusion, hold-wait, no preemption, circular wait.
16. **Q:** Break circular wait how? **A:** Consistent global lock ordering.
17. **Q:** Livelock vs deadlock? **A:** Livelock = active but no progress; deadlock = blocked cycle.
18. **Q:** Lock-free formal meaning? **A:** System makes progress — some thread completes in finite steps.
19. **Q:** Bounded queue shutdown? **A:** `close()` sets flag, `notify_all`, consumers drain, return nullopt.
20. **Q:** Process vs thread memory? **A:** Process isolated VMA; threads share heap/globals, own stacks.
21. **Q:** Context switch cost? **A:** ~μs + cache/TLB cold for new thread.
22. **Q:** TLB? **A:** Hardware cache of page table translations.
23. **Q:** False sharing? **A:** Different variables same cache line → coherence traffic.
24. **Q:** NUMA penalty? **A:** Remote socket memory slower than local.
25. **Q:** TCP vs UDP? **A:** TCP reliable ordered stream; UDP connectionless datagrams.
26. **Q:** TCP handshake? **A:** SYN → SYN-ACK → ACK.
27. **Q:** Port 443? **A:** HTTPS (HTTP over TLS).
28. **Q:** `getaddrinfo`? **A:** Modern host/port resolution (IPv4/IPv6).
29. **Q:** `htons`? **A:** Host to network byte order (big-endian).
30. **Q:** HTTP GET idempotent? **A:** Yes (should be safe to repeat).
31. **Q:** TLS provides? **A:** Encryption, integrity, server authentication (certs).
32. **Q:** REST stateless? **A:** Server doesn't store client session state between requests.
33. **Q:** `volatile` for threads? **A:** No — use `atomic` or mutex.
34. **Q:** `hardware_concurrency()`? **A:** Hint of concurrent hardware threads.
35. **Q:** Oversubscription? **A:** More CPU-bound threads than cores → context switch storm.
36. **Q:** `jthread` advantage? **A:** Auto-join RAII + stop_token cancellation.
37. **Q:** `shared_mutex` when? **A:** Read-mostly data — concurrent readers, exclusive writer.
38. **Q:** Exception from `async` task? **A:** Stored, re-thrown at `get()`.
39. **Q:** `relaxed` ordering use? **A:** Counters/stats where no other data piggybacks.
40. **Q:** Mutex unlock memory semantics? **A:** Release — prior writes visible to next acquirer.

---

## 5. Common Mistakes (whole week)

- **Forgetting to `join`/`detach`** before `std::thread` destruction → `std::terminate`.
- **Dangling reference** passed to thread (local variable, destroyed `std::ref` target).
- **Data race on plain `int`** — fix with `mutex` or `atomic`.
- **Calling `mutex::lock()` manually** — exception skips `unlock` → deadlock.
- **CV `wait` without predicate** — spurious wakeup bugs.
- **Notify without holding lock** (sometimes OK if careful) — classic lost wakeup if wrong.
- **`async` in loop without storing futures** — runs sequentially.
- **Calling `future::get()` twice** — second is error (except `shared_future`).
- **`volatile` instead of `atomic`** for flag synchronization.
- **Default `seq_cst` avoided wrongly** — premature `relaxed` without proof.
- **Inconsistent lock order** on two mutexes → deadlock.
- **Busy-wait** `while(!flag)` — burns CPU; use cv or `atomic::wait`.
- **Lock-free without reclamation plan** — use-after-free / ABA.
- **Thread pool >> cores** for CPU-bound work — oversubscription.
- **False sharing** on adjacent atomics — pad to cache line.
- **Assuming `send` sends all bytes** — must loop.
- **Forgetting `htons` on port** — wrong endian bind.
- **Blocking `accept` thread per client at scale** — use pool or epoll.
- **Confusing HTTP with TCP** — different layers.
- **DNS TTL ignored** during failover drills — stale IPs.

---

## 6. Top 50 Interview Questions (with brief answers)

1. **Concurrency vs parallelism?** Structure vs simultaneous execution; need multiple cores for parallelism.
2. **Process vs thread?** Process = isolated address space; thread = shared space, own stack, lighter create.
3. **Must every `std::thread` be joined?** Joined or detached before destruction.
4. **Why are thread arguments copied?** `std::thread` ctor decays args by value for lifetime safety; use `std::ref`.
5. **What is `std::jthread`?** C++20 RAII thread with automatic join and `stop_token` cancellation.
6. **Define data race in C++.** Same location, ≥1 write, unsynchronized non-atomic access → UB.
7. **Critical section?** Code touching shared state that must not run concurrently.
8. **Why RAII locks?** Destructor unlocks on all paths including exceptions.
9. **When `unique_lock` over `lock_guard`?** Condition variables, deferred/timed locking, manual unlock mid-scope.
10. **Spurious wakeup?** `wait` may return without notify; predicate loop fixes it.
11. **Lost wakeup?** Notify before wait starts; fix with predicate + holding mutex correctly.
12. **`notify_one` vs `notify_all`?** One vs all waiters; `all` for shutdown or many waiters same condition.
13. **What is `std::async`?** Runs callable asynchronously, returns `future`; destructor blocks.
14. **`launch::async` vs `deferred`?** New thread vs lazy run on `get()` in caller thread.
15. **Async loop gotcha?** Temporary futures destroy sequentially — store in `vector`.
16. **How are exceptions propagated?** `promise::set_exception` / async stores; `get()` rethrows.
17. **Why memory model?** Compiler/CPU reorder + caches break naive cross-thread visibility.
18. **Acquire/release example?** Write payload; `ready.store(true, release)`; consumer `load(acquire)` then read payload.
19. **`seq_cst` vs `relaxed`?** Total order vs atomicity only; default `seq_cst` unless proven safe relaxed.
20. **`compare_exchange` purpose?** Atomic read-modify-write if expected matches — lock-free building block.
21. **ABA problem?** Pointer value repeats but object changed; tag pointer or defer deletion.
22. **Four Coffman conditions?** Mutual exclusion, hold-wait, no preemption, circular wait.
23. **Prevent deadlock in C++?** Global lock order, `scoped_lock`, `try_lock` backoff.
24. **Livelock?** Threads actively retry, no forward progress.
25. **Lock-free vs wait-free?** System progress vs each thread bounded steps.
26. **When lock-free over mutex?** Profiled hot path, latency-sensitive, clear ownership (often SPSC).
27. **Bounded queue key parts?** Mutex, two CVs, predicates, `close`, no busy-wait.
28. **Context switch cost drivers?** Save/restore registers, kernel, cache/TLB miss.
29. **Virtual memory why?** Isolation, sparse address space, overcommit, mmap.
30. **Page fault types?** Minor (load), major (swap/disk), invalid (bad address).
31. **TLB role?** Fast translation cache for VPN→PFN.
32. **False sharing fix?** Pad/separate cache lines (`alignas(64)`).
33. **NUMA implication?** Pin threads and allocate near local memory on multi-socket.
34. **TCP vs UDP trade-off?** Reliable ordered stream vs low-latency datagrams, no guarantees.
35. **TCP handshake steps?** SYN, SYN-ACK, ACK.
36. **Socket server calls?** `socket`, `bind`, `listen`, `accept`, `read`/`write`, `close`.
37. **DNS purpose?** Name → IP (A/AAAA), cached with TTL.
38. **HTTP request structure?** Request line, headers, blank line, optional body.
39. **HTTPS?** HTTP over TLS on port 443.
40. **REST constraints (key)?** Stateless, uniform interface (resources/URIs), representations.
41. **Idempotent HTTP methods?** GET, PUT, DELETE (POST typically not).
42. **Status 404 vs 500?** Client not found vs server error.
43. **`volatile` thread-safe?** No — not synchronization; use `atomic`/mutex.
44. **`shared_mutex` use case?** Read-heavy shared data.
45. **`call_once` purpose?** Thread-safe one-time initialization.
46. **Thread pool sizing?** ≈ cores for CPU-bound; higher for I/O-bound blocking.
47. **MESI relevance?** Cache coherence protocol; doesn't replace C++ atomics for program order.
48. **Partial `recv` on TCP?** Stream — must loop until desired bytes or EOF.
49. **TLS handshake goal?** Agree cipher, authenticate cert, establish keys.
50. **Week 6 milestone?** Thread-safe bounded queue + thread pool composition.

---

## 7. Top Coding Questions (with solutions)

### 7.1 Thread-safe counter (mutex)
```cpp
#include <iostream>
#include <mutex>
#include <thread>
class SafeCounter {
    std::mutex m_;
    long long v_ = 0;
public:
    void inc() { std::lock_guard lk(m_); ++v_; }
    long long get() { std::lock_guard lk(m_); return v_; }
};
int main(){
    SafeCounter c;
    std::thread t1([&]{ for(int i=0;i<100000;++i) c.inc(); });
    std::thread t2([&]{ for(int i=0;i<100000;++i) c.inc(); });
    t1.join(); t2.join();
    std::cout << c.get() << '\n';
}
```
Expected: `200000`

### 7.2 Bounded queue producer/consumer
```cpp
// See Ch 42 Example 3 — BoundedQueue with push/pop/close
// sum 1..100 = 5050
```

### 7.3 `async` with stored futures
```cpp
#include <future>
#include <iostream>
#include <vector>
int work(int x){ return x*x; }
int main(){
    std::vector<std::future<int>> fs;
    for(int i=1;i<=5;++i)
        fs.push_back(std::async(std::launch::async, work, i));
    long long sum=0;
    for(auto& f: fs) sum += f.get();
    std::cout << sum << '\n';  // 1+4+9+16+25 = 55
}
```

### 7.4 Release/acquire flag
```cpp
#include <atomic>
#include <iostream>
#include <thread>
std::atomic<bool> ready{false};
int data = 0;
int main(){
    std::thread producer([&]{
        data = 42;
        ready.store(true, std::memory_order_release);
    });
    std::thread consumer([&]{
        while(!ready.load(std::memory_order_acquire)) {}
        std::cout << data << '\n';
    });
    producer.join(); consumer.join();
}
```
Expected: `42`

### 7.5 Deadlock-free bank transfer
```cpp
#include <iostream>
#include <mutex>
#include <thread>
struct Account {
    std::mutex m;
    int bal = 100;
};
void transfer(Account& a, Account& b, int amt){
    std::scoped_lock lk(a.m, b.m);
    a.bal -= amt; b.bal += amt;
}
int main(){
    Account x,y;
    std::thread t1([&]{ transfer(x,y,10); });
    std::thread t2([&]{ transfer(y,x,5); });
    t1.join(); t2.join();
    std::cout << x.bal << ' ' << y.bal << '\n';
}
```
Expected: `95 105`

### 7.6 Atomic counter (lock-free)
```cpp
#include <atomic>
#include <iostream>
#include <thread>
int main(){
    std::atomic<int> c{0};
    std::thread t1([&]{ for(int i=0;i<100000;++i) c.fetch_add(1, std::memory_order_relaxed); });
    std::thread t2([&]{ for(int i=0;i<100000;++i) c.fetch_add(1, std::memory_order_relaxed); });
    t1.join(); t2.join();
    std::cout << c << '\n';
}
```
Expected: `200000`

### 7.7 Fixed-size thread pool sketch
```cpp
#include <condition_variable>
#include <functional>
#include <iostream>
#include <mutex>
#include <queue>
#include <thread>
#include <vector>
class ThreadPool {
    std::mutex m_;
    std::condition_variable cv_;
    std::queue<std::function<void()>> q_;
    bool stop_ = false;
    std::vector<std::thread> workers_;
public:
    explicit ThreadPool(std::size_t n){
        for(std::size_t i=0;i<n;++i)
            workers_.emplace_back([this]{
                while(true){
                    std::function<void()> task;
                    {
                        std::unique_lock lk(m_);
                        cv_.wait(lk,[&]{ return stop_ || !q_.empty(); });
                        if(stop_ && q_.empty()) return;
                        task = std::move(q_.front()); q_.pop();
                    }
                    task();
                }
            });
    }
    void submit(std::function<void()> f){
        { std::lock_guard lk(m_); q_.push(std::move(f)); }
        cv_.notify_one();
    }
    ~ThreadPool(){
        { std::lock_guard lk(m_); stop_=true; }
        cv_.notify_all();
        for(auto& w: workers_) w.join();
    }
};
int main(){
    ThreadPool pool(2);
    pool.submit([]{ std::cout << "a\n"; });
    pool.submit([]{ std::cout << "b\n"; });
}
```

### 7.8 TCP echo client (POSIX)
```cpp
// See Ch 44 Example 2 — getaddrinfo + connect + send/recv
```

### 7.9 `call_once` initialization
```cpp
#include <iostream>
#include <mutex>
#include <thread>
std::once_flag flag;
int main(){
    auto init = []{ std::cout << "once\n"; };
    std::thread t1([&]{ std::call_once(flag, init); });
    std::thread t2([&]{ std::call_once(flag, init); });
    t1.join(); t2.join();
}
```
Expected: `once` printed once.

### 7.10 Compare-exchange max
```cpp
#include <atomic>
#include <iostream>
void update_max(std::atomic<int>& m, int v){
    int cur = m.load(std::memory_order_relaxed);
    while(v > cur && !m.compare_exchange_weak(cur, v, std::memory_order_relaxed)) {}
}
int main(){
    std::atomic<int> m{3};
    update_max(m, 10);
    std::cout << m << '\n';
}
```
Expected: `10`

---

## 8. Mock Interview — Week 6

> **Format:** 50 minutes. Interviewer prompts in **bold**; model answers follow. Do aloud, then code.

### Round 1 — Threads & mutex warm-up (10 min)

**Q1. "What happens if a `std::thread` is destroyed while still joinable?"**
*Model:* `std::terminate`. Must `join()` or `detach()` first. Prefer `jthread` for RAII join.

**Q2. "Define data race. Is it the same as race condition?"**
*Model:* Data race = same location, ≥1 write, unsynchronized non-atomic → UB. Race condition is broader logical timing bug; may be defined but wrong.

**Q3. "Write the condition-variable wait pattern for a bounded queue consumer."**
*Model:*
```cpp
std::unique_lock lk(m);
notEmpty_.wait(lk, [&]{ return !q_.empty() || closed_; });
```
Explain predicate handles spurious wakeups.

### Round 2 — Futures & atomics (12 min)

**Q4. "Why does this loop not run four tasks concurrently?"**
```cpp
for (int i = 0; i < 4; ++i)
    std::async(std::launch::async, work);
```
*Model:* Temporary `future` destroyed each iteration; `async` future destructor blocks until task done → sequential. Store futures in `vector`.

**Q5. "Explain acquire/release with a flag and an `int data`."**
*Model:* Producer writes `data`, then `ready.store(true, release)`. Consumer `ready.load(acquire)` synchronizes-with → sees `data==42`. Draw happens-before chain.

**Follow-ups:**
- *"`relaxed` when?"* → Pure counters, no piggybacked data dependencies.
- *"`volatile`?"* → Not for thread sync.

### Round 3 — Deadlock & bounded queue (15 min)

**Q6. "Implement a thread-safe bounded queue — no busy-wait, support shutdown."**
*Model:* See Ch 42 Example 3. Rubric: mutex, two CVs, predicates, `notify_one` on push/pop, `close` + `notify_all`, `optional` pop when drained.

**Q7. "Two mutexes — how prevent deadlock?"**
*Model:* Global order (always `m1` before `m2`) or `std::scoped_lock(m1,m2)`. Explain breaking circular wait.

**Follow-ups:**
- *"ABA?"* → CAS on pointer, value recycles; tag or hazard pointers.
- *"Mutex vs lock-free queue?"* → Default mutex; lock-free SPSC if profiled latency/contention.

### Round 4 — OS & networking (10 min)

**Q8. "Walk through a page fault on first touch."**
*Model:* PTE not present → trap → kernel allocates frame → update PTE → retry instruction.

**Q9. "TCP handshake and why not UDP for file download?"**
*Model:* SYN, SYN-ACK, ACK. TCP reliable ordered delivery; UDP no guarantee.

**Q10. "HTTPS vs HTTP — what changes on the wire?"**
*Model:* TLS handshake after TCP connect, encrypted HTTP application bytes, port 443, cert validation.

### Round 5 — Milestone build (13 min)

**Q11. "Build a thread pool on your bounded queue."**
*Model:* See §7.7. Workers wait on task queue; `submit` enqueues + `notify_one`; destructor sets `stop`, `notify_all`, joins.

**Scoring rubric (strong SDE-II):**
- Precise UB/data-race vocabulary.
- Correct CV predicate pattern without prompting.
- Knows `async` destructor + stored futures.
- Can implement bounded queue with `close()` semantics.
- Connects mutex unlock to release/acquire.
- Places TCP/HTTP/TLS at correct layers.
- Mentions false sharing / oversubscription when discussing performance.

---

## 9. Self-Assessment Checklist

Tick each before moving to Week 7:

- [ ] I can launch/join threads, use `std::ref`, and explain `jthread`/`stop_token`.
- [ ] I define data race precisely and fix with mutex or `atomic`.
- [ ] I use `wait(lk, pred)` and know when `notify_one` vs `notify_all`.
- [ ] I avoid the `async` temporary-future sequential trap.
- [ ] I explain acquire/release with a concrete flag+data example.
- [ ] I draw a deadlock cycle and give three fixes (order, `scoped_lock`, `try_lock`).
- [ ] I implemented a bounded queue with shutdown and no busy-wait.
- [ ] I explain virtual memory, page fault, TLB, false sharing, NUMA basics.
- [ ] I draw TCP handshake and describe sockets + HTTP + TLS + REST.
- [ ] I completed the mock interview aloud within 50 minutes.

---

*End of Week 6 Revision. Next: [Week 7 — Data Structures & Algorithms](../week-07-dsa/README.md).*
