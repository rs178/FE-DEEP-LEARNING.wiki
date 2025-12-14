Perfect — I’ll do this in **two clean parts**:

1️⃣ **Export JavaScript as a Markdown / Wiki-ready document**
2️⃣ **Immediately continue with TypeScript → Fundamentals**

---

# 📘 JavaScript Interview Preparation (Senior / Staff Level)

> **Scope:** Complete JavaScript concept inventory for 10+ years frontend engineers
> **Usage:** Interview prep, wiki, Notion, Obsidian, or internal docs

---

## JavaScript

### Fundamentals (1–50)

<details>
<summary><strong>Click to expand Fundamentals</strong></summary>

1. JavaScript execution model
2. Execution context
3. Call stack
4. Lexical scope
5. Scope chain
6. Global scope
7. Function scope
8. Block scope
9. Hoisting
10. Temporal Dead Zone (TDZ)
11. Closures
12. Closure pitfalls
13. Function declarations vs expressions
14. Arrow functions
15. `this` keyword
16. Implicit binding
17. Explicit binding (`call`, `apply`, `bind`)
18. Default binding
19. Constructor functions
20. Prototypes
21. `__proto__` vs `prototype`
22. Object creation patterns
23. Inheritance patterns
24. ES6 classes
25. Encapsulation techniques
26. Immutability
27. Primitive vs reference types
28. Equality (`==` vs `===`)
29. Type coercion
30. Truthy / falsy values
31. JavaScript data types
32. `typeof` operator
33. `instanceof`
34. Property descriptors
35. Enumerating properties
36. Spread operator
37. Rest parameters
38. Destructuring
39. Optional chaining
40. Nullish coalescing
41. Strict mode
42. ES Modules
43. Import / export semantics
44. Dynamic imports
45. Error handling
46. Custom errors
47. Stack traces
48. Garbage collection basics
49. Memory leaks (intro)
50. JS best practices

</details>

---

### Intermediate Concepts (51–100)

<details>
<summary><strong>Click to expand Intermediate</strong></summary>

51. Event loop
52. Promises
53. Async / await
54. Generator functions
55. Iterators
56. Symbols
57. WeakMap / WeakSet
58. Event delegation
59. Debounce & throttle
60. Currying
61. Composition vs inheritance
62. Higher-order functions
63. Memoization
64. Closures for debouncing
65. Deep vs shallow copy
66. `Object.freeze`
67. Proxy & Reflect
68. Module pattern
69. Revealing module pattern
70. Mixins
71. Event loop starvation
72. Microtasks vs macrotasks
73. Timers
74. Memory leaks (advanced causes)
75. GC optimization patterns
76. Async patterns
77. Promise utilities
78. `requestAnimationFrame`
79. Debugging async code
80. Event bubbling vs capturing
81. Custom events
82. MutationObserver
83. IntersectionObserver
84. Browser Web APIs
85. Layout thrashing
86. Functional programming patterns
87. Immutability helpers
88. Typed arrays
89. String performance
90. Template literals
91. Regular expressions
92. Number precision
93. Date & time pitfalls
94. JSON handling
95. Browser storage
96. Async error propagation
97. `eval` risks
98. JSONP & CORS
99. Data cloning strategies
100. JS design patterns

</details>

---

### Advanced / Senior-Level Concepts (101–150)

<details>
<summary><strong>Click to expand Advanced</strong></summary>

