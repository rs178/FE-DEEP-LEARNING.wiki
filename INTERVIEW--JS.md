## JAVASCRIPT 

## 1. Execution Context & the Call Stack

### Q1. Creation Phase vs. Execution Phase
Every time you run JavaScript, an **Execution Context** is created in two distinct stages:

* **Creation Phase**: The engine scans the code and sets up memory for variables and functions.
    * `var` declarations are hoisted and initialized as `undefined`.
    * `let` and `const` are hoisted but stay uninitialized in the **Temporal Dead Zone (TDZ)**.
    * Function declarations are stored in their entirety.
* **Execution Phase**: The engine executes the code line-by-line, assigning actual values to the memory slots created during the creation phase.



```javascript
console.log(greet); // (Creation) var is hoisted as undefined
// console.log(age); // (Creation) let is in TDZ; would throw ReferenceError

var greet = "Hello"; 
let age = 30;

function sayHi() { 
  console.log("Hi!"); 
}
```

### Q2. Recursion & the Call Stack
The **Call Stack** is a LIFO (Last In, First Out) structure. Every function invocation creates a new frame on the stack.



* **Maximum Call Stack Size Exceeded**: This occurs when the stack grows too large for the memory limit. It is usually caused by infinite recursion (missing a base case), causing the browser to throw a "Stack Overflow" error to prevent a system crash.

```javascript
function recurse(n) {
  if (n <= 0) return "Done"; // Base case
  return recurse(n - 1);
}
recurse(3); 
```

### Q3. Global vs. Function Context
The **Global Execution Context (GEC)** is created when the script starts. For every function call, a new **Function Execution Context (FEC)** is pushed onto the stack. When the function finishes, its FEC is popped off, and control returns to the GEC or the calling FEC.

---

## 2. Scopes & Variable Lifecycle

### Q1. var, let, and const Comparison

| Feature | `var` | `let` | `const` |
| :--- | :--- | :--- | :--- |
| **Scope** | Function-scoped | Block-scoped `{}` | Block-scoped `{}` |
| **Hoisting** | Initialized as `undefined` | Hoisted (Uninitialized) | Hoisted (Uninitialized) |
| **TDZ** | No | Yes | Yes |
| **Re-assignment** | Yes | Yes | No |

### Q2. Lexical Scoping
JavaScript uses **Lexical Scoping**, meaning the scope is determined by the physical location of the code within the file at "author time." Variable resolution follows the **Scope Chain**: checking the local scope first, then moving outward to parent scopes until reaching the Global scope.

### Q3. Block vs. Function Scope Bug
`var` ignores block boundaries (like `if` or `for`), which can cause unexpected behavior in asynchronous closures.

```javascript
// The Bug: var is function-scoped; 'i' is shared
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log('var:', i), 100); // Outputs 3, 3, 3
}

// The Fix: let is block-scoped; 'j' is unique per iteration
for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log('let:', j), 100); // Outputs 0, 1, 2
}
```

---

## 3. Primitive Types vs. Reference Types

### Q1. Stack vs. Heap
* **Stack**: Stores primitive values (Number, String, Boolean, etc.) and memory addresses (pointers). It features fast access but fixed sizes.
* **Heap**: Stores complex data like Objects and Arrays. It is larger and unstructured, suitable for data that grows dynamically.



### Q2. Immutability
* **Primitives**: Are immutable. You cannot modify a string; you can only replace the variable reference with a new string.
* **Objects**: The contents are mutable. A `const` object declaration only protects the **reference** (the pointer on the stack), not the internal data on the heap.

### Q3. Pass-by-Value vs. Reference
JavaScript is strictly **pass-by-value**. However, for objects, the "value" passed is the reference pointer.

```javascript
function mutate(obj, num) {
  obj.val = 20; // Mutates the original object in the heap
  num = 20;     // Only changes the local function copy
}

const myObj = { val: 10 };
let myNum = 10;
mutate(myObj, myNum);

console.log(myObj.val); // 20 (Reference affected)
console.log(myNum);    // 10 (Primitive unaffected)
```

---

## 4. Type Coercion & Equality

### Q1. Truthy/Falsy Evaluation
JavaScript coerces values to booleans in logical contexts (like `if` statements).
* **Falsy**: `false`, `0`, `""` (empty string), `null`, `undefined`, `NaN`.
* **Truthy**: Everything else, including `[]` (empty array) and `{}` (empty object).

### Q2. `[] == ![]` Walkthrough
1.  `![]` is evaluated first. Since `[]` is truthy, `![]` becomes `false`.
2.  The expression becomes `[] == false`.
3.  The `==` operator coerces the array to a primitive string: `"" == false`.
4.  Both are converted to numbers for comparison: `0 == 0`.
5.  **Result**: `true`.

### Q3. Strict (===) vs. Loose (==) Equality
* **Loose (==)**: Performs type coercion before comparing values.
* **Strict (===)**: Checks both value and type without coercion. This is the industry standard.
* **Valid use for `==`**: `if (variable == null)` is a clean shorthand to check if a variable is either `null` or `undefined`.

---

## 5. The `this` Keyword

### Q1. How `this` is Determined
* **Global**: Refers to the `window` object in browsers.
* **Method**: In `obj.fn()`, `this` refers to `obj`.
* **Arrow Function**: Inherits `this` from the parent lexical scope.
* **Constructor**: When using `new`, `this` refers to the new instance.

