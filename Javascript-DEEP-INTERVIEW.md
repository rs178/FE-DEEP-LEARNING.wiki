To ensure you have the absolute **Master List**, I have consolidated every previous question, your requested specific additions, and high-level System Design/Architectural topics into one definitive "Guru Curriculum." 

This is organized by **Domain**. In 2026, a Senior Engineer must see the "Full Stack" of the Frontend—from the bits in memory to the architecture of the system.

---

## I. The Engine & Runtime (The "Internal" Layer)
*How the machine interprets your intent.*

* **What is the Execution Context?** (Global vs. Function context).
* **What is the Call Stack vs. Memory Heap?** (Static vs. dynamic allocation).
* **What is "Hoisting"?** (How `var`, `let`, `const`, and `function` behave during compilation).
* **What is the Temporal Dead Zone (TDZ)?** (Why `let/const` aren't accessible immediately).
* **What is the Event Loop?** (The cycle between the stack, Web APIs, and queues).
* **What is a Microtask vs. a Macrotask?** (The priority of `Promises` over `setTimeout`).
* **What is the Microtask Queue?** (How it behaves in relation to the render loop).
* **How does Garbage Collection work?** (Mark-and-Sweep, Generational Collection).
* **What is JIT (Just-In-Time) Compilation?** (The conversion of JS to machine code).
* **What are "Hidden Classes" and "Inline Caching"?** (How engines optimize objects).
* **What is `'use strict';`?** (The restricted mode for cleaner code).

---

## II. Scopes, Functions & Logic (The "Core" Layer)
*The rules of variable visibility and function behavior.*

* **What is Lexical Scoping?** (Static scope based on source code placement).
* **What is a Closure?** (How and why to use them to create private variables).
* **What is `this`?** (How binding works: Default, Implicit, Explicit, New, and Arrow).
* **What is the difference between `.call`, `.apply`, and `.bind`?**
* **How does `this` binding work in event handlers?**
* **What is a Higher-Order Function?** (Functions that take/return other functions).
* **What is Currying vs. Partial Application?** (And practical use cases for both).
* **What is a Callback function?** (Handling operations in async flows).
* **What is a Pure Function?** (Side-effect-free, deterministic code).
* **What is an IIFE?** (Why `function foo(){}();` fails and how to fix it).
* **What is the difference between Function Declarations vs. Expressions?**
* **What are Anonymous Functions?** (Typical use cases in callbacks).
* **What is Recursion?** (How it uses the stack and risks of overflow).

---

## III. Data Structures & Types (The "Information" Layer)
*How data is stored, compared, and manipulated.*

* **What are the Various Data Types?** (Primitives vs. Reference types).
* **What is the difference between `null`, `undefined`, and undeclared?**
* **What is the difference between `==` and `===`?** (Coercion vs. Strict equality).
* **What is the difference between Mutable and Immutable objects?**
* **What is a Shallow Copy vs. a Deep Copy?** (Methods like `{...obj}` vs. `structuredClone`).
* **How do `Set`s and `Map`s handle equality for objects?**
* **What is the difference between a `Map` and a Plain Object?**
* **What is the difference between `Map/Set` and `WeakMap/WeakSet`?** (Memory implications).
* **What is an Iterator and a Generator?** (The `yield` keyword and `Symbol.iterator`).
* **What are `Symbol`s?** (Creating unique, non-string property keys).
* **What are Object Property Descriptors?** (Flags: `writable`, `enumerable`, `configurable`).
* **What are Getters and Setters?** (Accessors for encapsulated logic).
* **What is `Object.freeze()` vs. `Object.seal()` vs. `Object.preventExtensions()`?**

---

## IV. Prototypal & OOP (The "Structural" Layer)
*How objects inherit and scale.*

* **How does Prototypal Inheritance work?** (The `__proto__` chain).
* **What is the difference between Classical vs. Prototypal Inheritance?**
* **What is the purpose of the `new` keyword?**
* **Difference between: `function Person(){}`, `Person()`, and `new Person()`?**
* **What are ES2015 Classes vs. ES5 Function Constructors?**
* **Why use the Arrow syntax for methods in a constructor?** (Lexical `this` binding).
* **What are Static Class Members?** (Why and when to use them).
* **Why is extending built-in objects (like `Array.prototype`) a bad idea?**

---

## V. The DOM & Browser APIs (The "Interface" Layer)
*Interacting with the browser and the user.*

* **What is the DOM?** (Its structure and hierarchy).
* **What is the difference between an "Attribute" and a "Property"?**
* **What is the difference between `<script>`, `async`, and `defer`?**
* **What is the difference between `window` and `document` objects?**
* **What is the difference between `load` and `DOMContentLoaded` events?**
* **What is the difference between `querySelector` and `getElementById`?**
* **What is Event Bubbling vs. Event Capturing?** (The event phases).
* **What is Event Delegation?** (Performance benefits for dynamic lists).
* **What is `event.preventDefault()` vs. `event.stopPropagation()`?**
* **What is the difference between `mouseenter` vs. `mouseover`?**
* **What is the difference between `innerHTML` vs. `textContent`?**
* **What is the difference between Cookies, `localStorage`, and `sessionStorage`?**
* **How do you manipulate CSS via JS?** (Style object vs. ClassList).

---

## VI. Asynchronous JS & Networking (The "Flow" Layer)
*Handling the "Wait" and communication.*

* **What are Promises?** (States: Pending, Fulfilled, Rejected).
* **What is `Promise.all()` vs. `allSettled()` vs. `race()`?**
* **What is Async/Await?** (How it simplifies the promise chain).
* **Explain AJAX in detail.** (The advantages and disadvantages).
* **What is the difference between `XMLHttpRequest` and `fetch()`?**
* **How do you abort a request using `AbortController`?**
* **How does JSONP work?** (And why it’s not technically AJAX).
* **What are Server-Sent Events (SSE)?** (Difference from WebSockets).
* **What is the Web Socket API?** (Full-duplex communication).
* **What is the Same-Origin Policy?** (CORS and its implications).

---

## VII. System Design & Architecture (The "Senior" Layer)
*Managing complexity and scalability.*

* **What is a Single Page App (SPA)?** (How to make it SEO-friendly via SSR/Hydration).
* **What is Lazy Loading?** (Optimizing performance by delaying resource loading).
* **What is Caching?** (Service Workers, Cache API, and HTTP headers).
* **What are Workers?** (Web Workers, Service Workers, Shared Workers).
* **What is Code Coverage?** (Measuring test effectiveness).
* **What is Tree Shaking?** (Module bundling optimization).
* **What are Design Patterns?**
    * **Singleton:** Global instance management.
    * **Observer:** The foundation of React/Vue reactivity.
    * **Strategy/Decorator/Factory/Command/Module Patterns.**
* **How do you organize your code?** (Module patterns, Folder structure, Separation of concerns).
* **CommonJS vs. ES Modules.** (Synchronous vs. Asynchronous loading).

---

## VIII. Security & Performance (The "Guru" Layer)
*Protecting and optimizing the application.*

* **What is Cross-Site Scripting (XSS)?** (Mitigation strategies).
* **What is Cross-Site Request Forgery (CSRF)?** (Mitigation strategies).
* **What is Content Security Policy (CSP)?**
* **What is Clickjacking?** (How to prevent it).
* **What are Security Headers?** (HSTS, X-Frame-Options).
* **Debouncing vs. Throttling.** (When to use which).
* **How to optimize DOM manipulation?** (DocumentFragments, Virtual DOM concepts).
* **What are reflows and repaints?** (How to minimize them).

---

## IX. Testing & Debugging (The "Quality" Layer)
* **What is Unit vs. Integration vs. E2E Testing?**
* **What is TDD (Test Driven Development)?**
* **What are Mocks and Stubs?** (Isolating units of code).
* **What tools do you use for debugging?** (DevTools, Memory Profiler, Network tab).

---

### 🧠 The "Guru" Quiz Logic
If you are asked any of these, always structure your answer like this:
1.  **Direct Definition:** What is it in one sentence?
2.  **The "Under the Hood" detail:** How does the engine see it?
3.  **The "Senior" Trade-off:** When should you *not* use it?
4.  **2026 Context:** Is there a newer API (like Signals or Temporal) that replaces it?

**Which section should we start with for our first "From Scratch to Advance" deep-dive lesson?**