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

# JavaScript Advanced Internals: Lead Engineer's Wiki (Part 2)

## 8. Closures & Lexical Environments

### Q1. Defining a Closure
A **closure** is the combination of a function and the **lexical environment** within which that function was declared. It is not just the function itself; it is the function bundled with a reference to its outer scope.



### Q2. Private Variables (Module Pattern)
Closures are the primary mechanism for data encapsulation in JavaScript, allowing us to expose only what is necessary.

```javascript
const createVault = (secret) => {
  let _secret = secret; // Encapsulated variable
  return {
    checkSecret: (guess) => guess === _secret,
    updateSecret: (newSecret) => { _secret = newSecret; }
  };
};

const vault = createVault("1234");
console.log(vault.checkSecret("1234")); // true
console.log(vault._secret); // undefined (cannot access directly)
```

### Q3. Memory Implications
Variables "captured" by a closure stay in memory as long as the closure is alive.
* **Garbage Collection**: If an inner function is returned and stored in a global variable, the outer scope's variables cannot be collected.
* **Leads to**: Potential memory leaks if closures are attached to long-lived objects (like the DOM) without being cleaned up.

---

## 9. Prototypal Inheritance & the Prototype Chain

### Q1. __proto__ vs. prototype vs. constructor

| Property | Primary Role | Exists On |
| :--- | :--- | :--- |
| `prototype` | Object used as a template for instances | Constructor Functions / Classes |
| `__proto__` | Link to the parent prototype in the chain | All Objects (Instances) |
| `constructor` | Reference to the function that created the object | Prototype Objects |



### Q2. Property Resolution & Shadowing
When reading `obj.prop`, the engine checks the instance first, then follows `__proto__` recursively.

```javascript
const animal = { eats: true };
const rabbit = Object.create(animal);
rabbit.jumps = true;

// Shadowing
rabbit.eats = "crunchy"; 
console.log(rabbit.eats); // "crunchy" (Found on instance, shadows the prototype)
console.log(animal.eats); // true (Original remains unchanged)
```

---

## 10. Asynchronous JavaScript (Promises)

### Q1. Promise States
Promises are state machines that transition from **Pending** to either **Fulfilled** or **Rejected**. Native Promises are **not** cancellable (once started, they run to completion).



### Q2. Combinator Comparison

```javascript
const p1 = Promise.resolve(1);
const p2 = Promise.reject("Error");

// Rejects immediately if any fail
Promise.all([p1, p2]).catch(e => console.log("all failed"));

// Always waits for everything to settle
Promise.allSettled([p1, p2]).then(results => {
  /* [{status: 'fulfilled', value: 1}, {status: 'rejected', reason: 'Error'}] */
});
```

---

## 11. Async / Await

### Q1. Syntactic Sugar
`async/await` is sugar over **Promises** and **Generators**. It yields execution to the microtask queue, allowing asynchronous code to be written with synchronous-looking flow.

### Q2. Error Handling: try/catch vs .catch()
While `.catch()` is standard for promise chains, `try/catch` is preferred in async functions to handle both async and sync errors (like JSON parsing errors) in one place.

### Q3. Awaiting Non-Promises
If you `await` a primitive value, it is implicitly wrapped in `Promise.resolve()`. 
```javascript
async function test() {
  const x = await 5; // Becomes Promise.resolve(5)
  console.log(x);
}
```

---

## 12. Class Syntax (ES6+)

### Q1. Underlying Mechanics
Classes are **not** a new inheritance model; they are a wrapper for the Prototype Chain. Methods defined inside the class are added to `Class.prototype`.

### Q2. super() Requirements
In a derived class, `super()` must be called before `this`.
```javascript
class Parent { constructor() { this.p = 1; } }
class Child extends Parent {
  constructor() {
    // console.log(this); // ReferenceError
    super(); 
    console.log(this.p); // 1 (Initialized by Parent)
  }
}
```

---

## 13. Modules (ESM vs CJS)

### Q1. Module Comparison

| Feature | CommonJS (CJS) | ES Modules (ESM) |
| :--- | :--- | :--- |
| **Logic** | Runtime (Synchronous) | Static (Asynchronous) |
| **Exports** | `module.exports` | `export const ...` |
| **Tree-shaking** | Generally No | Yes (via Static Analysis) |

### Q2. Circular Dependencies
* **CJS**: Requires return an incomplete object.
* **ESM**: Uses live bindings; variables are linked before code execution, making circular dependencies more stable but still risky.

---

## 14. Map, Set, WeakMap, WeakSet

### Q1. Why use Map?
Objects only allow Strings/Symbols as keys. `Map` allows **any** value (Objects, Functions, etc.) as a key and maintains insertion order.

