
## JavaScript Fundamentals – Lead Frontend Engineer (10+ Years Experience)

This document explains **core JavaScript fundamentals in depth**, from the perspective of a senior/lead frontend engineer. Each section contains **numbered questions**, **clear mental models**, and **JavaScript code examples** where appropriate.

---

## JavaScript Execution Model

### 1. How does JavaScript execute code in a single-threaded environment?
JavaScript executes code on a **single main thread**, meaning only one statement can run at any moment. Concurrency is achieved through the **event loop**, not parallel execution.

Core components:
- **Call Stack** – executes synchronous code
- **Web APIs** – async browser APIs (timers, fetch, DOM events)
- **Microtask Queue** – Promises, queueMicrotask
- **Task Queue** – setTimeout, events
- **Event Loop** – orchestrates execution

```javascript
console.log("A");

setTimeout(() => console.log("B"), 0);

Promise.resolve().then(() => console.log("C"));

console.log("D");
```

Output:
```
A
D
C
B
```

---

### 2. What does “run-to-completion” mean?
Once a function begins executing, it **runs entirely before another task can interrupt it**. JavaScript has **no preemption**.

Guarantees:
- No shared-memory race conditions
- Predictable execution order

---

### 3. How does the call stack work?
The call stack is a **LIFO (Last In, First Out)** structure tracking active function calls.

```javascript
function a() {
  b();
}
function b() {
  c();
}
function c() {}

a();
```

Call stack progression:
```
a → b → c → pop → pop → pop
```

---

## Execution Context

### 4. What is an execution context?
An execution context is the **environment in which JavaScript code is evaluated and executed**.

Types:
- Global Execution Context
- Function Execution Context
- Eval Execution Context (rare, discouraged)

---

### 5. Difference between global and function execution context?

| Aspect | Global Context | Function Context |
|-----|-----|-----|
| Created | Once | Per function call |
| Scope | Global | Local + outer |
| this | globalThis | Depends on invocation |
| Lifetime | Entire app | Until function returns |

---

### 6. What gets created during execution context creation?
During the **creation phase**:
1. Lexical Environment
2. Variable Environment
3. `this` binding

---

## Call Stack

### 7. How does the call stack manage function calls?
Each function call:
1. Pushes a frame
2. Executes
3. Pops when finished

---

### 8. What causes stack overflow?
Excessive nested calls exceed stack memory.

```javascript
function recurse() {
  recurse();
}
recurse(); // RangeError
```

---

### 9. How does recursion impact the call stack?
Each recursive call consumes stack space. JavaScript engines **do not reliably optimize tail calls**, so recursion must be used carefully.

---

## Lexical Scope

### 10. What is lexical scoping?
Scope is determined by **where code is written**, not where it’s called.

---

### 11. How is scope determined in JavaScript?
By **static nesting of functions and blocks** at author time.

---

### 12. How does lexical scope differ from dynamic scope?

| Lexical Scope | Dynamic Scope |
|-------------|---------------|
| Based on code location | Based on call stack |
| Used in JavaScript | Not used |

---

## Scope Chain

### 13. What is the scope chain?
A chain of lexical environments used to resolve identifiers.

---

### 14. How does JS resolve variable lookups?
Search order:
1. Local scope
2. Parent scopes
3. Global scope

---

### 15. What happens if a variable is not found?
A `ReferenceError` is thrown.

---

## Global Scope

### 16. What lives in the global scope?
- Global variables
- Built-ins (`Array`, `Promise`)
- Browser globals (`window`, `document`)

---

### 17. Why is global scope pollution dangerous?
- Naming collisions
- Hidden dependencies
- Memory leaks

---

### 18. How do modules avoid global scope issues?
Each ES module has its **own top-level scope**.

---

## Function Scope

### 19. What variables are function-scoped?
Variables declared with `var`.

---

### 20. How does var differ from block scope?
`var` ignores block boundaries.

```javascript
if (true) {
  var x = 1;
}
console.log(x); // 1
```

---

### 21. Why was function scope problematic historically?
- Loop bugs
- Accidental overwrites
- Poor encapsulation

---

## Block Scope

### 22. What introduces block scope?
`let` and `const`.

---

### 23. Difference between let, const, and var?

| Keyword | Scope | Reassignable | Hoisted |
|------|------|-------------|--------|
| var | Function | Yes | Yes |
| let | Block | Yes | TDZ |
| const | Block | No | TDZ |

---

### 24. Common bugs caused by incorrect scoping?
- Loop closures
- Shadowing
- TDZ errors

---

## Hoisting

### 25. What is hoisting?
Declarations are moved to the **top of their scope** during compilation.

---

### 26. How are declarations hoisted?
- `var` → initialized to `undefined`
- `let/const` → TDZ
- Function declarations → fully hoisted

---

### 27. What is the temporal dead zone?
The period where `let/const` exist but cannot be accessed.

---

## Temporal Dead Zone (TDZ)

### 28. What is TDZ?
A safety window preventing premature access to variables.

---

### 29. Why does TDZ exist?
To eliminate bugs caused by accessing uninitialized bindings.

---

