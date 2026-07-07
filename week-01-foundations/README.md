# Week 1 — Language Foundations & the Build Process

> **Sections covered:** S1 (Programming Fundamentals) · **Chapters:** 01–05 · **Budget:** 18 hours
>
> **Exit milestone:** *"I understand exactly what the compiler does."*

---

## Learning Goals
- Explain the full journey: source → preprocessor → compiler → assembler → linker → executable.
- Reason about the program's memory layout (text/data/bss/heap/stack).
- Master types, `auto`, type deduction, and structured bindings.
- Use `constexpr`/`consteval`/`constinit` and understand `inline` (functions & variables).
- Understand translation units, ODR, header files, and static vs dynamic libraries.
- Know the preprocessor and why macros are dangerous.

## Topics & Chapters
| Ch | Title | Frequency | Est. hrs |
|---:|-------|:---------:|:--------:|
| [01](ch01-compilation-model.md) | The Compilation & Linking Model | ⭐⭐⭐ | 2.0 |
| 02 | Variables, Data Types & Type Deduction | ⭐⭐⭐⭐ | 2.5 |
| 03 | Operators, Expressions & Statements | ⭐⭐⭐ | 1.5 |
| 04 | Control Flow, Loops & Functions | ⭐⭐⭐ | 1.5 |
| 05 | Preprocessor, Macros, constexpr, Modules | ⭐⭐⭐ | 1.5 |

## Daily Milestones
| Day | Hours | Plan |
|-----|:-----:|------|
| Mon | 2.5 | Ch 01 fully + run every sample; draw the build pipeline from memory |
| Tue | 2.5 | Ch 02 + its MCQs and output-prediction |
| Wed | 2.5 | Ch 03 + Ch 04 theory |
| Thu | 2.5 | Ch 04 exercises + Ch 05 theory |
| Fri | 2.5 | Ch 05 exercises + advanced coding across the week |
| Sat | 3.0 | **Mock interview** (fundamentals) + review |
| Sun | 2.5 | Weekend revision: flashcards, cheat sheet, checkpoint self-test |

## Reading Schedule
- Read chapters in order; do not skip the walkthroughs.
- Type out (don't copy-paste) at least one program per chapter and compile it.

## Practice
- All chapter exercises (20 MCQ + 10 output + 10 debug + 10 coding + 5 advanced per chapter).
- Extra: compile a 2-file project by hand (`g++ -c`, then link) to feel translation units.

## Assignments
1. Write a program whose output depends on `static` initialization order, and explain it.
2. Produce and read the preprocessed output (`g++ -E`) and the assembly (`g++ -S`) of a small file.

## Mock Interview (Saturday)
- 45 min: "Walk me through what happens when you compile and run `hello.cpp`."
- Follow-ups: ODR violations, header guards vs `#pragma once`, `inline` variables.

## Weekend Revision (Sunday)
- Week-1 revision sheet + cheat sheet + flashcards (see `week-01-revision.md`).

## Progress Checkpoint (must pass to advance)
- [ ] Explain preprocessor → compile → assemble → link from memory.
- [ ] Predict the output of 20 tricky snippets.
- [ ] Draw the program memory layout and place a global, a local, and a `new` object.
