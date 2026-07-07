# Appendix F — Last-Week / Last-Day Revision & Interview Checklist

> **The condensation appendix.** This is your final approach — the last seven days, the day before, and the morning of. It assumes the work is already done. Nothing here is new material; it is a map for turning knowledge you already have into performance you can rely on under pressure.

## Table of Contents

1. [How to Use This Plan](#1-how-to-use-this-plan)
2. [The Last-Week Revision Plan (Day by Day)](#2-the-last-week-revision-plan-day-by-day)
3. [The Last-Day (Day-Before) Revision Plan](#3-the-last-day-day-before-revision-plan)
4. [Morning-of Interview Checklist](#4-morning-of-interview-checklist)
5. [Common Mistakes To Avoid (Right Before / During the Interview)](#5-common-mistakes-to-avoid-right-before--during-the-interview)
6. [Quick Revision Guide — One-Page Mental Model of the Whole Book](#6-quick-revision-guide--one-page-mental-model-of-the-whole-book)

---

## 1. How to Use This Plan

This appendix is **not for learning** — it is for *consolidating*. If a topic here is unfamiliar, do **not** try to learn it now; note it, skip it, and lean on your strengths. The single biggest mistake in the last week is trading confidence you have for depth you can't finish acquiring.

- [ ] You have already worked through Weeks 1–8 at least once. This is a re-index of that knowledge, not a substitute.
- [ ] Treat each day as **active recall + light drills**, not passive re-reading. Close the book and explain the concept aloud first; then check.
- [ ] Every review item points back to a chapter or appendix. Use those as the *source of truth*; this plan is the *itinerary*.
- [ ] Protect your sleep and your calm. In the last week, a rested brain that recalls 80% of the material beats an exhausted one that "knows" 95% but blanks.
- [ ] Keep a running **"one-liner sheet"** — a single page of the facts you keep forgetting (e.g., "`vector` invalidates all iterators on reallocation"). This becomes your Day-1 and morning-of skim (see §3 and §6).
- [ ] Time-boxes are targets, not contracts. If you're deep in productive practice, don't stop mechanically; if you're spiraling on one hard topic, *do* stop.

> **Mindset:** interviews reward clear communication and structured problem-solving at least as much as raw knowledge. This week you are polishing *how you think out loud*, not just *what you know*.

---

## 2. The Last-Week Revision Plan (Day by Day)

The week moves from **foundations → advanced language → systems → problem-solving → design/behavioral**, mirroring the book's own arc so each day builds on the last. Total ~2.5–3.5 focused hours/day; scale down if you're working full-time.

### Week-at-a-Glance

| Day | Focus Theme | Book Coverage | Core Drill | Time-box |
|:---:|-------------|---------------|------------|:--------:|
| **7** | Language Foundations & OOP | Weeks 1–2; App D §Language | Explain vtable + Rule of 5 aloud | ~3 h |
| **6** | Memory & Smart Pointers | Week 3; App D §Memory | Implement `unique_ptr` skeleton | ~3 h |
| **5** | STL & Complexity | Week 4; App D §Complexity | 3 problems, state Big-O each | ~3 h |
| **4** | Templates & Modern C++ | Week 5; App D §Modern | Write a variadic + concept | ~2.5 h |
| **3** | Concurrency, OS & Networking | Week 6; App C §MT | Producer/consumer with `condition_variable` | ~3 h |
| **2** | DSA Patterns | Week 7; App B, App D §Patterns | 4–5 timed problems across patterns | ~3.5 h |
| **1** | System Design + Behavioral + Light Review | Week 8; App C §SysDesign/Behavioral | 1 design walkthrough + 3 STAR stories | ~2.5 h |

---

### Day 7 (7 days out) — Language Foundations & OOP

**Focus:** Reset the foundation. These are the questions that open almost every interview and the ones you're most embarrassed to fumble.

**Review checklist** *(Weeks 1–2; Appendix A §1–2; Appendix D language cheat sheet)*
- [ ] Compilation model: preprocess → compile → assemble → link; translation units, ODR, `inline`.
- [ ] Declaration vs definition; `extern`, internal vs external linkage, anonymous namespaces.
- [ ] `const` / `constexpr` / `consteval`; top-level vs low-level `const`; `const` member functions & `mutable`.
- [ ] References vs pointers; lvalue vs rvalue references; reference lifetime and dangling.
- [ ] OOP: encapsulation/inheritance/polymorphism; **virtual dispatch & vtables**; `override`, `final`.
- [ ] **Rule of 0 / 3 / 5**; why a virtual destructor; slicing; `= default` / `= delete`.
- [ ] Construction/destruction order (bases → members → derived; reverse for destruction); RAII.

**Hands-on drills**
- [ ] From memory, draw the object layout + vtable for a base and a derived class with one virtual method. Verify against Week 2.
- [ ] Write a class demonstrating the Rule of 5; then delete the copy ops and explain when you'd do that.

**Time-box:** ~3 h (90 min recall + review, 60 min drills, 30 min buffer/one-liner sheet).

---

### Day 6 (6 days out) — Memory & Smart Pointers

**Focus:** The topic that separates C++ candidates from everyone else. Own the mental model of the stack, the heap, and ownership.

**Review checklist** *(Week 3; Appendix A §3–4; Appendix D memory cheat sheet)*
- [ ] Stack vs heap vs static/global; object lifetime & storage duration.
- [ ] `new`/`delete` vs `new[]`/`delete[]`; placement `new`; why raw `new`/`delete` are rare in modern code.
- [ ] **`unique_ptr`** (move-only, zero overhead), **`shared_ptr`** (control block, atomic refcount), **`weak_ptr`** (breaks cycles).
- [ ] `make_unique` / `make_shared` and *why* (exception safety, single allocation).
- [ ] Dangling pointers, double-free, use-after-free, leaks; how RAII prevents each.
- [ ] Shallow vs deep copy; move semantics as an ownership transfer.
- [ ] Custom deleters; `shared_ptr` aliasing constructor (nice-to-have).

**Hands-on drills**
- [ ] Implement a minimal `unique_ptr<T>`: constructor, destructor, move ctor/assign, deleted copy, `operator*`/`->`, `release`/`reset`. This one drill answers a dozen questions.
- [ ] Sketch a `shared_ptr` cycle (two nodes) and fix it with `weak_ptr`; explain the refcount at each step.

**Time-box:** ~3 h.

---

### Day 5 (5 days out) — STL & Complexity

**Focus:** Fluency. In coding rounds you should reach for the right container/algorithm without thinking, and state its complexity reflexively.

**Review checklist** *(Week 4; Appendix A §5; Appendix D complexity cheat sheet)*
- [ ] Container selection: `vector`, `deque`, `list`, `map`/`set` (RB-tree, ordered), `unordered_map`/`unordered_set` (hash), `array`, `stack`/`queue`/`priority_queue`.
- [ ] **Iterator invalidation rules** per container — the classic gotcha.
- [ ] Complexity of every common operation (see the decision table in §6).
- [ ] Core algorithms: `sort`, `stable_sort`, `find`, `lower_bound`/`upper_bound`, `accumulate`, `transform`, `partition`, `nth_element`, `unique`, the erase–remove idiom.
- [ ] `emplace_back` vs `push_back`; reserve to avoid reallocation.
- [ ] Custom comparators & hashers; heterogeneous lookup (C++14+).
- [ ] String handling: `string`, `string_view` (and its lifetime hazard).

**Hands-on drills**
- [ ] Solve 3 problems, each forcing a different container (`unordered_map` frequency count, `priority_queue` top-K, `set` for ordered ranges). State Big-O time **and** space before coding.
- [ ] Write the erase–remove idiom and `lower_bound`-based insertion from memory.

**Time-box:** ~3 h.

---

### Day 4 (4 days out) — Templates & Modern C++

**Focus:** The "senior signal." You won't be asked to write a metaprogramming library, but you must speak the language of generic, modern C++ confidently.

**Review checklist** *(Week 5; Appendix A §6–7; Appendix D modern cheat sheet)*
- [ ] Function & class templates; template argument deduction; CTAD.
- [ ] Variadic templates & fold expressions; perfect forwarding (`T&&` + `std::forward`); reference collapsing.
- [ ] `auto`, `decltype`, trailing return types; structured bindings.
- [ ] **Concepts** & `requires` (C++20); SFINAE and `enable_if` as the prior-art you can name.
- [ ] Lambdas: captures (value/ref/`this`/init-capture), `mutable`, generic lambdas, `constexpr` lambdas.
- [ ] `std::optional`, `std::variant`, `std::any`, `std::tuple`; `std::move` vs `std::forward`.
- [ ] Move semantics recap: value categories, when moves happen, `noexcept` moves and why they matter for `vector` growth.
- [ ] Ranges (C++20) at a high level; `constexpr`/`consteval`/`if constexpr`.

**Hands-on drills**
- [ ] Write a variadic `print(...)` using a fold expression; then constrain it with a `concept`.
- [ ] Implement a perfect-forwarding factory `make<T>(Args&&...)` and explain each `&&`/`forward`.

**Time-box:** ~2.5 h.

---

### Day 3 (3 days out) — Concurrency, OS & Networking

**Focus:** The systems layer. Interviewers probe whether you can reason about shared state and the machine under your program.

**Review checklist** *(Week 6; Appendix A §8–10; Appendix C multithreading bank)*
- [ ] `std::thread`, `jthread`, `join`/`detach`; `std::async`/`future`/`promise`/`packaged_task`.
- [ ] `mutex`, `lock_guard`, `unique_lock`, `scoped_lock`; `condition_variable` (and the predicate/spurious-wakeup rule).
- [ ] **Data races vs race conditions**; deadlock (four Coffman conditions) & avoidance (lock ordering).
- [ ] `atomic`, memory ordering at a nameable level (`relaxed` / `acquire`-`release` / `seq_cst`); `std::memory_order` intuition.
- [ ] `thread_local`; false sharing; the C++ memory model in one sentence.
- [ ] OS: process vs thread; virtual memory & paging; context switch; scheduling; syscalls; user vs kernel mode.
- [ ] Networking: TCP vs UDP; 3-way handshake; the OSI/TCP-IP layers; sockets; HTTP basics; blocking vs non-blocking I/O, `epoll`/`select`.

**Hands-on drills**
- [ ] Write a bounded producer/consumer queue with `mutex` + `condition_variable` (predicate form). This is the single most-asked concurrency problem.
- [ ] Verbally trace a two-lock deadlock, then fix it by consistent lock ordering (or `std::scoped_lock`).

**Time-box:** ~3 h.

---

### Day 2 (2 days out) — DSA Patterns

**Focus:** Pattern recognition under time pressure. You're not memorizing solutions — you're rehearsing the *reflex* that maps a problem to a pattern in the first 90 seconds.

**Review checklist** *(Week 7; Appendix B coding problems; Appendix D patterns cheat sheet)*
- [ ] Two pointers, sliding window, fast/slow pointers.
- [ ] Binary search (and "search on the answer"); prefix sums.
- [ ] Hashing for O(1) lookup; frequency maps.
- [ ] BFS/DFS on graphs & trees; topological sort; union-find.
- [ ] Recursion → backtracking → **DP** (memoization vs tabulation; identify the state).
- [ ] Heaps for top-K / streaming median; monotonic stack/queue.
- [ ] Intervals (sort + sweep); greedy vs DP recognition.

**Hands-on drills**
- [ ] 4–5 **timed** problems (25–35 min each) spanning different patterns; simulate the room: talk aloud, clarify, state complexity, dry-run on an example, then code.
- [ ] For any you miss, write a one-line "trigger → pattern" note on your one-liner sheet (e.g., "contiguous subarray + constraint → sliding window").

**Time-box:** ~3.5 h (this is your heaviest day).

---

### Day 1 (day before) — System Design + Behavioral + Light Review

> Keep this day **light and confidence-building.** See §3 for the full day-before protocol; the review content below is the substance.

**Focus:** Round out the non-coding rounds and taper. No new hard topics.

**Review checklist** *(Week 8; Appendix C system-design & behavioral banks)*
- [ ] LLD/OOD: SOLID, common design patterns (Factory, Strategy, Observer, Singleton pitfalls, RAII-as-pattern), UML-in-your-head.
- [ ] HLD framework: **requirements → estimates → API → data model → high-level diagram → deep dive → bottlenecks/trade-offs**.
- [ ] Scaling vocabulary: load balancing, caching, sharding, replication, CAP, consistency models, queues.
- [ ] Behavioral: prepare/refresh **6–8 STAR stories** covering conflict, failure, leadership, ambiguity, impact.
- [ ] Skim your one-liner sheet and the §6 mental model.

**Hands-on drills (light)**
- [ ] One 30-minute design walkthrough aloud (e.g., "design a URL shortener" or "a rate limiter") using the framework — no deep dive marathon.
- [ ] Recite 3 STAR stories out loud; check each has a metric and a clear "I" contribution.

**Time-box:** ~2.5 h, finished early. Then stop and follow §3.

---

## 3. The Last-Day (Day-Before) Revision Plan

The day before is about **arriving calm, rested, and primed** — not cramming. Your recall the next morning depends more on sleep and a settled nervous system than on the last three facts you jam in tonight.

### The rule of the day-before

> **Review, don't learn. Skim, don't dig. Rest, don't grind.**

**Do**
- [ ] A single **high-yield 2-hour skim** (ordered list below) — no more.
- [ ] Read your **one-liner sheet** once, slowly.
- [ ] Solve **one easy problem** you know you can finish, to end on a win (do not attempt a hard one).
- [ ] Do all logistics prep (below) so tomorrow has zero surprises.
- [ ] Get **7–9 hours of sleep**; stop screens ~1 hour before bed.

**Do NOT**
- [ ] ❌ Learn a new hard topic (advanced templates, lock-free algorithms, a new DP class).
- [ ] ❌ Attempt a brand-new "hard" problem — a late failure poisons confidence.
- [ ] ❌ Marathon-study past your normal bedtime.
- [ ] ❌ Compare notes with others / doom-scroll interview horror stories.
- [ ] ❌ Consume heavy caffeine/alcohol or eat something unusual.

### High-yield 2-hour skim (in this order)

1. **Appendix D — Complexity cheat sheet** (10 min): container ops + sorting/searching Big-O. Highest ROI facts in the book.
2. **Appendix D — Memory / smart-pointer cheat sheet** (15 min): ownership, Rule of 5, `unique`/`shared`/`weak`.
3. **Appendix D — Language & Modern C++ cheat sheet** (20 min): `const`/`constexpr`, references, move/forward, lambdas.
4. **§6 One-Page Mental Model** below (15 min): the whole book on one screen.
5. **DSA patterns cheat sheet** (20 min): the "trigger → pattern" table only.
6. **Your one-liner sheet** (15 min): your personal weak spots.
7. **Behavioral: your STAR story list** (15 min): titles + the one metric in each. Don't rewrite them.
8. **One easy warm-up problem** (10 min): finish it, close the laptop, done.

### Logistics prep — do this tonight

**Virtual interview**
- [ ] Test the coding platform (CoderPad / HackerRank / CodeSignal / Google Docs) — know its shortcuts and whether it runs code.
- [ ] Test **camera, mic, speakers/headphones**; charge/plug in the laptop.
- [ ] Confirm the **meeting link, time, and time zone**; add a 15-min-before reminder.
- [ ] Verify **internet** (and have a phone-hotspot backup); close bandwidth hogs.
- [ ] Prepare a **quiet, well-lit room**; tell housemates; silence phone notifications.
- [ ] Have paper + pen, water, and a spare `.cpp` scratch file / local compiler ready.

**Onsite interview**
- [ ] Confirm **address, building, floor, contact name**; plan the route and a buffer to **arrive 15 min early**.
- [ ] Prepare **ID / any required documents**; check parking/transit.
- [ ] Lay out clothes; pack water and a light snack.

**Both**
- [ ] Set two alarms.
- [ ] Put the §6 mental model and your one-liner sheet somewhere you'll glance at them in the morning.
- [ ] Write down 2–3 **questions to ask the interviewer** (shows engagement).

---

## 4. Morning-of Interview Checklist

Small, mechanical wins that stack into a calm, sharp state. Front-load everything so the hour before is quiet.

**Body & mind**
- [ ] Woke with enough buffer; did **not** hit snooze into a rush.
- [ ] Ate a normal, familiar breakfast — not too heavy, nothing experimental.
- [ ] Hydrated; a normal amount of coffee/tea (not extra).
- [ ] 5–10 min of light movement or breathing to burn off adrenaline.
- [ ] Used the bathroom right before; water within reach for the session.

**Environment & tech (virtual)**
- [ ] Laptop **plugged in / fully charged**; charger nearby.
- [ ] Internet checked; hotspot backup ready; bandwidth hogs closed.
- [ ] **Camera** framed, **mic** and **audio** tested (a 30-sec self-check call).
- [ ] Coding platform / IDE open and logged in; local compiler ready as backup.
- [ ] Room quiet, well-lit, tidy background; phone silenced; "do not disturb" on.
- [ ] Meeting link open, joined a few minutes early.

**Environment & logistics (onsite)**
- [ ] Left with a buffer to **arrive ~15 min early**; route/parking confirmed.
- [ ] ID and any documents in hand; phone charged.

**Materials**
- [ ] Paper + pen for scratch work / diagrams.
- [ ] §6 **one-page mental model** and one-liner sheet glanced at once — then set aside.
- [ ] Your list of questions for the interviewer.
- [ ] Resume copy handy (for behavioral references).

**Warm-up (the secret weapon)**
- [ ] Solve **one easy problem** (10–15 min) to get your hands and voice moving before the real thing. Do not start anything you might not finish.
- [ ] Say one clarifying question and one complexity statement aloud, to prime the habit.
- [ ] Positive, specific self-talk: *"I clarify, I think out loud, I test my code."*

---

## 5. Common Mistakes To Avoid (Right Before / During the Interview)

### Right Before

| Mistake | Why it hurts | Do this instead |
|---------|--------------|-----------------|
| Cramming new hard material in the last hour | Displaces recall of what you know; spikes anxiety | Skim only high-yield cheat sheets (§3) |
| Attempting a hard problem you might fail | A late loss tanks confidence going in | Warm up on **one easy** problem you'll finish |
| Skipping the tech check | Fumbling camera/mic burns your first minutes and composure | Full env check done the night before **and** morning-of (§4) |
| Too much caffeine / no food | Jitters, crash, or hunger fog mid-interview | Normal breakfast, normal caffeine, water nearby |
| Arriving/joining at the exact minute | Any hiccup makes you late and rattled | Be ready **10–15 min early** |

### During the Interview

| Mistake | Why it hurts | Do this instead |
|---------|--------------|-----------------|
| Jumping to code without clarifying | You solve the wrong problem; miss constraints | Restate the problem; ask about inputs, ranges, edge cases **before** coding |
| Not asking about constraints | You pick the wrong complexity target | Ask: size of `n`? value ranges? sorted? duplicates? memory limits? |
| Solving silently | Interviewer can't follow or help; reads as weak communication | **Narrate**: your approach, trade-offs, and why — think out loud |
| Not stating complexity | Signals you don't reason about efficiency | State **time & space Big-O** for your approach, and again after coding |
| Ignoring edge cases | Bugs on empty/one-element/overflow inputs cost you | List edge cases up front: empty, single, negatives, overflow, nulls, duplicates |
| Forgetting null / overflow handling | Classic C++ landmines; silent UB | Check pointers before deref; watch `int` overflow — use `long long`/`size_t` deliberately |
| Not testing your code | Undiscovered bugs read as carelessness | **Dry-run** on a normal case + an edge case; trace variables line by line |
| Over-optimizing too early | Wastes time; may never produce a working solution | Get a **correct brute force first**, state it, then optimize out loud |
| Poor variable names | Interviewer (and you) lose the thread; looks junior | Use intention-revealing names (`left`, `windowSum`, not `a`, `x2`) |
| Arguing with the interviewer | Reads as un-coachable; kills collaboration | Treat hints as gifts; incorporate feedback gracefully |
| Giving up when stuck | Ends the signal early | Verbalize what you know, shrink the problem, try a smaller/brute-force case |
| Not managing time | Run out before a working solution exists | Budget: ~5 clarify, ~10 plan, ~20 code, ~10 test; **get something working** |
| Not communicating trade-offs | Misses the senior signal | Compare approaches: "hash gives O(n) time for O(n) space vs sort's O(n log n) time, O(1) space" |

### Behavioral Pitfalls

| Mistake | Why it hurts | Do this instead |
|---------|--------------|-----------------|
| Rambling / no structure | Interviewer loses the point; runs out of time | Use **STAR**: Situation, Task, Action, Result |
| No clear "I" contribution | Can't assess *your* impact | Say what **you** did, not just "we" |
| Blaming others | Reads as low ownership/maturity | Own your part; frame conflict as resolution and learning |
| No metrics / vague results | Impact feels unsubstantiated | Quantify: "cut latency 40%," "unblocked a 5-person team" |
| Only positive, no growth | Looks unreflective | Have a genuine failure story with what you learned |
| Generic "tell me about yourself" | Wastes the opener | 60–90s: role → strengths → why this team, tailored |

---

## 6. Quick Revision Guide — One-Page Mental Model of the Whole Book

> The single page to glance at 5 minutes before you walk in.

### The 8 Pillars (and the one idea from each)

| Wk | Pillar | The one idea to carry in |
|:--:|--------|--------------------------|
| 1 | **Language & Build** | Code is *translation units* joined by the linker; ODR governs sharing. `const`/`constexpr` express intent. |
| 2 | **OOP & References** | Polymorphism = **virtual dispatch via vtable**; owning a base pointer ⇒ **virtual destructor**. Rule of 0/3/5. |
| 3 | **Memory & Pointers** | **RAII**: every resource owned by an object; ownership is `unique` by default, `shared` when truly shared, `weak` to break cycles. |
| 4 | **STL** | Pick the container by the *operation you do most*; know its Big-O and **iterator-invalidation** rule cold. |
| 5 | **Templates & Modern C++** | Generic + zero-overhead; **move** transfers ownership, `forward` preserves value category; constrain with **concepts**. |
| 6 | **Concurrency/OS/Net** | Protect shared mutable state (lock or `atomic`); avoid deadlock with **lock ordering**; TCP = reliable/ordered, UDP = fast/lossy. |
| 7 | **DSA** | Map problem → **pattern** in 90 s; always state time & space; correct-then-optimize. |
| 8 | **System Design & Behavioral** | Design: requirements→API→data→diagram→deep-dive→trade-offs. Behavioral: **STAR + metrics**. |

### Mnemonics
- **Rule of 0/3/5** — if you write one of {destructor, copy ctor, copy assign}, consider all; add move ctor/assign for the "5".
- **Four Coffman conditions** for deadlock — Mutual exclusion, Hold-and-wait, No preemption, Circular wait. Break any one.
- **STAR** — Situation, Task, Action, Result. **SOLID** — SRP, OCP, LSP, ISP, DIP.
- **"CV predicate"** — always wait on a `condition_variable` with a predicate (`cv.wait(lk, pred)`), never bare.
- **Clarify → Plan → Code → Test** — the four beats of every coding round.

### If You Only Remember 20 Things
- [ ] 1. A base class used polymorphically needs a **virtual destructor**.
- [ ] 2. **Rule of 0/3/5**; prefer Rule of 0 (let members manage themselves).
- [ ] 3. `unique_ptr` = sole owner, zero overhead; `shared_ptr` = ref-counted (atomic); `weak_ptr` breaks cycles.
- [ ] 4. Prefer `make_unique`/`make_shared` (exception-safe, one allocation for `shared`).
- [ ] 5. **RAII** turns "remember to free" into "the destructor does it."
- [ ] 6. `vector` reallocation **invalidates all iterators/pointers/refs**; `reserve` to avoid it.
- [ ] 7. `map`/`set` = balanced tree, **O(log n)**, ordered; `unordered_*` = hash, **O(1) avg**, unordered.
- [ ] 8. `emplace_back` constructs in place; `push_back` may copy/move.
- [ ] 9. `std::move` casts to rvalue (doesn't move); `std::forward` preserves value category in templates.
- [ ] 10. Prefer `const` and references; **pass big objects by `const&`**.
- [ ] 11. `constexpr` = compile-time capable; `const` = won't-change promise.
- [ ] 12. **Data race = UB.** Guard shared mutable state with a lock or `atomic`.
- [ ] 13. Prevent deadlock by acquiring locks in a **consistent global order** (or `std::scoped_lock`).
- [ ] 14. TCP = reliable, ordered, connection-based; UDP = fast, connectionless, lossy.
- [ ] 15. Process = own address space; thread = shared address space, own stack.
- [ ] 16. Binary search whenever data is sorted or the **answer is monotonic**.
- [ ] 17. Hash map = the default trade of **space for O(1) time**.
- [ ] 18. **Always state time & space complexity**, before and after coding.
- [ ] 19. **Clarify before coding**; **test after** (normal + edge cases).
- [ ] 20. Communicate constantly; behavioral answers use **STAR with a metric**.

### Decision Aid — Which Container?

| Need | Reach for | Why |
|------|-----------|-----|
| Fast index / cache-friendly, append at end | `vector` | O(1) amortized push_back, contiguous |
| Push/pop at both ends | `deque` | O(1) front & back |
| Key→value, **ordered** / range queries | `map` / `set` | O(log n), sorted, stable iterators |
| Key→value, fastest lookup, order irrelevant | `unordered_map` / `unordered_set` | O(1) avg |
| Always want max/min available | `priority_queue` | O(log n) push/pop, O(1) top |
| LIFO / FIFO discipline | `stack` / `queue` | intent-revealing adaptors |
| Many mid-list splices, no invalidation | `list` | O(1) splice; but poor cache locality |

### Decision Aid — Which Smart Pointer?

| Situation | Use |
|-----------|-----|
| One clear owner (the default) | `unique_ptr` |
| Genuinely shared ownership / unclear lifetime | `shared_ptr` |
| Non-owning observer of a `shared_ptr`, or cycle-breaker | `weak_ptr` |
| Just observing, no ownership, guaranteed to outlive | raw pointer / reference |

### Decision Aid — Which Cast?

| Intent | Cast |
|--------|------|
| Related types, safe up/down-cast with runtime check | `dynamic_cast` |
| Well-defined related conversions (numeric, up-cast, void*) | `static_cast` |
| Add/remove `const`/`volatile` only | `const_cast` |
| Bit reinterpretation (pointers/integers) — last resort | `reinterpret_cast` |
| **Never** in modern C++ | C-style `(T)x` |

### The Coding-Round Loop (say it, do it)
**Clarify** (inputs, ranges, edge cases) → **Plan** (approach + Big-O, out loud) → **Code** (clean names, correct-first) → **Test** (dry-run normal + edge) → **Optimize** (only if asked / time allows).

> You've done the work across 8 weeks. Today, just be the calm, clear engineer you already are. Clarify, think aloud, test. You've got this.
