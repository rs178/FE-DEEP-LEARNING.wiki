Below is a **wiki-ready, exhaustive React interview concept inventory** for **Senior / Staff (10+ years)** engineers, updated to include **modern React (18 → 19 directionally: concurrency, server components mindset, actions, compiler awareness)**.

I will follow your **strict format**, prioritize **breadth**, and keep **questions concise**.

---

# 📘 React Interview Preparation (Senior / Staff Level)

<!DOCTYPE html>
<html lang="en">

<body>

  <h1>React – Fundamentals to Advanced Concepts</h1>

  <!-- Fundamentals -->
  <h2>41. JSX & Virtual DOM</h2>
  <ol>
    <li><div class="question">Q1: What is JSX strictly? (What does it compile to in React 17+ vs older versions?)</div></li>
    <li><div class="question">Q2: Explain the Virtual DOM. Is it a copy of the DOM? How does it minimize reflows?</div></li>
    <li><div class="question">Q3: Why can't you return adjacent JSX elements without a wrapping Parent or Fragment?</div></li>
  </ol>

  <h2>42. Components, Props, & State</h2>
  <ol>
    <li><div class="question">Q1: Difference between Controlled and Uncontrolled components.</div></li>
    <li><div class="question">Q2: Why must state be treated as immutable? What happens if you mutate <code>state.value</code> directly?</div></li>
    <li><div class="question">Q3: Explain the "One-Way Data Flow" architecture.</div></li>
  </ol>

  <h2>43. The Component Lifecycle (Functional)</h2>
  <ol>
    <li><div class="question">Q1: Map the class lifecycle methods (<code>componentDidMount</code>, <code>componentDidUpdate</code>, <code>componentWillUnmount</code>) to the <code>useEffect</code> hook.</div></li>
    <li><div class="question">Q2: What does the dependency array in <code>useEffect</code> actually control? What happens if you omit it vs leaving it empty?</div></li>
    <li><div class="question">Q3: What is the cleanup function in <code>useEffect</code> used for? When does it run?</div></li>
  </ol>

  <h2>44. Lists & Keys</h2>
  <ol>
    <li><div class="question">Q1: Why is the <code>key</code> prop strictly necessary for lists?</div></li>
    <li><div class="question">Q2: Why is using index as a key considered an anti-pattern? What bug does it cause during reordering?</div></li>
    <li><div class="question">Q3: Do keys need to be globally unique or sibling-unique?</div></li>
  </ol>

  <!-- Intermediate Concepts -->
  <h2>45. Hooks Mechanics</h2>
  <ol>
    <li><div class="question">Q1: Explain the "Rules of Hooks". Why can't hooks be called inside loops or conditions?</div></li>
    <li><div class="question">Q2: How does React associate a specific <code>useState</code> call with a specific component instance across renders? (Linked list concept).</div></li>
    <li><div class="question">Q3: Difference between <code>useRef</code> and <code>useState</code>. Does changing a ref trigger a re-render?</div></li>
  </ol>

  <h2>46. Context API</h2>
  <ol>
    <li><div class="question">Q1: What problem does Context solve (Prop Drilling)?</div></li>
    <li><div class="question">Q2: If a Context Provider value changes, do all consumers re-render? How do you optimize this?</div></li>
    <li><div class="question">Q3: Compare Context + <code>useReducer</code> vs. Redux. When does Context break down?</div></li>
  </ol>

  <h2>47. Portals & Error Boundaries</h2>
  <ol>
    <li><div class="question">Q1: What is a React Portal? How does event bubbling work through a Portal?</div></li>
    <li><div class="question">Q2: Can you implement an Error Boundary with a Function Component? (Why/Why not?)</div></li>
    <li><div class="question">Q3: What types of errors does an Error Boundary catch vs. not catch (e.g., async, event handlers)?</div></li>
  </ol>

  <h2>48. Higher-Order Components (HOCs) & Render Props</h2>
  <ol>
    <li><div class="question">Q1: What is an HOC? How does it relate to composition?</div></li>
    <li><div class="question">Q2: What is the "Render Prop" pattern? Give an example (e.g., library usage like Formik or Downshift).</div></li>
    <li><div class="question">Q3: Why have Hooks largely replaced HOCs and Render Props?</div></li>
  </ol>

  <h2>49. Event Handling</h2>
  <ol>
    <li><div class="question">Q1: What is the "Synthetic Event" system? Why does React use it?</div></li>
    <li><div class="question">Q2: Explain Event Delegation in React 17/18. Where are the listeners actually attached?</div></li>
    <li><div class="question">Q3: How does <code>e.stopPropagation()</code> behave in React compared to native DOM events?</div></li>
  </ol>

  <!-- Advanced / Senior-Level Concepts -->
  <h2>50. Rendering & Reconciliation (Deep Dive)</h2>
  <ol>
    <li><div class="question">Q1: Explain the Diffing Algorithm. What heuristics does React use to make it O(n)?</div></li>
    <li><div class="question">Q2: What determines a "Component Type" change vs a "Prop" change? What happens to the state in each case?</div></li>
    <li><div class="question">Q3: Explain the Fiber Architecture. What is a "unit of work"? How does it enable pausing/resuming rendering?</div></li>
  </ol>

  <h2>51. Performance Optimization</h2>
  <ol>
    <li><div class="question">Q1: When should you strictly not use <code>useMemo</code> or <code>useCallback</code>? (Cost of memoization).</div></li>
    <li><div class="question">Q2: How does <code>React.memo</code> work? How do you handle object props (referential stability) passing into a memoized component?</div></li>
    <li><div class="question">Q3: Explain "Windowing" or "Virtualization" in the context of React lists.</div></li>
  </ol>

  <h2>52. React 18+ & Concurrency</h2>
  <ol>
    <li><div class="question">Q1: What is Concurrent React? It's not a feature, but a mechanism. Explain.</div></li>
    <li><div class="question">Q2: Difference between <code>useTransition</code> and <code>useDeferredValue</code>. When do you use which?</div></li>
    <li><div class="question">Q3: How does Automatic Batching work in React 18? (Promises, timeouts).</div></li>
  </ol>

  <h2>53. Suspense & Streaming</h2>
  <ol>
    <li><div class="question">Q1: Conceptualize React Suspense. How does a component "suspend" (throwing a Promise)?</div></li>
    <li><div class="question">Q2: How does Suspense enable "Render-as-you-fetch" vs "Fetch-on-render"?</div></li>
    <li><div class="question">Q3: What are the SEO implications of client-side Suspense vs Server Streaming?</div></li>
  </ol>

  <h2>54. Custom Hooks & Logic Extraction</h2>
  <ol>
    <li><div class="question">Q1: Design a <code>useFetch</code> hook that handles loading, error, data, and cancellation (AbortController).</div></li>
    <li><div class="question">Q2: Design a <code>usePrevious</code> hook to track the previous value of a state.</div></li>
    <li><div class="question">Q3: Design a <code>useClickOutside</code> hook. How do you handle removing the listener?</div></li>
  </ol>

  <h2>55. Architectural Patterns</h2>
  <ol>
    <li><div class="question">Q1: Compound Component Pattern (e.g., <code>&lt;Select&gt;&lt;Option /&gt;&lt;/Select&gt;</code>). How do they share state implicitly?</div></li>
    <li><div class="question">Q2: Controlled Props Pattern (allowing users to override internal state).</div></li>
    <li><div class="question">Q3: State Reducer Pattern (Inversion of Control for state logic).</div></li>
  </ol>

  <h2>56. Ref Management</h2>
  <ol>
    <li><div class="question">Q1: Explain <code>forwardRef</code>. Why is it needed?</div></li>
    <li><div class="question">Q2: What is <code>useImperativeHandle</code>? When is it acceptable to expose parent-accessible methods?</div></li>
    <li><div class="question">Q3: callback ref vs <code>useRef</code>. When do you need a callback ref?</div></li>
  </ol>

