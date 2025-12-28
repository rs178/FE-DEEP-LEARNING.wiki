
## JavaScript Interview Master Cheat Sheet (All 24 Topics)

Each topic follows **exactly** this structure:

**What is it? → Why does it exist? → How does it work? → When would I use it? → Pros / Cons → When not to use it → Built-in Implementation → How to Build It Yourself (Explanation + Code)**

---

## 1. Debounce

### What is it?
A higher-order function that delays execution until a function hasn’t been called for a certain time.

### Why does it exist?
User actions like typing or resizing can fire hundreds of events. Debounce prevents performance issues.

### How does it work?
A timer is reset on every call. The function runs only after no new calls occur within the delay.

### When would I use it?
- Search input
- Window resize
- Auto-save

### Pros / Cons
| Pros | Cons |
|---|---|
| Reduces unnecessary calls | Adds delay |
| Improves performance | Misses intermediate calls |

### When not to use it?
- Animations
- Real-time updates

### Built-in implementation
❌ JavaScript has **no native debounce**  
✅ Provided by libraries like Lodash (`_.debounce`)

### How to build it yourself
```javascript
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}
```

---

## 2. Array.prototype.reduce

### What is it?
A method that reduces an array into a single value.

### Why does it exist?
To unify looping, accumulating, mapping, and filtering logic.

### How does it work?
Each iteration passes an accumulator to the next iteration.

### When would I use it?
- Sum values
- Group data
- Flatten arrays

### Pros / Cons
| Pros | Cons |
|---|---|
| Very powerful | Hard to read |
| Functional | Easy to misuse |

### When not to use it?
- Simple loops

### Built-in implementation
```javascript
arr.reduce((acc, val) => acc + val, 0);
```

### How to build it yourself
```javascript
Array.prototype.myReduce = function (cb, initial) {
  let acc = initial ?? this[0];
  let start = initial ? 0 : 1;
  for (let i = start; i < this.length; i++) {
    acc = cb(acc, this[i], i, this);
  }
  return acc;
};
```

---

## 3. Classnames

### What is it?
Utility to conditionally join CSS class names.

### Why does it exist?
Dynamic styling logic becomes unreadable without it.

### How does it work?
Filters truthy values and object keys.

### When would I use it?
- React / Vue components

### Pros / Cons
| Pros | Cons |
|---|---|
| Cleaner JSX | Extra abstraction |

### When not to use it?
- Static CSS classes

### Built-in implementation
❌ No native  
✅ `classnames` npm package

### How to build it yourself
```javascript
function classNames(...args) {
  return args.flatMap(arg => {
    if (!arg) return [];
    if (typeof arg === 'string') return [arg];
    if (typeof arg === 'object')
      return Object.keys(arg).filter(k => arg[k]);
  }).join(' ');
}
```

---

## 4. Flatten

### What is it?
Recursively converts nested arrays into a single array.

### Why does it exist?
APIs often return deeply nested data.

### How does it work?
Uses recursion to flatten nested arrays.

### When would I use it?
- Data normalization

### Pros / Cons
| Pros | Cons |
|---|---|
| Simple | Stack overflow risk |

### When not to use it?
- Very deep nesting

### Built-in implementation
```javascript
arr.flat(Infinity);
```

### How to build it yourself
```javascript
function flatten(arr) {
  return arr.reduce(
    (acc, val) =>
      acc.concat(Array.isArray(val) ? flatten(val) : val),
    []
  );
}
```

---

## 5. Throttle

### What is it?
Limits function execution to once per time interval.

### Why does it exist?
To control frequent events like scrolling.

### How does it work?
Executes function only if enough time passed.

### When would I use it?
- Scroll
- Mouse movement

### Pros / Cons
| Pros | Cons |
|---|---|
| Predictable | Skips calls |

### When not to use it?
- Text input

### Built-in implementation
❌ No native  
✅ Lodash `_.throttle`

### How to build it yourself
```javascript
function throttle(fn, limit) {
  let last = 0;
  return (...args) => {
    const now = Date.now();
    if (now - last >= limit) {
      last = now;
      fn(...args);
    }
  };
}
```

---

## 6. Type Utilities II

### What is it?
Utilities to detect non-primitive types.