101. Event loop & rendering
102. Task prioritization
103. Long tasks & INP
104. `requestIdleCallback`
105. rAF internals
106. JS & rendering pipeline
107. Main thread contention
108. Web Workers
109. SharedArrayBuffer & Atomics
110. OffscreenCanvas
111. Structured cloning
112. Memory profiling
113. GC tuning awareness
114. JS engine optimizations
115. De-optimization
116. Inline caching
117. Hot vs cold paths
118. Monomorphism vs polymorphism
119. Performance cliffs
120. Binary data handling
121. Streaming APIs
122. Backpressure
123. AbortController
124. Fetch internals
125. HTTP caching interaction
126. Module loading performance
127. Tree shaking mechanics
128. Code splitting strategies
129. Lazy loading pitfalls
130. JS & accessibility
131. Cross-browser issues
132. Polyfills vs transpilation
133. Error boundaries (JS view)
134. Global error handlers
135. Source maps
136. JS sandboxing
137. Cross-origin isolation
138. Feature detection
139. Defensive coding
140. JS observability
141. Micro-frontend JS concerns
142. Third-party script risks
143. Runtime configuration
144. Feature flags
145. Resilience patterns
146. Circuit breakers (frontend)
147. JS API design
148. Backward compatibility
149. JS anti-patterns
150. Senior-level decision making

</details>

---

✅ **JavaScript section complete and wiki-ready**

---

# 📘 TypeScript Interview Preparation (Senior / Staff Level)

## TypeScript

### Fundamentals (Baseline Expectations)

1. **TypeScript vs JavaScript**

   * Q1: Why use TypeScript?
   * Q2: What problems does TS solve?
   * Q3: Tradeoffs of adding TS?

2. **Static typing**

   * Q1: What is static typing?
   * Q2: Compile-time vs runtime errors?
   * Q3: How does TS improve refactoring?

3. **Type inference**

   * Q1: How does TS infer types?
   * Q2: When does inference fail?
   * Q3: When should you annotate explicitly?

4. **Basic types**

   * Q1: `string`, `number`, `boolean`, `void`, `never`
   * Q2: When is `never` used?
   * Q3: Differences between `any` and `unknown`?

5. **`any`**

   * Q1: Why is `any` dangerous?
   * Q2: When is `any` acceptable?
   * Q3: Migration strategies away from `any`?

6. **`unknown`**

   * Q1: How is `unknown` safer than `any`?
   * Q2: How do you narrow `unknown`?
   * Q3: Common use cases?

7. **Union types**

   * Q1: How do union types work?
   * Q2: Narrowing unions?
   * Q3: Pitfalls with large unions?

8. **Intersection types**

   * Q1: What are intersection types?
   * Q2: When to use intersections?
   * Q3: Intersection vs interface extension?

9. **Literal types**

   * Q1: What are literal types?
   * Q2: How are they used in APIs?
   * Q3: Benefits for correctness?

10. **Enums**

    * Q1: Numeric vs string enums?
    * Q2: Enum vs union literals?
    * Q3: Why enums are often avoided?

11. **Type aliases**

    * Q1: What is a type alias?
    * Q2: Alias vs interface?
    * Q3: When to prefer alias?

12. **Interfaces**

    * Q1: What are interfaces?
    * Q2: Declaration merging?
    * Q3: Public API design with interfaces?

13. **Structural typing**

    * Q1: What is structural typing?
    * Q2: How does it differ from nominal typing?
    * Q3: Pros/cons in large codebases?

14. **Optional properties**

    * Q1: How do optional properties work?
    * Q2: Undefined vs optional?
    * Q3: Runtime safety issues?

15. **Readonly properties**

    * Q1: What does `readonly` enforce?
    * Q2: Compile-time vs runtime immutability?
    * Q3: Use cases?

16. **Index signatures**

    * Q1: What are index signatures?
    * Q2: Common misuse?
    * Q3: Alternatives?

17. **Function typing**

    * Q1: How do you type functions?
    * Q2: Optional and default params?
    * Q3: Rest parameters typing?

18. **Void vs never**

    * Q1: Difference between `void` and `never`?
    * Q2: When does a function return `never`?
    * Q3: Use cases?

19. **Type assertions**

    * Q1: What are type assertions?
    * Q2: `as` vs angle-bracket syntax?
    * Q3: Why assertions are risky?

20. **Strict mode flags**

    * Q1: What does `strict` enable?
    * Q2: `strictNullChecks` impact?
    * Q3: Migrating legacy code to strict?

---

Continuing **TypeScript** exactly in the same **exhaustive, inventory-style**, wiki-ready format.