### Q2. Call, Apply, Bind
These methods allow for explicit manual binding of `this`.

```javascript
const person = { name: "Alice" };
function greet(hobby) { console.log(`${this.name} likes ${hobby}`); }

greet.call(person, "coding");       // Immediate execution
greet.apply(person, ["coding"]);    // Immediate execution (Array args)
const bound = greet.bind(person);   // Returns a new bound function
bound("coding");
```

---

## 6. Functions as First-Class Citizens

### Q1. Definition
Functions are treated as objects. They can be assigned to variables, passed as arguments (callbacks), and returned from other functions (Higher-Order Functions).

### Q2. Declaration vs. Expression
* **Declarations**: Fully hoisted; they can be called before their definition in the code.
* **Expressions**: Follow variable hoisting rules; if assigned to `const`, they cannot be called before the line of declaration.

### Q3. IIFE (Immediately Invoked Function Expression)
```javascript
(function() {
  var privateVar = "secret";
})();
```
Historically, IIFEs were the primary pattern for creating **private scope** and avoiding global namespace pollution before the introduction of ES Modules.

---

## 7. Basic Event Loop (Runtime Model)

### Q1. Roles in the Runtime
* **Call Stack**: Executes synchronous code line-by-line.
* **Web APIs**: Browser threads that handle asynchronous tasks (timers, HTTP requests).
* **Callback Queue**: A waiting area for tasks ready to be pushed back to the stack.
* **Event Loop**: The "traffic cop" that pushes the next task from the Queue to the Stack only when the Stack is completely empty.



### Q2. Single-Threaded Nature
JavaScript's engine is single-threaded (one stack). However, the **browser environment** is multi-threaded, providing Web APIs that handle concurrency while JS "subscribes" to the results.

### Q3. The `while (true)` Block
An infinite `while` loop occupies the Call Stack forever. Since the Event Loop cannot push the next task until the stack is empty, the browser becomes unresponsive—preventing renders, clicks, and timers from executing.

# Intermediate Concepts

---

# JavaScript Advanced Internals: Lead Engineer's Wiki

## 8. Closures & Lexical Environments

### Q1. Defining a Closure
Technically, a **closure** is the combination of a function bundled together (enclosed) with references to its surrounding state (the **lexical environment**). 
* It is **not** just the function; it is the function **plus** its scope chain. 
* Closures allow a function to access variables from an outer scope even after that outer scope has finished executing.



### Q2. Emulating Private Variables
Closures enable the **Module Pattern**, which provides encapsulation by keeping variables inaccessible to the global scope while exposing a public API.

```javascript
const CounterModule = (() => {
  let _count = 0; // Private variable

  return {
    increment: () => ++_count,
    getCount: () => _count
  };
})();

console.log(CounterModule.getCount()); // 0
// console.log(CounterModule._count); // undefined (Private)
```

### Q3. Memory Implications
Variables inside a closure are **not** garbage-collected as long as the inner function exists and is reachable.
* **Memory Leak Risk**: If you create thousands of closures that reference large objects (like DOM nodes), those objects stay in memory even if the rest of the app no longer needs them.
* **GC Timing**: Closed-over variables are collected only when the closure itself is no longer referenced by any part of the application.

---

## 9. Prototypal Inheritance & the Prototype Chain

### Q1. The Prototype Trinity

| Property | Description |
| :--- | :--- |
| `prototype` | A property on **constructor functions** used to build `__proto__` when `new` is called. |
| `__proto__` | An internal link on an **instance** pointing to the prototype of its constructor. |
| `constructor` | A property on the prototype that points back to the function that created the instance. |



### Q2. Property Resolution
* **Reading**: The engine checks the object. If not found, it follows the `__proto__` link up the chain until it finds the property or hits `null`.
* **Writing**: When you assign a value (e.g., `obj.prop = 'val'`), JS usually creates the property on the **instance itself**, even if a property with that name exists on the prototype.

### Q3. Shadowing
**Shadowing** occurs when an object has a property with the same name as a property on its prototype chain. The instance property "shadows" (hides) the prototype version during lookups.

---

## 10. Asynchronous JavaScript (Promises)

### Q1. Promise States & Cancellation
Promises exist in one of three states:
1.  **Pending**: Initial state.
2.  **Fulfilled**: Operation completed successfully.
3.  **Rejected**: Operation failed.

* **Cancellation**: Native Promises **cannot** be cancelled. Once a Promise is initiated, it will attempt to settle. To handle cancellation, engineers typically use `AbortController`.



### Q2. Promise Combinators

| Method | Behavior |
| :--- | :--- |
| `Promise.all` | Rejects if **any** promise fails. Resolves when **all** succeed. |
| `Promise.race` | Settles as soon as the **first** promise settles (win or lose). |
| `Promise.allSettled` | Waits for all promises to settle and returns an array of results/errors. |
| `Promise.any` | Resolves as soon as the **first** promise **succeeds**. |

### Q3. Promise Hell
**Promise Hell** (or the Pyramid of Doom) occurs when multiple asynchronous operations are nested within `.then()` callbacks, making code unreadable.
* **Chaining**: Solves this by returning a new promise from a `.then()`, allowing a flat structure: `fetch().then(r => r.json()).then(data => process(data))`.