### Why does it exist?
`typeof` is unreliable for arrays, null, dates.

### How does it work?
Uses internal `[[Class]]` via `toString`.

### When would I use it?
- Validation
- Libraries

### Pros / Cons
| Pros | Cons |
|---|---|
| Accurate | Verbose |

### When not to use it?
- Primitive checks only

### Built-in implementation
```javascript
Object.prototype.toString.call(value);
```

### How to build it yourself
```javascript
function getType(val) {
  return Object.prototype.toString.call(val).slice(8, -1);
}
```

---

## 7. Promise.all

### What is it?
Resolves when **all promises resolve**.

### Why does it exist?
Parallel async operations.

### How does it work?
Tracks resolved promises count.

### When would I use it?
- Multiple API calls

### Pros / Cons
| Pros | Cons |
|---|---|
| Fast | Fails fast |

### When not to use it?
- Partial success allowed

### Built-in implementation
```javascript
Promise.all([p1, p2]);
```

### How to build it yourself
```javascript
function promiseAll(promises) {
  return new Promise((resolve, reject) => {
    let results = [];
    let done = 0;

    promises.forEach((p, i) => {
      Promise.resolve(p)
        .then(r => {
          results[i] = r;
          if (++done === promises.length) resolve(results);
        })
        .catch(reject);
    });
  });
}
```

---

## 8. Data Merging

### What is it?
Combines rows belonging to the same entity.

### Why does it exist?
Normalize duplicated backend data.

### How does it work?
Groups data by ID.

### When would I use it?
- Analytics
- Reports

### Pros / Cons
| Pros | Cons |
|---|---|
| Cleaner data | Extra memory |

### When not to use it?
- Small datasets

### Built-in implementation
❌ No direct built-in

### How to build it yourself
```javascript
function mergeById(rows) {
  const map = {};
  for (const r of rows) {
    map[r.id] ||= { id: r.id, values: [] };
    map[r.id].values.push(r.value);
  }
  return Object.values(map);
}
```

---

## 9. Deep Clone

### What is it?
Creates a full independent copy of a value.

### Why does it exist?
Avoid reference mutation.

### How does it work?
Recursively copies objects and arrays.

### When would I use it?
- Immutable state updates

### Pros / Cons
| Pros | Cons |
|---|---|
| Safe | Slow |

### When not to use it?
- Very large objects

### Built-in implementation
```javascript
structuredClone(obj);
```

### How to build it yourself
```javascript
function deepClone(obj) {
  if (obj === null || typeof obj !== 'object') return obj;
  const copy = Array.isArray(obj) ? [] : {};
  for (const k in obj) copy[k] = deepClone(obj[k]);
  return copy;
}
```

---

## 10. Event Emitter

### What is it?
Publish/subscribe event system.

### Why does it exist?
Decouple components.

### How does it work?
Stores listeners per event.

### When would I use it?
- Framework internals

### Pros / Cons
| Pros | Cons |
|---|---|
| Flexible | Hard to debug |

### When not to use it?
- Simple logic

### Built-in implementation
❌ No native  
✅ Node.js `EventEmitter`

### How to build it yourself
```javascript
class EventEmitter {
  constructor() {
    this.events = {};
  }
  on(e, fn) {
    (this.events[e] ||= []).push(fn);
  }
  emit(e, ...args) {
    this.events[e]?.forEach(fn => fn(...args));
  }
}
```

---

## 11. getElementsByStyle

### What is it?
Finds DOM elements by computed style.

### Why does it exist?
CSS-based querying.

### How does it work?
Uses `getComputedStyle`.

### When would I use it?
- UI testing tools

### Built-in implementation
❌ None

### How to build it yourself
```javascript
function getElementsByStyle(prop, value) {
  return [...document.querySelectorAll('*')]
    .filter(el => getComputedStyle(el)[prop] === value);
}
```

---

## 12. Function.prototype.call

### What is it?
Calls a function with explicit `this`.

### Why does it exist?
Context control.

### Built-in implementation
```javascript
fn.call(obj, a, b);
```

### How to build it yourself
```javascript
Function.prototype.myCall = function (ctx, ...args) {
  ctx = ctx || globalThis;
  const sym = Symbol();
  ctx[sym] = this;
  const res = ctx[sym](...args);
  delete ctx[sym];
  return res;
};
```

