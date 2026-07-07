# Chapter 65 — Company-Specific Preparation

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** N/A (strategy chapter) | **Importance:** 9/10
>
> **Section:** S17 Company-Specific Preparation | **Week:** 8 | **Prerequisites:** Ch 60–64 (LLD, patterns, systems, coding methodology, STAR)
>
> *This is a strategy chapter. The 20-section structure is preserved; "code" sections are adapted to prep checklists, per-company profiles, and tables. Nothing is left as an exercise.*

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
5. [Visual Explanation (ASCII Diagrams)](#5-visual-explanation-ascii-diagrams)
6. [Reference: The Universal Prep Checklist](#6-reference-the-universal-prep-checklist)
7. [Worked Examples (Per-Company Profiles)](#7-worked-examples-per-company-profiles)
8. [Step-by-Step Walkthroughs (Loops)](#8-step-by-step-walkthroughs-loops)
9. [Service vs Product vs Startup](#9-service-vs-product-vs-startup)
10. [Cross-Company Comparison Table](#10-cross-company-comparison-table)
11. [Compensation, Levels & Negotiation](#11-compensation-levels--negotiation)
12. [Timeline & Scheduling Considerations](#12-timeline--scheduling-considerations)
13. [Common Mistakes](#13-common-mistakes)
14. [Best Practices & Standards](#14-best-practices--standards)
15. [Interview Expectations & Real Industry Usage](#15-interview-expectations--real-industry-usage)
16. [FAQs](#16-faqs)
17. [Exercises](#17-exercises)
18. [Memory Tricks](#18-memory-tricks)
19. [Summary + Pointer-Based Recap](#19-summary--pointer-based-recap)
20. [Revision Notes + Cheat Sheet](#20-revision-notes--cheat-sheet)

---

## 1. Learning Objectives

By the end of this chapter you will be able to:

- Explain **why company-specific preparation** matters and how to research any target.
- Describe the **focus areas, question styles, and interview loops** of major employers: **Google, Meta, Amazon, Microsoft, Apple, NVIDIA, Bloomberg, Adobe, Oracle, Qualcomm, Intel, AMD, Samsung, VMware, Cisco, Uber, LinkedIn**.
- Distinguish **service-based vs product-based vs startup** interview cultures and adapt.
- Build a **per-company prep checklist** and a study plan tailored to your targets.
- Understand **leveling** (SDE-II / SE-II equivalents) and the basics of **negotiation**.
- Prioritize the right **C++ depth** (systems/embedded/HFT vs general product) per company.

---

## 2. Prerequisites

- All prior Week 8 chapters: LLD (Ch 60), patterns (Ch 61), systems (Ch 62), coding methodology (Ch 63), STAR (Ch 64).
- A solid DSA base (Week 7) and C++ depth (Weeks 1–6).
- A shortlist of **target companies** to focus your prep.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Every company runs a *different* gauntlet. Amazon obsesses over its 16 Leadership Principles; Google weights algorithmic depth and "Googleyness"; Bloomberg and HFT firms grill you on C++ internals and low-latency; NVIDIA/Qualcomm/Intel probe systems, parallelism, and hardware awareness. Preparing "generically" wastes effort and leaves you blindsided by a company's signature round. **Company-specific prep is the multiplier** that turns general competence into targeted offers.

### Analogy: playing different opponents

A tennis player scouts each opponent: one has a weak backhand, another a monster serve. You train the same fundamentals (fitness, strokes = DSA + C++), but you **tailor your game plan** to the opponent. Walking into an Amazon loop without polished Leadership-Principle stories is like facing a serve-and-volley player with no passing shot — you had the skills, but not the plan.

### Why it exists

Companies deliberately encode their culture and technical needs into their interviews. Knowing the format (how many rounds, what each tests), the **question style** (LeetCode-hard vs practical vs internals), and the **values** they screen for lets you allocate prep time efficiently and show up speaking their language.

---

## 4. Complete Explanation (Theory)

### 4.1 The four axes of company variation

1. **Algorithmic bar** — how hard/abstract the coding questions are (Google/Meta high; many service companies moderate).
2. **Systems/LLD emphasis** — HLD/LLD weight (senior product roles heavy; new-grad lighter).
3. **Language/internals depth** — C++-specific grilling (Bloomberg, HFT, NVIDIA, Qualcomm high; web-first product companies lower).
4. **Behavioral/culture weight** — Amazon (very high, LP-driven), Netflix, most companies moderate-high.

### 4.2 How to research a target company

- **Role & JD:** what stack, what team (embedded? cloud? HFT?) — dictates C++ depth needed.
- **Interview experiences:** Glassdoor, LeetCode discuss, Blind, levels.fyi for format and recent questions.
- **Values/principles:** the company's public leadership/culture docs (map STAR stories to them, Ch 64).
- **Recent tech:** their engineering blog, open-source, recent launches — fuels "why us" and thoughtful questions.
- **Levels:** map the role to the industry SDE-II band (see §11).

### 4.3 Interview loop anatomy (typical FAANG-style)

```text
1. Recruiter screen        (fit, logistics, sometimes 1 easy question)
2. Online assessment (OA)  (1–2 coding problems, timed) — common at Amazon/others
3. Phone/tech screen       (1 coding problem, 45 min)
4. Onsite "loop" (4–6):
     - 2–3 coding rounds (DSA)
     - 1 system design (LLD and/or HLD; level-dependent)
     - 1 behavioral (heavy at Amazon; "bar raiser")
     - sometimes 1 domain/deep-dive (C++/OS/concurrency)
5. Team match / hiring committee / debrief -> offer
```

### 4.4 Product vs service vs startup (high level)

- **Product companies** (Google, Meta, Amazon, Microsoft, Apple, NVIDIA, Bloomberg, Uber, LinkedIn, Adobe...): build their own products; harder algorithmic + design bars; strong comp; structured loops.
- **Service/consulting companies** (Infosys, TCS, Accenture, Cognizant, Wipro, Capgemini...): build for clients; interviews emphasize fundamentals, breadth, projects, and communication; generally lower algorithmic bar; faster loops.
- **Startups:** value scrappiness, breadth, ownership, and culture fit; practical coding + take-homes; fewer rounds; more direct founder contact; higher ambiguity and risk/reward.

### 4.5 C++-depth tiers by company type

| Tier | Companies (examples) | C++ focus |
|---|---|---|
| **Deep internals / low-latency** | Bloomberg, HFT (Jane Street/Citadel/Optiver-style), NVIDIA, Qualcomm, Intel, AMD | memory model, move semantics, templates, cache/perf, concurrency, undefined behavior, `noexcept`, allocators |
| **Systems / platform** | Microsoft (Windows/Office), VMware, Apple (systems), Cisco, Samsung | OS concepts, memory, concurrency, RAII, some internals |
| **General product** | Google, Meta, Amazon, Uber, LinkedIn, Adobe, Oracle | strong DSA + design; language-agnostic (C++ fine but internals less central) |

### 4.6 What "SDE-II" means across companies

Titles differ but the band is similar (~3–6 yrs experience, owns features/components independently, mentors juniors):

| Company | SDE-II-equivalent level |
|---|---|
| Google | L4 (SWE II) |
| Meta | E4 |
| Amazon | SDE II (L5) |
| Microsoft | SDE II (59–60) |
| Apple | ICT3 |
| Uber | L4 / 5a |
| LinkedIn | Senior (varies) |

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 The prep multiplier

```text
  General skills (DSA + C++ + design + STAR)
            │  × Company-specific plan
            ▼
   ┌──────────────────────────────────────┐
   │  Targeted performance in THEIR loop    │
   └──────────────────────────────────────┘
   Same skills, right plan  ->  offer.
   Same skills, no plan     ->  blindsided by the signature round.
```

### 5.2 Emphasis radar (relative weights, illustrative)

```text
Company     Algo  Design  C++internals  Behavioral
Google      ████  ███     █             ██
Meta        ████  ███     █             ██
Amazon      ███   ██      █             ████   (Leadership Principles!)
Microsoft   ███   ███     ██            ██
Apple       ███   ███     ██            ██
Bloomberg   ██    ██      ████          ██
NVIDIA      ███   ██      ████          █      (CUDA/parallel/systems)
Qualcomm    ██    ██      ████          █      (embedded/C, systems)
Uber        ███   ███     █             ██
```

---

## 6. Reference: The Universal Prep Checklist

Use this for **every** company, then add the company-specific items from §7.

```text
[ ] Read the JD; identify team/domain (embedded/cloud/HFT/web) and C++ depth needed
[ ] Research the loop format (rounds, OA?, take-home?) via levels.fyi / Glassdoor / Blind
[ ] Confirm your target LEVEL (SDE-II equivalent) and comp band (levels.fyi)
[ ] DSA: solve recent company-tagged problems (LeetCode company list), 2 mediums/day
[ ] Design: prepare 2–3 LLD (parking lot/elevator/rate limiter) + basic HLD (Ch 60,62)
[ ] C++ depth: revise move/templates/concurrency/memory (Weeks 2,3,5,6) if deep tier
[ ] Behavioral: 6–8 STAR stories, mapped to the company's values/principles (Ch 64)
[ ] "Why us": 2–3 specific reasons from their blog/products
[ ] Questions to ask each interviewer (team, challenges, growth)
[ ] Mock interview (coding + design + behavioral)
[ ] Logistics: IDE/environment, ID, quiet space (virtual), buffer time
```

---

## 7. Worked Examples (Per-Company Profiles)

Each profile: **focus areas · question style · behavioral · prep tips.**

### 7.1 Google
- **Focus:** algorithmic depth (graphs, DP, data structures), clean code, complexity rigor; system design for L5+.
- **Style:** abstract LeetCode medium/hard; interviewer wants optimal + trade-offs; strong "think aloud."
- **Behavioral:** "Googleyness & Leadership" — collaboration, humility, comfort with ambiguity, intellectual curiosity; hiring committee decides (not the interviewers alone).
- **Prep:** master graphs/DP/trees; practice explaining complexity precisely; prepare ambiguity/collaboration stories.

### 7.2 Meta (Facebook)
- **Focus:** coding speed + correctness (often **2 problems in 45 min**), practical DSA; product/system design; "Ninja"/behavioral.
- **Style:** fast-paced, expects near-optimal quickly; system design values real-world pragmatism and scale.
- **Behavioral:** "Move Fast," impact, being open/bold; emphasize scope and speed of your impact.
- **Prep:** drill speed (two mediums in 45 min), practice product design (news feed, messaging), quantify impact stories.

### 7.3 Amazon
- **Focus:** DSA (moderate difficulty) + **Leadership Principles (LP)** woven into *every* round; LLD/OOD common.
- **Style:** OA first (2 problems + work-simulation/LP survey); onsite has a **Bar Raiser**; behavioral is ~50% of the decision.
- **Behavioral:** **16 LPs** — Customer Obsession, Ownership, Invent & Simplify, Are Right A Lot, Bias for Action, Dive Deep, Deliver Results, Disagree & Commit, etc. Prepare **2 STAR stories per major LP**, with data.
- **Prep:** OOD (Ch 60), LP stories (Ch 64) above all; expect "tell me about a time..." repeatedly.

### 7.4 Microsoft
- **Focus:** DSA + practical problem-solving; system design; some CS-fundamentals (OS, OOP). Growth mindset culture.
- **Style:** collaborative, more conversational; "how would you improve this?"; design scaled to level.
- **Behavioral:** growth mindset, collaboration, learning from failure, inclusion.
- **Prep:** solid DSA, OOP/OS fundamentals, a learning-from-failure story; be collaborative in the room.

### 7.5 Apple
- **Focus:** varies **wildly by team** (systems, embedded, apps, silicon); craft and attention to detail; deep domain rounds.
- **Style:** team-specific; expect domain deep-dives (C++/systems for platform teams), practical coding.
- **Behavioral:** passion for craft, collaboration across functions, comfort with secrecy/ownership.
- **Prep:** research the *specific team*; sharpen the domain they work in; polish and detail matter.

### 7.6 NVIDIA
- **Focus:** systems, **parallelism/CUDA**, performance, C++ internals, sometimes GPU/architecture; DSA too.
- **Style:** deep technical — concurrency, memory, optimization; may probe GPU/parallel thinking.
- **Behavioral:** moderate; technical passion valued.
- **Prep:** C++ concurrency & memory model (Ch 41), performance/cache (Ch 43), parallel algorithms; know your projects deeply.

### 7.7 Bloomberg
- **Focus:** **C++ language internals** (heavy), DSA, some LLD; practical engineering.
- **Style:** expect detailed C++ (virtual/vtables, move semantics, RAII, memory, undefined behavior, `const` correctness) plus coding.
- **Behavioral:** standard; interest in finance/product a plus.
- **Prep:** revise Weeks 2–3, 5 (OOP, memory, templates/modern C++) thoroughly; be ready to explain *why*, not just *what*.

### 7.8 Adobe
- **Focus:** DSA, OOP/LLD, some C++/domain (graphics/imaging for certain teams).
- **Style:** moderate difficulty, practical; design questions; team-dependent domain depth.
- **Behavioral:** collaboration, creativity.
- **Prep:** DSA + OOD; brush up on relevant domain if the team is graphics/media.

### 7.9 Oracle
- **Focus:** DSA, databases/systems, OOP/LLD; practical engineering (cloud/DB teams).
- **Style:** moderate; sometimes DB/SQL and systems questions.
- **Behavioral:** standard.
- **Prep:** DSA + design; refresh DB/OS basics; some SQL.

### 7.10 Qualcomm
- **Focus:** **embedded/systems**, C (and C++), OS concepts, memory, low-level, sometimes DSP/hardware.
- **Style:** C/pointers/bit-manipulation, embedded scenarios, OS/concurrency; less abstract LeetCode.
- **Behavioral:** moderate.
- **Prep:** pointers (Ch 20), bit manipulation (Ch 59), OS (Ch 43), memory (Week 3); be comfortable in C-style low-level code.

### 7.11 Intel
- **Focus:** systems, architecture, C/C++, performance, parallelism; domain (firmware/drivers/compilers) team-dependent.
- **Style:** low-level + systems; some DSA; architecture awareness.
- **Behavioral:** moderate.
- **Prep:** C/C++ systems, OS, concurrency, computer architecture basics.

### 7.12 AMD
- **Focus:** similar to Intel/NVIDIA — systems, C/C++, performance, GPU/architecture for relevant teams.
- **Style:** technical systems + DSA.
- **Behavioral:** moderate.
- **Prep:** C++ + systems + architecture; parallelism if GPU team.

### 7.13 Samsung
- **Focus:** embedded/systems, C/C++, OS, DSA; team-dependent (mobile, silicon, appliances, R&D).
- **Style:** C/low-level, OS, algorithms; sometimes written tests.
- **Behavioral:** moderate.
- **Prep:** C, OS, embedded scenarios, DSA.

### 7.14 VMware (Broadcom)
- **Focus:** systems, virtualization, OS internals, concurrency, C/C++; DSA + design.
- **Style:** systems-heavy technical; design and OS deep-dives.
- **Behavioral:** collaboration.
- **Prep:** OS (processes, memory, scheduling), concurrency, systems design.

### 7.15 Cisco
- **Focus:** **networking**, systems, C/C++, DSA; protocols for networking teams.
- **Style:** networking (TCP/IP), systems, coding; team-dependent depth.
- **Behavioral:** collaboration.
- **Prep:** networking basics (Ch 44), OS, DSA, C/C++.

### 7.16 Uber
- **Focus:** DSA (solid), system design (ride-matching, maps, real-time), practical coding.
- **Style:** LeetCode medium/hard + real-world design; strong on scalability.
- **Behavioral:** ownership, impact.
- **Prep:** DSA + HLD/LLD for real-time systems (Ch 60, 62); scale/latency reasoning.

### 7.17 LinkedIn
- **Focus:** DSA, system design (feeds, graphs, search), practical coding; strong culture screen.
- **Style:** LeetCode medium/hard + design; values-driven behavioral.
- **Behavioral:** "members first," collaboration, ownership.
- **Prep:** DSA + design (feed/graph/search); values-aligned stories.

---

## 8. Step-by-Step Walkthroughs (Loops)

### 8.1 Preparing for an Amazon SDE-II loop (worked plan)

1. **Research:** confirm level (L5 = SDE II), read the **16 LPs**, check recent OA/onsite reports.
2. **OA (week -3):** practice timed 2-problem sets (arrays/strings/trees/graphs at medium level) + the work-simulation & LP survey style.
3. **Behavioral (weeks -3 to -1):** write **2 STAR stories per major LP** (Customer Obsession, Ownership, Dive Deep, Bias for Action, Deliver Results, Disagree & Commit). Rehearse aloud (Ch 64). The **Bar Raiser** will probe deeply — prepare for "why? what was *your* part? what data?"
4. **Coding (ongoing):** Amazon-tagged mediums; emphasize clean code + the Ch 63 methodology.
5. **Design:** an OOD/LLD (parking lot, library, or a domain object model) + basic scaling (Ch 60, 62).
6. **Mock:** full loop including a behavioral-heavy round.
7. **Day-of:** map each behavioral answer to an explicit LP; quantify results.

### 8.2 Preparing for a Bloomberg / low-latency C++ loop

1. **C++ internals blitz:** vtables & polymorphism (Ch 08), move semantics & perfect forwarding (Ch 35), RAII & smart pointers (Ch 18–19), memory model & atomics (Ch 41), `const` correctness, undefined behavior, `noexcept`.
2. **Expect "why" questions:** "What does `std::move` actually do?" "When is the copy elided?" "What's a dangling reference?" Practice explaining, not just using.
3. **DSA:** solid mediums; some LLD.
4. **Practical:** be ready to write clean, correct C++ (not pseudocode) and reason about performance/cache.
5. **Mock** with a C++-savvy peer who grills internals.

### 8.3 Preparing for a systems/embedded loop (Qualcomm/Intel/Samsung)

1. **C & pointers:** pointer arithmetic, `void*`, function pointers (Ch 20), bit manipulation (Ch 59).
2. **OS:** processes/threads, scheduling, virtual memory, caches (Ch 43); synchronization.
3. **Concurrency:** mutexes, race conditions, deadlocks (Ch 39–42).
4. **Scenarios:** embedded constraints (memory-limited, real-time), device drivers, interrupts (awareness).
5. **DSA:** moderate; often more fundamentals than abstract algorithms.

---

## 9. Service vs Product vs Startup

| Dimension | Service/Consulting | Product | Startup |
|---|---|---|---|
| **Examples** | TCS, Infosys, Accenture, Wipro, Cognizant, Capgemini | Google, Meta, Amazon, MSFT, Apple, NVIDIA, Bloomberg, Uber, LinkedIn | seed/Series-A companies |
| **Interview bar** | fundamentals, breadth, communication; lower algo bar | high algo + design bar; structured loops | practical coding + take-home; culture fit |
| **Rounds** | few, fast (aptitude + tech + HR) | 4–6 onsite + screens | 2–4, founder-involved |
| **What they value** | reliability, adaptability, client comms | depth, scalability, ownership | scrappiness, generalism, speed |
| **C++ focus** | fundamentals + projects | domain-dependent (see §4.5) | whatever the stack is |
| **Comp** | lower, stable | high (levels.fyi bands) | lower cash + equity upside |
| **Prep emphasis** | CS fundamentals, projects, communication | DSA + design + behavioral (this book) | build/ship stories, breadth, culture |

**Adaptation tips:**
- **Service:** be crisp on fundamentals (OOP, DBMS, OS), explain past projects clearly, show communication and adaptability.
- **Product:** the full Week 7–8 machine — algorithmic depth, design, polished STAR.
- **Startup:** emphasize ownership, breadth ("I can do frontend, backend, and ops"), shipping fast, and culture fit; be ready for take-homes and pragmatic questions.

---

## 10. Cross-Company Comparison Table

| Company | Algo bar | Design | C++ internals | Behavioral | Signature element |
|---|---|---|---|---|---|
| Google | High | Med–High | Low | Med | Hiring committee, Googleyness |
| Meta | High | Med–High | Low | Med | 2 problems/45 min, move fast |
| Amazon | Med | Med | Low | **Very High** | 16 Leadership Principles + Bar Raiser |
| Microsoft | Med–High | Med–High | Med | Med | Growth mindset, conversational |
| Apple | Med–High | Med–High | Med | Med | Team-specific deep-dives |
| NVIDIA | Med–High | Med | **High** | Low–Med | CUDA/parallel/perf |
| Bloomberg | Med | Med | **High** | Med | C++ internals grilling |
| Adobe | Med | Med | Med | Med | OOD + domain (graphics) |
| Oracle | Med | Med | Med | Med | DB/systems |
| Qualcomm | Med | Med | **High (C)** | Low–Med | Embedded/DSP, OS |
| Intel | Med | Med | **High** | Med | Architecture/systems |
| AMD | Med | Med | **High** | Med | Systems/GPU |
| Samsung | Med | Med | High (C) | Med | Embedded, written tests |
| VMware | Med | Med–High | High | Med | Virtualization/OS internals |
| Cisco | Med | Med | Med–High | Med | Networking/protocols |
| Uber | High | High | Low | Med | Real-time system design |
| LinkedIn | High | High | Low | Med | Feed/graph/search design |

*(Bars are relative and role/team-dependent; treat as directional, verify with recent reports.)*

---

## 11. Compensation, Levels & Negotiation

- **Know your level:** map the role to the SDE-II band (§4.6); comp scales steeply with level, so leveling matters as much as the offer.
- **Comp components:** base salary + **signing bonus** + **equity (RSUs/options)** + annual bonus. Product companies weight equity heavily; startups weight equity/options with more risk.
- **Research bands:** use **levels.fyi** for real per-level, per-company numbers.
- **Negotiation basics:** be polite and data-driven; **competing offers** are the strongest lever; negotiate the *whole* package (base, sign-on, equity, sometimes level); never accept on the spot — ask for time.
- **Don't undersell:** recruiters expect negotiation; the first offer is rarely the ceiling.
- **Beware exploding offers** (short deadlines) — ask for reasonable time to decide.

---

## 12. Timeline & Scheduling Considerations

```text
WEEKS OUT   FOCUS
   -6..-4   DSA volume (Week 7), pick targets, research loops/levels
   -4..-2   Design (Ch 60,62) + C++ depth for deep-tier targets;
            write STAR bank (Ch 64), map to each company's values
   -2..-1   Company-tagged problems; full mock loops; "why us" + questions
     -1     Light review, rest; confirm logistics; taper volume
   day-of   Warm up 1 easy problem; hydrate; arrive early / test A/V
   after    Send thank-you; reflect/notes; if rejected, ask for feedback & reapply later
```

- **Batch interviews:** schedule your top choice a bit later so earlier loops serve as practice.
- **Cooldowns:** most companies allow re-applying after 6–12 months; a rejection is not permanent.

---

## 13. Common Mistakes

- **One-size-fits-all prep** — ignoring a company's signature round (e.g., Amazon LPs, Bloomberg C++ internals).
- **Wrong C++ depth** — over-preparing internals for a product web role, or under-preparing them for Bloomberg/HFT/NVIDIA.
- **No "why us"** — generic answers signal low interest.
- **Ignoring level** — accepting a down-level without noticing, or targeting the wrong band.
- **Under-preparing behavioral for Amazon** — treating LPs as an afterthought.
- **Not researching the team (Apple/Qualcomm)** — their content is team-specific.
- **No mocks** — first real interview shouldn't be your first practice.
- **Accepting the first offer / not negotiating.**
- **Burning out** by over-scheduling with no rest days.
- **Trusting stale info** — formats change; verify recent reports.

---

## 14. Best Practices & Standards

- **Tailor prep per target** using §6 checklist + §7 profile.
- **Match C++ depth to the tier** (§4.5): deep internals for Bloomberg/HFT/NVIDIA/Qualcomm/Intel; DSA+design for general product.
- **Prepare Amazon LPs seriously** if targeting Amazon (2 stories/LP).
- **Research team & company** (blog, products) for "why us" and smart questions.
- **Confirm level and comp band** (levels.fyi) before and during the process.
- **Do full mock loops** (coding + design + behavioral).
- **Sequence interviews** so lower-priority ones warm you up.
- **Negotiate** politely with data and competing offers.
- **Reflect after each** loop and iterate.

---

## 15. Interview Expectations & Real Industry Usage

**What to expect:** each company runs its own loop with distinct emphasis; the *content* (DSA, design, C++, behavioral) is shared across this book, but the *weighting and flavor* differ. Recruiters often tell you the format — ask them.

**Real usage:** company-specific prep mirrors real engineering: you adapt to each team's stack, culture, and standards. The research skills (reading docs, understanding a system's constraints, aligning with team values) are the same ones you'll use on the job. Knowing the landscape also helps you choose *where* you'll thrive (systems vs product vs startup).

---

## 16. FAQs

- **Q:** How many companies should I target?
  **A:** A focused shortlist (~4–8). Enough for options and practice, few enough to prepare each well. Sequence your top pick later.

- **Q:** Do I need to grind 500 LeetCode problems per company?
  **A:** No. Build strong pattern coverage once (Week 7), then do each company's **tagged recent problems** (~30–50) to calibrate style.

- **Q:** How important are Amazon's Leadership Principles?
  **A:** Critical — behavioral is roughly half the decision and every round touches LPs. Prepare 2 STAR stories per major LP with data.

- **Q:** I'm a strong C++ dev but weak on abstract algorithms — which companies suit me?
  **A:** Bloomberg, HFT, NVIDIA, Qualcomm, Intel, AMD, VMware, Cisco (systems/internals-heavy) reward C++/systems depth more than abstract algo prowess.

- **Q:** Service vs product — can I move from service to product?
  **A:** Yes; ramp up DSA + design + behavioral (Weeks 7–8) since product bars are higher and more algorithmic.

- **Q:** How do I answer "why do you want to work here?"
  **A:** Cite specific products/tech/teams from their blog and tie to your goals; avoid generic praise.

- **Q:** Should I negotiate even a great offer?
  **A:** Yes, politely and with data. Recruiters expect it; use competing offers as leverage; negotiate the whole package.

- **Q:** How do I handle very team-specific companies like Apple?
  **A:** Research the specific team's domain and prepare that depth; expect deep-dives into their area.

- **Q:** Is C or C++ tested at embedded companies?
  **A:** Often both, with heavy C and low-level/pointer/bit questions (Qualcomm, Samsung); be fluent in C-style memory and OS.

---

## 17. Exercises

### 17.1 Multiple Choice (20)

1. Which company is most known for Leadership Principles? A) Google B) Amazon C) Meta D) Apple
2. Which weights C++ internals most heavily? A) Uber B) Bloomberg C) LinkedIn D) Meta
3. Meta coding rounds often require: A) 1 hard/hour B) 2 problems/45 min C) take-home D) no coding
4. Google's final decision is made by: A) each interviewer B) a hiring committee C) the recruiter D) HR
5. Amazon's deep-probing extra interviewer is the: A) Bar Raiser B) Committee C) Closer D) Lead
6. Qualcomm interviews emphasize: A) web frameworks B) embedded/C/OS C) GraphQL D) ML only
7. levels.fyi is used for: A) mock interviews B) comp/level data C) resumes D) referrals
8. SDE-II ≈ at Google: A) L3 B) L4 C) L6 D) L8
9. Startups typically value: A) narrow specialization B) scrappiness/breadth/ownership C) only algorithms D) tenure
10. NVIDIA commonly probes: A) parallelism/CUDA/perf B) SQL joins C) CSS D) REST only
11. Service companies generally have: A) higher algo bar than FAANG B) lower algo bar, fundamentals focus C) no interviews D) equity-heavy comp
12. "Why us?" should be: A) generic praise B) specific to their tech/products C) skipped D) about salary
13. Best negotiation lever: A) begging B) competing offers + data C) threats D) none
14. Apple interview content is: A) identical company-wide B) highly team-specific C) only behavioral D) only design
15. Bloomberg likely asks about: A) vtables/move/RAII B) React hooks C) Kubernetes only D) nothing technical
16. Amazon LP prep target: A) 0 stories B) 1 story total C) ~2 stories per major LP D) memorize LPs verbatim only
17. VMware focus: A) virtualization/OS internals B) mobile UI C) marketing D) SQL only
18. Cisco often tests: A) networking/protocols B) game dev C) GraphQL D) nothing
19. You should schedule your top-choice interview: A) first B) somewhat later (after practice loops) C) never D) randomly
20. First job offer is: A) always final B) usually negotiable C) illegal to negotiate D) lower than market always