---

## 11. Async / Await

### Q1. Underlying Mechanism
`async/await` is syntactic sugar over **Promises** and **Generators**. An `async` function automatically wraps the return value in a `Promise`, and `await` pauses execution as if it were a `yield` in a generator.

### Q2. Error Handling
* **.catch()**: Used with standard promise chains.
* **try/catch**: Used inside `async` functions. It is generally preferred for readability as it handles both synchronous and asynchronous errors in the same block.

### Q3. Awaiting Non-Promise Values
If you `await` a primitive (like `await 42`), the engine wraps it in a resolved promise: `Promise.resolve(42)`. Execution still yields to the microtask queue, meaning it becomes asynchronous.

---

## 12. Class Syntax (ES6+)

### Q1. Transpilation to ES5
Classes are "special functions." In ES5, a `class` is converted into a constructor function where methods are defined on the `.prototype` property.

```javascript
// ES6
class User { constructor(name) { this.name = name; } }

// ES5 Equivalent
function User(name) { this.name = name; }
```

### Q2. super() in Derived Classes
In a subclass, `super()` calls the parent constructor.
* **Requirement**: You **must** call `super()` before accessing `this`. This is because the parent class is responsible for initializing the object that `this` refers to.

### Q3. Static Methods
Static methods are defined on the class constructor itself, not the prototype. They are inherited through the constructor's prototype chain (`SubClass.__proto__ === ParentClass`).

---

## 13. Modules (ESM vs CJS)

### Q1. Runtime vs. Build-time

| Feature | CommonJS (CJS) | ES Modules (ESM) |
| :--- | :--- | :--- |
| **Syntax** | `require` / `module.exports` | `import` / `export` |
| **Loading** | Synchronous (Runtime) | Asynchronous (Static/Build-time) |
| **Tree-shaking** | Difficult (Dynamic) | Native (Static) |