---

## 13. List Format

### What is it?
Formats arrays into human-readable strings.

### Built-in implementation
```javascript
new Intl.ListFormat().format(arr);
```

### How to build it yourself
```javascript
function formatList(arr) {
  if (arr.length <= 1) return arr.join('');
  return `${arr.slice(0, -1).join(', ')} and ${arr.at(-1)}`;
}
```

---

## 14. Map Async Limit

### What is it?
Async mapping with concurrency control.

### Built-in implementation
❌ None

### How to build it yourself
```javascript
async function mapAsyncLimit(arr, limit, fn) {
  const res = [];
  let i = 0;

  async function worker() {
    while (i < arr.length) {
      const idx = i++;
      res[idx] = await fn(arr[idx]);
    }
  }

  await Promise.all(Array(limit).fill(0).map(worker));
  return res;
}
```

---

## 15. Deep Equal

### Built-in implementation
❌ No native deep compare

### How to build it yourself
```javascript
function deepEqual(a, b) {
  if (a === b) return true;
  if (typeof a !== 'object' || typeof b !== 'object' || !a || !b)
    return false;
  const keysA = Object.keys(a);
  const keysB = Object.keys(b);
  if (keysA.length !== keysB.length) return false;
  return keysA.every(k => deepEqual(a[k], b[k]));
}
```

---

## 16. Promise.any

### Built-in implementation
```javascript
Promise.any(promises);
```

### How to build it yourself
```javascript
function promiseAny(promises) {
  return new Promise((resolve, reject) => {
    let errors = [];
    let count = 0;
    promises.forEach(p =>
      Promise.resolve(p)
        .then(resolve)
        .catch(e => {
          errors.push(e);
          if (++count === promises.length)
            reject(new AggregateError(errors));
        })
    );
  });
}
```

---

## 17. Deep Omit

### Built-in implementation
❌ None

### How to build it yourself
```javascript
function deepOmit(obj, keys) {
  if (Array.isArray(obj))
    return obj.map(v => deepOmit(v, keys));
  if (obj && typeof obj === 'object') {
    return Object.fromEntries(
      Object.entries(obj)
        .filter(([k]) => !keys.includes(k))
        .map(([k, v]) => [k, deepOmit(v, keys)])
    );
  }
  return obj;
}
```

---

## 18. Promisify

### Built-in implementation
```javascript
require('util').promisify(fn);
```

### How to build it yourself
```javascript
function promisify(fn) {
  return (...args) =>
    new Promise((res, rej) =>
      fn(...args, (err, data) => err ? rej(err) : res(data))
    );
}
```

---

## 19. Memoize

### Built-in implementation
❌ None

### How to build it yourself
```javascript
function memoize(fn) {
  const cache = new Map();
  return arg => {
    if (cache.has(arg)) return cache.get(arg);
    const res = fn(arg);
    cache.set(arg, res);
    return res;
  };
}
```

---

## 20. Squash Object

### Built-in implementation
❌ None

### How to build it yourself
```javascript
function squash(obj, prefix = '', res = {}) {
  for (const k in obj) {
    const key = prefix ? `${prefix}.${k}` : k;
    if (typeof obj[k] === 'object' && obj[k] !== null)
      squash(obj[k], key, res);
    else res[key] = obj[k];
  }
  return res;
}
```

---

## 21. getElementsByClassName

### Built-in implementation
```javascript
document.getElementsByClassName('class');
```

### How to build it yourself
```javascript
function getByClass(root, cls) {
  let res = [];
  if (root.classList?.contains(cls)) res.push(root);
  for (const c of root.children || []) {
    res = res.concat(getByClass(c, cls));
  }
  return res;
}
```

---

## 22. Curry

### Built-in implementation
❌ None

### How to build it yourself
```javascript
function curry(fn) {
  return function curried(...args) {
    return args.length >= fn.length
      ? fn(...args)
      : (...next) => curried(...args, ...next);
  };
}
```

---

## 23. HTML Serializer

### Built-in implementation
❌ None

