# Week 8 — Revision Sheet, Cheat Sheet, Flash Cards, Mistakes, Top 50 Q&A, Top Coding, Full Mock Loop

> **Covers:** Ch 60 (LLD), Ch 61 (Design Patterns), Ch 62 (Caching/Scalability/API), Ch 63 (Coding Methodology), Ch 64 (Behavioral/STAR), Ch 65 (Company-Specific).
>
> **Use this** the night before an interview and on the morning of. It is a *compression* of Week 8 — study the chapters first, then drill this.

---

## Table of Contents
1. [Revision Sheet (Topic-by-Topic)](#1-revision-sheet-topic-by-topic)
2. [One-Screen Cheat Sheet](#2-one-screen-cheat-sheet)
3. [Flash Cards](#3-flash-cards)
4. [Common Mistakes (All Chapters)](#4-common-mistakes-all-chapters)
5. [Top 50 Interview Questions (with Brief Answers)](#5-top-50-interview-questions-with-brief-answers)
6. [Top Coding / Design Questions](#6-top-coding--design-questions)
7. [Full Mock Loop for Week 8](#7-full-mock-loop-for-week-8)
8. [Final Checklist](#8-final-checklist)

---

## 1. Revision Sheet (Topic-by-Topic)

### 1.1 Low-Level Design (Ch 60)
- **Process:** Clarify → Requirements → Entities (nouns→classes, verbs→methods) → Relationships → API → Diagram → Deep-dive → Trade-offs.
- **UML relationships:** association (`───`, uses, raw ptr/ref) · aggregation (`◇──`, has/shared, shared_ptr) · composition (`◆──`, owns/dies-with, value/unique_ptr) · inheritance (`△──`, is-a).
- **Ownership in C++:** own → `unique_ptr`; share → `shared_ptr`; observe → raw pointer; break cycle → `weak_ptr`.
- **Model variation:** data tag → `enum class`; behavioral subtype → inheritance; runtime-swappable → Strategy.
- **Always:** virtual dtor on polymorphic base; `override`; program to interfaces (DIP); SRP (no god classes); `std::optional` for "absent".
- **Canonical:** parking lot, elevator, rate limiter, vending machine, library, movie booking, splitwise, chess, order book.

### 1.2 Design Patterns (Ch 61)
- **Creational:** Singleton, Factory Method, Abstract Factory, Builder, Prototype.
- **Structural:** Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy.
- **Behavioral:** Strategy, Observer, Command, State, Template Method, Iterator, Chain of Responsibility, Visitor, Mediator, Memento, Interpreter.
- **Concurrency:** thread-safe Singleton (Meyers/`call_once`), Producer–Consumer (mutex+2 condvars), Thread Pool, Monitor Object, Active Object, Future/Promise, RW-lock (`shared_mutex`).
- **Modern C++:** `std::function`+lambdas for Strategy/Command; `unique_ptr` ownership; Meyers Singleton for thread safety.
- **Decisions:** runtime behavior swap → Strategy; add behavior w/o subclass explosion → Decorator; 1↔many notify → Observer; undo/queue → Command; interface mismatch → Adapter; simplify API → Facade.

### 1.3 Caching, Scalability & API (Ch 62)
- **Cache metric:** hit rate; eff.latency = hit%·hitLat + miss%·missLat.
- **Eviction:** LRU (default, O(1) = list + hashmap), LFU, FIFO, Random, TTL.
- **Write:** through (sync), back (async, lossy), around (skip cache).
- **Invalidation:** TTL, write-through, versioned keys, cache-aside; hazards: thundering herd, penetration, hot key.
- **Scale:** vertical vs horizontal (needs stateless); LB, replication (read scale), sharding (write/storage), consistent hashing (K/N keys move, virtual nodes balance).
- **CAP:** partition ⇒ choose C or A; eventual consistency common (AP).
- **API:** nouns not verbs; GET/POST/PUT/PATCH/DELETE; codes 200/201/204/400/401/403/404/409/429/500/503; idempotency keys; cursor pagination; `/v1`; 429+Retry-After; REST (edge) vs gRPC (internal) vs GraphQL (field-pick).

### 1.4 Coding Methodology (Ch 63)
- **7 phases (UEBOPCT):** Understand → Examples → Brute force → Optimize → Plan → Code → Test.
- **Size oracle:** n≤20 → 2^n; ≤500 → n³; ≤5e3 → n²; ≤1e6 → n log n/n; ≤1e9 → log n/O(1).
- **Pattern triggers:** seen-before → hash; sorted/pair → two pointers; contiguous → sliding window; kth → heap; monotonic → binary search; overlapping subproblems → DP; local⇒global → greedy; shortest/levels → BFS/DFS/Dijkstra/Union-Find; prefix → prefix sums/segtree; next-greater/undo → stack; subsets/perms → backtracking.
- **Communicate** aloud; state O() at each stage; test empty/one/dup/negative/overflow.
- **Gotchas:** signed overflow = UB (`long long`); off-by-one; `mid=lo+(hi-lo)/2`; `'\n'` not `endl`; recursion depth.

### 1.5 Behavioral / STAR (Ch 64)
- **STAR(L):** Situation → Task → **Action (≈50%, first person)** → Result (quantified) → Learning.
- **Story bank:** 6–8 rich stories, tagged to themes (ownership, conflict, failure, achievement, leadership, communication, mentoring, ambiguity, deadline).
- **Rules:** "we" for context, "I" for actions; quantify results; own failures + learning; ~2 min; positive, honest; rehearse aloud.
- **Company values:** Amazon = 16 LPs (2 stories each); Google = Googleyness; Meta = impact/move fast; MSFT = growth mindset.

### 1.6 Company-Specific (Ch 65)
- **Multiplier:** general skills × company plan.
- **Deep C++ tier:** Bloomberg, HFT, NVIDIA, Qualcomm, Intel, AMD, VMware, Cisco.
- **DSA+design tier:** Google, Meta, Amazon, Uber, LinkedIn, Adobe, Oracle, Microsoft.
- **Signatures:** Amazon LPs+Bar Raiser; Google committee+algo; Meta 2 problems/45 min; Apple team-specific; Bloomberg C++ internals; NVIDIA CUDA/perf; Qualcomm/Intel/Samsung embedded/OS.
- **Service vs product vs startup;** confirm level & comp (levels.fyi); negotiate with data + competing offers.

---

## 2. One-Screen Cheat Sheet

```text
WEEK 8 MASTER CHEAT SHEET
────────────────────────────────────────────────────────────────
LLD:  Clarify→Reqs→Entities→Relations→API→Diagram→DeepDive→Tradeoffs
  ─assoc(raw*) ◇aggr(shared) ◆comp(value/unique) △inherit(is-a)
  own=unique share=shared observe=raw* cycle=weak
  virtual dtor + override + interfaces(DIP) + SRP + optional
PATTERNS:
  Creational: Singleton Factory AbstractFactory Builder Prototype
  Structural: Adapter Bridge Composite Decorator Facade Flyweight Proxy
  Behavioral: Strategy Observer Command State Template Iterator CoR Visitor
  Concurrency: safe-Singleton ProducerConsumer ThreadPool Monitor
               ActiveObject Future/Promise RW-lock(shared_mutex)
CACHE: hitRate; LRU=list+hashmap O(1); write through/back/around;
  invalidate TTL/version/cache-aside; stampede/penetration/hotkey
SCALE: stateless+horizontal; LB; replicate(reads); shard(writes);
  consistent hashing (K/N move, vnodes); CAP: partition⇒C or A
API: nouns; GET/POST/PUT/PATCH/DELETE; 2xx/4xx/5xx; idempotency;
  cursor pages; /v1; 429+Retry-After; REST/gRPC/GraphQL
CODING (UEBOPCT): Understand Examples Brute Optimize Plan Code Test
  size oracle picks target O(); patterns table; long long; test edges
STAR(L): Situation Task ACTION(50%,"I") Result(quantified) Learning
  6-8 story bank; own failures; map to company values
COMPANY: research role/rounds/values; confirm level/comp;
  Amazon=LPs; Bloomberg/NVIDIA/Qualcomm=C++/systems deep;
  Google/Meta=algo; service/product/startup adapt; negotiate
────────────────────────────────────────────────────────────────
```

---

## 3. Flash Cards

Q/A pairs — cover the answer, recall, flip.

1. **Q:** Composition vs aggregation? **A:** Composition = owns, part dies with whole (value/`unique_ptr`); aggregation = has, shared, part outlives whole (`shared_ptr`).
2. **Q:** How to break a parent↔child ownership cycle? **A:** `weak_ptr` for the back-reference.
3. **Q:** Thread-safe Singleton in C++? **A:** Meyers — function-local `static` (C++11 magic statics) or `std::call_once`.
4. **Q:** Strategy vs State? **A:** Strategy = client picks algorithm; State = object transitions between states and changes its own behavior.
5. **Q:** Decorator's benefit over subclassing? **A:** Compose behaviors at runtime; avoids subclass explosion for combinations.
6. **Q:** LRU data structure? **A:** hashmap(key→list iterator) + doubly linked list; `get`/`put` O(1) via `splice`.
7. **Q:** LRU vs LFU? **A:** LRU evicts least-recently used (recency); LFU evicts least-frequently used (keeps perennial hot items).
8. **Q:** Write-through vs write-back? **A:** through = write cache+DB sync (consistent); back = write cache now, DB later (fast, lossy).
9. **Q:** Why consistent hashing? **A:** `mod N` remaps ~all keys on membership change; ring moves only ≈K/N; vnodes balance load.
10. **Q:** CAP under partition? **A:** Choose Consistency or Availability; most web systems pick AP + eventual consistency.
11. **Q:** Idempotent HTTP verbs? **A:** GET, PUT, DELETE (and HEAD); POST is not (use idempotency keys).
12. **Q:** 429 means? **A:** Too Many Requests — return with `Retry-After`.
13. **Q:** REST vs gRPC vs GraphQL? **A:** REST edge/cacheable; gRPC internal binary/HTTP2; GraphQL client field selection.
14. **Q:** 7 coding phases? **A:** Understand, Examples, Brute force, Optimize, Plan, Code, Test (UEBOPCT).
15. **Q:** n ≤ 20 hints at? **A:** exponential/backtracking/bitmask DP.
16. **Q:** "Find pair summing to target" (unsorted) pattern? **A:** hash map (one pass, O(n)).
17. **Q:** Contiguous subarray constraint pattern? **A:** sliding window (O(n), each element in/out once).
18. **Q:** Overflow-safe integer type in C++? **A:** `long long`; signed overflow is UB.
19. **Q:** STAR stands for? **A:** Situation, Task, Action, Result (+Learning).
20. **Q:** How much of a STAR answer is Action? **A:** ~50%, in first person ("I...").
21. **Q:** Best "failure" answer ending? **A:** the fix + the learning; own it fully.
22. **Q:** Amazon's behavioral framework? **A:** 16 Leadership Principles (prepare 2 STAR stories each).
23. **Q:** Which companies grill C++ internals? **A:** Bloomberg, HFT, NVIDIA, Qualcomm, Intel, AMD, VMware.
24. **Q:** SDE-II ≈ at Google/Meta/Amazon? **A:** L4 / E4 / L5.
25. **Q:** SOLID? **A:** SRP, OCP, LSP, ISP, DIP.
26. **Q:** DIP in one line? **A:** Depend on abstractions (interfaces), not concretions.
27. **Q:** Producer–Consumer primitives? **A:** mutex + two condition variables (notFull, notEmpty) on a bounded buffer.
28. **Q:** `shared_mutex` allows? **A:** many readers OR one writer.
29. **Q:** Token bucket rate limiter idea? **A:** refill tokens over time; allow if ≥1 token, consume one.
30. **Q:** Facade vs Adapter? **A:** Facade simplifies a subsystem's API; Adapter converts one interface to another.

---

## 4. Common Mistakes (All Chapters)

**LLD:** god classes (SRP); confusing composition/aggregation; missing virtual dtor; enum+switch everywhere (OCP); leaking internals in API; premature concurrency; sentinel returns instead of `optional`.

**Patterns:** Singleton overuse (global state, untestable); missing virtual dtor; dangling observers; `std::function` cost in hot loops; hand-rolled double-checked locking; State pattern faked with a giant switch; pattern soup / YAGNI; thread pool dtor not joining.

**Caching/Scale:** unbounded cache (OOM); ignoring invalidation (stale data); `hash % N` sharding; stateful services; thundering herd on hot-key expiry; verbs in REST URLs; non-idempotent retries; no pagination; breaking changes without versioning.

**Coding:** coding before understanding; not clarifying constraints; skipping brute force; silent coding; no edge cases; off-by-one & integer overflow; `std::endl` in loops; ignoring hints; poor time management; not testing.

**Behavioral:** no structure; all "we"; no metrics; too long/short; fake failures/weaknesses; blaming; trashing employers; hypotheticals instead of real stories; not listening; robotic script; no reflection.

**Company:** one-size-fits-all prep; wrong C++ depth; no "why us"; ignoring level; under-preparing Amazon LPs; not researching the team; no mocks; accepting first offer; burnout; stale info.

---

## 5. Top 50 Interview Questions (with Brief Answers)

**Design / LLD (1–12)**
1. **Design a parking lot.** → Entities: Lot◆Floor◆Spot, Vehicle hierarchy, Ticket, FeeStrategy; `park→optional<Ticket>`, `unpark→fee`; concurrency via lock/atomic reservation; free-lists for O(1) at scale.
2. **Design an elevator system.** → Cars + Controller; SCAN algorithm (serve stops in current direction then reverse); pluggable dispatch (nearest/least-busy) via interface.
3. **Design a rate limiter.** → Token bucket per client in a map; refill over time; thread-safe via sharded mutex; alt: sliding window.
4. **Composition vs inheritance — when each?** → Composition (has-a) by default; inheritance only for true "is-a" with substitutability (LSP).
5. **How do you model ownership in C++ LLD?** → `unique_ptr` (owns), `shared_ptr` (shares), raw ptr/ref (observes), `weak_ptr` (cycles).
6. **What are the four UML relationships?** → association, aggregation, composition, inheritance.
7. **Design a vending machine.** → State pattern (Idle/HasMoney/Dispensing); product inventory; coin handling.
8. **Design a library management system.** → Book, Member, Loan, Catalog; borrow/return with due-date fees.
9. **How do you make an LLD extensible?** → Program to interfaces (DIP), OCP (add subtype/strategy without editing), SRP.
10. **Enum vs polymorphism for types?** → Enum for pure data tags; polymorphism when subtypes have different behavior.
11. **Design an order book.** → price→PriceLevel (FIFO queue of orders); add/cancel O(log n)/O(1); match by crossing best bid/ask.
12. **Why virtual destructor on a base?** → Deleting a derived via base pointer without it is UB (only base part destroyed).

**Patterns (13–24)**
13. **Name the GoF categories.** → Creational, Structural, Behavioral.
14. **When Strategy?** → Interchangeable algorithms swapped at runtime; realizes OCP.
15. **When Observer?** → One subject notifies many observers on state change (pub/sub, events).
16. **Thread-safe Singleton?** → Meyers static / `call_once`.
17. **Decorator vs inheritance?** → Decorator composes responsibilities at runtime; avoids combinatorial subclasses.
18. **Factory Method vs Abstract Factory?** → Method = one product via subclass hook; Abstract = families of related products.
19. **What is a Command?** → Request as an object (undo/redo, queuing); `std::function` in modern C++.
20. **Adapter vs Facade?** → Adapter converts an interface; Facade simplifies a subsystem.
21. **Producer–Consumer implementation?** → Bounded buffer, mutex + notFull/notEmpty condition variables.
22. **Thread Pool — why?** → Reuse worker threads; avoid per-task thread creation cost.
23. **Is Singleton an anti-pattern?** → Often overused; global state hurts testability; prefer DI.
24. **CRTP / static polymorphism — why in patterns?** → Devirtualize hot paths; keep flexibility without vtable cost.

**Caching/Scale/API (25–37)**
25. **How does an LRU cache work?** → hashmap + doubly linked list; move-to-front on access; evict tail; O(1).
26. **LRU vs LFU?** → recency vs frequency (see flashcard 7).
27. **Cache write policies?** → through/back/around.
28. **How to keep cache consistent with DB?** → cache-aside + TTL (eventual), explicit invalidation on writes, versioned keys.
29. **What is cache stampede and the fix?** → Many misses on a hot key expiring; fix with single-flight, jittered TTL, locks.
30. **Vertical vs horizontal scaling?** → bigger machine vs more machines (needs stateless).
31. **What is consistent hashing?** → Ring; key→first node clockwise; adding a node moves ≈K/N keys; vnodes balance.
32. **Explain CAP.** → Under partition choose C or A; often AP + eventual consistency.
33. **Sharding vs replication?** → Sharding splits data (scales writes/storage); replication copies data (scales reads, fault tolerance).
34. **REST best practices?** → nouns, correct verbs/status codes, idempotency, pagination, versioning, rate limiting, structured errors.
35. **Idempotency — why and how for POST?** → Safe retries; client sends idempotency key, server dedups.
36. **REST vs gRPC?** → REST/JSON at the edge (cacheable, browser); gRPC/protobuf internal (fast, typed, streaming).
37. **Back-of-envelope: 1B events/day QPS?** → 1e9 / 86400 ≈ ~11.6k QPS average (peaks higher).

**Coding methodology (38–43)**
38. **Walk me through solving a coding problem.** → UEBOPCT: understand/clarify → examples/edges → brute force + O() → optimize via pattern → plan → code → test.
39. **How do constraints guide approach?** → size oracle picks target complexity (n≤20 exp, ≤1e6 n log n, ≤1e9 log n).
40. **Why write brute force first?** → Correct baseline, partial credit, prevents freezing.
41. **How do you avoid overflow in C++?** → Use `long long` for sums/products; signed overflow is UB.
42. **What edge cases do you always check?** → empty, one element, duplicates, negatives, overflow, sorted/reverse, cycles.
43. **How do you get unstuck?** → simplify, brute force, try patterns, change data structure, work backwards, verbalize.

**Behavioral (44–50)**
44. **Tell me about a failure.** → Real high-stakes failure, own it, show fix + safeguard + learning (STAR-L).
45. **A conflict with a coworker.** → Understand their view, bring data/prototype, propose compromise, preserve relationship.
46. **Greatest weakness.** → Real, non-fatal weakness + concrete improvement steps + result.
47. **A time you led without authority.** → Data + quick win → rally volunteers → measurable impact.
48. **Disagree with your manager.** → Respectful, data-backed disagreement; disagree-and-commit once decided.
49. **Proudest achievement.** → Quantified impact story; ~50% your actions.
50. **Why do you want to work here?** → Specific products/tech/team tied to your goals (not generic praise).

---

## 6. Top Coding / Design Questions

Drill these; they recur across the target companies (solutions/approaches in Ch 60–63).

**Coding (apply UEBOPCT, state complexity, test edges):**
1. Two Sum (hash, O(n)).
2. Best Time to Buy/Sell Stock (one pass).
3. Maximum Subarray — Kadane's (DP, handle all-negative).
4. Contains Duplicate (hash set).
5. Valid Anagram (count/sort).
6. Group Anagrams (hash by sorted key).
7. Product of Array Except Self (prefix/suffix, no division).
8. Longest Substring Without Repeating Characters (sliding window).
9. Minimum Size Subarray Sum (sliding window).
10. Merge Intervals (sort + sweep).
11. Move Zeroes (two pointers, in-place).
12. Binary Search / rotated sorted array search.
13. Trapping Rain Water (two pointers, O(n)).
14. LRU Cache (design + code, O(1)).
15. Number of Islands (BFS/DFS).
16. Course Schedule (topological sort / cycle detection).
17. Kth Largest Element (heap / quickselect).
18. Word Ladder (BFS on implicit graph).
19. Median of Two Sorted Arrays (binary search on partition).
20. Serialize/Deserialize Binary Tree (traversal design).

**Design/LLD:**
1. Parking lot. 2. Elevator. 3. Rate limiter. 4. LRU/LFU cache. 5. Vending machine. 6. Library system. 7. Movie-ticket booking (seat locking). 8. Splitwise expense sharing. 9. URL shortener (with caching + sharding). 10. Chess/board-game object model. 11. Notification system (Observer/Strategy). 12. Logger with pluggable sinks (interfaces/DIP).

---

## 7. Full Mock Loop for Week 8

Simulate a real onsite. Total ≈ 2 hours. Do it timed, out loud, ideally with a peer.

### 7.1 Round 1 — Coding (45 min)
- **Problem A (warm-up, ~15 min):** *Two Sum* variant — return indices; then follow-up: "what if the array is sorted?" (two pointers, O(1) space).
- **Problem B (main, ~30 min):** *Longest Substring Without Repeating Characters.*
  - Apply **UEBOPCT**: clarify (charset? case?), examples/edges (empty, all same), brute O(n²), optimize to sliding window O(n) with a last-index map, plan, code (compilable C++), test on `"abcabcbb"→3`, `"bbbbb"→1`, `""→0`.
  - **Score yourself:** clarified? brute stated? optimal + complexity? clean code? tested edges? talked throughout?

### 7.2 Round 2 — Low-Level Design (45 min)
- **Prompt:** *Design a parking lot* (Ch 60).
  - Clarify (floors/types/payment/concurrency), list requirements, entities + relationships (draw the ASCII diagram), API (`park`/`unpark`), pick a `FeeStrategy` (Strategy pattern), write core classes.
  - **Deep dive** when prompted: "make it thread-safe" → mutex or atomic spot reservation; "scale to 10k spots" → per-type free lists (O(1)).
  - **Score yourself:** clean responsibilities (SRP)? correct ownership (composition vs association)? extensible (new vehicle/fee)? handled concurrency + trade-offs?

### 7.3 Round 3 — Behavioral (30 min)
Answer 4 prompts, ~2 min each, STAR(L), first person, quantified:
1. "Tell me about a time you took **ownership** of something outside your role."
2. "Tell me about a **conflict** and how you resolved it."
3. "Tell me about a **failure** and what you learned."
4. "Tell me about your proudest **achievement**."
- If targeting Amazon, **map each to a Leadership Principle** and lead with it.
- **Score yourself:** clear arc? Action ≈50% and "I"? quantified result? learning? ~2 min? honest/positive?

### 7.4 Debrief (10 min)
- Rate each round Strong Hire / Hire / Lean / No.
- Note the **one biggest weakness** in each round and one concrete fix.
- Repeat weekly with new problems (Ch 63 §6 list) and new LLD prompts (parking lot → elevator → booking system).

### 7.5 Mock Loop Scorecard (template)

```text
ROUND        SIGNAL        TOP STRENGTH            TOP FIX
Coding       [ Hire ]      optimal + tests         talk more during silence
LLD          [ Lean ]      clean classes           discuss concurrency earlier
Behavioral   [ Hire ]      quantified results       tighten Situation (too long)
Overall      [ Hire ]      ─                        add metrics to every story
```

---

## 8. Final Checklist

```text
NIGHT BEFORE
[ ] Skim this revision sheet + each chapter's §20 cheat sheet
[ ] Re-read your STAR story bank aloud once (6-8 stories)
[ ] Re-map stories to the specific company's values (Amazon LPs etc.)
[ ] Prepare "why us" + questions to ask
[ ] Confirm logistics (IDE/env, ID, quiet space, A/V for virtual), sleep

MORNING OF
[ ] Warm up with ONE easy coding problem
[ ] Review the pattern-trigger table + size oracle (Ch 63)
[ ] Review UML relationships + LLD process (Ch 60)
[ ] Hydrate, arrive early / test A/V, breathe

DURING
[ ] Coding: UEBOPCT, think aloud, state O(), test edges
[ ] LLD: clarify first, ownership explicit, discuss trade-offs
[ ] Behavioral: STAR(L), "I", quantify, ~2 min, pause for follow-ups
[ ] Ask thoughtful questions; be positive

AFTER
[ ] Send thank-you; jot notes; if rejected, request feedback & plan reapply (6-12 mo)
```

---

*End of Week 8. Next: the appendices (500 questions, 300 coding problems, topic banks, cheat sheets, timelines, last-week/last-day plan) for final drilling.*
