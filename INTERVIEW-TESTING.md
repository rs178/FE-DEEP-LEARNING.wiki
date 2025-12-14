Continuing **exactly in order**, same **exhaustive, wiki-ready, inventory style**.

---

# 📘 Testing & Quality Interview Preparation (Senior / Staff Level)

## Testing & Quality

---
<!DOCTYPE html>
<html lang="en">

<body>

  <h1>Testing & Quality – Fundamentals to Advanced Concepts</h1>

  <!-- Fundamentals -->
  <h2>80. Testing Pyramid</h2>
  <ol>
    <li><div class="question">Q1: Define Unit, Integration, and End-to-End (E2E) tests. What is the tradeoff between cost/speed and confidence?</div></li>
    <li><div class="question">Q2: What is an "Assertion"?</div></li>
    <li><div class="question">Q3: Why should tests be independent and deterministic?</div></li>
  </ol>

  <h2>81. Jest / Vitest Basics</h2>
  <ol>
    <li><div class="question">Q1: Explain <code>describe</code>, <code>it</code>, <code>beforeEach</code>, <code>afterAll</code>.</div></li>
    <li><div class="question">Q2: How do you mock a function? (<code>jest.fn()</code>).</div></li>
    <li><div class="question">Q3: What is Snapshot Testing? When is it useful and when is it dangerous?</div></li>
  </ol>

  <!-- Intermediate Concepts -->
  <h2>82. React Testing Library (RTL)</h2>
  <ol>
    <li><div class="question">Q1: Why does RTL encourage testing by "accessible roles" (e.g., <code>getByRole</code>) rather than implementation details (e.g., class names)?</div></li>
    <li><div class="question">Q2: Difference between <code>getBy...</code>, <code>queryBy...</code>, and <code>findBy...</code> queries.</div></li>
    <li><div class="question">Q3: How do you test a user interaction (click/type)? (<code>user-event</code> vs <code>fireEvent</code>).</div></li>
  </ol>

  <h2>83. Mocking Strategies</h2>
  <ol>
    <li><div class="question">Q1: How do you mock a module that is imported by the component you are testing?</div></li>
    <li><div class="question">Q2: What is MSW (Mock Service Worker)? How does it differ from mocking fetch globally?</div></li>
    <li><div class="question">Q3: How do you handle date/time in tests to avoid flakiness?</div></li>
  </ol>

  <h2>84. TDD (Test Driven Development)</h2>
  <ol>
    <li><div class="question">Q1: Explain the "Red-Green-Refactor" cycle.</div></li>
    <li><div class="question">Q2: What are the benefits of writing the test before the code?</div></li>
    <li><div class="question">Q3: What is "Code Coverage"? Is 100% coverage a good goal? Why or why not?</div></li>
  </ol>

  <!-- Advanced / Senior-Level Concepts -->
  <h2>85. E2E Testing (Playwright/Cypress)</h2>
  <ol>
    <li><div class="question">Q1: How does Cypress/Playwright handle "flakiness" due to network latency or animations? (Automatic waiting).</div></li>
    <li><div class="question">Q2: Should you mock the backend in E2E tests or run against a real staging environment? Discuss tradeoffs.</div></li>
    <li><div class="question">Q3: How do you handle authentication in E2E tests without logging in through the UI every time?</div></li>
  </ol>

  <h2>86. Visual Regression Testing</h2>
  <ol>
    <li><div class="question">Q1: What is Visual Regression Testing (e.g., Percy, Chromatic)?</div></li>
    <li><div class="question">Q2: How do you handle dynamic content (dates, random IDs) in visual tests?</div></li>
    <li><div class="question">Q3: What is the difference between pixel-match testing and DOM-snapshot testing?</div></li>
  </ol>

  <h2>87. Static Analysis & Quality Gates</h2>
  <ol>
    <li><div class="question">Q1: Difference between ESLint (code quality) and Prettier (formatting).</div></li>
    <li><div class="question">Q2: How do you enforce quality gates in a CI/CD pipeline? (Husky hooks, blocking merges).</div></li>
    <li><div class="question">Q3: What is "Mutation Testing"?</div></li>
  </ol>

</body>
</html>

## Fundamentals (1–30)

1. **Why testing matters**

   * Q1: What problems does testing solve?
   * Q2: Cost of bugs in production?
   * Q3: Testing vs confidence?

2. **Testing pyramid**

   * Q1: What is the testing pyramid?
   * Q2: Why more unit than E2E?
   * Q3: When the pyramid breaks?