### How to build it yourself
```javascript
function serialize(node, indent = 0) {
  const space = ' '.repeat(indent);
  let html = `${space}<${node.tag}>\n`;
  node.children?.forEach(c => {
    html += serialize(c, indent + 2);
  });
  return html + `${space}</${node.tag}>\n`;
}
```

---

## 24. JSON.stringify

### What is it?
Serializes JS values into JSON strings.

### Built-in implementation
```javascript
JSON.stringify(obj);
```

### How to build it yourself
```javascript
function jsonStringify(val) {
  if (val === null) return 'null';
  if (typeof val === 'string') return `"${val}"`;
  if (typeof val !== 'object') return String(val);
  if (Array.isArray(val))
    return `[${val.map(jsonStringify).join(',')}]`;
  return `{${Object.entries(val)
    .map(([k, v]) => `"${k}":${jsonStringify(v)}`)
    .join(',')}}`;
}
```

---



# JavaScript Technical Interview Master Guide

This guide covers 24 essential JavaScript coding interview topics, structured to provide deep conceptual understanding and practical implementation strategies.

---

## 1. Debounce

### What is it?
Debounce is a programming practice used to ensure that a heavy-duty function doesn't fire too often, causing performance issues. It limits the rate at which a function can fire.

### Why does it exist?
To improve performance by preventing expensive operations (like API calls or DOM manipulation) from executing on every single high-frequency event (like typing or scrolling).

### How does it work?
It uses a timer. Every time the event is triggered, the previous timer is canceled, and a new one starts. The function only executes if the timer completes without being reset.

```javascript
function debounce(func, wait) {
  let timeout;
  return function(...args) {
    clearTimeout(timeout);
    timeout = setTimeout(() => func.apply(this, args), wait);
  };
}
```

### When would I use it?
* **Search bars:** Wait for the user to stop typing before fetching results.
* **Window Resizing:** Recalculate layout only after the user finishes dragging the window.

### Pros/Cons
| Pros | Cons |
| :--- | :--- |
| Saves server resources and bandwidth. | Can feel laggy if the wait time is too high. |
| Prevents UI flickering. | Not suitable if immediate feedback is required. |

### When not to use it?
Do not use it for events where you need a constant stream of updates, like a shooting mechanism in a game or a scroll-based progress bar (use Throttle instead).

---

## 2. Array.prototype.reduce

### What is it?
A higher-order function that executes a "reducer" callback function on each element of the array, resulting in a single output value.

### Why does it exist?
To transform an array into any other data type (number, string, object, or another array) in a declarative manner.

### How does it work?
It iterates through the array, passing the result of the previous calculation (the accumulator) into the next iteration.

```javascript
Array.prototype.myReduce = function(callback, initialValue) {
  let accumulator = initialValue === undefined ? this[0] : initialValue;
  let startIndex = initialValue === undefined ? 1 : 0;
  
  for (let i = startIndex; i < this.length; i++) {
    accumulator = callback(accumulator, this[i], i, this);
  }
  return accumulator;
};
```

### When would I use it?
* Summing values in an array.
* Grouping objects by a specific property.
* Flattening arrays.

### Pros/Cons
| Pros | Cons |
| :--- | :--- |
| Highly versatile; can replace map/filter. | Harder to read/debug for beginners. |
| Functional and immutable approach. | Performance is slightly slower than a for-loop. |

### When not to use it?
When a simple `forEach` or `map` is more readable. If you aren't actually "reducing" to a value, don't use it.

---

## 3. Classnames

### What is it?
A utility function that conditionally joins CSS class names together into a single string.

### Why does it exist?
In modern UI frameworks like React, class names often depend on state (e.g., `is-active`, `is-disabled`). Manually concatenating strings with template literals becomes messy.

### How does it work?
It accepts strings, objects, or arrays, filters out falsy values, and joins the keys/values into a space-separated string.

```javascript
function classNames(...args) {
  const classes = [];
  args.forEach(arg => {
    if (!arg) return;
    if (typeof arg === 'string') classes.push(arg);
    else if (typeof arg === 'object') {
      for (const key in arg) {
        if (arg[key]) classes.push(key);
      }
    }
  });
  return classes.join(' ');
}
```

### When would I use it?
* Applying a `hidden` class only when `isVisible` is false.
* Toggling themes based on a variable.