### 30. How does TDZ prevent bugs?
It fails fast with runtime errors.

---

## Closures

### 31. What is a closure?
A function that **retains access to variables from its lexical scope** even after that scope exits.

```javascript
function counter() {
  let count = 0;
  return () => ++count;
}
```

---

### 32. How do closures retain state?
They keep references to their lexical environment.

---

### 33. Real-world use cases of closures?
- React hooks
- Memoization
- Event handlers
- Encapsulation

---

## Common Closure Pitfalls

### 34. How can closures cause memory leaks?
Long-lived closures retaining large objects.

---

### 35. Closures in loops—what can go wrong?
```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000);
}
// 3, 3, 3
```

---

### 36. How do you debug closure-related issues?
- Heap snapshots
- Retained object inspection
- Scope analysis

---

## Function Declarations vs Expressions

### 37. What’s the difference?
Declarations are hoisted; expressions are not.

---

### 38. How does hoisting differ?
```javascript
foo(); // works
function foo() {}

bar(); // error
const bar = () => {};
```

---

### 39. When to use each?
- Declarations: public APIs
- Expressions: callbacks, closures

---

## Arrow Functions

### 40. How do arrow functions differ?
- No `this`
- No `arguments`
- Cannot be constructors

---

### 41. How is `this` handled?
Lexically inherited from parent scope.

---

### 42. When should arrow functions not be used?
- Object methods
- Constructors
- Prototype methods

---

## `this` Keyword

### 43. How is `this` determined?
By **call site**, not definition.

---

### 44. What are the binding rules (priority)?
1. `new`
2. `bind`
3. `call/apply`
4. Implicit
5. Default

---

### 45. Common `this` bugs?
- Lost context in callbacks
- Arrow misuse

---

## Implicit Binding

### 46. What is implicit binding?
`this` refers to the object before the dot.

---

### 47. How does method invocation affect this?
```javascript
obj.method(); // this === obj
```

---

### 48. How can implicit binding be lost?
```javascript
const fn = obj.method;
fn(); // this lost
```

---

## Explicit Binding

### 49. How do call, apply, and bind work?
They explicitly set `this`.

---

### 50. Differences between them?

| Method | Invocation | Arguments |
|-----|-----|-----|
| call | Immediate | Comma-separated |
| apply | Immediate | Array |
| bind | Deferred | Comma-separated |

---

### 51. Real-world use cases?
Event handlers, callbacks, partial application.

---

## Default Binding

### 52. What happens when no binding rule applies?
`this` defaults to:
- `window` (non-strict)
- `undefined` (strict)

---

### 53. How does strict mode change default binding?
Prevents accidental global access.

---

### 54. Why is default binding risky?
Leads to silent global mutations.

---

## Constructor Functions

### 55. How does `new` work internally?
1. Create object
2. Set prototype
3. Bind `this`
4. Return object

---

### 56. What happens if `new` is omitted?
`this` points to global or undefined.

---

### 57. How does constructor binding affect `this`?
It overrides all other bindings.

---

## Prototypes

### 58. What is the prototype chain?
A linked inheritance chain for property lookup.

---

### 59. How does property lookup work?
Object → prototype → prototype’s prototype → null.

---

### 60. Why is prototypal inheritance used?
Memory efficiency and dynamic behavior.

---

## `__proto__` vs `prototype`

### 61. Difference between them?
- `prototype`: constructor property
- `__proto__`: internal linkage

---

### 62. When should each be used?
Prefer `Object.getPrototypeOf`.

---

### 63. Why is `__proto__` discouraged?
Legacy, slower, non-standard originally.

---

## Object Creation Patterns

### 64. Object literals vs constructors vs Object.create?

| Pattern | Use Case |
|------|------|
| Literal | Simple data |
| Constructor | Shared methods |
| Object.create | Precise control |

---

### 65. Tradeoffs?
- Constructors need `new`
- Factories allow composition

---

### 66. When to use factory functions?
When avoiding inheritance and favoring composition.

---

## Inheritance Patterns

### 67. How is inheritance implemented?
Via prototypes.

---

### 68. Classical vs prototypal inheritance?
JS uses **prototypal** inheritance.

---

### 69. Common inheritance pitfalls?
- Deep chains
- Tight coupling

---

## ES6 Classes

### 70. Are classes syntactic sugar?
Yes—over prototypes.

---

### 71. How do classes map to prototypes?
Methods live on `.prototype`.

---

### 72. When should classes be avoided?
Functional programming, composition-heavy designs.

---

## Encapsulation

### 73. How do you achieve encapsulation?
Closures, private fields, modules.

---

### 74. Closures vs private fields?

| Approach | Pros | Cons |
|------|------|------|
| Closures | Strong privacy | Memory |
| `#private` | Clear syntax | Newer |

---

### 75. Tradeoffs?
Readability vs flexibility.

---

## Immutability

### 76. Why is immutability important?
Predictability, debugging, state management.

---

### 77. How do you enforce immutability?
Spread, `Object.freeze`, libraries.

---

### 78. Performance tradeoffs?
More allocations, fewer side effects.

---

## Primitive vs Reference Types

### 79. Differences?
Primitives copied by value; objects by reference.