### Q2. Tree-shaking
Tree-shaking (dead code elimination) relies on **ESM**. Because `import` and `export` are static statements (they can't be put inside an `if` block), the bundler can determine exactly which functions are used before the code even runs.

### Q3. Circular Dependencies
* **CJS**: Returns a partially evaluated object. This often leads to `undefined` errors.
* **ESM**: Uses "live bindings." The module record is linked before execution, so as long as the variable is eventually defined, the circular reference works.

---

## 14. Map, Set, WeakMap, WeakSet

### Q1. Map vs. Object
* **Keys**: `Map` keys can be any type (objects, functions, primitives). Object keys are converted to strings/symbols.
* **Size**: `Map` has a `.size` property; objects require `Object.keys(obj).length`.
* **Performance**: `Map` is optimized for frequent additions and removals.

### Q2. WeakMap & Garbage Collection
A `WeakMap` holds **weak references** to its keys (which must be objects).
* **GC**: If no other references to the key object exist, the entry is automatically removed from the `WeakMap` and the object is garbage-collected.
* **Non-iterable**: `WeakMap` is non-iterable because the contents depend on the current state of the GC, which is non-deterministic.

### Q3. WeakSet Use Case
Strictly used for "tagging" objects. For example, checking if an object instance is valid for a specific operation without preventing that object from being collected later.

---

## 15. Iterators & Generators

### Q1. Iterable Protocol
An object is **iterable** if it implements the `[Symbol.iterator]` method, which must return an iterator object with a `next()` method.

### Q2. Generators
Generator functions (`function*`) can be paused and resumed. Unlike normal functions which run to completion, generators return an **Iterator** and yield values one by one.

### Q3. yield and Two-way Communication
`yield` not only sends values out but can also receive values back into the function:
```javascript
function* flow() {
  const result = yield "Give me a value";
  console.log(result);
}
const g = flow();
g.next(); // { value: "Give me a value", done: false }
g.next("Received!"); // Logs "Received!"
```

---

## 16. Error Handling

### Q1. Error Types
* **Error**: Generic base class.
* **ReferenceError**: Accessing a variable that doesn't exist.
* **TypeError**: Operating on a value of the wrong type (e.g., `null.map()`).
* **SyntaxError**: Code that violates language rules (detected at parse-time).

### Q2. Custom Error Class
```javascript
class DatabaseError extends Error {
  constructor(message) {
    super(message);
    this.name = "DatabaseError";
    // Error.captureStackTrace(this, DatabaseError); // Node.js specific
  }
}
```

### Q3. Async Callback Limitations
`try/catch` **cannot** catch errors in asynchronous callbacks (like `setTimeout` or raw event listeners) because the `try` block finishes executing before the callback is ever added to the Call Stack. Promises or `async/await` are required to handle these gracefully.

---

# Advanced / Senior-Level Concepts

---

## 17. Memory Management & Garbage Collection

**Q1.** Explain **Mark and Sweep**.

* How does it handle circular references vs reference counting?

**Q2.** Three common memory leak patterns in SPAs.

**Q3.** Difference between **Young Generation** and **Old Generation** in V8.

---

## 18. Event Loop: Microtasks vs Macrotasks

**Q1.** Order execution of:

* `setTimeout`
* `Promise.resolve`
* `queueMicrotask`
* `requestAnimationFrame`

**Q2.** How to mitigate main-thread blocking via chunking/yielding?

**Q3.** When does the browser render UI relative to task queues?

---

## 19. V8 Engine Internals

**Q1.** What are **Hidden Classes (Shapes)**?

* Impact of dynamic property addition

**Q2.** Explain **Inline Caching (IC)**.

**Q3.** What causes function de-optimization (deopt)?

---

## 20. Metaprogramming (Proxy & Reflect)

**Q1.** How do Proxies intercept operations?

* Use case: validation or reactivity

**Q2.** Relationship between Proxy traps and Reflect methods.

**Q3.** Can you proxy a proxy?

* Performance implications

---

## 21. Functional Programming Patterns

**Q1.** Currying vs Partial Application

* Implement a curry utility

**Q2.** Concept of Higher-Order Functions / Components

**Q3.** Function Composition (`pipe` / `compose`)

* Relation to point-free style

---

## 22. Concurrency & Web Workers

**Q1.** How do Web Workers achieve parallelism?

* What can’t they access?

**Q2.** Explain `SharedArrayBuffer` and `Atomics`.

**Q3.** Cost of message serialization via `postMessage`.

---

## 23. Structured Clone & Deep Copying

**Q1.** `structuredClone()` vs `JSON.parse(JSON.stringify())`

**Q2.** Why deep copying is discouraged in high-performance paths?

**Q3.** Implement a deep clone handling circular references.

---

## 24. Security Primitives in JavaScript

**Q1.** Differences between:

* `Object.freeze()`
* `Object.seal()`
* `Object.preventExtensions()`

**Q2.** What is Prototype Pollution?

* Defense strategies

**Q3.** Risks of `eval()` and `new Function()`

* Why CSP blocks them

---

## 25. Performance Patterns

**Q1.** Memoization

* Implement it
* Memory vs CPU trade-offs

**Q2.** Throttling vs Debouncing

* Implement both

**Q3.** How Virtualization (Windowing) works for large lists

---



## JavaScript

### Fundamentals (Baseline Expectations)

1. **JavaScript execution model**

   * Q1: How does JavaScript execute code in a single-threaded environment?
   * Q2: What does “run-to-completion” mean?
   * Q3: How does the call stack work?

2. **Execution context**

   * Q1: What is an execution context?
   * Q2: Difference between global and function execution context?
   * Q3: What gets created during execution context creation?

3. **Call stack**

   * Q1: How does the call stack manage function calls?
   * Q2: What causes stack overflow?
   * Q3: How does recursion impact the call stack?

4. **Lexical scope**

   * Q1: What is lexical scoping?
   * Q2: How is scope determined in JS?
   * Q3: How does lexical scope differ from dynamic scope?

5. **Scope chain**

   * Q1: What is the scope chain?
   * Q2: How does JS resolve variable lookups?
   * Q3: What happens if a variable is not found?

6. **Global scope**

   * Q1: What lives in the global scope?
   * Q2: Why is global scope pollution dangerous?
   * Q3: How do modules avoid global scope issues?

7. **Function scope**

   * Q1: What variables are function-scoped?
   * Q2: How does `var` differ from block scope?
   * Q3: Why was function scope problematic historically?

8. **Block scope**

   * Q1: What introduces block scope?
   * Q2: Difference between `let`, `const`, and `var`?
   * Q3: Common bugs caused by incorrect scoping?

9. **Hoisting**

   * Q1: What is hoisting?
   * Q2: How are `var`, `let`, `const`, and functions hoisted?
   * Q3: What is the temporal dead zone?

10. **Temporal Dead Zone (TDZ)**

    * Q1: What is TDZ?
    * Q2: Why does TDZ exist?
    * Q3: How does TDZ prevent bugs?

11. **Closures**

    * Q1: What is a closure?
    * Q2: How do closures retain state?
    * Q3: Real-world use cases of closures?

12. **Common closure pitfalls**

    * Q1: How can closures cause memory leaks?
    * Q2: Closures in loops—what can go wrong?
    * Q3: How do you debug closure-related issues?

13. **Function declarations vs expressions**

    * Q1: What’s the difference?
    * Q2: How does hoisting differ?
    * Q3: When to use each?

14. **Arrow functions**

    * Q1: How do arrow functions differ from regular functions?
    * Q2: How is `this` handled in arrow functions?
    * Q3: When should arrow functions not be used?

15. **`this` keyword**

    * Q1: How is `this` determined?
    * Q2: What are the binding rules?
    * Q3: Common `this` bugs?

16. **Implicit binding**

    * Q1: What is implicit binding?
    * Q2: How does method invocation affect `this`?
    * Q3: How can implicit binding be lost?

17. **Explicit binding**

    * Q1: How do `call`, `apply`, and `bind` work?
    * Q2: Differences between them?
    * Q3: Real-world use cases?

18. **Default binding**

    * Q1: What happens when no binding rule applies?
    * Q2: How does strict mode change default binding?
    * Q3: Why is default binding risky?

19. **Constructor functions**

    * Q1: How does `new` work internally?
    * Q2: What happens if `new` is omitted?
    * Q3: How does constructor binding affect `this`?

20. **Prototypes**

    * Q1: What is the prototype chain?
    * Q2: How does property lookup work?
    * Q3: Why is prototypal inheritance used?

21. **`__proto__` vs `prototype`**

    * Q1: Difference between them?
    * Q2: When should each be used?
    * Q3: Why is `__proto__` discouraged?

22. **Object creation patterns**

    * Q1: Object literals vs constructors vs `Object.create`?
    * Q2: Tradeoffs of each approach?
    * Q3: When to use factory functions?

23. **Inheritance patterns**

    * Q1: How is inheritance implemented in JS?
    * Q2: Classical vs prototypal inheritance?
    * Q3: Common inheritance pitfalls?

24. **ES6 classes**

    * Q1: Are classes syntactic sugar?
    * Q2: How do classes map to prototypes?
    * Q3: When should classes be avoided?

25. **Encapsulation in JavaScript**

    * Q1: How do you achieve encapsulation?
    * Q2: Closures vs private fields?
    * Q3: Tradeoffs of each approach?

26. **Immutability**

    * Q1: Why is immutability important?
    * Q2: How do you enforce immutability?
    * Q3: Performance tradeoffs of immutability?

27. **Primitive vs reference types**

    * Q1: Differences between primitives and objects?
    * Q2: How does assignment differ?
    * Q3: How does this affect equality checks?

28. **Equality (`==` vs `===`)**

    * Q1: Difference between loose and strict equality?
    * Q2: Why is `==` discouraged?
    * Q3: Edge cases in equality comparisons?

29. **Type coercion**

    * Q1: What is implicit coercion?
    * Q2: Common coercion rules?
    * Q3: How does coercion cause bugs?

30. **Truthy and falsy values**

    * Q1: What values are falsy?
    * Q2: Common pitfalls with truthiness?
    * Q3: How does this affect conditionals?

31. **Data types**

    * Q1: What are JavaScript’s data types?
    * Q2: How are symbols used?
    * Q3: When to use BigInt?

32. **`typeof` operator**

    * Q1: What does `typeof` return for different values?
    * Q2: Why is `typeof null` a bug?
    * Q3: Alternatives to `typeof`?

33. **`instanceof`**

    * Q1: How does `instanceof` work?
    * Q2: When does it fail?
    * Q3: Alternatives for type checking?

34. **Object property descriptors**

    * Q1: What are writable, enumerable, configurable?
    * Q2: How do getters/setters work?
    * Q3: When to use property descriptors?

35. **Enumerating object properties**

    * Q1: `for...in` vs `Object.keys` vs `Object.entries`?
    * Q2: Prototype chain implications?
    * Q3: Performance considerations?

36. **Spread operator**

    * Q1: How does spread work for objects and arrays?
    * Q2: Shallow vs deep copy implications?
    * Q3: Common misuse cases?

37. **Rest parameters**

    * Q1: How do rest parameters differ from `arguments`?
    * Q2: Why are rest parameters preferred?
    * Q3: Performance considerations?

38. **Destructuring**

    * Q1: How does destructuring work?
    * Q2: Default values and renaming?
    * Q3: Common destructuring pitfalls?

39. **Optional chaining**

    * Q1: What problem does optional chaining solve?
    * Q2: How does it differ from logical AND?
    * Q3: Performance or readability tradeoffs?

40. **Nullish coalescing**

    * Q1: Difference between `??` and `||`?
    * Q2: When should `??` be used?
    * Q3: Common mistakes?

41. **Strict mode**

    * Q1: What does strict mode enforce?
    * Q2: How does it change runtime behavior?
    * Q3: Why should strict mode be used?

42. **Modules (ESM)**

    * Q1: How do ES modules work?
    * Q2: Difference between ESM and CommonJS?
    * Q3: Benefits of module scoping?

43. **Import/export semantics**

    * Q1: Named vs default exports?
    * Q2: How does tree shaking rely on exports?
    * Q3: Circular dependency issues?

44. **Dynamic imports**

    * Q1: How do dynamic imports work?
    * Q2: Use cases in frontend apps?
    * Q3: Impact on bundling?

45. **Error handling**

    * Q1: How does `try/catch` work?
    * Q2: Sync vs async error handling?
    * Q3: Common error-handling anti-patterns?

46. **Custom errors**

    * Q1: Why create custom error classes?
    * Q2: How do you extend `Error` properly?
    * Q3: How are errors surfaced in production?

47. **Stack traces**

    * Q1: How are stack traces generated?
    * Q2: How do source maps affect them?
    * Q3: Debugging minified stack traces?

48. **Garbage collection basics**

    * Q1: How does JS garbage collection work?
    * Q2: What is reachability?
    * Q3: Common GC misconceptions?

49. **Memory leaks (fundamentals)**

    * Q1: What causes memory leaks in JS?
    * Q2: How do closures contribute?
    * Q3: How do you detect leaks?

50. **Best practices for JS fundamentals**

    * Q1: What coding patterns improve maintainability?
    * Q2: How do you avoid common JS pitfalls?
    * Q3: What distinguishes senior-level JS code?

### JavaScript

### Intermediate Concepts

51. **Event loop**

* Q1: How does the JS event loop work?
* Q2: Difference between macrotasks and microtasks?
* Q3: How do promises interact with the event loop?

52. **Promises**

* Q1: How do promises work internally?
* Q2: Difference between `then` chaining and `async/await`?
* Q3: Common pitfalls with unhandled promise rejections?

53. **Async/await**

* Q1: How does `async/await` work under the hood?
* Q2: Error handling strategies with async/await?
* Q3: How to run multiple async calls concurrently?

54. **Generator functions**

* Q1: How do generators differ from regular functions?
* Q2: How does `yield` work?
* Q3: Use cases for generators in frontend apps?

55. **Iterators**

* Q1: How do iterators work?
* Q2: Difference between iterables and iterators?
* Q3: Implement a custom iterator.

56. **Symbol type**

* Q1: What are symbols used for?
* Q2: How do symbols prevent property collisions?
* Q3: How are well-known symbols used?

57. **WeakMap and WeakSet**

* Q1: How do WeakMap/WeakSet differ from Map/Set?
* Q2: Memory management benefits?
* Q3: Common use cases?

58. **Event delegation**

* Q1: What is event delegation?
* Q2: Why is it useful for large DOM trees?
* Q3: How does it affect memory and performance?

59. **Debouncing and throttling**

* Q1: Difference between debounce and throttle?
* Q2: Implement both in JS.
* Q3: Use cases for each in frontend apps?

60. **Currying**

* Q1: What is currying?
* Q2: How is it different from partial application?
* Q3: Benefits and tradeoffs in JS?

61. **Composition vs inheritance**

* Q1: When to use composition over inheritance?
* Q2: How to implement composition in JS?
* Q3: Tradeoffs in frontend architecture?

62. **Higher-order functions**

* Q1: What are higher-order functions?
* Q2: Examples in array methods or React?
* Q3: Benefits and pitfalls?

63. **Function memoization**

* Q1: What is memoization?
* Q2: Implement memoization in JS.
* Q3: Memory/performance tradeoffs?

64. **Debouncing with closures**

* Q1: Why closures are needed for debouncing?
* Q2: Memory considerations?
* Q3: Pitfalls when used incorrectly?

65. **Deep vs shallow copy**

* Q1: Difference between shallow and deep copies?
* Q2: How to perform deep copy safely?
* Q3: Performance considerations?

66. **Object.freeze and immutability**

* Q1: What does `Object.freeze` do?
* Q2: Limitations of shallow freeze?
* Q3: Alternatives for immutability?

67. **Proxy and Reflect**

* Q1: How does a Proxy work?
* Q2: Use cases for validation or logging?
* Q3: Performance considerations?

68. **Module pattern**

* Q1: How to implement the module pattern in JS?
* Q2: Differences between ES modules and module pattern?
* Q3: Benefits in large-scale apps?

69. **Revealing module pattern**

* Q1: What is the revealing module pattern?
* Q2: How does it differ from basic module pattern?
* Q3: Use cases in frontend libraries?

70. **Mixin pattern**

* Q1: How do mixins work in JS?
* Q2: Pros and cons vs inheritance?
* Q3: Avoiding conflicts in large codebases?

71. **Event loop starvation**

* Q1: What is event loop starvation?
* Q2: How do long-running synchronous tasks affect the UI?
* Q3: How to mitigate it?

72. **Microtasks vs macrotasks**

* Q1: Difference between microtasks and macrotasks?
* Q2: Examples of each in browsers?
* Q3: How does it affect render timing?

73. **`setTimeout` and `setInterval`**

* Q1: How do they interact with the event loop?
* Q2: Minimum delay and throttling behavior?
* Q3: Why timers can be inaccurate?

74. **Memory leaks (intermediate)**

* Q1: What causes memory leaks in closures or DOM references?
* Q2: Detecting leaks in Chrome DevTools?
* Q3: Strategies to prevent leaks?

75. **Garbage collection optimizations**

* Q1: How to write memory-efficient code?
* Q2: Avoiding retaining large DOM or JS objects?
* Q3: Tradeoffs between memory and performance?

76. **Async patterns**

* Q1: Callback vs promises vs async/await?
* Q2: How to chain multiple async tasks effectively?
* Q3: Error propagation patterns?

77. **Promise.all vs allSettled vs race**

* Q1: Differences and use cases?
* Q2: Error handling differences?
* Q3: Performance tradeoffs?

78. **SetTimeout vs requestAnimationFrame**

* Q1: When to use `requestAnimationFrame`?
* Q2: Why is it better for animations?
* Q3: Differences in throttling behavior?

79. **Function debuggers**

* Q1: How to debug closures or call stacks?
* Q2: Using breakpoints and console tracing?
* Q3: Pitfalls when debugging async code?

80. **Event bubbling vs capturing**

* Q1: What is the difference?
* Q2: How to implement capturing?
* Q3: Common mistakes in DOM event handling?

81. **Custom events**

* Q1: How to create and dispatch custom events?
* Q2: Use cases for decoupled communication?
* Q3: Memory/performance considerations?

82. **MutationObserver**

* Q1: What is MutationObserver?
* Q2: Use cases in dynamic DOM apps?
* Q3: Alternatives and limitations?

83. **IntersectionObserver**

* Q1: How does IntersectionObserver work?
* Q2: Use cases for lazy loading?
* Q3: Performance benefits vs scroll listeners?

84. **Web APIs interaction**

* Q1: How do JS and browser APIs interact?
* Q2: Common pitfalls in async DOM operations?
* Q3: Event-driven vs polling strategies?

85. **Timers and throttling loops**

* Q1: How to prevent layout thrashing?
* Q2: Difference between requestAnimationFrame and setTimeout?
* Q3: Tradeoffs for heavy computations?

86. **Functional programming in JS**

* Q1: What is FP in JS?
* Q2: Common FP helpers: map, filter, reduce?
* Q3: Pros/cons in large-scale apps?

87. **Immutability helpers**

* Q1: How to implement immutability without libraries?
* Q2: Use of `Object.assign` vs spread?
* Q3: Libraries like Immer—tradeoffs?

88. **Array vs typed array**

* Q1: Differences and use cases?
* Q2: Performance considerations?
* Q3: Typed arrays for WebGL/large data?

89. **String manipulation and performance**

* Q1: Immutable strings and concatenation costs?
* Q2: Efficient string building patterns?
* Q3: Pitfalls in large DOM/string operations?

90. **Template literals**

* Q1: Syntax and interpolation?
* Q2: Tagged templates?
* Q3: Security issues (XSS) with interpolation?

91. **Regular expressions**

* Q1: How are regex patterns used in JS?
* Q2: Common regex pitfalls?
* Q3: Performance considerations?

92. **Number handling**

* Q1: Floating point precision issues?
* Q2: How to safely compare numbers?
* Q3: BigInt vs Number?

93. **Date and time**

* Q1: How to handle timezones in JS?
* Q2: Pitfalls with `Date` object?
* Q3: Libraries vs native handling?

94. **JSON handling**

* Q1: `JSON.parse` and `JSON.stringify` pitfalls?
* Q2: Circular references handling?
* Q3: Security concerns with untrusted JSON?

95. **Browser storage**

* Q1: Differences between localStorage, sessionStorage, IndexedDB?
* Q2: When to use each?
* Q3: Quota limits and performance?

96. **Error propagation in async code**

* Q1: How to propagate errors in promises?
* Q2: How to propagate errors in async/await?
* Q3: Best practices for global error handling?

97. **Eval and security**

* Q1: Risks of using `eval`?
* Q2: Safe alternatives?
* Q3: When might `Function` constructor be used safely?

98. **JSONP and CORS**

* Q1: Why was JSONP used historically?
* Q2: How does CORS solve cross-origin requests?
* Q3: Common CORS pitfalls in frontend?

99. **Data cloning patterns**

* Q1: Deep vs shallow cloning approaches?
* Q2: Libraries vs manual cloning?
* Q3: Tradeoffs in performance and memory?

100. **JS coding patterns**

* Q1: Module, revealing module, singleton, observer patterns?
* Q2: How patterns help in large-scale apps?
* Q3: Anti-patterns to avoid?

---

### JavaScript

### Advanced / Senior-Level Concepts

101. **Event loop deep dive**

* Q1: How does rendering interleave with the event loop?
* Q2: When does the browser paint relative to tasks?
* Q3: How can JS block rendering without blocking the event loop?

102. **Task prioritization**

* Q1: How are tasks prioritized in browsers?
* Q2: How do microtasks starve rendering?
* Q3: How do you design long-running logic safely?

103. **Long tasks & responsiveness**

* Q1: What qualifies as a long task?
* Q2: How do long tasks affect INP?
* Q3: How do you break up long tasks?

104. **requestIdleCallback**

* Q1: How does `requestIdleCallback` work?
* Q2: When is it unsafe to use?
* Q3: How does it compare to `setTimeout`?

105. **requestAnimationFrame internals**

* Q1: Why is rAF synced to refresh rate?
* Q2: How does rAF interact with layout and paint?
* Q3: How do you cancel or throttle rAF loops?

106. **JS and the rendering pipeline**

* Q1: How does JS trigger layout, paint, and composite?
* Q2: What causes layout thrashing?
* Q3: How do you batch DOM reads/writes?

107. **Main thread contention**

* Q1: What competes for the main thread?
* Q2: How do you reduce main-thread work?
* Q3: How do frameworks affect contention?

108. **Web Workers**

* Q1: When should you use Web Workers?
* Q2: What data can be transferred vs cloned?
* Q3: Worker lifecycle and limitations?

109. **SharedArrayBuffer & Atomics**

* Q1: What problems do they solve?
* Q2: Why are they restricted by security headers?
* Q3: Real-world frontend use cases?

110. **OffscreenCanvas**

* Q1: What is OffscreenCanvas?
* Q2: How does it improve performance?
* Q3: Browser support considerations?

111. **Structured cloning algorithm**

* Q1: What data types are supported?
* Q2: How does it differ from JSON cloning?
* Q3: Performance implications?

112. **Memory profiling**

* Q1: How do you analyze heap snapshots?
* Q2: What is a retained object?
* Q3: How do you identify leaks over time?

113. **GC tuning awareness**

* Q1: How do allocations affect GC?
* Q2: Why are short-lived objects cheaper?
* Q3: How do frameworks minimize GC pressure?

114. **JS engine optimizations**

* Q1: What is JIT compilation?
* Q2: How do hidden classes work?
* Q3: How does polymorphism affect performance?

115. **De-optimization**

* Q1: What causes de-opts in JS engines?
* Q2: How do dynamic shapes hurt performance?
* Q3: How do you write JIT-friendly code?

116. **Inline caching**

* Q1: What is inline caching?
* Q2: How does it speed up property access?
* Q3: How do shape changes break caching?

117. **Hot vs cold code paths**

* Q1: How do engines optimize hot paths?
* Q2: How do you identify hot paths?
* Q3: Why should hot paths be predictable?

118. **Monomorphism vs polymorphism**

* Q1: What is monomorphic code?
* Q2: Why is polymorphism slower?
* Q3: How do you design APIs to stay monomorphic?

119. **JS performance cliffs**

* Q1: What are common performance cliffs?
* Q2: Examples with arrays and objects?
* Q3: How do you avoid accidental cliffs?

120. **Typed arrays & binary data**

* Q1: When are typed arrays preferred?
* Q2: Memory layout differences?
* Q3: Interop with Web APIs?

121. **Streaming APIs**

* Q1: What are readable/writable streams?
* Q2: How do streams reduce memory usage?
* Q3: Browser support caveats?

122. **Backpressure**

* Q1: What is backpressure?
* Q2: How do streams handle it?
* Q3: Why does it matter for large data?

123. **AbortController**

* Q1: How does AbortController work?
* Q2: How do you cancel fetch requests?
* Q3: Common mistakes when aborting?

124. **Fetch internals**

* Q1: How does fetch differ from XHR?
* Q2: Streaming response handling?
* Q3: Error handling semantics?

125. **HTTP caching & JS**

* Q1: How does JS interact with HTTP cache?
* Q2: Cache-control vs ETag?
* Q3: When does fetch bypass cache?

126. **Module loading performance**

* Q1: How are ES modules loaded?
* Q2: Waterfall vs parallel loading?
* Q3: Impact on startup performance?

127. **Tree shaking mechanics**

* Q1: What enables tree shaking?
* Q2: Why do side effects break it?
* Q3: How do you design tree-shakable APIs?

128. **Code splitting strategies**

* Q1: Route-based vs component-based splitting?
* Q2: Tradeoffs of granular splits?
* Q3: Over-splitting risks?

129. **Lazy loading pitfalls**

* Q1: When does lazy loading hurt UX?
* Q2: How do you preload intelligently?
* Q3: Measuring real-world impact?

130. **JS and accessibility**

* Q1: How can JS break accessibility?
* Q2: Focus management pitfalls?
* Q3: How to design accessible interactions?

131. **Cross-browser inconsistencies**

* Q1: What JS behaviors differ across browsers?
* Q2: How do you test for inconsistencies?
* Q3: Polyfill vs workaround decisions?

132. **Polyfills vs transpilation**

* Q1: Difference between polyfill and transpile?
* Q2: Runtime vs build-time tradeoffs?
* Q3: How do you choose target browsers?

133. **Error boundaries (JS perspective)**

* Q1: What errors can JS catch?
* Q2: Sync vs async error boundaries?
* Q3: Global error handling patterns?

134. **Global error handlers**

* Q1: `window.onerror` vs `unhandledrejection`?
* Q2: What errors are missed?
* Q3: Production logging strategies?

135. **Source maps**

* Q1: How do source maps work?
* Q2: Security considerations?
* Q3: Debugging minified production code?

136. **JS sandboxing**

* Q1: How do iframes sandbox JS?
* Q2: PostMessage security?
* Q3: Use cases for isolation?

137. **Cross-origin isolation**

* Q1: What is cross-origin isolation?
* Q2: Why is it required for advanced APIs?
* Q3: Deployment challenges?

138. **JS feature detection**

* Q1: Feature detection vs UA sniffing?
* Q2: How does Modernizr work?
* Q3: Designing future-proof code?

139. **Defensive JS coding**

* Q1: How do you guard against bad inputs?
* Q2: Fail-fast vs graceful degradation?
* Q3: Runtime validation strategies?

140. **Observability from JS**

* Q1: What signals can JS expose?
* Q2: Custom performance marks?
* Q3: Correlating JS errors to user impact?

141. **JS in micro-frontend environments**

* Q1: How do globals collide?
* Q2: Versioning shared dependencies?
* Q3: Isolation strategies?

142. **Third-party script risks**

* Q1: How do third-party scripts impact performance?
* Q2: Security implications?
* Q3: How do you sandbox or defer them?

143. **Runtime configuration patterns**

* Q1: Build-time vs runtime config?
* Q2: Injecting config safely?
* Q3: Avoiding redeploys?

144. **Feature flags**

* Q1: How do feature flags work in JS?
* Q2: Performance impact?
* Q3: Cleaning up stale flags?

145. **Resilience patterns**

* Q1: How do you handle partial failures?
* Q2: Retry vs fallback strategies?
* Q3: Avoiding retry storms?

146. **Circuit breakers (frontend)**

* Q1: What is a circuit breaker?
* Q2: When is it useful on the frontend?
* Q3: UX considerations?

147. **JS API design**

* Q1: What makes a good JS API?
* Q2: Backward compatibility concerns?
* Q3: Versioning strategies?

148. **Backward compatibility**

* Q1: How do you evolve JS APIs safely?
* Q2: Deprecation strategies?
* Q3: Communicating breaking changes?

149. **JS anti-patterns**

* Q1: Common senior-level anti-patterns?
* Q2: Why they persist in large codebases?
* Q3: How do you remove them safely?

150. **Senior-level JS decision making**

* Q1: How do you evaluate JS tradeoffs?
* Q2: When is “simpler” better than “clever”?
* Q3: What distinguishes senior JS code?

---



