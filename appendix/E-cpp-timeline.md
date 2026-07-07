# Appendix E — C++ Timeline & Modern-Feature Timeline

> A compact, interview-ready reference mapping every C++ standard (C++98 → C++23) to the headline features it introduced, plus a master feature-to-standard lookup for answering "since which version?" instantly.

## Table of Contents

1. [The C++ Standard Timeline](#1-the-c-standard-timeline)
2. [Modern C++ Feature Timeline (Master Table)](#2-modern-c-feature-timeline-master-table)
3. ["Which Standard Introduced X?" Quick Lookup](#3-which-standard-introduced-x-quick-lookup)
4. [Interview Tips on Versions](#4-interview-tips-on-versions)

---

## 1. The C++ Standard Timeline

```text
 1998        2003        2011        2014        2017        2020        2023
   |           |           |           |           |           |           |
 C++98 ----- C++03 ----- C++11 ----- C++14 ----- C++17 ----- C++20 ----- C++23
   |           |           |           |           |           |           |
 STL,       Bug-fix    "Modern    Polish of   Big lib +   Concepts,   expected,
 templates, TC1        C++" era   C++11       language    ranges,     mdspan,
 exceptions             begins                 features    coroutines, print,
                                                           modules     deducing this

Legend:  major release  ●        minor / defect-fix release  ○
 C++98 ●   C++03 ○   C++11 ●   C++14 ○   C++17 ●   C++20 ●   C++23 ●
```

A rough mental model interviewers like to hear:

| Era | Standards | Theme |
|-----|-----------|-------|
| Classic C++ | C++98, C++03 | The STL and generic programming foundation |
| Modern C++ | C++11, C++14, C++17 | Value semantics, move, lambdas, type inference, library growth |
| Contemporary C++ | C++20, C++23 | Concepts, ranges, coroutines, modules, and a richer standard library |

---

### C++98 (1998) — "The first ISO standard"

The original ISO/IEC 14882:1998 standard that turned C++ from a Bell Labs dialect into a formally standardized language. It codified the Standard Template Library (STL) — the containers, iterators, and algorithms model built on templates — which remains the conceptual core of the language today. Everything "modern" is layered on top of this foundation.

- Templates (class and function templates) and generic programming
- The Standard Template Library: containers (`vector`, `list`, `map`, `set`, `deque`), iterators, algorithms (`sort`, `find`, `accumulate`)
- Exceptions (`try`/`catch`/`throw`) and exception safety
- Namespaces (`namespace`, `using`)
- RTTI: `dynamic_cast`, `typeid`, and `<typeinfo>`
- New-style casts: `static_cast`, `reinterpret_cast`, `const_cast`
- `bool` as a built-in type
- `std::string` and I/O streams (`<iostream>`, `<sstream>`)
- `std::auto_ptr` (later deprecated and removed)
- Member templates, `explicit` constructors, mutable members

### C++03 (2003) — "Technical Corrigendum 1 (TC1)"

A maintenance release (ISO/IEC 14882:2003) rather than a feature release. It fixed defects and ambiguities discovered in C++98 — most notably clarifying value-initialization semantics — but introduced essentially no new user-facing language features. For interview purposes, "C++98/03" is usually spoken of as a single classic baseline.

- Bug fixes and wording clarifications over C++98 (defect reports resolved)
- Well-defined **value-initialization** (e.g. `T()` zero-initializes appropriately)
- Clarified semantics for `std::vector` contiguity guarantee
- No significant new language or library features

### C++11 (2011) — "Modern C++ begins"

The transformative release (ISO/IEC 14882:2011, once known as "C++0x") that redefined idiomatic C++. It introduced move semantics, lambdas, automatic type deduction, a memory model with a threading library, and smart pointers — making resource-safe, expressive, and concurrent code the norm. When people say "modern C++," this is where it starts.

- `auto` type deduction and `decltype`
- Rvalue references, **move semantics**, `std::move`, `std::forward`
- Lambda expressions (`[](){ ... }`)
- Range-based `for` loops
- Smart pointers: `std::unique_ptr`, `std::shared_ptr`, `std::weak_ptr`
- `nullptr` and `std::nullptr_t`
- `constexpr` (compile-time evaluation)
- Uniform initialization / brace-init `{}` and `std::initializer_list`
- Variadic templates and parameter packs
- The concurrency library: `std::thread`, `std::mutex`, `std::atomic`, `std::future`, `std::async`, the memory model
- `enum class` (scoped enumerations)
- `override`, `final`, `= default`, `= delete`
- `static_assert`
- Unordered containers: `unordered_map`, `unordered_set`
- `std::tuple`, `std::array`, `std::function`, `std::bind`
- `noexcept`, right-angle-bracket fix (`>>`), trailing return types
- Raw string literals, user-defined literals, `char16_t`/`char32_t`

### C++14 (2014) — "The polish release"

A smaller, incremental standard (ISO/IEC 14882:2014) that refined C++11's ambitious feature set, smoothing rough edges rather than adding big new subsystems. It made lambdas and `constexpr` far more usable and filled an embarrassing library gap with `std::make_unique`.

- Generic lambdas (`[](auto x){ ... }`)
- Lambda init-capture / capture with initializer (`[y = x]{ ... }`)
- Return-type deduction for ordinary functions (`auto f() { ... }`)
- Relaxed `constexpr` (loops, local variables, multiple statements)
- Variable templates
- `std::make_unique`
- Binary literals (`0b1010`) and digit separators (`1'000'000`)
- `[[deprecated]]` attribute
- `std::integer_sequence`, transparent operator functors (`std::less<>`)

### C++17 (2017) — "The convenience release"

A substantial standard (ISO/IEC 14882:2017) that delivered widely loved ergonomic language features alongside major library additions like the filesystem library and vocabulary types. It removed a lot of boilerplate and made template metaprogramming dramatically more readable via `if constexpr` and fold expressions.

- Structured bindings (`auto [a, b] = pair;`)
- `if constexpr` (compile-time branching)
- Fold expressions (`(args + ...)`)
- Class Template Argument Deduction (CTAD) — `std::pair p{1, 2.0};`
- `if`/`switch` with initializer (`if (auto it = m.find(k); it != m.end())`)
- Inline variables (`inline int x = 0;` in headers)
- Vocabulary types: `std::optional`, `std::variant`, `std::any`
- `std::string_view`
- `<filesystem>` library
- Parallel algorithms (execution policies, `std::execution::par`)
- `[[nodiscard]]`, `[[maybe_unused]]`, `[[fallthrough]]` attributes
- Guaranteed copy elision
- `std::apply`, `std::invoke`, `std::byte`
- Nested namespace definitions (`namespace a::b::c {}`)

### C++20 (2020) — "The next big leap"

A landmark release (ISO/IEC 14882:2020) often compared to C++11 in impact. It introduced the "big four" long-anticipated features — concepts, ranges, coroutines, and modules — plus a wave of quality-of-life additions like `std::format`, the spaceship operator, and a modernized concurrency toolkit. Some features (modules, coroutines) had uneven toolchain support well after 2020.

- **Concepts** and `requires` clauses (constrained templates)
- **Ranges** library and lazy **views** (`std::views::filter`, `transform`)
- **Coroutines** (`co_await`, `co_yield`, `co_return`)
- **Modules** (`import`, `export module`)
- Three-way comparison / spaceship operator `<=>` and `<compare>`
- Designated initializers (`Point{.x = 1, .y = 2}`)
- `consteval` (immediate functions) and `constinit`
- `std::span`
- `std::format` (type-safe formatting)
- Calendar and time-zone support in `<chrono>`
- Concurrency: `std::jthread`, `std::stop_token`, `std::latch`, `std::barrier`, `std::counting_semaphore`, `std::atomic_ref`, atomic smart pointers, `atomic<T>::wait`/`notify`
- `[[likely]]` / `[[unlikely]]` attributes
- Abbreviated function templates (`void f(auto x)`)
- `constexpr` virtual functions, `constexpr` allocation, `consteval`
- `using enum`, template lambdas, `[=, this]` capture
- `std::bit_cast`, `<bit>`, `std::to_array`, `std::ssize`

### C++23 (2023) — "Filling the gaps"

The most recent standard (ISO/IEC 14882:2023). It is a consolidation release that rounds out C++20: better error handling with `std::expected`, easier I/O with `std::print`, multidimensional data with `std::mdspan`, and numerous ranges and library refinements. `deducing this` is its standout language feature, simplifying CRTP and perfect-forwarding member functions.

- `std::expected<T, E>` (value-or-error without exceptions)
- `std::mdspan` (multidimensional array view)
- `std::print` / `std::println` (`<print>`)
- Deducing `this` (explicit object parameter)
- `if consteval`
- `std::flat_map` / `std::flat_set`
- `std::generator` (coroutine-based lazy range)
- `<stacktrace>` (`std::stacktrace`)
- Ranges additions: `views::zip`, `views::enumerate`, `views::chunk`, `views::slide`, `views::join_with`, `ranges::to`
- `std::string_view`/`std::string` `contains`, `std::optional` monadic ops (`and_then`, `transform`, `or_else`)
- Multidimensional `operator[]`
- `[[assume]]` attribute, `#warning`, named universal character escapes
- `std::byteswap`, `std::to_underlying`, `std::unreachable`
- Standard library modules (`import std;`)

---

## 2. Modern C++ Feature Timeline (Master Table)

Features from C++11 through C++23, grouped by standard. Examples are intentionally tiny.

| # | Feature | Standard | One-line description | Tiny example |
|---|---------|----------|----------------------|--------------|
| 1 | `auto` | C++11 | Deduce a variable's type from its initializer | `auto x = 42;` |
| 2 | `decltype` | C++11 | Yield the declared type of an expression | `decltype(x) y = x;` |
| 3 | `nullptr` | C++11 | Type-safe null pointer literal | `int* p = nullptr;` |
| 4 | Range-based `for` | C++11 | Iterate a range without explicit iterators | `for (auto v : vec) {}` |
| 5 | Lambdas | C++11 | Inline anonymous function objects | `auto f = []{ return 1; };` |
| 6 | Rvalue references | C++11 | Bind to temporaries to enable moves | `void g(T&& t);` |
| 7 | Move semantics | C++11 | Transfer resources instead of copying | `T b = std::move(a);` |
| 8 | `std::move` | C++11 | Cast to rvalue to allow moving | `auto y = std::move(x);` |
| 9 | `std::forward` | C++11 | Perfect-forward preserving value category | `f(std::forward<T>(t));` |
| 10 | Uniform init `{}` | C++11 | Brace initialization for any type | `int a{5}; vector<int> v{1,2};` |
| 11 | `std::initializer_list` | C++11 | Accept braced element lists | `void f(std::initializer_list<int>);` |
| 12 | `constexpr` | C++11 | Compile-time constant evaluation | `constexpr int sq(int n){return n*n;}` |
| 13 | Variadic templates | C++11 | Templates with parameter packs | `template<class...Ts> void f(Ts...);` |
| 14 | `std::thread` | C++11 | Portable OS thread | `std::thread t(func);` |
| 15 | `std::atomic` | C++11 | Lock-free atomic operations | `std::atomic<int> c{0};` |
| 16 | `std::mutex` | C++11 | Mutual-exclusion primitive | `std::lock_guard lg(m);` |
| 17 | `std::future` / `async` | C++11 | Asynchronous result retrieval | `auto fut = std::async(work);` |
| 18 | `std::unique_ptr` | C++11 | Exclusive-ownership smart pointer | `auto p = std::unique_ptr<T>(new T);` |
| 19 | `std::shared_ptr` | C++11 | Reference-counted shared ownership | `std::shared_ptr<T> p;` |
| 20 | `std::weak_ptr` | C++11 | Non-owning observer of `shared_ptr` | `std::weak_ptr<T> w = p;` |
| 21 | `enum class` | C++11 | Scoped, strongly-typed enums | `enum class Color { Red, Green };` |
| 22 | `override` | C++11 | Mark an intended virtual override | `void f() override;` |
| 23 | `final` | C++11 | Forbid further overriding/derivation | `struct S final {};` |
| 24 | `= default` / `= delete` | C++11 | Request or forbid special members | `S(const S&) = delete;` |
| 25 | `noexcept` | C++11 | Declare a function won't throw | `void f() noexcept;` |
| 26 | `static_assert` | C++11 | Compile-time assertion | `static_assert(sizeof(int)==4);` |
| 27 | `unordered_map` | C++11 | Hash-based associative container | `std::unordered_map<int,int> m;` |
| 28 | `std::tuple` | C++11 | Fixed-size heterogeneous collection | `auto t = std::make_tuple(1, 'a');` |
| 29 | `std::array` | C++11 | Fixed-size STL-friendly array | `std::array<int,3> a{1,2,3};` |
| 30 | `std::function` | C++11 | Type-erased callable wrapper | `std::function<int()> f = g;` |
| 31 | `std::bind` | C++11 | Bind arguments to a callable | `auto h = std::bind(f, 1, _1);` |
| 32 | Trailing return type | C++11 | Return type after parameters | `auto f() -> int;` |
| 33 | Raw string literals | C++11 | Literals without escape processing | `auto s = R"(a\b)";` |
| 34 | User-defined literals | C++11 | Custom suffixes for literals | `auto d = 90_deg;` |
| 35 | Generic lambdas | C++14 | Lambdas with `auto` parameters | `auto f = [](auto x){ return x; };` |
| 36 | Lambda init-capture | C++14 | Introduce new names in capture | `auto f = [n=1]{ return n; };` |
| 37 | Return-type deduction | C++14 | Deduce a function's return type | `auto f(){ return 42; }` |
| 38 | Relaxed `constexpr` | C++14 | Loops/locals inside `constexpr` | `constexpr int f(){int s=0;/*loop*/return s;}` |
| 39 | Variable templates | C++14 | Templated variables | `template<class T> constexpr T pi = T(3.14);` |
| 40 | `std::make_unique` | C++14 | Safe `unique_ptr` factory | `auto p = std::make_unique<T>();` |
| 41 | Binary literals | C++14 | Base-2 integer literals | `int m = 0b1011;` |
| 42 | Digit separators | C++14 | Readability separators in literals | `int n = 1'000'000;` |
| 43 | Structured bindings | C++17 | Destructure into multiple names | `auto [k, v] = *m.begin();` |
| 44 | `if constexpr` | C++17 | Compile-time conditional branch | `if constexpr (cond) {}` |
| 45 | Fold expressions | C++17 | Reduce a parameter pack | `return (args + ...);` |
| 46 | CTAD | C++17 | Deduce class template args | `std::pair p{1, 2.5};` |
| 47 | `if`/`switch` init | C++17 | Init-statement inside `if` | `if (auto it=m.find(k); it!=m.end()){}` |
| 48 | Inline variables | C++17 | Header-safe global definitions | `inline int gCounter = 0;` |
| 49 | `std::optional` | C++17 | Maybe-a-value container | `std::optional<int> o = 5;` |
| 50 | `std::variant` | C++17 | Type-safe tagged union | `std::variant<int,std::string> v = 1;` |
| 51 | `std::any` | C++17 | Type-erased single value | `std::any a = 42;` |
| 52 | `std::string_view` | C++17 | Non-owning string reference | `std::string_view sv = "hi";` |
| 53 | `<filesystem>` | C++17 | Portable path/file operations | `std::filesystem::exists(p);` |
| 54 | Parallel algorithms | C++17 | Execution-policy STL algorithms | `std::sort(std::execution::par, b, e);` |
| 55 | `[[nodiscard]]` | C++17 | Warn when return value ignored | `[[nodiscard]] int f();` |
| 56 | `[[maybe_unused]]` | C++17 | Suppress unused warnings | `[[maybe_unused]] int x;` |
| 57 | `std::byte` | C++17 | Typed raw-byte representation | `std::byte b{0xFF};` |
| 58 | `std::invoke` | C++17 | Uniformly call any callable | `std::invoke(f, args);` |
| 59 | Concepts | C++20 | Named constraints on templates | `template<std::integral T> void f(T);` |
| 60 | `requires` clause | C++20 | Constrain a template inline | `template<class T> requires C<T> void f();` |
| 61 | Ranges | C++20 | Composable algorithm pipelines | `std::ranges::sort(v);` |
| 62 | Views | C++20 | Lazy, non-owning range adaptors | `auto r = v \| std::views::filter(pred);` |
| 63 | Coroutines | C++20 | Suspendable functions | `co_return 42;` |
| 64 | `co_await` | C++20 | Suspend awaiting a result | `int x = co_await task;` |
| 65 | `co_yield` | C++20 | Produce a value and suspend | `co_yield i;` |
| 66 | Modules | C++20 | Component-based compilation units | `import std.core;` |
| 67 | Spaceship `<=>` | C++20 | Auto-generate comparisons | `auto operator<=>(const S&) const = default;` |
| 68 | Designated inits | C++20 | Initialize members by name | `Point{.x = 1, .y = 2};` |
| 69 | `consteval` | C++20 | Force compile-time evaluation | `consteval int f(){ return 1; }` |
| 70 | `constinit` | C++20 | Guarantee static init at compile time | `constinit int g = 5;` |
| 71 | `std::span` | C++20 | Non-owning view over contiguous data | `std::span<int> s{arr};` |
| 72 | `std::format` | C++20 | Type-safe string formatting | `std::format("{}-{}", a, b);` |
| 73 | Calendar/time zones | C++20 | Rich date/time in `<chrono>` | `std::chrono::year{2026}/7/7;` |
| 74 | `std::jthread` | C++20 | Auto-joining, stoppable thread | `std::jthread t(func);` |
| 75 | `std::stop_token` | C++20 | Cooperative cancellation token | `if (st.stop_requested()) return;` |
| 76 | `std::latch` | C++20 | Single-use thread countdown | `std::latch l{3}; l.count_down();` |
| 77 | `std::barrier` | C++20 | Reusable thread synchronization point | `std::barrier b{2};` |
| 78 | `std::counting_semaphore` | C++20 | Counting resource semaphore | `std::counting_semaphore<> sem{1};` |
| 79 | `std::atomic_ref` | C++20 | Atomic ops on non-atomic objects | `std::atomic_ref{x}.fetch_add(1);` |
| 80 | `[[likely]]` / `[[unlikely]]` | C++20 | Branch-prediction hints | `if (x) [[likely]] {}` |
| 81 | `std::bit_cast` | C++20 | Reinterpret bits safely | `auto i = std::bit_cast<int>(f);` |
| 82 | `using enum` | C++20 | Bring enumerators into scope | `using enum Color;` |
| 83 | `std::expected` | C++23 | Value-or-error return type | `std::expected<int,E> r = 5;` |
| 84 | `std::mdspan` | C++23 | Multidimensional array view | `std::mdspan m{data, 2, 3};` |
| 85 | `std::print` | C++23 | Direct formatted console output | `std::print("{}\n", x);` |
| 86 | Deducing `this` | C++23 | Explicit object parameter | `auto f(this Self&& self);` |
| 87 | `if consteval` | C++23 | Branch on constant evaluation | `if consteval { } else { }` |
| 88 | `std::flat_map` | C++23 | Sorted-vector-backed map | `std::flat_map<int,int> m;` |
| 89 | `std::flat_set` | C++23 | Sorted-vector-backed set | `std::flat_set<int> s;` |
| 90 | `std::generator` | C++23 | Coroutine-based lazy range | `std::generator<int> g();` |
| 91 | `<stacktrace>` | C++23 | Capture current call stack | `std::stacktrace::current();` |
| 92 | `views::zip` | C++23 | Iterate ranges in lockstep | `for (auto [a,b] : std::views::zip(x,y)){}` |
| 93 | `views::enumerate` | C++23 | Index-value pairs over a range | `for (auto [i,v] : std::views::enumerate(v)){}` |
| 94 | `ranges::to` | C++23 | Materialize a range into a container | `auto v = r \| std::ranges::to<std::vector>();` |
| 95 | Monadic `optional` | C++23 | Chain optional transformations | `o.and_then(f).transform(g);` |
| 96 | `std::to_underlying` | C++23 | Convert enum to its base type | `std::to_underlying(Color::Red);` |
| 97 | `std::unreachable` | C++23 | Mark unreachable code paths | `std::unreachable();` |
| 98 | Multidim `operator[]` | C++23 | Multiple subscript arguments | `m[i, j] = 1;` |
| 99 | `[[assume]]` | C++23 | Give the optimizer an assumption | `[[assume(x > 0)]];` |
| 100 | `import std;` | C++23 | Import the whole standard library | `import std;` |

---

## 3. "Which Standard Introduced X?" Quick Lookup

Alphabetical quick reference for the classic "since which standard?" interview question.

| Feature | Standard |
|---------|----------|
| `[[assume]]` | C++23 |
| `[[likely]]` / `[[unlikely]]` | C++20 |
| `[[nodiscard]]` | C++17 |
| `auto` (type deduction) | C++11 |
| Binary literals (`0b…`) | C++14 |
| Calendar / time zones (`<chrono>`) | C++20 |
| Class Template Arg Deduction (CTAD) | C++17 |
| Concepts | C++20 |
| `constexpr` | C++11 |
| `constexpr` (relaxed) | C++14 |
| `consteval` | C++20 |
| `constinit` | C++20 |
| Coroutines (`co_await`/`co_yield`/`co_return`) | C++20 |
| `decltype` | C++11 |
| Deducing `this` | C++23 |
| Designated initializers | C++20 |
| Digit separators (`1'000`) | C++14 |
| `enum class` | C++11 |
| Fold expressions | C++17 |
| Generic lambdas | C++14 |
| `if constexpr` | C++17 |
| `if consteval` | C++23 |
| `if`/`switch` with initializer | C++17 |
| Inline variables | C++17 |
| Lambdas | C++11 |
| Lambda init-capture | C++14 |
| Modules | C++20 |
| Move semantics / rvalue refs | C++11 |
| `noexcept` | C++11 |
| `nullptr` | C++11 |
| Parallel algorithms | C++17 |
| Range-based `for` | C++11 |
| Ranges & views | C++20 |
| Return-type deduction (functions) | C++14 |
| Smart pointers (`unique`/`shared`/`weak`) | C++11 |
| Spaceship operator `<=>` | C++20 |
| Structured bindings | C++17 |
| `static_assert` | C++11 |
| `std::any` | C++17 |
| `std::array` | C++11 |
| `std::atomic` | C++11 |
| `std::atomic_ref` | C++20 |
| `std::barrier` / `std::latch` | C++20 |
| `std::counting_semaphore` | C++20 |
| `std::expected` | C++23 |
| `std::filesystem` | C++17 |
| `std::flat_map` / `std::flat_set` | C++23 |
| `std::format` | C++20 |
| `std::function` | C++11 |
| `std::generator` | C++23 |
| `std::jthread` | C++20 |
| `std::make_shared` | C++11 |
| `std::make_unique` | C++14 |
| `std::mdspan` | C++23 |
| `std::optional` | C++17 |
| `std::print` / `std::println` | C++23 |
| `std::span` | C++20 |
| `std::stacktrace` | C++23 |
| `std::string_view` | C++17 |
| `std::thread` | C++11 |
| `std::tuple` | C++11 |
| `std::variant` | C++17 |
| Uniform init `{}` | C++11 |
| Unordered containers | C++11 |
| `using enum` | C++20 |
| Variable templates | C++14 |
| Variadic templates | C++11 |

> Common traps: `make_unique` is **C++14** (not C++11, even though `make_shared` and `unique_ptr` are C++11). `std::string_view` is **C++17** while `std::span` is **C++20**. `std::format` is **C++20** but `std::print` is **C++23**.

---

## 4. Interview Tips on Versions

- **Know what "modern C++" means.** When an interviewer says "modern C++," they almost always mean C++11 and later — value semantics, RAII with smart pointers, `auto`, lambdas, range-`for`, and avoiding raw `new`/`delete`. Anchor your answers there.
- **Default to a safe baseline.** C++17 is a very safe assumption for production compilers today (GCC, Clang, MSVC all fully support it). C++20 support is broad but feature-uneven; C++23 support is still maturing across toolchains. Mentioning this awareness signals real-world experience.
- **Be precise about attribution.** Interviewers love the "since which standard?" gotcha. Nail the classic traps: `make_unique` (C++14), `std::string_view` (C++17), `std::span`/`std::format` (C++20), `std::print`/`std::expected` (C++23).
- **Coroutines and modules are "language-level, library-thin" in C++20.** C++20 shipped the coroutine *machinery* but no standard coroutine types (`std::generator` only arrived in C++23). Modules are standardized but build-system and toolchain support lagged for years — say you'd verify support before adopting them on a team.
- **Frame move semantics as the headline C++11 idea.** If asked what changed most in modern C++, "move semantics and value-category-aware design" is a strong, senior-sounding answer.
- **Prefer the highest-level tool that's available.** Ranges over manual iterator loops, `std::format`/`std::print` over `printf`/stringstreams, `std::optional`/`std::expected` over sentinel values and out-parameters — but qualify by the standard the codebase targets.
- **Talk about migration realism.** Real teams pin a standard via `-std=c++17`/`/std:c++20`. Mention that adopting a new standard is gated by compiler versions, CI, and third-party library support, not just personal preference.
- **Don't over-claim C++23.** It's fine to reference `std::expected`, `std::mdspan`, `deducing this`, and `std::print`, but acknowledge that full library support is still landing across the major compilers.