### 17.2 Match / Classify (10)

Match the company to its signature emphasis.

1. Amazon → ? 2. Bloomberg → ? 3. Meta → ? 4. Google → ? 5. NVIDIA → ? 6. Qualcomm → ? 7. Uber → ? 8. Microsoft → ? 9. Cisco → ? 10. VMware → ?

Options: (a) Leadership Principles/Bar Raiser, (b) C++ internals, (c) 2 problems/45 min + move fast, (d) hiring committee + Googleyness, (e) CUDA/parallel/perf, (f) embedded/C/OS, (g) real-time system design, (h) growth mindset/conversational, (i) networking/protocols, (j) virtualization/OS internals.

### 17.3 Spot-the-Prep-Mistake (10)

1. Targeting Amazon but preparing zero behavioral stories. → Fix?
2. Preparing deep C++ template metaprogramming for a Meta product coding round. → Fix?
3. Applying to Bloomberg with only Python and no C++ internals review. → Fix?
4. Generic "you're a great company" for "why us." → Fix?
5. Not checking your target level; accepting a down-level silently. → Fix?
6. First-ever interview is your dream company (no mocks). → Fix?
7. Ignoring the specific Apple team's domain. → Fix?
8. Grinding 400 random LeetCode with no company tags 3 days before. → Fix?
9. Accepting the first offer instantly with no negotiation. → Fix?
10. Preparing only algorithms for Qualcomm embedded role. → Fix?