---

### 80. How does assignment differ?
```javascript
const a = {};
const b = a;
```

---

### 81. Equality implications?
References must match.

---

## Equality

### 82. `==` vs `===`?
Strict equality avoids coercion.

---

### 83. Why is `==` discouraged?
Hidden coercion rules.

---

### 84. Edge cases?
```javascript
[] == false // true
```

---

## Type Coercion

### 85. What is implicit coercion?
Automatic type conversion.

---

### 86. Common rules?
String + number → string.

---

### 87. How does coercion cause bugs?
Unexpected truthy/falsy values.

---

## Truthy and Falsy

### 88. What values are falsy?
`false, 0, '', null, undefined, NaN`

---

### 89. Common pitfalls?
```javascript
if (count) // fails for 0
```

---

### 90. Conditional impact?
Incorrect branching logic.

---

## Data Types

### 91. JavaScript data types?
Primitive + Object.

---

### 92. How are symbols used?
Unique object keys.

---

### 93. When to use BigInt?
Large integers beyond safe range.

---

## `typeof`

### 94. What does typeof return?
```javascript
typeof null // "object"
```

---

### 95. Why is typeof null a bug?
Legacy implementation.

---

### 96. Alternatives?
`Array.isArray`, `Object.prototype.toString`.

---

## `instanceof`

### 97. How does instanceof work?
Checks prototype chain.

---

### 98. When does it fail?
Multiple realms (iframes).

---

### 99. Alternatives?
Duck typing, symbols.

---

## Object Property Descriptors

### 100. What are writable, enumerable, configurable?
They define property behavior.

---

### 101. Getters/setters?
Computed properties.

---

### 102. When to use?
Libraries, frameworks.

---

## Enumerating Properties

### 103. for...in vs Object.keys vs Object.entries?

| Method | Includes Prototype |
|-----|-----|
| for...in | Yes |
| Object.keys | No |

---

### 104. Prototype implications?
for...in walks chain.

---

### 105. Performance considerations?
Avoid deep chains.

---

## Spread Operator

### 106. How does spread work?
Shallow copy.

---

### 107. Shallow vs deep copy?
Nested objects are shared.

---

### 108. Misuse cases?
Assuming deep immutability.

---

## Rest Parameters

### 109. Rest vs arguments?
Rest is a real array.

---

### 110. Why preferred?
Cleaner, predictable.

---

### 111. Performance?
Minimal overhead.

---

## Destructuring

### 112. How does destructuring work?
Pattern matching.

---

### 113. Defaults and renaming?
```javascript
const { x: y = 1 } = {};
```

---

### 114. Pitfalls?
Undefined destructuring.

---

## Optional Chaining

### 115. What problem does it solve?
Null-safe access.

---

### 116. vs logical AND?
Stops earlier.

---

### 117. Tradeoffs?
Readability improved.

---

## Nullish Coalescing

### 118. `??` vs `||`?
Respects `0` and `''`.

---

### 119. When to use?
Defaulting values.

---

### 120. Common mistakes?
Using with booleans incorrectly.

---

## Strict Mode

### 121. What does it enforce?
Safer semantics.

---

### 122. Runtime changes?
No silent globals.

---

### 123. Why use it?
Predictability.

---

## Modules (ESM)

### 124. How do ES modules work?
Static imports, isolated scope.

---

### 125. ESM vs CommonJS?

| Feature | ESM | CJS |
|-----|-----|-----|
| Syntax | import | require |
| Tree shaking | Yes | No |

---

### 126. Benefits?
Encapsulation, tooling.

---

## Import/Export

### 127. Named vs default exports?
Named preferred.

---

### 128. Tree shaking?
Relies on static exports.

---

### 129. Circular dependencies?
Can cause undefined bindings.

---

## Dynamic Imports

### 130. How do they work?
Return promises.

---

### 131. Frontend use cases?
Code splitting.

---

### 132. Bundling impact?
Smaller initial bundles.

---

## Error Handling

### 133. try/catch behavior?
Catches sync errors.

---

### 134. Sync vs async?
Async requires await.

---

### 135. Anti-patterns?
Swallowing errors.

---

## Custom Errors

### 136. Why create custom errors?
Better semantics.

---

### 137. Extending Error?
```javascript
class AppError extends Error {}
```

---

### 138. Production surfacing?
Logging + monitoring.

---

## Stack Traces

### 139. How generated?
From call stack.

---

### 140. Source maps?
Map minified code.

---

### 141. Debugging minified traces?
Use source maps.

---

## Garbage Collection

### 142. How does GC work?
Reachability-based.

---

### 143. What is reachability?
Accessible from roots.

---

### 144. Misconceptions?
Manual freeing.

---

## Memory Leaks

### 145. Causes?
Globals, listeners, closures.

---

### 146. Closure contribution?
Retained references.

---

### 147. Detection?
DevTools memory profiling.

---

## Best Practices

### 148. Maintainable patterns?
Pure functions, small modules.

---

### 149. Avoid pitfalls?
Prefer const, strict mode.

---

### 150. Senior-level JS?
Clarity, predictability, runtime mastery.

---

