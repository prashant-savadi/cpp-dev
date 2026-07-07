# Week 3 Revision — Memory Management & Pointers

> **Covers:** Ch 15–21 (S3 Memory, S4 Pointers) · **Use:** last-mile review before interviews.
>
> **Exit milestone:** *"I reason about every byte and every pointer."*

This document is your one-stop review for Week 3. It contains: a **Revision Sheet** (topic-by-topic), a **Formula/Rules Sheet**, a **Consolidated Cheat Sheet**, **Flash Cards**, a **Common Mistakes** catalog, the **Top 50 Interview Questions** (with brief answers), **Top Coding Questions**, and a **full Mock Interview** with model answers.

---

## Table of Contents
1. [Revision Sheet (by chapter)](#1-revision-sheet-by-chapter)
2. [Formula & Rules Sheet](#2-formula--rules-sheet)
3. [Consolidated Cheat Sheet](#3-consolidated-cheat-sheet)
4. [Flash Cards](#4-flash-cards)
5. [Common Mistakes (Week-wide)](#5-common-mistakes-week-wide)
6. [Top 50 Interview Questions (with brief answers)](#6-top-50-interview-questions-with-brief-answers)
7. [Top Coding Questions](#7-top-coding-questions)
8. [Mock Interview — Week 3](#8-mock-interview--week-3)

---

## 1. Revision Sheet (by chapter)

### Ch 15 — Memory Model: Stack, Heap & Layout
- **Segments (low→high):** text (code, RO) · rodata (literals/vtables, RO) · data (init globals) · bss (zero globals) · **heap** (grows ↑) · gap · **stack** (grows ↓).
- **Stack:** automatic storage; LIFO frames; alloc = move stack pointer (fast); auto-freed on scope exit; small (1–8 MB); cache-hot.
- **Heap/free store:** dynamic storage; you free (`delete`/`free`) or RAII; large; slower; fragmentable.
- **Storage durations:** automatic (scope) · static (program) · dynamic (`new`→`delete`) · thread (`thread_local`).
- **`static` local:** in data/bss; initialized once on first use; thread-safe since C++11.
- **Virtual memory:** private per-process address space in ~4 KB pages; MMU maps to frames; demand paging; ASLR randomizes addresses; bad page → SIGSEGV.
- **Rule:** prefer stack; heap for runtime size / long lifetime / large objects — via smart pointers/containers. Never `return &local`.

### Ch 16 — Alignment, Padding & Fragmentation
- **Alignment requirement** `alignof(T)`: power of two; object address must be a multiple. x86-64: char1 short2 int/float4 long/double/ptr8 longdouble16.
- **Struct alignment** = max member alignment; **`sizeof`** = multiple of that.
- **Padding:** internal (between members) + trailing (after last, so arrays stay aligned).
- **Layout algo:** `offset = roundUp(offset, alignof(m)); place; offset += sizeof(m);` then `sizeof = roundUp(offset, structAlign)`.
- **Shrink structs:** order members **largest alignment → smallest**.
- **`alignas(N)`** increases alignment (SIMD/cache); **`#pragma pack`** removes padding (I/O only, misaligned/risky).
- **Fragmentation:** internal (waste inside blocks) vs external (free split into unusable holes).
- **False sharing:** distinct vars on one cache line written by different cores → pad to 64 B (`hardware_destructive_interference_size`).

### Ch 17 — new/delete, malloc/free, Placement New & Allocators
- **`new T`** = `operator new` (bytes) + **constructor**; typed `T*`; throws `bad_alloc`. **`delete`** = destructor + `operator delete`.
- **`malloc`/`free`**: raw bytes; no ctor/dtor; `void*`; null on failure; `max_align_t`.
- **Never mix** families or scalar/array forms. `new[]`↔`delete[]` (array cookie stores count).
- **Placement `new`** `new(ptr)T(...)`: construct in your memory (no alloc); must call `ptr->~T()`; never `delete`.
- **Failure:** default throws; `new(std::nothrow)`→nullptr; `set_new_handler`.
- **Allocator internals:** free lists, size classes, coalescing, arenas, `sbrk`/`mmap`.
- **Custom:** arena/bump (O(1), reset frees all) · pool/free-list (same-size, O(1)) · `std::pmr` (runtime).
- **Modern:** prefer `make_unique`/`make_shared`/containers.

### Ch 18 — Smart Pointers & Internals
- **`unique_ptr`**: exclusive, move-only, ~zero overhead (1 ptr with default deleter). Default choice.
- **`shared_ptr`**: shared; 2 pointers + control block; copy = **atomic** `++strong`.
- **Control block:** strong count + weak count + deleter/allocator (+ object for `make_shared`).
- **Lifetime:** object destroyed at **strong==0**; control block freed at **strong==0 && weak==0**.
- **`weak_ptr`**: non-owning; `lock()`→`shared_ptr`(or null); `expired()`; breaks **cycles**.
- **Cycle of `shared_ptr` leaks** → back-edge = `weak_ptr`.
- **`make_shared`** = one allocation + exception-safe (caveat: memory held until weak==0). **`make_unique`** = no leak.
- **`enable_shared_from_this`** → `shared_from_this()` (never `shared_ptr(this)`).
- **Custom deleter:** `unique_ptr` in the type; `shared_ptr` in the control block.
- **Thread safety:** count atomic; object not; mutating one `shared_ptr` from many threads needs `atomic<shared_ptr>`.

### Ch 19 — RAII & Resource Management
- **RAII:** constructor acquires, destructor releases; resource life = object life; cleanup on **every** path.
- **Stack unwinding:** exception destroys automatic objects (reverse ctor order) up to a `catch`.
- **Destructors are `noexcept`**; throwing during unwinding → `std::terminate`.
- **Exclusive RAII:** delete copy; move steals + nulls source; **Rule of Five**.
- **Rule of Zero (prefer):** compose from RAII members; write no special members.
- **Std RAII:** `unique_ptr`/`shared_ptr`, `vector`/`string`, `lock_guard`/`scoped_lock`, `fstream`, `jthread`.
- **Exception safety:** basic (no leaks) < strong (copy-and-swap) < nothrow. Mark moves `noexcept`.

### Ch 20 — Every Pointer Concept
- **Pointer** = address; `sizeof(T*)`=8 (64-bit). `&`=address-of, `*`=dereference (inverses).
- **`nullptr`** (C++11) over `NULL`/`0`; deref null = UB.
- **Arithmetic** scales by `sizeof(T)`: `p+n`, `p[n]==*(p+n)`, `q-p`=element count; valid within array + one-past-end.
- **Array decay:** `a`→`&a[0]`; size lost in functions (use length/`std::span`).
- **`T**`** pointer-to-pointer; **`void*`** typeless (no deref/arithmetic; cast to use).
- **const combos:** `const int*`=pointee const; `int* const`=pointer const; read right-to-left.
- **Function pointer** `Ret(*)(Args)`; **pointer-to-member** `T C::*` / `Ret (C::*)(...)` with `.*`/`->*`.
- **Pointer vs reference:** nullable/rebindable/arithmetic vs must-bind/fixed/clean.

### Ch 21 — Memory Bugs
- **Four (all UB):** leak (unreachable un-freed) · dangling (ptr to dead memory) · use-after-free (using it) · double-delete (free twice).
- **Also:** buffer overflow, wild/uninitialized ptr, new/delete mismatch, iterator/reference invalidation.
- **Cures:** RAII + smart pointers + containers + single ownership; `weak_ptr` for cycles; `.at()`/`span`; init all; match families; `reserve`/re-fetch.
- **Detect:** ASan (UAF/overflow/double-free), LSan (leaks), UBSan (UB), MSan (uninit), Valgrind; `clang-tidy`/`cppcheck`/`-fanalyzer`. Run in CI.

---

## 2. Formula & Rules Sheet

**Struct size / alignment**
```text
alignof(struct)  = max(alignof(member_i))
offset(member_i) = roundUp(runningOffset, alignof(member_i))
sizeof(struct)   = roundUp(afterLastMember, alignof(struct))
roundUp(n, a)    = (n + a - 1) / a * a          (a is a power of two)
minimize padding → sort members by DECREASING alignment
```

**Pointer arithmetic**
```text
address(p + n) = address(p) + n * sizeof(T)
p[n]           = *(p + n)
q - p          = (address(q) - address(p)) / sizeof(T)   (same array; ptrdiff_t)
valid range    = [ &a[0] , &a[0] + N ]  (one-past-end OK to form, not deref)
```

**Smart-pointer ref counting**
```text
copy shared_ptr   : strong += 1 (atomic)
destroy shared_ptr: strong -= 1 (atomic); if 0 → destroy OBJECT
weak_ptr copy     : weak   += 1
release           : if strong==0 && weak==0 → free CONTROL BLOCK
weak.lock()       : CAS-increment strong iff strong != 0, else empty
```

**Ownership / allocation matching (never violate)**
```text
new  T      ↔ delete   p
new  T[]    ↔ delete[] p
malloc(n)   ↔ free(p)
placement new(ptr)T ↔ ptr->~T()   (never delete)
```

**Rules of thumb**
```text
Rule of Zero : need no dtor/copy/move? → use RAII members, write none.
Rule of Three: custom dtor/copy-ctor/copy-assign → probably need all three.
Rule of Five : + move-ctor + move-assign (C++11); make moves noexcept.
const read L→R: const LEFT of * = data const; RIGHT of * = pointer const.
Prefer: stack > heap ; unique_ptr > shared_ptr ; reference > pointer ; container > raw array.
```

---

## 3. Consolidated Cheat Sheet

```text
┌───────────────────────── WEEK 3 MASTER CHEAT SHEET ───────────────────────────┐
│ LAYOUT (low→high): TEXT | RODATA | DATA | BSS | HEAP →→ ... ←← STACK           │
│ STACK: auto, fast, scope-bound, small, grows DOWN.                            │
│ HEAP : dynamic, you free (or RAII), big, grows UP, fragmentable.              │
│ DURATIONS: automatic · static · dynamic · thread.                             │
│ VIRTUAL MEM: per-process pages(~4KB), MMU, demand paging, ASLR, SIGSEGV.      │
│                                                                               │
│ ALIGN: alignof: char1 short2 int/float4 long/double/ptr8. struct=max member.  │
│   sizeof=multiple of align. Order members BIG→SMALL to shrink. alignas↑ pack↓.│
│   frag: internal(inside) vs external(holes). false sharing→align 64B.         │
│                                                                               │
│ ALLOC: new=operator new+ctor(throws); delete=dtor+operator delete.            │
│   malloc/free=bytes,no ctor/dtor,null-fail. NEVER mix families/array forms.   │
│   placement new(ptr)T → ptr->~T(). arena=bump+reset; pool=free-list.          │
│                                                                               │
│ SMART PTRS: unique(1 owner,move-only) · shared(N,ctrl block,atomic count) ·   │
│   weak(observe,lock()). obj dies@strong0; block freed@strong0&&weak0.         │
│   cycle→leak→weak_ptr. make_shared=1 alloc. enable_shared_from_this.          │
│                                                                               │
│ RAII: ctor acquires, dtor releases; runs on every path incl. unwinding.       │
│   dtor noexcept. Rule of 0/3/5. moves noexcept. lock_guard/unique_ptr/vector. │
│                                                                               │
│ POINTERS: &=addr *=deref. nullptr. p+n scales by sizeof(T). p[n]=*(p+n).      │
│   array decays (size lost). void*=no deref/arith. const L→R. fn ptr / mem ptr.│
│                                                                               │
│ BUGS(UB): leak·dangling·UAF·double-free (+overflow,wild,mismatch,invalidation)│
│   CURE: RAII+smart ptrs+containers+single ownership+weak for cycles+.at().    │
│   DETECT: -fsanitize=address,undefined ; valgrind ; clang-tidy.               │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic f.cpp -o f && ./f              │
└───────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Flash Cards

> Cover the answer; recall it; flip.

**Card 1** — *Q:* Which way do stack and heap grow? *A:* Stack grows **down** (toward low addresses), heap grows **up**; toward each other.

**Card 2** — *Q:* Where does a `static` local live and when is it initialized? *A:* Data/BSS; initialized **once on first use**; thread-safe since C++11.

**Card 3** — *Q:* `sizeof(struct{char;int;char;})` (int=4)? *A:* **12** (1 + 3 pad + 4 + 1 + 3 pad).

**Card 4** — *Q:* How to minimize struct padding? *A:* Order members **largest alignment first**.

**Card 5** — *Q:* Internal vs external fragmentation? *A:* Internal = waste **inside** a block; external = free memory split into **non-contiguous holes**.

**Card 6** — *Q:* What is false sharing? *A:* Two variables on the **same cache line** written by different cores → line ping-pongs → slow. Fix: align to 64 B.

**Card 7** — *Q:* `new` vs `malloc`? *A:* `new` = allocate **+ constructor**, typed, throws on failure; `malloc` = raw bytes, `void*`, null on failure, no ctor.

**Card 8** — *Q:* What does placement `new` require you to do? *A:* Provide aligned storage and call the **destructor explicitly** (`p->~T()`); never `delete`.

**Card 9** — *Q:* Contents of a `shared_ptr` control block? *A:* Strong count + weak count + deleter/allocator (+ object storage for `make_shared`).

**Card 10** — *Q:* When is the object destroyed vs control block freed? *A:* Object at **strong==0**; control block at **strong==0 && weak==0**.

**Card 11** — *Q:* Why do `shared_ptr` cycles leak, and the fix? *A:* Strong counts never reach 0; make a back-edge a **`weak_ptr`**.

**Card 12** — *Q:* Why `make_shared` over `new`+`shared_ptr`? *A:* **One allocation**, exception-safe, better locality (caveat: object memory held until weak==0).

**Card 13** — *Q:* Is `shared_ptr` thread-safe? *A:* The **count** is atomic; the **object** is not; a single instance mutated by many threads needs `atomic<shared_ptr>`.

**Card 14** — *Q:* What is RAII in one line? *A:* The **destructor releases** what the constructor acquired; cleanup on every path.

**Card 15** — *Q:* What runs during stack unwinding? *A:* Destructors of fully-constructed **automatic** objects, in reverse construction order.

**Card 16** — *Q:* Rule of Zero vs Five? *A:* Zero = use RAII members, write no special members; Five = if you manage a resource, define/delete dtor + 2 copy + 2 move.

**Card 17** — *Q:* Why must a destructor be `noexcept`? *A:* Throwing during unwinding (another exception active) calls `std::terminate`.

**Card 18** — *Q:* `p + 1` for `int* p` moves how far? *A:* `sizeof(int)` bytes (one element), not one byte.

**Card 19** — *Q:* `const int*` vs `int* const`? *A:* `const int*` = pointee const (can repoint); `int* const` = pointer const (can modify pointee).

**Card 20** — *Q:* Why `nullptr` over `NULL`? *A:* `NULL` is an integer `0` → wrong overload; `nullptr` has type `nullptr_t` → resolves to pointer overloads.

**Card 21** — *Q:* Can you dereference or do arithmetic on `void*`? *A:* No — cast to a typed pointer first (no element type/size).

**Card 22** — *Q:* Dangling pointer vs use-after-free? *A:* Dangling = points to dead memory; UAF = **using** it (deref/write/call).

**Card 23** — *Q:* Why is UAF a security risk? *A:* The freed block may be reused by another (attacker-controlled) object; a stale pointer reads/writes it.

**Card 24** — *Q:* How do you make `delete` idempotent-ish against double-delete? *A:* Set the pointer to `nullptr` after `delete` (`delete nullptr` is safe).

**Card 25** — *Q:* Best tools to catch memory bugs? *A:* AddressSanitizer + UBSan + LeakSanitizer; Valgrind; `clang-tidy`/`-fanalyzer`.

**Card 26** — *Q:* When does `vector::push_back` invalidate pointers/iterators? *A:* On **reallocation** (size exceeds capacity); `reserve` to avoid.

**Card 27** — *Q:* Difference between free store and heap? *A:* Pedantically `new`/`delete` use free store, `malloc`/`free` use heap; usually the same allocator.

**Card 28** — *Q:* `unique_ptr` overhead? *A:* With the default deleter, **none** — size of a raw pointer.

---

## 5. Common Mistakes (Week-wide)

1. **`return &local;`** → dangling pointer to a dead stack frame. Return by value / heap+smart pointer.
2. **Forgetting `delete`** (or skipping it on early return/exception) → leak. Use RAII.
3. **Mismatched forms** — `new[]`/`delete`, `malloc`/`delete` → UB. Match families; prefer containers.
4. **Double-delete / use-after-free** → heap corruption / exploit. Single ownership; null after delete.
5. **`shared_ptr` cycles** → leak. Use `weak_ptr` back-edges.
6. **Two `shared_ptr`s from one raw pointer** → two control blocks → double-free. Copy the `shared_ptr` / `make_shared`.
7. **`shared_ptr<T>(this)`** → second control block → double-free. Use `enable_shared_from_this`.
8. **Passing `shared_ptr` by value** to read-only functions → atomic churn. Pass `const&` or raw `T*`.
9. **`sizeof(struct) == sum of members`** assumption → ignores padding.
10. **Serializing raw structs** across ABIs → padding/endianness differences. Serialize fields explicitly.
11. **Giant array on the stack** → stack overflow. Use heap/`vector`.
12. **Uninitialized pointer/value** → wild deref/UB. Initialize always.
13. **Dereferencing `void*`** or doing arithmetic on it → ill-formed.
14. **`NULL`/`0`** instead of `nullptr` → overload bugs.
15. **`const` position confusion** — pointee vs pointer const.
16. **Holding a pointer/iterator across container mutation** → invalidation/UAF.
17. **Writing a destructor but not copy/move** (Rule of Five) → double-free.
18. **Throwing from a destructor** → `std::terminate` during unwinding.
19. **Over-using `shared_ptr`** where `unique_ptr`/raw observer suffices → overhead + unclear ownership.
20. **Assuming a crash location is the bug location** — UB corrupts elsewhere; use sanitizers.

---

## 6. Top 50 Interview Questions (with brief answers)

1. **Explain the memory layout of a C++ program.** → text(code,RO)/rodata(literals,vtables)/data(init globals)/bss(zero globals)/heap(↑)/stack(↓).
2. **Stack vs heap?** → Stack: auto, fast, scope-bound, small, grows down. Heap: dynamic, you free, large, grows up, fragmentable.
3. **What are the storage durations?** → automatic, static, dynamic, thread.
4. **Where does a `static` local live and when is it initialized?** → data/bss; once on first use; thread-safe since C++11.
5. **What is virtual memory?** → Per-process address space in pages, MMU-translated to physical frames; isolation, demand paging, ASLR.
6. **Why do addresses differ each run?** → ASLR randomizes segment bases.
7. **What causes a stack overflow?** → Deep recursion / huge frames vs the small fixed stack (guard page faults).
8. **What is a dangling pointer? Show one.** → `return &local;` or use after `delete`.
9. **What is alignment and why does it exist?** → Required address multiple for a type; hardware accesses aligned data efficiently/correctly.
10. **Compute `sizeof(struct{char;int;char;})`.** → 12 (padding).
11. **How do you shrink a struct?** → Reorder members largest alignment first.
12. **`alignas` vs `#pragma pack`?** → `alignas` increases alignment; `pack` removes padding (risky, I/O only).
13. **Internal vs external fragmentation?** → Waste inside blocks vs free split into holes.
14. **What is false sharing and the fix?** → Distinct vars on one cache line written by different cores; pad to 64 B.
15. **What does `new` do under the hood?** → `operator new` (bytes) + constructor; returns typed pointer; throws `bad_alloc`.
16. **`new` vs `malloc`?** → ctor/dtor, typed vs `void*`, throw vs null, overridable, alignment.
17. **Why `delete[]` vs `delete`?** → Array cookie stores count → runs N destructors; mixing is UB.
18. **What is placement `new`?** → Construct in existing storage; pair with explicit `~T()`; used by `vector`, `optional`, allocators.
19. **How does `malloc` work internally?** → Free lists/size classes, coalescing, arenas, `sbrk`/`mmap`.
20. **What is a memory pool/arena and when to use it?** → Preallocated fixed-size (pool) / bump+reset (arena); fast, no fragmentation; allocation-heavy hot paths.
21. **`unique_ptr` vs `shared_ptr` vs `weak_ptr`?** → Exclusive move-only / shared ref-counted / non-owning observer.
22. **How does `shared_ptr` work internally?** → Two pointers + control block (strong/weak counts + deleter); atomic counts.
23. **When is the object destroyed vs the control block freed?** → strong==0 / strong==0 && weak==0.
24. **Why does a reference cycle leak? Fix?** → Counts never reach 0; use `weak_ptr`.
25. **Why `make_shared`?** → One allocation, exception-safe, locality (caveat: weak holds memory).
26. **What is `enable_shared_from_this`?** → Safe `shared_ptr` to `this` sharing the existing control block.
27. **Is `shared_ptr` thread-safe?** → Count atomic; object not; single instance mutation needs `atomic<shared_ptr>`.
28. **What is `weak_ptr::lock()`?** → Atomically promotes to `shared_ptr` if the object is alive, else null.
29. **`auto_ptr` vs `unique_ptr`?** → `auto_ptr` copy transfers ownership (broken), removed C++17; `unique_ptr` is move-only.
30. **What is a custom deleter and where is it stored?** → Releases non-`new` resources; `unique_ptr`: in the type; `shared_ptr`: in the control block.
31. **What is RAII?** → Constructor acquires, destructor releases; automatic, deterministic, exception-safe cleanup.
32. **How does RAII interact with exceptions?** → Stack unwinding runs destructors on the error path.
33. **What is stack unwinding?** → Destroying automatic objects while propagating an exception to a `catch`.
34. **Why must destructors not throw?** → Double exception during unwinding → `std::terminate`.
35. **Rule of Zero/Three/Five?** → Zero: RAII members, write none. Three: dtor+copy(2). Five: +move(2).
36. **What are the exception-safety guarantees?** → Basic (no leaks) / strong (commit-or-rollback) / nothrow.
37. **How to implement the strong guarantee?** → Copy-and-swap.
38. **Why mark moves `noexcept`?** → So containers move (not copy) on reallocation.
39. **What is a pointer; `*` vs `&`?** → Holds an address; `*` dereferences, `&` takes address.
40. **Explain pointer arithmetic.** → Scales by `sizeof(T)`; `p[n]==*(p+n)`; `q-p` = element count.
41. **What is array decay?** → Array name → pointer to first element; size lost in functions.
42. **Read `const int* const p`.** → Const pointer to const int (right-to-left).
43. **`const int*` vs `int* const`?** → Pointee const vs pointer const.
44. **What is `void*` and its limits?** → Typeless address; can't deref/arithmetic without casting.
45. **Declare a function pointer.** → `int (*fp)(int,int) = &f;`.
46. **What is a pointer-to-member?** → Refers to a class member; used with `.*`/`->*` and an object.
47. **Pointer vs reference?** → Nullable/rebindable/arithmetic vs must-bind/fixed/clean syntax.
48. **Name the four memory bugs.** → Leak, dangling, use-after-free, double-delete.
49. **Dangling vs use-after-free?** → Dangling points to dead memory; UAF uses it.
50. **How do you detect memory bugs?** → AddressSanitizer/UBSan/LeakSanitizer/Valgrind, static analysis; run in CI.

---

## 7. Top Coding Questions

These are the hands-on problems most likely to appear. Practice writing them cleanly from scratch.

1. **Implement `unique_ptr`** (move-only; `get`/`release`/`reset`/`operator*`/`->`; RAII delete). → See Ch 18 §8.1.
2. **Implement a ref-counted `shared_ptr` + `weak_ptr`** with a control block, atomic strong/weak counts, and a race-free `lock()`. → See Ch 18 §8.2.
3. **Implement a `make_shared`** that fuses object + control block into one allocation (placement `new`, explicit destructor).
4. **Write an RAII wrapper** for a C resource (`FILE*`/socket/handle) with the Rule of Five (move nulls source).
5. **Write a `ScopeGuard`** (runs a callable in its destructor; `dismiss()` to cancel). → Ch 19 §7 Ex 5.
6. **Implement a bump/arena allocator** (`allocate` advances an offset; `reset` frees all). → Ch 17 §7 Ex 5.
7. **Implement a fixed-size pool (free-list) allocator** for same-sized nodes (O(1) allocate/free).
8. **Reverse an array in place** using two pointers.
9. **Detect and fix a `shared_ptr` cycle** in a parent/child graph using `weak_ptr`; prove destructors run.
10. **Compute struct layout at compile time** with a `constexpr alignUp` and `static_assert(sizeof)`.
11. **Wrap `malloc`/`free`** in an RAII `Buffer` class with correct copy/move.
12. **Implement `std::mem_fn`-like** invocation via a pointer-to-member-function.
13. **Fix iterator invalidation** in a `vector` loop (reserve / re-fetch / index).
14. **Write a leak-free dynamic 2D array** (or replace with `vector<vector<T>>`/flat vector) and free correctly.
15. **Override global `operator new`/`delete`** to count allocations and print a leak report at exit.

---

## 8. Mock Interview — Week 3

> Simulated 45-minute senior C++ memory round. Read the question, attempt aloud, then check the model answer. Timings are suggestions.

### Part A — Warm-up (5 min)

**A1. "Walk me through the memory layout of a running C++ program and place these: a global `int g=5;`, a local `int x;`, `new int(1)`, and a string literal `"hi"`."**

*Model answer:* Segments low→high: **text** (code, RO), **rodata** (holds `"hi"` and vtables), **data** (holds `g=5`), **bss** (zero-init globals), **heap** (grows up — holds the `new int(1)`), a large gap, then the **stack** (grows down — holds `x`). `g` is static duration, `x` automatic, the `new int` dynamic (I must `delete` it or wrap in `unique_ptr`), and `"hi"` is read-only static data.

**A2. "Which of those must I free, and how would you do it safely?"**

*Model answer:* Only the `new int(1)`. Safely: `auto p = std::make_unique<int>(1);` — RAII frees it on every path including exceptions.

### Part B — Alignment (5 min)

**B1. "Compute `sizeof` of `struct S { char a; double b; int c; char d; };` on x86-64, and reorder to minimize it."**

*Model answer:* Trace: `a`@0 (offset 1); `b` needs align 8 → pad to 8, `b`@8 (offset 16); `c` align 4 → 16 (offset 20); `d`@20 (offset 21); struct align = 8 → round 21→24. **`sizeof(S)=24`.** Reorder largest-first: `struct S2{ double b; int c; char a; char d; };` → `b`@0, `c`@8, `a`@12, `d`@13, pad to 16. **`sizeof(S2)=16`** — saved 8 bytes.

**B2. "Two threads increment two adjacent counters and it doesn't scale. Why, and fix?"**

*Model answer:* **False sharing** — both counters live on one 64-byte cache line, so each core's write invalidates the other's cached line (ping-pong). Fix: `alignas(std::hardware_destructive_interference_size)` (or `alignas(64)`) on each counter so they occupy separate lines.

### Part C — Allocation (5 min)

**C1. "Difference between `new`/`delete` and `malloc`/`free`? What breaks if I `free` a `new`'d object?"**

*Model answer:* `new` = `operator new` (raw bytes) **+ constructor**, returns a typed pointer, throws `bad_alloc` on failure, honors type alignment, and is overridable. `malloc` returns uninitialized `void*`, no constructor, null on failure. `free`-ing a `new`'d object skips the **destructor** (leaking members / broken invariants) and uses mismatched bookkeeping → **undefined behavior**. Always match families.

**C2. "When would you write a custom allocator, and what kinds?"**

*Model answer:* When profiling shows allocation is a bottleneck or you need deterministic latency / no fragmentation. **Arena/bump** (O(1) allocate, reset frees everything — per-frame/request), **pool/free-list** (many same-sized objects, O(1) alloc/free), or `std::pmr` for runtime-selectable resources.

### Part D — Core: Implement `shared_ptr` (15 min)

**D1. "Implement `shared_ptr` with a thread-safe reference count and a `weak_ptr` that can `lock()`. Then explain the lifetime rules."**

*Model answer:* Provide the Ch 18 §8.2 implementation. Key points to state while coding:
- A `shared_ptr` holds **two pointers**: to the object and to a heap **control block**.
- The control block has **atomic** `strong` and `weak` counts.
- **Copy** does an atomic `++strong`; **destroy** does an atomic `--strong`; at `strong==0` destroy the **object**; when `strong==0 && weak==0` free the **control block**.
- `weak_ptr` adjusts `weak`; `lock()` must **CAS-increment `strong` only if it's not already 0**, otherwise return an empty `shared_ptr` (this is what makes it race-free and cycle-safe).

```cpp
// (abbreviated — see Ch 18 §8.2 for the full compilable version)
struct ControlBlock { std::atomic<long> strong{1}, weak{0}; virtual void destroy() noexcept=0; virtual ~ControlBlock()=default; };
// SharedPtr: {T* ptr_; ControlBlock* ctrl_;}  copy: ++strong; dtor: if(--strong==0){destroy(); if(weak==0) delete ctrl_;}
// WeakPtr::lock(): CAS loop incrementing strong iff strong!=0.
```

**D2 (follow-up). "Why `weak_ptr`? What problem does it solve?"**

*Model answer:* Pure reference counting cannot reclaim **cycles**: if A and B hold `shared_ptr`s to each other, neither strong count reaches 0 → leak. Making one edge a `weak_ptr` (non-owning) breaks the cycle. `weak_ptr` also enables caches and safe back-pointers: you `lock()` to check liveness before use, avoiding use-after-free.

**D3 (follow-up). "Why not `shared_ptr<T>(this)` inside a method? And `enable_shared_from_this`?"**

*Model answer:* `shared_ptr<T>(this)` creates a **second, independent control block** unaware of the existing owners → the object is deleted twice. Deriving from `std::enable_shared_from_this<T>` and calling `shared_from_this()` returns a `shared_ptr` that shares the **existing** control block (it holds an internal `weak_ptr` set when the first `shared_ptr` took ownership).

**D4 (follow-up). "Why `make_shared` over `new` + `shared_ptr`?"**

*Model answer:* `make_shared` allocates the object and control block in **one** allocation (fewer `new`s, better cache locality) and is exception-safe. Caveat: the object's storage is only released when the control block is freed (weak==0), so long-lived `weak_ptr`s to a large object keep its memory around — in that case use `shared_ptr<T>(new T)`.

### Part E — RAII & Debugging (10 min)

**E1. "A service occasionally deadlocks after an exception in a critical section. Diagnose."**

*Model answer:* Likely a **manual `lock()`/`unlock()`** where an exception between them skips the `unlock`, leaving the mutex held forever → deadlock. Fix with RAII: `std::lock_guard`/`std::unique_lock`/`std::scoped_lock`, whose destructor unlocks during stack unwinding on every path.

**E2. "Spot the bugs."**

```cpp
Widget* make() {
    Widget* w = new Widget;
    if (!w->init()) return nullptr;   // (1)
    return w;
}
void use() {
    Widget* w = make();
    process(w);                        // (2) may throw
    delete w;
}
```

*Model answer:*
- **(1) Leak:** on `init()` failure, `w` is leaked (never deleted) before `return nullptr`.
- **(2) Leak on exception:** if `process` throws, `delete w` never runs.
- Also `use()` doesn't null-check `w` (could be `nullptr`).
- **Fix (RAII):** return `std::unique_ptr<Widget>` from `make` (delete on the failure path automatically), and hold a `unique_ptr` in `use` so it frees on any path:
```cpp
std::unique_ptr<Widget> make() {
    auto w = std::make_unique<Widget>();
    if (!w->init()) return nullptr;   // w freed automatically
    return w;
}
void use() {
    auto w = make();
    if (w) process(w.get());          // freed on every path, even if process throws
}
```

**E3. "A crash reproduces 1 in 100 runs and never under the debugger. What class of bug, and how do you find it?"**

*Model answer:* Non-deterministic crashes point to **undefined behavior** — likely **use-after-free**, an **uninitialized read**, or a **data race**. Freed memory "sometimes" still holds valid bytes, so it passes most runs. Find it by building with **`-fsanitize=address,undefined`** (and ThreadSanitizer if concurrency is suspected) and running the test suite — ASan reports `heap-use-after-free` with both the allocation/free and use stack traces. Valgrind is an alternative needing no recompile. Add these to CI + fuzzing.

### Part F — Rapid-fire (5 min)

- **"Dangling vs UAF?"** → Dangling points to dead memory; UAF uses it.
- **"`delete nullptr`?"** → Safe no-op; hence null-after-delete prevents double-delete.
- **"When does `vector` invalidate iterators?"** → On reallocation (growth beyond capacity) and erase.
- **"`p + 1` for `int*` advances how much?"** → `sizeof(int)` bytes.
- **"`const int*` vs `int* const`?"** → Pointee const vs pointer const.
- **"Is `unique_ptr` copyable?"** → No; move-only.
- **"Overhead of `unique_ptr`?"** → None with the default deleter (size of a pointer).
- **"How to break a `shared_ptr` cycle?"** → Make a back-edge a `weak_ptr`.

### Scoring rubric (self-assess)

| Area | Strong signal |
|------|---------------|
| Layout & durations | Names all segments + growth + storage durations without hesitation |
| Alignment | Computes `sizeof` correctly and reorders to shrink |
| Allocation | Clear on new vs malloc, placement new, custom allocators |
| Smart pointers | Implements `shared_ptr`/`weak_ptr` with atomics + race-free `lock()`; explains cycles, `make_shared`, `enable_shared_from_this` |
| RAII | Explains unwinding, Rule of 0/5, fixes leak/deadlock via RAII |
| Bugs & tools | Identifies bug classes on sight; names ASan/UBSan/Valgrind and uses them |

**Pass bar for SDE-II:** confidently implement `shared_ptr` + `weak_ptr`, explain the control block and lifetime rules, spot leaks/UAF in a snippet and fix them with RAII, and name the sanitizers.

---

*End of Week 3 Revision. Back to [Week 3 Overview](README.md) · Next week: [Week 4 — The Standard Template Library](../week-04-stl/README.md).*