---

## 4. Flatten

### What is it?
A function that takes a nested array (e.g., `[1, [2, [3]]]`) and converts it into a single-level array (`[1, 2, 3]`).

### Why does it exist?
Data from APIs or complex algorithms often arrives in nested structures that are difficult to iterate over or filter.

### How does it work?
It recursively checks if an element is an array. If it is, it calls itself; if not, it pushes the value to the result.

```javascript
function flatten(array) {
  let res = [];
  array.forEach(item => {
    if (Array.isArray(item)) {
      res.push(...flatten(item));
    } else {
      res.push(item);
    }
  });
  return res;
}
```

### When would I use it?
* Processing tree-like data structures.
* Normalizing data for a list component.

---

## 5. Throttle

### What is it?
Throttle ensures a function is called at most once in a specified time interval, regardless of how many times the event is triggered.

### Why does it exist?
Unlike Debounce (which waits for a pause), Throttle guarantees execution at regular intervals during a continuous event.

### How does it work?
It uses a "cool down" flag or timestamp to track when the function was last executed.



```javascript
function throttle(func, wait) {
  let inThrottle;
  return function(...args) {
    if (!inThrottle) {
      func.apply(this, args);
      inThrottle = true;
      setTimeout(() => inThrottle = false, wait);
    }
  };
}
```

### When would I use it?
* **Scroll events:** Updating a "back to top" button visibility while the user is scrolling.
* **Resize events:** Updating UI components as the window is being dragged.

---

## 6. Type Utilities II

### What is it?
A set of functions (like `isPlainObject`, `isArray`, `isFunction`) to accurately detect the type of a variable.

### Why does it exist?
JavaScript’s `typeof` operator is notoriously unreliable (e.g., `typeof null` is `"object"`, and `typeof []` is `"object"`).

### How does it work?
Most reliable checks use `Object.prototype.toString.call(value)`.

```javascript
const isPlainObject = (val) => Object.prototype.toString.call(val) === '[object Object]';
const isArray = (val) => Array.isArray(val);
const isMap = (val) => val instanceof Map;
```

---

## 7. Promise.all

### What is it?
A method that takes an iterable of promises and returns a single Promise that resolves when all of the input promises have resolved.

### Why does it exist?
To handle multiple asynchronous operations in parallel and wait for all of them to finish before proceeding.

### How does it work?
It tracks the count of resolved promises. If any promise rejects, the entire `Promise.all` rejects immediately.

```javascript
function promiseAll(promises) {
  return new Promise((resolve, reject) => {
    let results = [];
    let completed = 0;
    promises.forEach((p, i) => {
      Promise.resolve(p).then(val => {
        results[i] = val;
        completed++;
        if (completed === promises.length) resolve(results);
      }).catch(reject);
    });
  });
}
```

### When would I use it?
* Fetching data from three different APIs that are required to render a single page.

### Pros/Cons
* **Pros:** Maximum concurrency (speed).
* **Cons:** "All-or-nothing" behavior. One failure crashes the whole set.

---

## 8. Data Merging

### What is it?
A function to combine multiple data objects sharing a common identifier (like a `userId`).

### Why does it exist?
In databases or API responses, user info might be split across different tables or endpoints (e.g., "Profile" and "Account Settings").

### How does it work?
Iterate through datasets and use a Map or Object to store and merge records based on a key.

---

## 9. Deep Clone

### What is it?
Creating a completely independent copy of an object, including all nested objects and arrays.

### Why does it exist?
Standard assignments (`const a = b`) only copy the reference. "Shallow clones" (`{...obj}`) only copy the first level. Modifying a nested object in a shallow clone affects the original.

### How does it work?
Recursively iterate through the object. For every object/array found, create a new instance and copy its properties.

```javascript
function deepClone(obj) {
  if (obj === null || typeof obj !== 'object') return obj;
  let copy = Array.isArray(obj) ? [] : {};
  for (let key in obj) {
    copy[key] = deepClone(obj[key]);
  }
  return copy;
}
```

### When not to use it?
If the object contains circular references, this simple implementation will cause a stack overflow. Use `structuredClone()` in modern browsers.

---