### 17.4 Planning Tasks (10)

1. Write a **prep checklist** (from §6) customized for **your** top-choice company.
2. Build a **4-week study calendar** targeting two specific companies with different emphases.
3. List **3 "why us" reasons** for a company you want, sourced from their engineering blog.
4. Map **6 STAR stories** to a chosen company's values (Amazon LPs or Google Googleyness).
5. Identify your **C++-depth tier** need for three target companies (§4.5) and list topics to revise.
6. Draft **5 questions** to ask interviewers at a product company.
7. Create a **mock-loop schedule** (coding + design + behavioral) for one target.
8. Research and record the **loop format** (rounds/OA/take-home) for two companies.
9. Determine the **SDE-II-equivalent level** and comp band for two companies via levels.fyi.
10. Write a **negotiation script** for responding to a first offer.

### 17.5 Advanced (5)

1. Build a **full 6-week prep plan** across three companies (one product, one systems/C++-deep, one startup), allocating hours per axis (algo/design/C++/behavioral).
2. Create a **company-emphasis matrix** for your 5 targets (rows = companies, cols = algo/design/C++/behavioral) and derive where to spend the most time.
3. Prepare a **Bloomberg-style C++ internals Q&A** (10 questions: vtables, move, RAII, UB, `const`, `noexcept`, allocators) with your answers.
4. Prepare an **Amazon LP portfolio**: 2 STAR stories for each of 6 LPs, each mapped and quantified.
5. Draft a **decision framework** for choosing between a service, product, and startup offer (weigh comp, growth, risk, learning, culture) and apply it to hypothetical offers.