---

## TypeScript

### Fundamentals (continued)

21. **Optional chaining in TypeScript**

* Q1: How does TS type optional chaining?
* Q2: When does it still produce runtime errors?
* Q3: Optional chaining vs defensive checks?

22. **Nullish coalescing**

* Q1: How does `??` affect type narrowing?
* Q2: Difference vs `||` in TS?
* Q3: Common bugs with falsy values?

23. **Non-null assertion (`!`)**

* Q1: What does non-null assertion do?
* Q2: Why is it dangerous?
* Q3: When is it acceptable?

24. **Definite assignment assertion**

* Q1: What problem does `!:` solve?
* Q2: Common misuse cases?
* Q3: Alternatives?

25. **Type narrowing**

* Q1: What is control flow analysis?
* Q2: How does TS narrow types?
* Q3: Where does narrowing fail?

26. **Type guards**

* Q1: What is a type guard?
* Q2: Custom type guards?
* Q3: Runtime vs compile-time tradeoffs?

27. **`in` operator narrowing**

* Q1: How does `in` narrow union types?
* Q2: Pitfalls with optional properties?
* Q3: When is it unsafe?

28. **`instanceof` narrowing**

* Q1: How does `instanceof` work in TS?
* Q2: Why does it fail across realms?
* Q3: Alternatives?

29. **Discriminated unions**

* Q1: What is a discriminated union?
* Q2: Why is it preferred for state modeling?
* Q3: Exhaustiveness checking?

30. **Exhaustive switch checking**

* Q1: How to enforce exhaustive checks?
* Q2: Using `never` for safety?
* Q3: Benefits for refactoring?

---

### Intermediate Concepts

31. **Generics – fundamentals**

* Q1: Why use generics?
* Q2: Generic constraints?
* Q3: When not to use generics?

32. **Generic functions**

* Q1: How does inference work with generics?
* Q2: Explicit vs inferred generics?
* Q3: Common inference failures?

33. **Generic interfaces**

* Q1: How do generic interfaces work?
* Q2: When to parameterize interfaces?
* Q3: API design implications?

34. **Generic classes**

* Q1: Use cases for generic classes?
* Q2: Runtime implications?
* Q3: When are they overkill?

35. **Generic constraints (`extends`)**

* Q1: How do constraints work?
* Q2: Why constrain generics?
* Q3: Over-constraining pitfalls?

36. **Default generic types**

* Q1: Why use default generics?
* Q2: Improving API ergonomics?
* Q3: When defaults backfire?

37. **Utility types – overview**

* Q1: Why utility types exist?
* Q2: When to use vs custom types?
* Q3: Readability tradeoffs?

38. **`Partial<T>`**

* Q1: What does `Partial` do?
* Q2: Shallow vs deep partial?
* Q3: Common misuse?

39. **`Required<T>`**

* Q1: How does `Required` work?
* Q2: Interaction with optional properties?
* Q3: Runtime mismatch risks?

40. **`Readonly<T>`**

* Q1: Compile-time immutability?
* Q2: Shallow vs deep readonly?
* Q3: When readonly hurts flexibility?

41. **`Pick<T, K>`**

* Q1: How does `Pick` work?
* Q2: Use cases in API shaping?
* Q3: Alternatives?

42. **`Omit<T, K>`**

* Q1: How does `Omit` work?
* Q2: Why it’s common in React props?
* Q3: Pitfalls with refactoring?

43. **`Record<K, T>`**

* Q1: What problem does `Record` solve?
* Q2: Record vs index signatures?
* Q3: Runtime assumptions?

44. **`ReturnType<T>`**

* Q1: How does ReturnType work?
* Q2: Why useful for refactors?
* Q3: Limitations?

45. **`Parameters<T>`**

* Q1: How does Parameters work?
* Q2: Use cases in wrapper functions?
* Q3: API coupling risks?

46. **Mapped types**

* Q1: What are mapped types?
* Q2: How do they iterate keys?
* Q3: Performance considerations?

