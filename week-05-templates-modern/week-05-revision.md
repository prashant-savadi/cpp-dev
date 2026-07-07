# Week 5 — Revision Sheet · Formula Sheet · Cheat Sheet · Flash Cards · Common Mistakes · Top 50 Q&A · Top Coding Questions · Mock Interview

> **Covers:** Ch 30–37 (Templates & Modern C++) · Sections S7 (Templates) + S8 (Modern C++)
>
> **How to use:** Read the Revision Sheet top-to-bottom the night before; drill the Flash Cards and Top-50 the morning of; do the Mock Interview aloud with a timer. Every code snippet compiles with `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file`.

---

## Table of Contents
1. [Revision Sheet (chapter-by-chapter)](#1-revision-sheet-chapter-by-chapter)
2. [Formula Sheet (rules & mechanics)](#2-formula-sheet-rules--mechanics)
3. [One-Page Cheat Sheet](#3-one-page-cheat-sheet)
4. [Flash Cards (Q → A)](#4-flash-cards-q--a)
5. [Common Mistakes (whole week)](#5-common-mistakes-whole-week)
6. [Top 50 Interview Questions (with brief answers)](#6-top-50-interview-questions-with-brief-answers)
7. [Top Coding Questions (with solutions)](#7-top-coding-questions-with-solutions)
8. [Mock Interview — Week 5](#8-mock-interview--week-5)
9. [Self-Assessment Checklist](#9-self-assessment-checklist)

---

## 1. Revision Sheet (chapter-by-chapter)

### Ch 30 — Template Fundamentals & Instantiation
- **Template = recipe**; **instantiation = generated code** per concrete type (**monomorphization**). No use → no code; uncalled members of a class template aren't instantiated.
- **Deduction** mirrors `auto`: `T` (copy, strips cv/ref, array→ptr), `T&` (keeps const, array stays array), `const T&` (binds anything), `T&&` (forwarding ref). Deduction **matches, never converts**; conflicts = error.
- **Two-phase lookup**: non-dependent names @definition, dependent names @instantiation → need `this->m()`, `Base<T>::m()`, `typename T::type`, `x.template g<0>()`.
- **NTTP**: compile-time values as params (`<class T, size_t N>`); `auto` NTTP (C++17); floats/structural (C++20).
- **Templates live in headers** (definition needed at instantiation); symbols weak/COMDAT (ODR-exempt). **`extern template`** cuts build time. **CTAD** (C++17): deduce class args from ctor args.
- **Runtime = zero overhead**; cost = compile time + binary bloat.

### Ch 31 — Specialization & Variadic Templates
- **Full spec** `template<> struct S<int>` (all args fixed); **partial spec** `template<class T> struct S<T*>` (**class templates only**). **Functions can't be partially specialized → overload.**
- Compiler picks the **most specialized** matching template; ambiguity = error; none → primary.
- **Variadic**: `template<class... Ts> f(Ts... args)`. `sizeof...(Ts)` = **element count**. Can't index a pack.
- **Expansion**: `args...` (all), `f(args)...` (each), `std::forward<Ts>(args)...` (forward each).
- **Process packs**: recursion + base case, or **fold expressions** (Ch 34, preferred).
- **Forwarding factory** (`make_unique`/`emplace`): `Args&&... + std::forward<Args>(args)...`.
- `std::vector<bool>` is a specialization with a **proxy** `operator[]` (not `bool&`).

### Ch 32 — SFINAE, `enable_if` & Type Traits
- **SFINAE** = "Substitution Failure Is Not An Error": failed substitution **in the signature** removes a candidate (no error). Failure **in the body** = hard error.
- **Traits** (`<type_traits>`): predicate (`is_integral_v`, `is_same_v`) + transform (`remove_reference_t`, `decay_t`, `conditional_t`). `_v`=value, `_t`=type.
- **`enable_if`**: `<true,T>::type = T`; `<false,T>::type` **missing** → disables overload. Prefer NTTP placement `std::enable_if_t<C,int> = 0`.
- **Detection idiom**: `void_t<decltype(declval<T>().m())>` → `true_type`/`false_type`. `declval` = fake value in unevaluated context (never called).
- **`if constexpr`** (C++17): one function, untaken branch **not instantiated** → replaces many SFINAE overloads.
- **Rule: read SFINAE, write concepts.**

### Ch 33 — Concepts & Constraints (C++20)
- **Concept** = named compile-time predicate: `template<class T> concept C = ...;`.
- **`requires` expression** checks *validity* (never runs): simple (`a+b;`), type (`typename T::x;`), compound (`{e} -> Concept;`, optional `noexcept`), nested (`requires Concept<...>;`).
- **`requires` clause** *applies* a constraint (takes bool). `requires requires {...}` = clause + expression.
- **Apply 4 ways**: `template<C T>` | `requires C<T>` | trailing `requires` | `C auto`.
- **Subsumption**: most-constrained overload wins; build concepts **from concepts** (atomic constraints).
- Standard: `integral`, `same_as`, `convertible_to`, `totally_ordered`, `invocable`, `ranges::range`. **Zero runtime cost**; huge error-message win.

### Ch 34 — Fold Expressions & Compile-Time Programming
- **Folds** (C++17, always parenthesized): unary right `(E op ...)`, unary left `(... op E)`, binary right `(E op...op I)`, binary left `(I op...op E)`. **Pack-then-dots = right fold.**
- **Empty pack** (unary): only `&&`(true), `||`(false), `,`(void); else error → use **binary fold with identity** (`+`→0, `*`→1).
- **Comma fold** `((f(x)), ...)` = for-each side effect.
- **`constexpr`** may / **`consteval`** must / **`constinit`** initializes — at compile time. `const` = immutable (maybe runtime init).
- **`constexpr` for values; templates/traits for types.** Compile-time tables via `constexpr std::array`.

### Ch 35 — Move Semantics & Perfect Forwarding
- **Value categories**: lvalue (named), prvalue (temp), xvalue (`std::move`d); rvalue = movable.
- **Move** = steal resources (O(1)), leave source valid-but-unspecified.
- **`std::move`** = *unconditional* cast to rvalue (marks movable; **doesn't move**). **`std::forward<T>`** = *conditional* cast (preserves caller's category).
- **Forwarding reference** = deduced `T&&`/`auto&&`; binds both. **Reference collapsing**: any `&` → `&`; only `&& &&` → `&&`.
- **Factory**: `template<class T,class...A> T make(A&&...a){ return T(std::forward<A>(a)...); }`.
- **`noexcept` moves** or `vector` copies on growth. **`return local;`** (not `std::move`). Don't `move` a `const` object. Forward each arg once; named vars are lvalues.

### Ch 36 — `noexcept`, `constexpr` & Modern Idioms
- **`noexcept`**: specifier (promise) vs operator (`noexcept(expr)` query). Throwing from `noexcept` → **`std::terminate`**. **`vector` moves on growth only if move is `noexcept`.** Conditional: `noexcept(noexcept(expr))`.
- **Compile-time keywords**: `const`/`constexpr`/`consteval`/`constinit`.
- **Attributes**: `[[nodiscard]]`, `[[maybe_unused]]`, `[[likely]]`/`[[unlikely]]`.
- **Structured bindings** `auto [a,b]=...;`, **init-`if`** `if (auto x=f(); x)`.
- **Vocabulary types**: `optional` (maybe), `variant` (type-safe one-of + `visit`), `any` (type-erased), `string_view`/`span` (non-owning — beware dangling).
- **`operator<=>` = default** → all six comparisons; designated initializers `{.x=1}`.

### Ch 37 — Coroutines & Modules Overview
- **Coroutine** = suspendable/resumable function; state in a (heap, stackless) **frame**. `co_await` (async), `co_yield` (generator), `co_return` (finish).
- **Machinery**: `promise_type` + `std::coroutine_handle` + awaitables. **No threads spawned** (executor resumes). C++20 = mechanism; **C++23 adds `std::generator`**.
- **Module** = compile interface **once** → BMI → fast `import`; only `export`ed names visible; **macros don't leak**. `export module m;` (interface) vs `module m;` (implementation). ODR/linking unchanged; templates in the interface unit.

---

## 2. Formula Sheet (rules & mechanics)

**Template argument deduction (`f(expr)`):**
```
param T        → T = decay(expr)          (strips cv/ref, array→ptr, fn→ptr)
param T&       → T = type of lvalue        (keeps const; array stays array)
param const T& → T = type without const    (binds lvalue & rvalue)
param T&&      → lvalue: T = U&  ; rvalue: T = U      (forwarding reference)
```

**Reference collapsing:**
```
T&  &   → T&
T&  &&  → T&
T&& &   → T&
T&& &&  → T&&        (only case that yields &&)
```

**`std::move` / `std::forward`:**
```
std::move(x)        = static_cast<remove_reference_t<T>&&>(x)      (ALWAYS rvalue)
std::forward<T>(x)  = static_cast<T&&>(x)
    T = U&  → lvalue (copy)     T = U → rvalue (move)
```

**Fold expressions:**
```
(E op ...)      = E1 op (E2 op (... op En))     unary RIGHT
(... op E)      = ((E1 op E2) op ...) op En     unary LEFT
(I op ... op E) = ((I op E1) op ...) op En      binary LEFT
(E op ... op I) = E1 op (... op (En op I))      binary RIGHT
empty unary: && →true, || →false, , →void() ; else ERROR
identities: + →0, * →1, && →true, || →false
```

**`enable_if`:**
```
enable_if<true , T>::type = T
enable_if<false, T>::type = (does not exist → SFINAE removes the overload)
enable_if_t<B,T> = typename enable_if<B,T>::type
```

**Detection idiom:**
```
template<class,class=void> struct has_X : false_type {};
template<class T> struct has_X<T, void_t<decltype(declval<T>().X())>> : true_type {};
```

**Concept application (equivalent):**
```
template<C T> R f(T);
template<class T> requires C<T> R f(T);
template<class T> R f(T) requires C<T>;
R f(C auto);
```

**Specialization ordering:** `full  >  more-specialized partial  >  primary`.

**`vector` reallocation:** `is_nothrow_move_constructible<T>` ? **move** : **copy**.

**Compile-time keyword semantics:**
```
const     : runtime-immutable (may be runtime-initialized)
constexpr : compile-time constant / function usable at compile & run time
consteval : MUST be evaluated at compile time (immediate function)
constinit : static/thread-local initialized at compile time (mutable)
```

---

## 3. One-Page Cheat Sheet

```text
┌──────────────────────── WEEK 5 MASTER CHEAT SHEET ────────────────────────┐
│ TEMPLATES: recipe→instantiation(monomorph). defs in HEADERS. deduce≈auto. │
│   two-phase: this-> / Base<T>:: / typename / .template  | extern template │
│ SPECIALIZE: full<> | partial<T*> (CLASS only) | functions → OVERLOAD      │
│   most-specialized wins | primary is fallback                             │
│ VARIADIC: <class...Ts>(Ts...a); sizeof...=count; expand a... / f(a)... /  │
│   forward<Ts>(a)... ; process via recursion+base OR fold                  │
│ SFINAE: fail in SIGNATURE→drop candidate; fail in BODY→hard error         │
│   enable_if_t<C,int>=0 ; void_t detection ; declval (unevaluated)         │
│   if constexpr: one fn, untaken branch not instantiated                   │
│ CONCEPTS(C++20): concept C=...; requires-expr (simple/type/compound/nested)│
│   apply: <C T> | requires C<T> | trailing | C auto ; SUBSUMPTION          │
│   std: integral, same_as, convertible_to, totally_ordered, ranges::range  │
│ FOLDS(C++17): (0+...+x) sum, (1*...*x) prod, (true&&...&&x) all           │
│   pack-then-dots=RIGHT fold ; empty unary ok only &&/||/, ; binary=identity│
│ constexpr(may)/consteval(must)/constinit(init) ; constexpr for VALUES     │
│ MOVE: std::move=cast(marks movable); move ctor steals; noexcept moves!     │
│   forwarding ref = deduced T&& ; collapse: only &&&&→&& ; forward preserves│
│   factory: T(std::forward<A>(a)...) ; return local; NOT std::move(local)  │
│ noexcept: throw→terminate; vector moves on growth iff noexcept move        │
│ MODERN: optional/variant/any ; string_view/span (non-own, dangling!) ;    │
│   operator<=>=default (6 cmp) ; [[nodiscard]] ; auto [a,b]= ; if(x=f();x) │
│ COROUTINES: co_await/co_yield/co_return; frame(heap); promise_type+handle │
│   no threads (executor resumes); C++23 std::generator                     │
│ MODULES: export module m; | module m; | import m; compile-once BMI;       │
│   macros DON'T leak ; only export'd visible ; templates in interface      │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file           │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Flash Cards (Q → A)

1. **Q:** What is template instantiation? **A:** The compiler generating concrete code for a template with specific arguments (on use). Monomorphization — one copy per type.
2. **Q:** Why do templates live in headers? **A:** The full definition must be visible where the template is instantiated.
3. **Q:** Two-phase lookup? **A:** Non-dependent names resolved at definition; dependent names at instantiation → need `this->`/`typename`.
4. **Q:** Does template deduction do conversions? **A:** No — it matches; conflicts are errors.
5. **Q:** Can you partially specialize a function template? **A:** No. Overload instead.
6. **Q:** `sizeof...(pack)`? **A:** Number of elements (constexpr size_t), not bytes.
7. **Q:** How to stop variadic recursion? **A:** Base-case overload, or use a fold.
8. **Q:** SFINAE meaning? **A:** Substitution Failure Is Not An Error — failed substitution in a signature drops the candidate.
9. **Q:** Soft vs hard SFINAE failure? **A:** Signature = soft (drop candidate); body = hard error.
10. **Q:** How does `enable_if` disable an overload? **A:** `enable_if<false,T>::type` doesn't exist → substitution failure.
11. **Q:** Detection idiom tools? **A:** `std::void_t` + `std::declval` + partial specialization.
12. **Q:** `if constexpr`? **A:** Compile-time branch; untaken branch not instantiated (needn't be valid).
13. **Q:** What is a concept? **A:** A named compile-time predicate on types.
14. **Q:** `requires` clause vs expression? **A:** Clause applies a constraint (bool); expression defines a validity check (produces bool).
15. **Q:** Subsumption? **A:** Most-constrained overload wins; build concepts from concepts.
16. **Q:** Four fold forms? **A:** `(E op...)`, `(...op E)`, `(E op...op I)`, `(I op...op E)`.
17. **Q:** Empty unary fold valid operators? **A:** `&&`(true), `||`(false), `,`(void); else error.
18. **Q:** `constexpr` vs `consteval` vs `constinit`? **A:** May / must / initialized — at compile time.
19. **Q:** Does `std::move` move? **A:** No — it's a cast to rvalue; the move ctor does the work.
20. **Q:** `std::forward<T>`? **A:** Conditional cast preserving the caller's value category.
21. **Q:** Forwarding reference? **A:** A deduced `T&&` (or `auto&&`); binds lvalues and rvalues.
22. **Q:** Reference collapsing? **A:** Any `&` → `&`; only `&& &&` → `&&`.
23. **Q:** Why `noexcept` move ctor? **A:** `vector` moves (not copies) on reallocation only if the move is `noexcept`.
24. **Q:** Why not `return std::move(local)`? **A:** Disables NRVO and forces a move.
25. **Q:** Throwing from `noexcept`? **A:** `std::terminate`.
26. **Q:** `optional` vs `variant` vs `any`? **A:** Maybe-value / type-safe one-of / type-erased any.
27. **Q:** `string_view` danger? **A:** Non-owning → dangles if the source dies.
28. **Q:** `operator<=> = default`? **A:** Generates all six comparison operators.
29. **Q:** What makes a function a coroutine? **A:** Using `co_await`/`co_yield`/`co_return`.
30. **Q:** Do coroutines create threads? **A:** No; an executor resumes them.
31. **Q:** Module vs header? **A:** Compiled interface (parsed once, no macro leak) vs textual paste.
32. **Q:** `export module` vs `module`? **A:** Interface unit vs implementation unit.
33. **Q:** CTAD? **A:** Class Template Argument Deduction — deduce class args from constructor args (C++17).
34. **Q:** `extern template`? **A:** Suppress instantiation in this TU (instantiate once elsewhere) → faster builds.
35. **Q:** Moved-from state? **A:** Valid but unspecified.
36. **Q:** `std::declval` usage? **A:** Fake value of `T` in unevaluated contexts (`decltype`); never called.
37. **Q:** `_v` vs `_t` trait suffixes? **A:** `_v` = value (bool/const), `_t` = type.
38. **Q:** Perfect-forwarding factory shape? **A:** `T(std::forward<Args>(args)...)` with `Args&&...`.
39. **Q:** C++23 coroutine addition? **A:** `std::generator`.
40. **Q:** Where do templates go in modules? **A:** The interface unit (like headers).

---

## 5. Common Mistakes (whole week)

- **Template definition in `.cpp`** → undefined reference. Put templates in headers (or explicit instantiation).
- **Missing `typename`/`this->`** for dependent types/base members.
- **Partially specializing a function template** — illegal; overload instead.
- **Forgetting a variadic base case** — "no matching function for `f()`". Use a base case or fold.
- **Constraint in the body, not the signature** — hard error instead of SFINAE.
- **Two `enable_if` overloads with identical signatures** — use distinct anonymous NTTPs.
- **Empty unary fold for `+`/`*`** — compile error; use a binary fold with identity.
- **Wrong fold identity** (`0` for product) or **left/right confusion** for `-`,`/`.
- **`std::move` on a `const` object** — silently copies (binds copy ctor).
- **`return std::move(local)`** — disables NRVO.
- **Forwarding an argument twice** — second use sees a moved-from value.
- **Using `std::move` instead of `std::forward`** in a forwarding template — wrongly moves lvalues.
- **Missing `noexcept` on move ctor/swap** — `vector` copies on growth.
- **Dereferencing an empty `optional`** / **wrong `std::get` on a `variant`** → UB / `bad_variant_access`.
- **Dangling `string_view`/`span`** to a temporary or destroyed buffer.
- **`return` (not `co_return`) in a coroutine**; **`main` as a coroutine** (illegal).
- **Expecting macros to cross `import`** — they don't.
- **Assuming C++20 ships `std::generator`** — it's C++23.
- **Building concepts from opaque `bool`** — breaks subsumption → ambiguous overloads.
- **Over-constraining/under-constraining** templates — reject valid types or get deep errors.

---

## 6. Top 50 Interview Questions (with brief answers)

1. **What is a template and what is instantiation?** A recipe; instantiation is the compiler generating concrete code per type (monomorphization), lazily on use.
2. **Why must templates be in headers?** The definition must be visible where instantiated.
3. **Explain two-phase lookup.** Non-dependent names @definition, dependent @instantiation → `this->`, `typename` needed.
4. **How does `T`, `T&`, `const T&`, `T&&` deduce?** By-value strips cv/ref; `T&` keeps const; `const T&` binds anything; `T&&` is a forwarding ref.
5. **What is a non-type template parameter?** A compile-time value parameter (`<size_t N>`); `auto` NTTP in C++17.
6. **CTAD?** Deduce class template args from constructor args (C++17); deduction guides help.
7. **What is template bloat and how to reduce it?** Per-type code duplication; thin templates, `extern template`, fewer instantiations.
8. **Full vs partial specialization?** All args fixed vs shape-constrained; partial is class-only.
9. **Can you partially specialize a function template?** No — overload instead.
10. **How does the compiler pick a specialization?** Most-specialized-wins (partial ordering); primary is fallback.
11. **What is a parameter pack?** A template/function parameter accepting 0+ typed arguments.
12. **How do you process a pack?** Recursion + base case, or fold expressions (preferred).
13. **`sizeof...`?** Element count, not bytes.
14. **Why is `std::vector<bool>` special?** A specialization packing bits; `operator[]` returns a proxy.
15. **What is perfect forwarding?** Preserving each argument's value category through a generic wrapper via `Args&&...` + `std::forward`.
16. **What does SFINAE stand for and mean?** Substitution Failure Is Not An Error — failed signature substitution drops a candidate.
17. **Soft vs hard failure?** Signature (soft, SFINAE) vs body (hard error).
18. **How does `enable_if` work?** `enable_if<false>::type` doesn't exist → naming it prunes the overload.
19. **How to detect if a type has member `X`?** Detection idiom: `void_t<decltype(declval<T>().X())>`.
20. **What is `std::declval`?** A fake `T` value for unevaluated contexts; never called.
21. **`if constexpr` vs SFINAE?** One function with a compile-time branch (untaken branch not instantiated) vs pruning overloads.
22. **What is a concept?** A named compile-time predicate on types (C++20).
23. **`requires` clause vs expression?** Apply a constraint vs define a validity check.
24. **Name the four requirement kinds.** Simple, type, compound (`{e}->C`), nested (`requires`).
25. **What is subsumption?** More-constrained overload wins; build concepts from concepts.
26. **Name standard concepts.** `integral`, `same_as`, `convertible_to`, `totally_ordered`, `invocable`, `ranges::range`.
27. **How do concepts improve on SFINAE?** Readability, error messages, automatic ordering.
28. **What is a fold expression?** Apply a binary op across a pack without recursion; four forms.
29. **Left vs right fold?** Pack-then-dots = right fold (right-assoc); dots-then-pack = left fold.
30. **Empty-pack fold rules?** Only `&&`/`||`/`,` for unary; use binary folds with identity otherwise.
31. **`constexpr` vs `consteval` vs `constinit`?** May / must / initialized — at compile time.
32. **`constexpr` vs template metaprogramming?** `constexpr` for values (readable, dual-use); templates for types.
33. **Value categories?** lvalue (named), prvalue (temp), xvalue (`std::move`d); rvalue = movable.
34. **Does `std::move` move?** No — a cast to rvalue; the move ctor moves.
35. **`std::move` vs `std::forward`?** Unconditional vs conditional cast to rvalue.
36. **What is a forwarding reference?** Deduced `T&&`/`auto&&`; binds both categories.
37. **Reference collapsing rules?** Only `&& &&` → `&&`; everything else → `&`.
38. **Why must move ops be `noexcept`?** `vector` moves on growth only if `noexcept`.
39. **Why not `return std::move(local)`?** Disables NRVO.
40. **Moved-from object state?** Valid but unspecified.
41. **What is `noexcept` (specifier vs operator)?** A no-throw promise vs a compile-time query.
42. **What happens if a `noexcept` function throws?** `std::terminate`.
43. **`optional` vs `variant` vs `any`?** Maybe-value / type-safe one-of / type-erased.
44. **`string_view`/`span` danger?** Non-owning → dangling.
45. **What does `operator<=>` give you?** All six comparisons from one.
46. **What is a coroutine?** A function that can suspend and resume; state in a heap frame.
47. **`co_await`/`co_yield`/`co_return`?** Async suspend / yield a value / finish.
48. **Do coroutines create threads?** No; an executor resumes them.
49. **What is a module and how does it differ from a header?** Compiled interface (parsed once, no macro leak) vs textual paste.
50. **When did coroutines/modules/`std::generator` arrive?** Coroutines & modules: C++20; `std::generator`: C++23.

---

## 7. Top Coding Questions (with solutions)

### 7.1 Generic `max` with variadic fold
```cpp
#include <iostream>
#include <algorithm>
template <class T, class... R>
constexpr T max_of(T a, R... rest) {
    T m = a;
    ((m = std::max(m, static_cast<T>(rest))), ...);   // comma fold
    return m;
}
int main(){ std::cout << max_of(3, 9, 2, 7, 1) << '\n'; }   // 9
// g++ -std=c++20 -Wall -Wextra -Wpedantic q1.cpp -o q1 && ./q1
```

### 7.2 `make_unique` from scratch (perfect forwarding)
```cpp
#include <memory>
#include <utility>
#include <iostream>
template <class T, class... Args>
std::unique_ptr<T> my_make_unique(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}
int main(){ auto p = my_make_unique<std::pair<int,int>>(1,2); std::cout<<p->first<<p->second<<'\n'; } // 12
```

### 7.3 `is_container` via a concept and via SFINAE
```cpp
#include <concepts>
#include <type_traits>
#include <utility>
#include <vector>
// concept version
template <class T> concept Container = requires (T c){ c.begin(); c.end(); typename T::value_type; };
// SFINAE version
template <class,class=void> struct is_container_s : std::false_type {};
template <class T> struct is_container_s<T, std::void_t<
    decltype(std::declval<T>().begin()), decltype(std::declval<T>().end())>> : std::true_type {};
static_assert(Container<std::vector<int>> && is_container_s<std::vector<int>>::value);
static_assert(!Container<int> && !is_container_s<int>::value);
int main(){}
```

### 7.4 A `Result<T,E>` constrained + move-aware
```cpp
#include <variant>
#include <string>
#include <iostream>
template <class T, class E>
class [[nodiscard]] Result {
    std::variant<T,E> v_;
    explicit Result(std::variant<T,E> v): v_(std::move(v)) {}
public:
    static Result ok(T t){ return Result(std::variant<T,E>(std::in_place_index<0>, std::move(t))); }
    static Result err(E e){ return Result(std::variant<T,E>(std::in_place_index<1>, std::move(e))); }
    bool has_value() const { return v_.index()==0; }
    const T& value() const { return std::get<0>(v_); }
    const E& error() const { return std::get<1>(v_); }
};
int main(){
    auto r = Result<int,std::string>::ok(42);
    if (r.has_value()) std::cout << r.value() << '\n';   // 42
}
```

### 7.5 Type-safe variadic logger (fold)
```cpp
#include <iostream>
#include <string_view>
template <class... Ts>
void log(std::string_view level, const Ts&... args){
    std::cout << '[' << level << ']';
    ((std::cout << ' ' << args), ...);   // comma fold
    std::cout << '\n';
}
int main(){ log("INFO", "user", 7, "logged in"); }   // [INFO] user 7 logged in
```

### 7.6 Move-only RAII wrapper (noexcept, no double-free)
```cpp
#include <iostream>
class Handle {
    int id_;
public:
    explicit Handle(int id): id_(id) { std::cout << "open " << id_ << '\n'; }
    ~Handle(){ if (id_ != -1) std::cout << "close " << id_ << '\n'; }
    Handle(Handle&& o) noexcept : id_(o.id_) { o.id_ = -1; }
    Handle& operator=(Handle&& o) noexcept { if(this!=&o){ id_=o.id_; o.id_=-1; } return *this; }
    Handle(const Handle&) = delete;
    Handle& operator=(const Handle&) = delete;
};
Handle make(){ return Handle(1); }        // NRVO / move
int main(){ auto h = make(); (void)h; }    // open 1 ; close 1 (once)
```

### 7.7 `constexpr` compile-time table
```cpp
#include <array>
#include <iostream>
constexpr std::array<int, 10> make_squares(){
    std::array<int,10> a{};
    for (int i=0;i<10;++i) a[i]=i*i;
    return a;
}
constexpr auto kSquares = make_squares();
int main(){ static_assert(kSquares[9]==81); std::cout << kSquares[7] << '\n'; }   // 49
```

### 7.8 Tag-dispatch (or `if constexpr`) `advance`
```cpp
#include <iterator>
#include <vector>
#include <list>
#include <iostream>
template <class It>
void advance_(It& it, int n){
    if constexpr (std::random_access_iterator<It>) it += n;
    else while (n-- > 0) ++it;
}
int main(){
    std::vector<int> v{1,2,3,4}; auto vi=v.begin(); advance_(vi,2); std::cout<<*vi<<'\n'; // 3
    std::list<int> l{1,2,3,4};   auto li=l.begin(); advance_(li,2); std::cout<<*li<<'\n'; // 3
}
```

### 7.9 Lazy generator (coroutine)
```cpp
#include <coroutine>
#include <iostream>
#include <exception>
template <class T> struct Gen {
    struct promise_type {
        T cur;
        Gen get_return_object(){ return Gen{std::coroutine_handle<promise_type>::from_promise(*this)}; }
        std::suspend_always initial_suspend(){ return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        std::suspend_always yield_value(T v){ cur=v; return {}; }
        void return_void(){}
        void unhandled_exception(){ std::terminate(); }
    };
    std::coroutine_handle<promise_type> h;
    explicit Gen(std::coroutine_handle<promise_type> hh): h(hh){}
    ~Gen(){ if(h) h.destroy(); }
    Gen(const Gen&)=delete; Gen(Gen&& o) noexcept: h(o.h){ o.h={}; }
    bool next(){ h.resume(); return !h.done(); }
    T value() const { return h.promise().cur; }
};
Gen<int> squares(int n){ for(int i=1;i<=n;++i) co_yield i*i; }
int main(){ auto g=squares(5); while(g.next()) std::cout<<g.value()<<' '; std::cout<<'\n'; } // 1 4 9 16 25
```

### 7.10 Constrained `make` factory (concepts + forwarding)
```cpp
#include <concepts>
#include <utility>
#include <iostream>
#include <string>
template <class T, class... Args>
    requires std::constructible_from<T, Args...>
T build(Args&&... args){ return T(std::forward<Args>(args)...); }
int main(){
    auto s = build<std::string>(3, 'x');   // xxx
    std::cout << s << '\n';
    // build<std::string>(1,2,3);          // ERROR: constraint not satisfied (clear message)
}
```

---

## 8. Mock Interview — Week 5

> **Format:** 45 minutes. Interviewer prompts in **bold**; model answers/rubric follow. Do it aloud, then code the tasks.

### Round 1 — Warm-up concepts (8 min)

**Q1. "Walk me through what happens when the compiler sees `std::vector<int> v; v.push_back(1);`."**
*Model:* `vector<int>` is instantiated (monomorphization) — only the members used (`push_back`, ctor, dtor) are generated. Definition comes from the header. Each distinct type gets its own code; runtime is zero-overhead.

**Q2. "Explain two-phase lookup with a case where `this->` fixes a build."**
*Model:* Non-dependent names resolved at definition; dependent at instantiation. Calling a base-class member from a *dependent* base (`Derived<T> : Base<T>`) with an unqualified name fails Phase-1 lookup; `this->member()` makes it dependent → found at instantiation.

### Round 2 — The core forwarding question (12 min)

**Q3. "Implement a `make` factory using perfect forwarding, and explain every `&&` and `std::forward`."**
*Model solution:*
```cpp
template <class T, class... Args>
T make(Args&&... args) { return T(std::forward<Args>(args)...); }
```
*Explanation to give:* `Args&&...` are forwarding references (deduced `T&&`); for an lvalue argument `Args = U&` (collapses to `U&`), for an rvalue `Args = U` (`U&&`). Inside the function `args` are *named* → lvalues, so `std::forward<Args>(args)` conditionally casts each back to its original category, so lvalues copy and rvalues move into `T`'s constructor.

**Follow-ups (expect these):**
- *"What if I used `std::move` instead of `std::forward`?"* → It would move even lvalues the caller wants to keep → bug.
- *"Explain reference collapsing."* → Only `&& &&` → `&&`; any `&` → `&`.
- *"`std::move` vs `std::forward`?"* → Unconditional vs conditional cast to rvalue.
- *"Why must the move ctor be `noexcept`?"* → `vector` reallocation moves only if `noexcept`, else copies.

### Round 3 — Constrain it (10 min)

**Q4. "Constrain your `make` so it only accepts types constructible from the arguments; do it with a concept, then contrast with SFINAE."**
*Model:*
```cpp
template <class T, class... Args>
    requires std::constructible_from<T, Args...>
T make(Args&&... args){ return T(std::forward<Args>(args)...); }
```
SFINAE alternative: `std::enable_if_t<std::is_constructible_v<T, Args...>, int> = 0`. Concept wins on readability and error messages ("constraint not satisfied" vs "no matching function"). Mention subsumption if asked about overload selection.

### Round 4 — Milestone build (12 min)

**Q5. "Build a small generic `Result<T, E>` type (variant-like) with `has_value`, `value`, `error`, marked `[[nodiscard]]`."**
*Model:* see [§7.4]. Rubric: uses `std::variant`, correct index access, `[[nodiscard]]`, move-aware construction, clear API. Bonus: constrain `E`/`T`, add `value_or`.

**Follow-ups:**
- *"How would you make `value()` safe if empty?"* → Check `has_value()`, or throw, or return `optional`.
- *"How does `variant` store its value?"* → In-place, largest alternative + index; no heap.

### Round 5 — Rapid fire (3 min)

- *"`sizeof...`?"* → element count.
- *"Empty `(xs + ...)`?"* → error; use `(0 + ... + xs)`.
- *"`return std::move(local)`?"* → disables NRVO; don't.
- *"Coroutines create threads?"* → No.
- *"`std::generator` — which standard?"* → C++23.
- *"Modules and macros?"* → macros don't leak through `import`.

### Scoring rubric (what a strong SDE-II shows)
- **Precision of vocabulary** (instantiation vs specialization; move vs cast; clause vs expression).
- **Correct forwarding** code without hints, and can justify each token.
- **Knows the `noexcept`/`vector` connection** and the `return std::move` anti-pattern.
- **Reaches for concepts** in C++20 and can still read SFINAE.
- **Awareness** of coroutines/modules trade-offs and standard versions.

---

## 9. Self-Assessment Checklist

Tick each before moving to Week 6:

- [ ] I can explain instantiation, monomorphization, and why templates live in headers.
- [ ] I can state the deduction rules for `T`, `T&`, `const T&`, `T&&` and reference collapsing.
- [ ] I can write full and partial (class) specializations and know functions overload instead.
- [ ] I can write a variadic function and process the pack with a fold.
- [ ] I can express one constraint with SFINAE (`enable_if`/detection) and again with a concept.
- [ ] I can implement a perfect-forwarding factory and justify `std::forward`.
- [ ] I know why move ops must be `noexcept` and why `return std::move(local)` is wrong.
- [ ] I can choose among `constexpr`/`consteval`/`constinit` and among `optional`/`variant`/`any`.
- [ ] I can explain what a coroutine and a module are, their use cases, and standard versions.
- [ ] I completed the mock interview aloud within 45 minutes.

---

*End of Week 5 Revision. Next: [Week 6 — Concurrency, OS & Networking](../week-06-concurrency-os-net/README.md).*