3. **Unit testing**

   * Q1: What is a unit test?
   * Q2: What should be mocked?
   * Q3: Common mistakes?

4. **Integration testing**

   * Q1: What is integration testing?
   * Q2: Unit vs integration?
   * Q3: When integration is preferred?

5. **End-to-end testing**

   * Q1: What E2E validates?
   * Q2: Cost vs value?
   * Q3: Flakiness risks?

6. **Test granularity**

   * Q1: How small is too small?
   * Q2: Overlapping tests?
   * Q3: Maintenance concerns?

7. **Behavior vs implementation**

   * Q1: Why test behavior?
   * Q2: What is implementation testing?
   * Q3: Fragility risks?

8. **Deterministic tests**

   * Q1: What makes a test deterministic?
   * Q2: Sources of randomness?
   * Q3: Fixing flaky tests?

9. **Assertions**

   * Q1: Good assertion qualities?
   * Q2: Over-asserting?
   * Q3: Readability concerns?

10. **Test naming**

    * Q1: What makes a good test name?
    * Q2: Given/When/Then?
    * Q3: Naming anti-patterns?

11. **Test isolation**

    * Q1: Why isolation matters?
    * Q2: Shared state risks?
    * Q3: Reset strategies?

12. **Mocking basics**

    * Q1: What should be mocked?
    * Q2: Over-mocking?
    * Q3: When mocks lie?

13. **Stubbing vs mocking**

    * Q1: Differences?
    * Q2: Use cases?
    * Q3: Common confusion?

14. **Spies**

    * Q1: When to spy?
    * Q2: Assertion scope?
    * Q3: Spy abuse?

15. **Snapshot testing**

    * Q1: What snapshots test?
    * Q2: Why they rot?
    * Q3: Proper usage?

16. **Test data**

    * Q1: Fixtures vs factories?
    * Q2: Hardcoded data risks?
    * Q3: Realism tradeoffs?

17. **Test environments**

    * Q1: Node vs jsdom?
    * Q2: Browser differences?
    * Q3: Consistency issues?

18. **Testing async code**

    * Q1: Awaiting async behavior?
    * Q2: Timing issues?
    * Q3: Race conditions?

19. **Timeouts**

    * Q1: When timeouts hide bugs?
    * Q2: Proper async handling?
    * Q3: Performance impact?

20. **Coverage**

    * Q1: What coverage means?
    * Q2: Line vs branch coverage?
    * Q3: Coverage pitfalls?

21. **False confidence**

    * Q1: How tests give false confidence?
    * Q2: Missing edge cases?
    * Q3: Blind spots?

22. **Manual testing**

    * Q1: When manual testing is needed?
    * Q2: Complementing automation?
    * Q3: Exploratory testing?

23. **Regression testing**

    * Q1: What is regression?
    * Q2: Preventing regressions?
    * Q3: Test prioritization?

24. **Smoke tests**

    * Q1: Purpose of smoke tests?
    * Q2: What to include?
    * Q3: CI placement?

25. **Test ownership**

    * Q1: Who owns tests?
    * Q2: Shared responsibility?
    * Q3: Accountability?

26. **Testing philosophy**

    * Q1: What is your testing philosophy?
    * Q2: Speed vs confidence?
    * Q3: Team alignment?

27. **Testing ROI**

    * Q1: Measuring test value?
    * Q2: When to delete tests?
    * Q3: Maintenance cost?

28. **Testing legacy code**

    * Q1: Where to start?
    * Q2: Characterization tests?
    * Q3: Refactor safety?

29. **Testing edge cases**

    * Q1: How to identify edge cases?
    * Q2: Boundary conditions?
    * Q3: Failure modes?

30. **Senior testing mindset**

    * Q1: What seniors optimize for?
    * Q2: Preventing brittle suites?
    * Q3: Coaching teams?

---

## Intermediate Concepts (31–70)

31. **Jest architecture**

* Q1: How Jest runs tests?
* Q2: Parallelization?
* Q3: Watch mode behavior?

32. **Test lifecycle hooks**

* Q1: beforeEach vs beforeAll?
* Q2: Cleanup responsibilities?
* Q3: Hidden dependencies?

33. **Mock modules**

* Q1: jest.mock behavior?
* Q2: Hoisting pitfalls?
* Q3: Partial mocks?

34. **Mock reset vs clear**

* Q1: resetAllMocks vs clearAllMocks?
* Q2: Test isolation?
* Q3: Unexpected side effects?

35. **Fake timers**

* Q1: When to use fake timers?
* Q2: Pitfalls with async code?
* Q3: Modern vs legacy timers?

