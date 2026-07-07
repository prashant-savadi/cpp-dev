# Week 2 — Object-Oriented Programming & References

> **Sections covered:** S2 (OOP), S5 (References) · **Chapters:** 06–14 · **Budget:** 18 hours
>
> **Exit milestone:** *"I design class hierarchies and apply the Rule of 5 correctly."*

---

## Learning Goals
- Master encapsulation, constructors/destructors, and initialization order.
- Distinguish inheritance vs composition vs aggregation vs dependency.
- Explain runtime polymorphism via **virtual tables** and object memory layout.
- Use all four casts correctly and know when each is legal/UB.
- Implement operator overloading and understand `friend`.
- Implement copy and move semantics; apply Rule of 0/3/5.
- Explain CRTP, multiple inheritance, the diamond problem, virtual inheritance, and object slicing.
- Apply the SOLID principles in design.
- Master lvalue/rvalue/forwarding references and lifetime extension.

## Topics & Chapters
| Ch | Title | Frequency | Est. hrs |
|---:|-------|:---------:|:--------:|
| 06 | Classes, Objects & Encapsulation | ⭐⭐⭐⭐ | 1.5 |
| 07 | Inheritance, Composition, Aggregation | ⭐⭐⭐⭐ | 1.5 |
| 08 | Polymorphism, Virtual Tables & Layout | ⭐⭐⭐⭐ | 2.0 |
| 09 | Casting & RTTI | ⭐⭐⭐ | 1.5 |
| 10 | Operator Overloading & friend | ⭐⭐⭐ | 1.0 |
| 11 | Copy & Move Semantics, Rule of 0/3/5 | ⭐⭐⭐⭐ | 2.0 |
| 12 | CRTP, Multiple Inheritance, Slicing | ⭐⭐⭐ | 1.5 |
| 13 | SOLID Principles | ⭐⭐⭐ | 1.0 |
| 14 | References | ⭐⭐⭐⭐ | 1.0 |

## Daily Milestones
| Day | Hours | Plan |
|-----|:-----:|------|
| Mon | 2.5 | Ch 06 + Ch 07 |
| Tue | 2.5 | Ch 08 (draw vtables) + exercises |
| Wed | 2.5 | Ch 09 + Ch 10 |
| Thu | 2.5 | Ch 11 (Rule of 5) + exercises |
| Fri | 2.5 | Ch 12 + Ch 13 + Ch 14 |
| Sat | 3.0 | **Mock**: design a class hierarchy live |
| Sun | 2.5 | Revision + checkpoint |

## Assignments
1. Implement a `String` class with correct Rule of 5 and a swap-based assignment.
2. Draw the memory layout + vtable for a `Base`/`Derived` pair with 2 virtual methods.

## Mock Interview (Saturday)
- "Design a shape hierarchy; add a clone; explain slicing when stored by value."
- Follow-ups: why virtual destructors, `dynamic_cast` cost, move vs copy elision.

## Progress Checkpoint
- [ ] Draw a vtable for a 2-level hierarchy.
- [ ] Implement Rule of 5 with no leaks and self-assignment safety.
- [ ] Explain object slicing and the diamond problem with diagrams.