### 17.6 Scenario-Based Questions

1. You have loops at Amazon and Bloomberg in the same week — how do you split prep time and why?
2. You're strong in C++/systems but weak in DP — which 4 of the 18 companies do you prioritize and how do you shore up the gap?
3. A recruiter won't tell you the level — what do you ask and how do you calibrate prep?
4. You get an exploding offer (48-hour deadline) while mid-process elsewhere — what do you do?
5. You bombed a Google loop — when/how do you re-apply and what changes?
6. You must choose between a stable service-company offer and a risky startup with more equity — how do you decide?

### 17.7 Answer Key

**MCQ:** 1-B, 2-B, 3-B, 4-B, 5-A, 6-B, 7-B, 8-B, 9-B, 10-A, 11-B, 12-B, 13-B, 14-B, 15-A, 16-C, 17-A, 18-A, 19-B, 20-B.

**Match/Classify:** 1-a, 2-b, 3-c, 4-d, 5-e, 6-f, 7-g, 8-h, 9-i, 10-j.

**Spot-the-Prep-Mistake (fixes):**
1. Prepare 2 STAR stories per major LP (behavioral ≈ half the decision).
2. Focus on fast, correct DSA (2 mediums/45 min) and product design; skip deep TMP.
3. Review C++ internals (Weeks 2–3, 5) and practice writing real C++, not just Python.
4. Cite specific products/tech/teams from their blog tied to your goals.
5. Confirm the target level up front; don't accept a silent down-level.
6. Do mock loops first; make your dream company a later slot.
7. Research the specific team's domain and prepare that depth.
8. Switch to the company's tagged recent problems to calibrate style.
9. Ask for time; negotiate the package with data/competing offers.
10. Prepare C/pointers/bit-manipulation/OS/embedded scenarios, not just algorithms.