36. **Testing React components**

* Q1: Rendering strategies?
* Q2: Shallow vs full render?
* Q3: Preferred patterns?

37. **React Testing Library**

* Q1: Queries priority?
* Q2: Why avoid test IDs?
* Q3: User-centric testing?

38. **User events**

* Q1: userEvent vs fireEvent?
* Q2: Async behavior?
* Q3: Realism tradeoffs?

39. **Testing hooks**

* Q1: Testing custom hooks?
* Q2: Wrapper patterns?
* Q3: Hook isolation?

40. **Testing context**

* Q1: Providing context in tests?
* Q2: Mocking providers?
* Q3: Over-mocking risks?

41. **Testing forms**

* Q1: Validation testing?
* Q2: Accessibility assertions?
* Q3: Async submission?

42. **Testing API calls**

* Q1: Mocking fetch?
* Q2: MSW advantages?
* Q3: Contract confidence?

43. **Mock Service Worker (MSW)**

* Q1: How MSW works?
* Q2: Browser vs Node?
* Q3: Realism benefits?

44. **Contract testing**

* Q1: What is contract testing?
* Q2: Frontend benefits?
* Q3: API drift prevention?

45. **Visual regression testing**

* Q1: What it catches?
* Q2: Flakiness causes?
* Q3: Tooling options?

46. **Playwright basics**

* Q1: Why Playwright?
* Q2: Browser support?
* Q3: Auto-waiting?

47. **Cypress vs Playwright**

* Q1: Architectural differences?
* Q2: CI reliability?
* Q3: Tradeoffs?

48. **E2E test design**

* Q1: What flows to test?
* Q2: Avoiding duplication?
* Q3: Speed concerns?

49. **Test data seeding**

* Q1: Stable test data?
* Q2: Environment resets?
* Q3: CI implications?

50. **Authentication in tests**

* Q1: Login shortcuts?
* Q2: Security tradeoffs?
* Q3: Test speed?

51. **Parallel test execution**

* Q1: Benefits?
* Q2: Shared state risks?
* Q3: CI tuning?

52. **Flaky tests**

* Q1: Common causes?
* Q2: Detection strategies?
* Q3: Ownership?

53. **Test retries**

* Q1: When retries hide bugs?
* Q2: Legitimate retry cases?
* Q3: Policy decisions?

54. **CI test failures**

* Q1: Debugging CI-only failures?
* Q2: Environment parity?
* Q3: Logging strategies?

55. **Test performance**

* Q1: Measuring slow tests?
* Q2: Optimizing runtime?
* Q3: Test splitting?

56. **Mutation testing**

* Q1: What mutation testing proves?
* Q2: Cost vs value?
* Q3: Adoption challenges?

57. **Accessibility testing**

* Q1: Automated a11y tests?
* Q2: Axe limitations?
* Q3: Manual audits?

58. **Security testing**

* Q1: Frontend security tests?
* Q2: XSS detection?
* Q3: Tooling?

59. **Cross-browser testing**

* Q1: Why it matters?
* Q2: Tooling?
* Q3: Scope decisions?

60. **Mobile testing**

* Q1: Viewport testing?
* Q2: Touch interactions?
* Q3: Device emulation limits?

61. **Snapshot maintenance**

* Q1: When to update snapshots?
* Q2: Review discipline?
* Q3: Deleting snapshots?

62. **Refactoring tests**

* Q1: When tests block refactors?
* Q2: Decoupling strategies?
* Q3: Signals of bad tests?

63. **Test debt**

* Q1: What is test debt?
* Q2: How it accumulates?
* Q3: Paying it down?

64. **Testing in monorepos**

* Q1: Shared configs?
* Q2: Test boundaries?
* Q3: CI scaling?

65. **Ownership & accountability**

* Q1: Who fixes broken tests?
* Q2: Rotating ownership?
* Q3: Cultural impact?

66. **TDD**

* Q1: What TDD really is?
* Q2: Benefits beyond tests?
* Q3: When TDD fails?

67. **BDD**

* Q1: BDD vs TDD?
* Q2: Business language benefits?
* Q3: Tooling complexity?

68. **Testing documentation**

* Q1: Tests as documentation?
* Q2: Readability?
* Q3: Onboarding value?

69. **Quality gates**

* Q1: Blocking merges on tests?
* Q2: Coverage thresholds?
* Q3: Developer friction?

70. **Senior-level testing judgment**

* Q1: What to test vs skip?
* Q2: Speed vs confidence tradeoffs?
* Q3: Leading quality culture?

---