</body>
</html>

## React

---

## Fundamentals (1–30)

1. **React mental model**

   * Q1: What problem does React solve?
   * Q2: Why UI as a function of state?
   * Q3: What does React NOT manage?

2. **Declarative vs imperative UI**

   * Q1: Why declarative UI scales better?
   * Q2: Tradeoffs vs imperative DOM manipulation?
   * Q3: Debugging differences?

3. **JSX**

   * Q1: What is JSX transformed into?
   * Q2: Why JSX is not HTML?
   * Q3: JSX performance implications?

4. **Elements vs components**

   * Q1: Difference between React elements and components?
   * Q2: Why elements are immutable?
   * Q3: How does this affect rendering?

5. **Functional components**

   * Q1: Why functional over class components?
   * Q2: Are functions re-executed on render?
   * Q3: Performance implications?

6. **Props**

   * Q1: How are props passed?
   * Q2: Props immutability?
   * Q3: Common prop misuse?

7. **State**

   * Q1: What is state?
   * Q2: Local vs global state?
   * Q3: When state should NOT be used?

8. **State updates**

   * Q1: Why state updates are async?
   * Q2: Batching behavior?
   * Q3: Functional updates?

9. **Controlled vs uncontrolled components**

   * Q1: Differences?
   * Q2: Tradeoffs?
   * Q3: When uncontrolled is preferred?