47. **Readonly mapped modifiers**

* Q1: How do modifiers work?
* Q2: Adding/removing readonly?
* Q3: API evolution concerns?

48. **Conditional types**

* Q1: What are conditional types?
* Q2: When are they evaluated?
* Q3: Readability vs power tradeoff?

49. **Distributive conditional types**

* Q1: What makes conditional types distributive?
* Q2: Common surprises?
* Q3: How to prevent distribution?

50. **`infer` keyword**

* Q1: What does `infer` do?
* Q2: Common patterns using infer?
* Q3: Debugging inferred types?

---

### Advanced / Senior-Level Concepts

51. **Advanced conditional types**

* Q1: Nested conditional types?
* Q2: Performance implications?
* Q3: When they become unmaintainable?

52. **Recursive types**

* Q1: How do recursive types work?
* Q2: Depth limits in TS?
* Q3: Use cases (ASTs, schemas)?

53. **Template literal types**

* Q1: What are template literal types?
* Q2: String manipulation at type level?
* Q3: Real-world API safety?

54. **Key remapping in mapped types**

* Q1: How does key remapping work?
* Q2: Renaming properties safely?
* Q3: Refactor implications?

55. **Indexed access types**

* Q1: What are indexed access types?
* Q2: How do they model object access?
* Q3: Common mistakes?

56. **Lookup types**

* Q1: How lookup types differ from indexing?
* Q2: Usage in generic APIs?
* Q3: Debugging complexity?

57. **Type-level computation**

* Q1: What is type-level programming?
* Q2: Where should you stop?
* Q3: Cost vs benefit?

58. **Branded types**

* Q1: What are branded/opaque types?
* Q2: Preventing primitive misuse?
* Q3: Runtime vs compile-time enforcement?

59. **Nominal typing patterns**

* Q1: How to simulate nominal typing?
* Q2: Why TS is structurally typed?
* Q3: Use cases in domain modeling?

60. **API boundary typing**

* Q1: Why API boundaries matter?
* Q2: Internal vs external types?
* Q3: Versioning strategies?

61. **Runtime validation vs TS**

* Q1: Why TS is not runtime safety?
* Q2: Zod / io-ts patterns?
* Q3: Performance implications?

62. **Type-safe error handling**

* Q1: Modeling errors in types?
* Q2: Result vs throw patterns?
* Q3: DX tradeoffs?

63. **Type-safe configuration**

* Q1: Typing env/config objects?
* Q2: Build-time vs runtime config?
* Q3: Preventing misconfiguration?

64. **Typing async functions**

* Q1: How async affects return types?
* Q2: Promise inference pitfalls?
* Q3: Error typing limitations?

65. **Typing fetch / API clients**

* Q1: End-to-end typed APIs?
* Q2: Client vs server ownership?
* Q3: Schema-driven typing?

66. **Typing React props**

* Q1: PropsWithChildren vs explicit children?
* Q2: Default props typing?
* Q3: Over-typing components?

67. **Typing React hooks**

* Q1: Typing custom hooks?
* Q2: Generic hooks patterns?
* Q3: Inference vs annotation?

68. **Context typing**

* Q1: How to type React context safely?
* Q2: Null context pitfalls?
* Q3: Enforcing provider usage?

69. **Typing reducers**

* Q1: How to type reducers correctly?
* Q2: Discriminated unions for actions?
* Q3: Scaling reducer types?

70. **Type-safe state machines**

* Q1: Modeling states with unions?
* Q2: Preventing invalid transitions?
* Q3: Complexity tradeoffs?

71. **Declaration merging**

* Q1: How does declaration merging work?
* Q2: When is it useful?
* Q3: Why it’s dangerous in large codebases?

72. **Module augmentation**

* Q1: What is module augmentation?
* Q2: Extending third-party libraries?
* Q3: Maintenance risks?

73. **`.d.ts` files**

* Q1: When do you write `.d.ts`?
* Q2: Ambient vs module declarations?
* Q3: Common mistakes?

