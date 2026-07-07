# Chapter Template — The Quality Contract

Every chapter in this book **must** follow this exact structure. This guarantees consistency and ensures none of the required elements are ever skipped. Copy this skeleton to start any new chapter.

> When writing a chapter, keep the section numbers and headings identical. Fill each section fully — never write "left as an exercise," never summarize instead of explaining.

---

```markdown
# Chapter N — <Title>

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15 min | **Importance:** 8/10
>
> **Section:** <syllabus section> | **Week:** <n> | **Prerequisites:** Ch X, Ch Y

---

## 1. Learning Objectives
By the end of this chapter you will be able to:
- ...
- ...

## 2. Prerequisites
- Concept / chapter needed before this one (with links).

## 3. Intuition & Real-World Analogy
- Plain-English intuition.
- A concrete real-world analogy.
- *Why this feature exists* (the problem it solves).

## 4. Complete Explanation (Theory)
- Full, self-contained theory. Define every term the first time it appears.

## 5. Visual Explanation (ASCII Diagrams)
- Memory diagrams, flow charts, state machines — as ASCII.

## 6. Syntax Reference
- All relevant syntax forms with minimal snippets.

## 7. Worked Examples (Copyable, Compilable)
- Multiple complete programs. Each includes the compile command and expected output.

## 8. Step-by-Step Walkthroughs
- Trace execution / memory / compiler behavior line by line for at least one example.

## 9. Legacy C++ vs Modern C++
| Aspect | Legacy (C++98/03/11) | Modern (C++17/20) |
|--------|----------------------|-------------------|
| ... | ... | ... |

## 10. Cross-Language Comparison
| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| ... | ... | ... | ... | ... | ... |

## 11. Compiler Behavior & Memory Implications
- What the compiler emits; ABI notes; `sizeof`/layout implications.

## 12. Performance Considerations
- Costs, cache behavior, allocations, and how to measure.

## 13. Common Mistakes
- Bulleted list of real pitfalls, each with the fix.

## 14. Best Practices & Coding Standards
- Guidelines (with references to Core Guidelines where relevant).

## 15. Interview Expectations & Real Industry Usage
- What interviewers probe; how the concept is used in production systems.

## 16. FAQs
- **Q:** ... **A:** ...

## 17. Exercises
### 17.1 Multiple Choice (20)
### 17.2 Output Prediction (10)
### 17.3 Debugging (10)
### 17.4 Coding (10)
### 17.5 Advanced Coding (5)
### 17.6 Scenario-Based & Company Questions
### 17.7 Answer Key
> Full solutions/explanations for every exercise above.

## 18. Memory Tricks
- Mnemonics and mental models.

## 19. Summary + Pointer-Based Recap
- Prose summary, then a bulleted "pointer-based" quick recap.

## 20. Revision Notes + Cheat Sheet
- One-screen cheat sheet for last-minute review.
```

---

## Non-Negotiable Rules

1. **Every code snippet compiles** with `-std=c++20 -Wall -Wextra`. Include the command + expected output.
2. **No shallow explanations.** Explain the *why* and the *how*, not just the *what*.
3. **No forward references without teaching the prerequisite** (link to it, or explain inline).
4. **All 20/10/10/10/5 exercises are present** and have answers.
5. **Consistent terminology** across the whole book (see the glossary conventions in the appendices).
6. **ASCII diagrams** for anything spatial (memory, layout, control flow, data structures).