10. **Event handling**

    * Q1: Synthetic events?
    * Q2: Event pooling (historical)?
    * Q3: Native vs React events?

11. **Conditional rendering**

    * Q1: Patterns for conditional UI?
    * Q2: Ternary vs logical AND?
    * Q3: Readability pitfalls?

12. **Lists & keys**

    * Q1: Why keys are required?
    * Q2: Why index as key is dangerous?
    * Q3: Effects on reconciliation?

13. **Fragments**

    * Q1: Why fragments exist?
    * Q2: Fragment vs div?
    * Q3: Keyed fragments?

14. **Composition**

    * Q1: Composition vs inheritance?
    * Q2: Children patterns?
    * Q3: Slot-based composition?

15. **Children prop**

    * Q1: What is `children`?
    * Q2: Function-as-children?
    * Q3: Overuse risks?

16. **Default props**

    * Q1: Default values in functional components?
    * Q2: TS implications?
    * Q3: Runtime vs compile-time defaults?

17. **Pure components**

    * Q1: What makes a component pure?
    * Q2: Why purity matters?
    * Q3: Side effects risks?

18. **Immutability**

    * Q1: Why immutable updates?
    * Q2: What breaks if you mutate?
    * Q3: Performance tradeoffs?

19. **One-way data flow**

    * Q1: Why unidirectional flow?
    * Q2: Debugging benefits?
    * Q3: Comparison with two-way binding?

20. **Lifting state up**

    * Q1: When to lift state?
    * Q2: Downsides?
    * Q3: Alternatives?

21. **Derived state**

    * Q1: What is derived state?
    * Q2: Why it’s an anti-pattern?
    * Q3: Correct alternatives?

22. **Rendering vs committing**

    * Q1: Render phase vs commit phase?
    * Q2: Why separation exists?
    * Q3: What runs in each phase?

23. **Re-render triggers**

    * Q1: What causes a re-render?
    * Q2: Parent vs child re-renders?
    * Q3: Preventing unnecessary renders?

24. **StrictMode**

    * Q1: What does StrictMode do?
    * Q2: Why double-invocation?
    * Q3: Production impact?

25. **React versioning**

    * Q1: What changed from 16 → 18?
    * Q2: Why React evolves slowly?
    * Q3: Backward compatibility?

26. **Error handling basics**

    * Q1: How React handles render errors?
    * Q2: Limitations?
    * Q3: User experience concerns?

27. **Component boundaries**

    * Q1: What is a component boundary?
    * Q2: Why boundaries matter?
    * Q3: Granularity tradeoffs?

28. **Props drilling**

    * Q1: What is props drilling?
    * Q2: Why it becomes a problem?
    * Q3: Alternatives?

29. **Context (intro)**

    * Q1: What problem does context solve?
    * Q2: When NOT to use it?
    * Q3: Performance concerns?

30. **React mental performance model**

    * Q1: How React “thinks” about updates?
    * Q2: Why renders are cheap?
    * Q3: When they’re not?

---

## Intermediate Concepts (31–70)

31. **Hooks overview**

* Q1: Why hooks were introduced?
* Q2: Rules of hooks?
* Q3: Benefits over classes?

32. **useState**

* Q1: Lazy initialization?
* Q2: Functional updates?
* Q3: Batching behavior?

33. **useEffect**

* Q1: Effect lifecycle?
* Q2: Dependency array rules?
* Q3: Cleanup timing?

34. **useEffect pitfalls**

* Q1: Infinite loops?
* Q2: Stale closures?
* Q3: Over-fetching?

35. **useLayoutEffect**

* Q1: Difference vs useEffect?
* Q2: When is it required?
* Q3: Performance risks?

36. **useRef**

* Q1: useRef vs useState?
* Q2: Mutability implications?
* Q3: Common use cases?

37. **useCallback**

* Q1: What problem does it solve?
* Q2: When it hurts performance?
* Q3: Dependency pitfalls?

38. **useMemo**

* Q1: Memoization use cases?
* Q2: Cost vs benefit?
* Q3: Overuse risks?

39. **Memoization strategy**