74. **Third-party typings**

* Q1: How to evaluate type quality?
* Q2: Fixing broken typings?
* Q3: Fork vs patch strategies?

75. **TypeScript compiler options**

* Q1: Important `tsconfig` flags?
* Q2: Strictness tradeoffs?
* Q3: Performance impact?

76. **Incremental builds**

* Q1: How incremental compilation works?
* Q2: Monorepo considerations?
* Q3: CI optimizations?

77. **Project references**

* Q1: What are project references?
* Q2: When to use them?
* Q3: Build complexity tradeoffs?

78. **Monorepo TypeScript**

* Q1: Sharing types across packages?
* Q2: Versioning strategies?
* Q3: Build performance concerns?

79. **TypeScript performance**

* Q1: What slows down TS compilation?
* Q2: How to optimize large projects?
* Q3: Tradeoffs of advanced types?

80. **Editor tooling**

* Q1: How TS powers IDE features?
* Q2: Language server limitations?
* Q3: Debugging type issues?

81. **Refactoring with TS**

* Q1: How TS enables safe refactors?
* Q2: Refactoring public APIs?
* Q3: Avoiding breaking changes?

82. **Migration strategies**

* Q1: Migrating JS → TS incrementally?
* Q2: Handling legacy code?
* Q3: Team adoption challenges?

83. **Type ownership**

* Q1: Who owns shared types?
* Q2: Preventing type drift?
* Q3: API governance?

84. **Backward compatibility**

* Q1: Evolving types safely?
* Q2: Deprecation patterns?
* Q3: Communicating breaking changes?

85. **Over-typing vs under-typing**

* Q1: How much typing is enough?
* Q2: Signals of over-engineering?
* Q3: Balancing DX and safety?

86. **Type-driven design**

* Q1: Designing APIs from types first?
* Q2: Benefits for correctness?
* Q3: When it slows development?

87. **TypeScript anti-patterns**

* Q1: Common senior-level mistakes?
* Q2: Why they persist?
* Q3: How to fix them safely?

88. **Type erasure**

* Q1: What is type erasure?
* Q2: Runtime implications?
* Q3: Why TS can’t enforce runtime safety?

89. **Interop with JavaScript**

* Q1: Typing JS-heavy codebases?
* Q2: JSDoc vs TS?
* Q3: Gradual typing strategies?

90. **Interop with JSON**

* Q1: Safely typing JSON data?
* Q2: Validation vs trust?
* Q3: Schema-driven approaches?

91. **TS and build tools**

* Q1: TS with Babel vs tsc?
* Q2: Build-time tradeoffs?
* Q3: Source map issues?

92. **TS in testing**

* Q1: Typing mocks and test utilities?
* Q2: Tradeoffs in strict tests?
* Q3: DX vs safety?

93. **TS in Node vs browser**

* Q1: Lib definitions differences?
* Q2: DOM vs Node typings?
* Q3: Target environments?

94. **TS for performance-critical code**

* Q1: Does TS affect runtime performance?
* Q2: Where TS helps optimization?
* Q3: Misconceptions?

95. **TS and security**

* Q1: What TS can and cannot prevent?
* Q2: Type safety vs security?
* Q3: Common false assumptions?

96. **TypeScript and code reviews**

* Q1: What to look for in TS reviews?
* Q2: Smells in type definitions?
* Q3: Coaching junior devs?

97. **Public API typing**

* Q1: Designing stable public types?
* Q2: Semver and types?
* Q3: Breaking change detection?

98. **TS in large teams**

* Q1: Enforcing consistency?
* Q2: Linting vs compiler?
* Q3: Governance models?

99. **TypeScript at scale**

* Q1: Lessons from large TS codebases?
* Q2: When TS becomes a bottleneck?
* Q3: Mitigation strategies?

100. **Senior-level TypeScript judgment**

* Q1: When to simplify types?
* Q2: When to accept unsafety?
* Q3: What distinguishes senior TS usage?

---

✅ **TypeScript now covered with 100+ concepts**

---