**Planning/Advanced/Scenario:** Self-graded against the chapter. Rubric: (a) uses the §6 checklist and §7 profiles; (b) matches C++ depth to the correct tier; (c) maps behavioral stories to the right company values; (d) confirms level/comp; (e) includes mocks and rest. E.g., **Scenario 1 (Amazon+Bloomberg same week):** split time so Bloomberg prep is C++ internals + DSA and Amazon prep is LP stories + OOD + DSA; the shared DSA base serves both, so front-load internals for Bloomberg and behavioral for Amazon. **Scenario 6 (service vs startup):** apply the §5.1/§9 trade-offs — weigh comp stability vs equity upside, learning/breadth, risk tolerance, and culture fit against your personal goals.

---

## 18. Memory Tricks

- **"Amazon = LPs."** If it's Amazon, lead with Leadership Principles (2 stories each).
- **"Bloomberg/HFT/NVIDIA/Qualcomm/Intel/AMD = C++/systems deep."** Grill your internals.
- **"Google/Meta = algo + speed."** Two mediums, think aloud, optimal.
- **"Tailor, don't blanket."** Same skills × the right plan = offer.
- **"Research 3 R's":** **R**ole (team/domain), **R**ounds (format), **R**ules (values/level).
- **levels.fyi for levels & pay.**

