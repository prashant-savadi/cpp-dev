# Week 5 — Templates & Modern C++

> **Sections covered:** S7 (Templates), S8 (Modern C++) · **Chapters:** 30–37 · **Budget:** 18 hours
>
> **Exit milestone:** *"I read and write generic and modern C++20 code confidently."*

---

## Learning Goals
- Understand the template instantiation model and two-phase lookup.
- Use full and partial specialization and variadic templates.
- Apply SFINAE, `enable_if`, and type traits.
- Write and use C++20 concepts and constraints.
- Use fold expressions and compile-time programming.
- Deeply understand move semantics, rvalue references, and perfect forwarding.
- Use `noexcept` and `constexpr` correctly; know coroutines/modules at overview level.

## Topics & Chapters
| Ch | Title | Frequency | Est. hrs |
|---:|-------|:---------:|:--------:|
| 30 | Template Fundamentals | ⭐⭐⭐⭐ | 2.0 |
| 31 | Specialization & Variadics | ⭐⭐⭐ | 2.0 |
| 32 | SFINAE, enable_if & Type Traits | ⭐⭐⭐ | 2.0 |
| 33 | Concepts & Constraints | ⭐⭐⭐ | 1.5 |
| 34 | Fold Expressions & Compile-Time | ⭐⭐ | 1.5 |
| 35 | Move Semantics & Perfect Forwarding | ⭐⭐⭐⭐ | 2.5 |
| 36 | noexcept, constexpr & Modern Idioms | ⭐⭐⭐ | 1.5 |
| 37 | Coroutines & Modules Overview | ⭐⭐ | 1.0 |

## Daily Milestones
| Day | Hours | Plan |
|-----|:-----:|------|
| Mon | 2.5 | Ch 30 + Ch 31 |
| Tue | 2.5 | Ch 32 + exercises |
| Wed | 2.5 | Ch 33 + Ch 34 |
| Thu | 2.5 | Ch 35 (forwarding) + exercises |
| Fri | 2.5 | Ch 36 + Ch 37 |
| Sat | 3.0 | **Mock**: write a small generic library component |
| Sun | 2.5 | Revision + checkpoint |

## Milestone Build
- A generic `Result<T, E>` / small `variant`-like type constrained with concepts.

## Mock Interview (Saturday)
- "Write a `make` factory using perfect forwarding; constrain it with a concept."
- Follow-ups: reference collapsing, `std::move` vs `std::forward`, SFINAE vs concepts.

## Progress Checkpoint
- [ ] Write a variadic template that sums/prints a pack.
- [ ] Express one constraint with SFINAE and again with a concept.
- [ ] Explain perfect forwarding and reference collapsing precisely.