### Q2. WeakMap & Garbage Collection
A `WeakMap` key must be an object. If that object has no other references, it (and its value in the WeakMap) can be garbage collected.

```javascript
let user = { id: 1 };
const metadata = new WeakMap();
metadata.set(user, "Session data");

user = null; // metadata entry is now eligible for Garbage Collection
```

---

## 15. Iterators & Generators

### Q1. Iterable Protocol
An object is iterable if it has a `[Symbol.iterator]` property.

### Q2. Generator Functions
Generators (`function*`) can pause execution using `yield`. This is useful for custom iterators or handling async streams.

```javascript
function* fibonacci() {
  let [prev, curr] = [0, 1];
  while (true) {
    yield curr;
    [prev, curr] = [curr, prev + curr];
  }
}
const gen = fibonacci();
console.log(gen.next().value); // 1
console.log(gen.next().value); // 1
console.log(gen.next().value); // 2
```

---

## 16. Error Handling

### Q1. Error Types
* **ReferenceError**: Variable is not defined.
* **TypeError**: Value is not of the expected type (e.g., `null.foo()`).
* **SyntaxError**: Code is unparseable.

### Q2. Custom Error Class
```javascript
class APIError extends Error {
  constructor(message, status) {
    super(message);
    this.name = "APIError";
    this.status = status;
    if (Error.captureStackTrace) {
      Error.captureStackTrace(this, APIError);
    }
  }
}
```

### Q3. Async Pitfall
`try/catch` cannot catch errors inside a `setTimeout` or a raw callback because the execution of the `try` block has already completed when the error occurs. You must handle the error **inside** the callback or use Promises.
---


# Advanced / Senior-Level Concepts

---

# JavaScript Engineering: Advanced Internals & Patterns

## 17. Memory Management & Garbage Collection

### Q1. Mark and Sweep vs. Reference Counting
Modern engines like V8 use **Mark and Sweep**. 
* **Reference Counting**: Increments a counter for each reference. If it hits 0, it's collected. **The Flaw**: Circular references (A points to B, B points to A) stay at 1, leaking memory forever.
* **Mark and Sweep**: Starts from "Roots" (Global, Call Stack). It traverses the graph, "marking" everything reachable. Anything unvisited is "swept." It handles circular references naturally because if the cycle isn't reachable from a root, both are swept.



### Q2. Common Memory Leak Patterns in SPAs
1.  **Forgotten Timers/Callbacks**: `setInterval` in a component that unmounts but never calls `clearInterval`.
2.  **Detached DOM Nodes**: Keeping a JS reference to a DOM node that has been removed from the document.
3.  **Closures**: Accidentally holding large objects in an outer scope that an inner function references, preventing collection.

### Q3. Young Generation vs. Old Generation
V8 uses **Generational Collection**:
* **Young Generation (Scavenge)**: Small, fast. Where new objects live. It’s split into "From-space" and "To-space." Garbage is cleared frequently.
* **Old Generation (Mark-Sweep/Compact)**: Where objects go after surviving the Young Gen. It's larger and collected less frequently to minimize main-thread pauses (Stop-the-world).

---

## 18. Event Loop: Microtasks vs. Macrotasks

### Q1. Execution Order
The order is: **Synchronous Code** -> **Microtasks** -> **Rendering (RAF)** -> **Macrotasks**.

1.  `queueMicrotask` & `Promise.resolve`: **Microtasks** (Execute immediately after the current script/task and before the next loop).
2.  `requestAnimationFrame`: **Render** phase (Executes before the next repaint).
3.  `setTimeout`: **Macrotask** (Executes in the next loop iteration).

### Q2. Chunking/Yielding
To prevent long-running JS from freezing the UI, "yield" back to the event loop.

```javascript
async function processLargeArray(items) {
  for (let i = 0; i < items.length; i++) {
    process(items[i]);
    if (i % 100 === 0) {
      // Yield to the event loop to let the UI breathe
      await new Promise(resolve => setTimeout(resolve, 0));
    }
  }
}
```



---

## 19. V8 Engine Internals

### Q1. Hidden Classes (Shapes)
V8 creates **Hidden Classes** behind the scenes to optimize property lookups. 
* **Impact**: If you add properties in a different order or dynamically, V8 creates different Hidden Classes for objects that look the same, forcing slower lookups. Always initialize properties in the constructor.

### Q2. Inline Caching (IC)
V8 remembers where it found a property on a specific Hidden Class. If the function is called again with the same "Shape," it skips the lookup and goes straight to the memory offset.