---

## 19. Summary + Pointer-Based Recap

Company-specific preparation is the multiplier on your general skills: every employer runs a different loop with a different emphasis, and knowing each one lets you allocate prep time and speak their language. Research the role, rounds, and values; confirm your level and comp band; and match your C++ depth to the company tier — deep internals for Bloomberg/HFT/NVIDIA/Qualcomm/Intel/AMD, DSA-plus-design for general product companies like Google/Meta/Amazon/Uber/LinkedIn, and adapt to service (fundamentals + communication) or startup (scrappiness + breadth) cultures. Prepare Amazon's Leadership Principles seriously, do full mock loops, sequence your interviews so lesser choices warm you up, and negotiate politely with data.

**Pointer-based recap:**
- Prep multiplier: general skills × company-specific plan.
- Four axes: algo bar, design emphasis, C++ internals depth, behavioral weight.
- Research **role, rounds, values**; confirm **level & comp** (levels.fyi).
- C++ tiers: deep internals (Bloomberg/HFT/NVIDIA/Qualcomm/Intel/AMD/VMware) vs DSA+design (Google/Meta/Amazon/Uber/LinkedIn).
- Amazon = Leadership Principles (2 stories/LP) + Bar Raiser; Google/Meta = algo depth/speed + committee/Googleyness.
- Systems/embedded (Qualcomm/Intel/Samsung/Cisco/VMware) = C, pointers, OS, concurrency, networking.
- Service vs product vs startup: adapt bar, rounds, and what you emphasize.
- Do mocks, sequence loops, negotiate with data and competing offers.