* Q1: When to memoize?
* Q2: Component vs value memoization?
* Q3: Profiling guidance?

40. **React.memo**

* Q1: How React.memo works?
* Q2: Shallow comparison implications?
* Q3: When it’s useless?

41. **Custom hooks**

* Q1: When to extract a hook?
* Q2: Hook composition?
* Q3: API design for hooks?

42. **Hooks rules enforcement**

* Q1: Why hooks must be top-level?
* Q2: What breaks if violated?
* Q3: Linting role?

43. **Context API**

* Q1: How context propagation works?
* Q2: Provider re-render behavior?
* Q3: Splitting contexts?

44. **Context performance**

* Q1: Why context can cause re-renders?
* Q2: Optimization strategies?
* Q3: Selector patterns?

45. **State colocation**

* Q1: What is state colocation?
* Q2: Benefits?
* Q3: Over-colocation risks?

46. **State lifting vs duplication**

* Q1: When duplication is acceptable?
* Q2: Sync risks?
* Q3: Consistency tradeoffs?

47. **Derived data**

* Q1: useMemo vs recompute?
* Q2: Memoization correctness?
* Q3: Cache invalidation?

48. **Forms handling**

* Q1: Controlled form patterns?
* Q2: Performance with large forms?
* Q3: Validation strategies?

49. **Refs forwarding**

* Q1: forwardRef use cases?
* Q2: Encapsulation concerns?
* Q3: API design pitfalls?

50. **Imperative handles**

* Q1: What is useImperativeHandle?
* Q2: When to expose imperative APIs?
* Q3: Abuse risks?

51. **Error boundaries**

* Q1: What errors they catch?
* Q2: Why hooks can’t catch render errors?
* Q3: UX strategies?

52. **Suspense (intro)**

* Q1: What problem does Suspense solve?
* Q2: What Suspense is NOT?
* Q3: Mental model?

53. **Suspense for data fetching**

* Q1: How Suspense changes data fetching?
* Q2: Cache requirements?
* Q3: Adoption challenges?

54. **Lazy loading**

* Q1: React.lazy mechanics?
* Q2: Bundle splitting strategies?
* Q3: UX tradeoffs?

55. **Code splitting**

* Q1: Route-based vs component-based?
* Q2: Granularity decisions?
* Q3: Over-splitting issues?

56. **Portals**

* Q1: Why portals exist?
* Q2: Event bubbling behavior?
* Q3: Accessibility concerns?

57. **Refs vs state**

* Q1: When refs are appropriate?
* Q2: Anti-patterns?
* Q3: Debugging difficulty?

58. **Render props**

* Q1: Render props pattern?
* Q2: Downsides?
* Q3: Hooks replacement?

59. **Higher-order components**

* Q1: HOC use cases today?
* Q2: Composition issues?
* Q3: Why hooks replaced most HOCs?

60. **Component libraries**

* Q1: Building reusable components?
* Q2: API stability?
* Q3: Versioning concerns?

61. **Design systems in React**

* Q1: Role of React in design systems?
* Q2: Token propagation?
* Q3: Theming strategies?

62. **Accessibility in React**

* Q1: ARIA usage?
* Q2: Keyboard navigation?
* Q3: Common a11y bugs?

63. **Internationalization**

* Q1: i18n patterns in React?
* Q2: Performance impact?
* Q3: Dynamic locale switching?

64. **Testing React components**

* Q1: Unit vs integration tests?
* Q2: Testing behavior vs implementation?
* Q3: Common testing mistakes?

65. **React Testing Library philosophy**

* Q1: Why RTL discourages shallow tests?
* Q2: User-centric testing?
* Q3: Tradeoffs?

66. **State management intro**

* Q1: When local state is insufficient?
* Q2: Signs you need global state?
* Q3: Overuse dangers?

67. **Redux mental model**

* Q1: Why Redux exists?
* Q2: Tradeoffs?
* Q3: When not to use Redux?

68. **Modern Redux (RTK)**

* Q1: Why RTK?
* Q2: Immutability handling?
* Q3: Async logic patterns?

69. **React Query / TanStack Query**

* Q1: Server state vs client state?
* Q2: Caching strategy?
* Q3: Stale data handling?

70. **Apollo Client**

* Q1: GraphQL client responsibilities?
* Q2: Normalized cache?
* Q3: Cache invalidation challenges?

---

## Advanced / Senior-Level Concepts (71–110)

71. **Reconciliation algorithm**

* Q1: How diffing works?
* Q2: Role of keys?
* Q3: Complexity guarantees?