## 10. Event Emitter

### What is it?
A design pattern (Observer Pattern) where an object (the emitter) maintains a list of dependents (subscribers) and notifies them of state changes.

### Why does it exist?
To decouple components. A "User" component can emit a "login" event without needing to know which other parts of the app need to react to it.

### How does it work?
It maintains a Map where keys are event names and values are arrays of callback functions.

```javascript
class EventEmitter {
  constructor() { this.events = {}; }
  on(name, cb) {
    (this.events[name] = this.events[name] || []).push(cb);
  }
  emit(name, ...args) {
    (this.events[name] || []).forEach(cb => cb(...args));
  }
}
```

---

## 11. getElementsByStyle

### What is it?
A DOM utility to find all elements on a page that have a specific CSS property value (e.g., all elements with `color: red`).

### How does it work?
It usually involves a recursive traversal of the DOM tree or using `document.querySelectorAll('*')` and checking `getComputedStyle(el)`.

---

## 12. Function.prototype.call

### What is it?
A method that calls a function with a given `this` value and arguments provided individually.

### Why does it exist?
To "borrow" methods from other objects or explicitly set the context of a function.

### How does it work?
It temporarily attaches the function to the context object, executes it, and then removes it.

```javascript
Function.prototype.myCall = function(context, ...args) {
  context = context || window;
  const sym = Symbol();
  context[sym] = this;
  const result = context[sym](...args);
  delete context[sym];
  return result;
};
```

---

## 13. List Format

### What is it?
A function that formats an array of strings into a human-readable list (e.g., `['Apple', 'Orange', 'Banana']` → `"Apple, Orange and Banana"`).

### When would I use it?
Generating UI text like "Users John, Jane, and 3 others liked this."

---

## 14. Map Async Limit

### What is it?
An asynchronous utility that maps an array but limits the number of concurrent active promises (e.g., only 3 downloads at a time).

### Why does it exist?
To avoid overwhelming a server or the browser's network stack when dealing with hundreds of requests.

---

## 15. Deep Equal

### What is it?
A function that checks if two objects are structurally identical (same keys and same values at all depths).

### Why does it exist?
`{a:1} === {a:1}` is `false` in JavaScript because objects are compared by reference, not value.

---

## 16. Promise.any

### What is it?
Returns a promise that resolves as soon as **any** of the input promises resolves.

### When would I use it?
If you are requesting data from three different mirror servers and you only care about the one that responds first.

---

## 17. Deep Omit

### What is it?
A function that removes specific keys from an object, no matter how deep they are nested.

---

## 18. Promisify

### What is it?
A utility that converts a function using a callback (like Node.js `fs.readFile`) into a function that returns a Promise.

### How does it work?
```javascript
function promisify(fn) {
  return function(...args) {
    return new Promise((resolve, reject) => {
      fn(...args, (err, result) => {
        if (err) reject(err);
        else resolve(result);
      });
    });
  };
}
```

---

## 19. Memoize

### What is it?
An optimization technique that stores the results of expensive function calls and returns the cached result when the same inputs occur again.

### Why does it exist?
To speed up programs by trading memory for time (caching).

### When not to use it?
When the function is not "pure" (i.e., it depends on external state or time) or when the input space is so large that the cache would consume too much memory.

---

## 20. Squash Object

### What is it?
Flattens a nested object into a single level, using dot notation for keys (e.g., `{a: {b: 1}}` becomes `{"a.b": 1}`).

---

## 21. getElementsByClassName

### What is it?
A manual implementation of the native DOM method to find elements containing specific CSS classes.

---

## 22. Curry

### What is it?
A transformation of a function from `f(a, b, c)` to `f(a)(b)(c)`.

### Why does it exist?
To enable "partial application," allowing you to fix some arguments and create a new, more specific function.

---

## 23. HTML Serializer

### What is it?
Converting a JavaScript object representation of a DOM tree (like a Virtual DOM node) into an actual HTML string.

---

## 24. JSON.stringify

### What is it?
Converts a JavaScript value to a JSON string.

### How does it work?
It recursively handles strings, numbers, booleans, null, arrays, and objects. It ignores functions and undefined values.

### When not to use it?
On objects with circular references (it will throw an error).

---