---

## 20. Revision Notes + Cheat Sheet

```text
COMPANY-SPECIFIC PREP ONE-SCREEN CHEAT SHEET
──────────────────────────────────────────────────────────
UNIVERSAL PLAN: research (role/rounds/values) -> confirm level/comp
  -> DSA (tagged) -> design (LLD+HLD) -> C++ depth (if deep tier)
  -> STAR bank mapped to values -> "why us" -> mocks -> logistics
AXES: algo bar | design | C++ internals | behavioral
SIGNATURE ROUNDS:
  Amazon    -> 16 Leadership Principles + Bar Raiser (2 stories/LP)
  Google    -> algo depth + hiring committee + Googleyness
  Meta      -> 2 problems/45min + move fast + product design
  Microsoft -> growth mindset, conversational, fundamentals
  Apple     -> TEAM-specific deep dives (research the team!)
  Bloomberg -> C++ internals (vtables/move/RAII/UB/const)
  NVIDIA    -> parallel/CUDA/perf/systems + C++
  Qualcomm/Intel/AMD/Samsung -> embedded/C/OS/low-level/arch
  VMware    -> virtualization/OS internals   Cisco -> networking
  Uber/LinkedIn -> DSA + real-time/feed/graph system design
C++ DEPTH TIER:
  DEEP: Bloomberg,HFT,NVIDIA,Qualcomm,Intel,AMD,VMware,Cisco
  DSA+DESIGN: Google,Meta,Amazon,Uber,LinkedIn,Adobe,Oracle,MSFT
SERVICE vs PRODUCT vs STARTUP:
  service=fundamentals+comms  product=algo+design+behavioral
  startup=scrappiness+breadth+ownership+take-homes
LEVELS: SDE-II ~ Google L4 / Meta E4 / Amazon L5 / MSFT 59-60
NEGOTIATE: data + competing offers; whole package; ask for time
──────────────────────────────────────────────────────────
```