72. **Fiber architecture**

* Q1: Why Fiber was introduced?
* Q2: Incremental rendering?
* Q3: Priority-based updates?

73. **Concurrent rendering**

* Q1: What is concurrency in React?
* Q2: Interruptible rendering?
* Q3: UX benefits?

74. **Automatic batching (React 18+)**

* Q1: What changed?
* Q2: When batching breaks?
* Q3: Performance impact?

75. **Transitions**

* Q1: What is useTransition?
* Q2: Urgent vs non-urgent updates?
* Q3: UX implications?

76. **Deferred values**

* Q1: What does useDeferredValue do?
* Q2: When to use it?
* Q3: Alternative approaches?

77. **Suspense boundaries**

* Q1: Boundary placement strategies?
* Q2: Nested Suspense?
* Q3: Error + Suspense interplay?

78. **Streaming UI**

* Q1: How streaming affects rendering?
* Q2: UX tradeoffs?
* Q3: Backend dependencies?

79. **Server Components (React 19 mindset)**

* Q1: What are Server Components?
* Q2: Why zero-bundle components?
* Q3: Constraints and tradeoffs?

80. **Client vs Server Components**

* Q1: Separation rules?
* Q2: Data fetching implications?
* Q3: Migration challenges?

81. **Actions (React 19 direction)**

* Q1: What are React Actions?
* Q2: How they change mutations?
* Q3: Form handling evolution?

82. **useOptimistic**

* Q1: Optimistic UI patterns?
* Q2: Rollback handling?
* Q3: Consistency risks?

83. **Compiler (React Compiler awareness)**

* Q1: What problem compiler solves?
* Q2: Auto-memoization?
* Q3: Developer mental shift?

84. **Performance profiling**

* Q1: React Profiler usage?
* Q2: Identifying wasted renders?
* Q3: Metrics to watch?

85. **Render thrashing**

* Q1: Causes of render thrashing?
* Q2: Prevention strategies?
* Q3: Detection techniques?

86. **Large list virtualization**

* Q1: Why virtualization is needed?
* Q2: Windowing tradeoffs?
* Q3: UX considerations?

87. **Scheduling priorities**

* Q1: How React schedules updates?
* Q2: Priority lanes?
* Q3: Starvation risks?

88. **Hydration**

* Q1: What is hydration?
* Q2: Mismatch causes?
* Q3: Debugging hydration errors?

89. **Partial hydration**

* Q1: Why partial hydration?
* Q2: Performance benefits?
* Q3: Complexity tradeoffs?

90. **React in micro-frontends**

* Q1: Shared React instances?
* Q2: Isolation strategies?
* Q3: Version conflicts?

91. **Designing React APIs**

* Q1: Stable vs flexible APIs?
* Q2: Composition-first design?
* Q3: Backward compatibility?

92. **Backward compatibility**

* Q1: Breaking changes in components?
* Q2: Deprecation strategies?
* Q3: Communication with consumers?

93. **Error recovery**

* Q1: Recovering from render errors?
* Q2: UX fallback strategies?
* Q3: Logging considerations?

94. **Third-party scripts**

* Q1: Script loading strategies?
* Q2: Isolation risks?
* Q3: Performance impact?

95. **Security in React**

* Q1: XSS prevention in JSX?
* Q2: dangerouslySetInnerHTML risks?
* Q3: Trusted Types?

96. **React + CSP**

* Q1: CSP issues with inline scripts?
* Q2: Nonce handling?
* Q3: Dev vs prod differences?

97. **Memory leaks in React**

* Q1: Common leak patterns?
* Q2: Effect cleanup?
* Q3: Detection tools?

98. **Observability**

* Q1: Error boundaries + Sentry?
* Q2: Tracing user interactions?
* Q3: Performance metrics?

99. **React anti-patterns**

* Q1: Overusing memoization?
* Q2: God components?
* Q3: Premature optimization?

100. **React at scale**

* Q1: Lessons from large apps?
* Q2: Team coordination?
* Q3: Architectural guardrails?

101. **Senior-level React judgment**

* Q1: When to break “best practices”?
* Q2: Simplicity vs abstraction?
* Q3: What distinguishes staff-level React engineers?

---

✅ **React complete (100+ concepts, React 19–aware, interview-grade)**

If you want, next I can continue with:

* **Next.js (App Router, RSC, caching, streaming)**
* **HTML/CSS (accessibility-heavy, staff-level)**
* **Testing & Quality**
* **Frontend System Design (end-to-end interview style)**