### Q3. De-optimization (Deopt)
V8's "TurboFan" optimizes functions based on type stability. If you suddenly change a variable's type (e.g., from `Int` to `String`), V8 throws away the optimized machine code and falls back to interpreted bytecode.

---

## 20. Metaprogramming (Proxy & Reflect)

### Q1. Proxies & Reactivity
A `Proxy` wraps an object to intercept fundamental operations (get, set, delete).

```javascript
const user = { name: "Gemini" };
const proxy = new Proxy(user, {
  set(target, prop, value) {
    console.log(`Setting ${prop} to ${value}`);
    target[prop] = value;
    return true; // Success
  }
});
```

### Q2. Relationship with Reflect
`Reflect` provides the default behavior for every trap. You should use `Reflect` inside a Proxy to ensure the original operation completes correctly, especially with `this` context and inheritance.

### Q3. Proxying a Proxy
Yes, you can. However, every layer adds a performance overhead as every "get" must traverse through every handler. Use with caution in hot paths.

---

## 21. Functional Programming Patterns

### Q1. Currying Utility
**Currying** transforms a function of $n$ arguments into $n$ functions of 1 argument.

```javascript
const curry = (fn) => {
  return function curried(...args) {
    if (args.length >= fn.length) return fn.apply(this, args);
    return (...args2) => curried.apply(this, [...args, ...args2]);
  };
};

const sum = (a, b, c) => a + b + c;
const curriedSum = curry(sum);
console.log(curriedSum(1)(2)(3)); // 6
```

### Q2. Composition (Pipe vs. Compose)
**Pipe** flows left-to-right; **Compose** flows right-to-left.
* **Point-free style**: Writing functions without mentioning the data they operate on (e.g., `const logic = pipe(fnA, fnB)`).

---

## 22. Concurrency & Web Workers

### Q1. Parallelism
Web Workers run on a separate OS thread. They have **no access** to the DOM, `window`, or `document`. They communicate via `postMessage`.

### Q2. SharedArrayBuffer & Atomics
* **SAB**: Allows multiple threads (Main and Worker) to point to the same chunk of memory.
* **Atomics**: Provides safe ways to read/write to SAB, preventing race conditions (e.g., `Atomics.add`).

### Q3. postMessage Cost
Data sent via `postMessage` is copied using the **Structured Clone Algorithm**. For large datasets, this can cause a "serialization bottleneck." Use **Transferables** (like `ArrayBuffer`) to transfer ownership without copying.

---

## 23. Structured Clone & Deep Copying

### Q1. Comparison

| Feature | `JSON.parse/stringify` | `structuredClone()` |
| :--- | :--- | :--- |
| **Dates/RegExp** | Lost (converted to string) | Preserved |
| **Circular Refs** | Throws Error | Handled correctly |
| **Undefined/Maps** | Stripped/Lost | Preserved |

### Q2. Performance trade-off
Deep copying recursively visits every node. In high-performance paths (like 60fps animations), this causes "GC pressure" and significant CPU latency. Prefer **Immutability patterns** (like `immer` or object spreads) where possible.

### Q3. Deep Clone with Circular Refs
```javascript
function deepClone(obj, hash = new WeakMap()) {
  if (Object(obj) !== obj) return obj; // primitives
  if (hash.has(obj)) return hash.get(obj); // circular ref
  
  const result = Array.isArray(obj) ? [] : {};
  hash.set(obj, result);
  
  Object.keys(obj).forEach(key => {
    result[key] = deepClone(obj[key], hash);
  });
  return result;
}
```

---

## 24. Security Primitives

### Q1. Object Protection

| Method | Add Properties | Delete Properties | Modify Values |
| :--- | :---: | :---: | :---: |
| `preventExtensions` | No | Yes | Yes |
| `seal` | No | No | Yes |
| `freeze` | No | No | No |

### Q2. Prototype Pollution
Attacker injects properties into `Object.prototype` (often via unsafe merge/JSON). 
* **Defense**: Use `Object.create(null)` for maps, validate inputs, or use `Map` instead of plain objects.

---

## 25. Performance Patterns

### Q1. Memoization Implementation
Trade memory (the cache) for CPU (the calculation).

```javascript
function memoize(fn) {
  const cache = new Map();
  return (...args) => {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}
```

### Q2. Throttle vs. Debounce
* **Debounce**: Wait until the "noise" stops (e.g., Search input).
* **Throttle**: Execute at most once per $X$ ms (e.g., Scroll/Resize).



### Q3. Virtualization (Windowing)
Instead of rendering 10,000 list items, you only render what fits in the viewport + a small buffer. As the user scrolls, you swap the data in the existing DOM nodes, keeping the DOM tree small and memory usage low.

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



