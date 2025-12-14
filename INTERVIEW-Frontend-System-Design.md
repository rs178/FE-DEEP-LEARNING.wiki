Continuing **in strict order**, same **exhaustive, senior/staff-level, wiki-ready format**.

---

# 📘 Frontend System Design (Senior / Staff Level)

## Frontend System Design

---
<!DOCTYPE html>
<html lang="en">

<body>

  <h1>Frontend System Design – Fundamentals to Advanced Concepts</h1>

  <!-- Fundamentals -->
  <h2>96. Component Design</h2>
  <ol>
    <li><div class="question">Q1: Define "Atomic Design" (Atoms, Molecules, Organisms).</div></li>
    <li><div class="question">Q2: Difference between a "Smart" (Container) and "Dumb" (Presentational) component.</div></li>
    <li><div class="question">Q3: How do you decide when to abstract a piece of UI into a reusable component?</div></li>
  </ol>

  <h2>97. State Management Architecture</h2>
  <ol>
    <li><div class="question">Q1: When to use Local State vs Global State vs Server State (React Query)?</div></li>
    <li><div class="question">Q2: What is "Prop Drilling"? List 3 ways to solve it.</div></li>
    <li><div class="question">Q3: What is a Finite State Machine (FSM)? Why is it better than boolean flags for complex UI?</div></li>
  </ol>

  <!-- Intermediate Concepts -->
  <h2>98. API Layer Design</h2>
  <ol>
    <li><div class="question">Q1: REST vs GraphQL. Discuss the "Over-fetching" and "Under-fetching" problem.</div></li>
    <li><div class="question">Q2: How do you handle API versioning on the frontend?</div></li>
    <li><div class="question">Q3: What is a BFF (Backend for Frontend) pattern? When is it required?</div></li>
  </ol>

  <h2>99. Design Systems</h2>
  <ol>
    <li><div class="question">Q1: What is the difference between a Component Library and a Design System? (Tokens, Tone of Voice, Guidelines).</div></li>
    <li><div class="question">Q2: How do you handle versioning of a design system (breaking changes)?</div></li>
    <li><div class="question">Q3: What are Design Tokens? How do they bridge design (Figma) and code?</div></li>
  </ol>

  <h2>100. Mono-repos vs. Multi-repos</h2>
  <ol>
    <li><div class="question">Q1: Pros and cons of a Monorepo (e.g., Nx, Turborepo) for frontend teams.</div></li>
    <li><div class="question">Q2: How do you manage shared dependencies in a monorepo?</div></li>
    <li><div class="question">Q3: What is the impact of monorepos on CI/CD build times?</div></li>
  </ol>

  <!-- Advanced / Senior-Level Concepts -->
  <h2>101. Micro-Frontends</h2>
  <ol>
    <li><div class="question">Q1: What problem do Micro-frontends solve? (Organizational scaling vs technical scaling).</div></li>
    <li><div class="question">Q2: Compare implementation strategies: Iframe vs Web Components vs Module Federation.</div></li>
    <li><div class="question">Q3: How do you handle shared state and routing between micro-frontends?</div></li>
  </ol>

  <h2>102. Application Shell & Offline First</h2>
  <ol>
    <li><div class="question">Q1: What is the App Shell Model?</div></li>
    <li><div class="question">Q2: How do Service Workers enable Offline capabilities (PWA)?</div></li>
    <li><div class="question">Q3: Explain "Optimistic UI". How do you handle rollbacks if the server request fails?</div></li>
  </ol>

  <h2>103. Large Scale Architecture</h2>
  <ol>
    <li><div class="question">Q1: How do you refactor a massive legacy jQuery/AngularJS app to React? (Strangler Fig Pattern).</div></li>
    <li><div class="question">Q2: How do you enforce architecture boundaries (e.g., dependency cruisers) to prevent spaghetti code?</div></li>
    <li><div class="question">Q3: Design a system for "Internationalization (i18n)" at scale. (Translation management, lazy loading locales, formatting).</div></li>
  </ol>

</body>
</html>

## Fundamentals (1–30)

1. **What is frontend system design**

   * Q1: What problems does frontend system design solve?
   * Q2: How is it different from backend design?
   * Q3: What signals seniority here?

2. **Requirements gathering**

   * Q1: Functional vs non-functional requirements?
   * Q2: Clarifying ambiguous requirements?
   * Q3: Common missed requirements?

3. **User-centric design**

   * Q1: Designing around user journeys?
   * Q2: Handling edge user flows?
   * Q3: Accessibility as a requirement?

4. **Frontend architecture overview**

   * Q1: What are typical frontend layers?
   * Q2: UI vs domain logic?
   * Q3: Separation of concerns?

5. **Monolithic frontend**

   * Q1: What is a monolithic SPA?
   * Q2: When monoliths work well?
   * Q3: Scaling limits?

6. **Single Page Applications (SPA)**

   * Q1: SPA benefits?
   * Q2: SPA drawbacks?
   * Q3: SEO implications?

7. **Multi-page applications (MPA)**

   * Q1: When MPAs are better?
   * Q2: Performance tradeoffs?
   * Q3: Developer experience?

8. **Hybrid rendering**

   * Q1: Mixing SPA and MPA?
   * Q2: Migration strategies?
   * Q3: Complexity risks?

9. **State ownership**

   * Q1: What state lives where?
   * Q2: Local vs global state?
   * Q3: Over-globalization risks?

10. **Client vs server responsibilities**

    * Q1: What belongs on client?
    * Q2: Security implications?
    * Q3: Performance tradeoffs?

11. **Data fetching strategies**

    * Q1: When to fetch data?
    * Q2: Client vs server fetching?
    * Q3: Caching implications?

12. **API design for frontend**

    * Q1: Frontend-friendly APIs?
    * Q2: Over-fetching issues?
    * Q3: Backend-for-Frontend (BFF)?

13. **Error handling**

    * Q1: Error boundaries?
    * Q2: User-facing errors?
    * Q3: Retry strategies?

14. **Loading states**

    * Q1: Skeletons vs spinners?
    * Q2: Progressive loading?
    * Q3: UX tradeoffs?

15. **Empty states**

    * Q1: Why empty states matter?
    * Q2: UX patterns?
    * Q3: Edge cases?

16. **Navigation design**

    * Q1: Routing strategies?
    * Q2: Deep linking?
    * Q3: Browser history handling?

17. **URL as state**

    * Q1: What belongs in the URL?
    * Q2: Shareability benefits?
    * Q3: Security concerns?

18. **Component boundaries**

    * Q1: How to define components?
    * Q2: Avoiding prop drilling?
    * Q3: Over-abstraction risks?

19. **Design systems**

    * Q1: Why design systems exist?
    * Q2: Adoption challenges?
    * Q3: Governance?

20. **Reusable components**

    * Q1: What makes components reusable?
    * Q2: API stability?
    * Q3: Customization patterns?

21. **Styling strategies**

    * Q1: Global vs scoped styles?
    * Q2: Theming?
    * Q3: Consistency enforcement?

22. **Feature flags**

    * Q1: Why use feature flags?
    * Q2: Runtime vs build-time flags?
    * Q3: Cleanup strategies?

23. **Internationalization (i18n)**

    * Q1: i18n architecture?
    * Q2: RTL support?
    * Q3: Performance considerations?

24. **Accessibility by design**

    * Q1: Shifting left on accessibility?
    * Q2: Design collaboration?
    * Q3: Audit readiness?

25. **Performance as a requirement**

    * Q1: Setting performance budgets?
    * Q2: Enforcing constraints?
    * Q3: Tradeoffs?

26. **Security as a requirement**

    * Q1: Frontend threat model?
    * Q2: Secure defaults?
    * Q3: Developer education?

27. **Scalability concerns**

    * Q1: Scaling codebases?
    * Q2: Scaling teams?
    * Q3: Organizational impact?

28. **Maintainability**

    * Q1: Signals of maintainable code?
    * Q2: Refactoring strategies?
    * Q3: Avoiding tech debt?

29. **Observability**

    * Q1: What to observe?
    * Q2: Frontend logging?
    * Q3: Actionable signals?

30. **Senior design mindset**

    * Q1: Tradeoff articulation?
    * Q2: Long-term thinking?
    * Q3: Decision documentation?

---

## Intermediate Concepts (31–70)

31. **Micro-frontends**

* Q1: What are micro-frontends?
* Q2: When they make sense?
* Q3: When to avoid them?

32. **Micro-frontend architectures**

* Q1: Build-time vs runtime?
* Q2: iframe vs module federation?
* Q3: Tradeoffs?

33. **Module Federation**

* Q1: How module federation works?
* Q2: Versioning issues?
* Q3: Runtime failures?

34. **Shared dependencies**

* Q1: Avoiding duplication?
* Q2: Dependency conflicts?
* Q3: Upgrade strategy?

35. **Routing in micro-frontends**

* Q1: Centralized vs distributed routing?
* Q2: Deep links?
* Q3: Navigation ownership?

36. **Design system at scale**

* Q1: Versioning components?
* Q2: Breaking changes?
* Q3: Adoption enforcement?

37. **Monorepos**

* Q1: Monorepo benefits?
* Q2: Tooling (Nx, Turborepo)?
* Q3: Scaling CI?

38. **Polyrepos**

* Q1: When polyrepos are better?
* Q2: Dependency management?
* Q3: Coordination cost?

39. **Code ownership**

* Q1: Ownership models?
* Q2: Review responsibilities?
* Q3: Reducing bottlenecks?

40. **Frontend domain modeling**

* Q1: Modeling business logic?
* Q2: UI vs domain separation?
* Q3: Avoiding anemic models?

41. **State management at scale**

* Q1: Redux vs server state?
* Q2: Normalization?
* Q3: Performance implications?

42. **Server state vs client state**

* Q1: Differentiating state types?
* Q2: Sync strategies?
* Q3: Caching?

43. **Caching layers**

* Q1: Browser vs CDN vs app cache?
* Q2: Invalidation?
* Q3: Consistency tradeoffs?

44. **Offline support**

* Q1: When offline matters?
* Q2: Data consistency?
* Q3: UX challenges?

45. **Optimistic updates**

* Q1: Why optimistic UI?
* Q2: Rollback strategies?
* Q3: Error handling?

46. **Form architecture**

* Q1: Controlled vs uncontrolled?
* Q2: Validation strategies?
* Q3: Performance issues?

47. **Complex UI workflows**

* Q1: Wizards and flows?
* Q2: State persistence?
* Q3: Failure recovery?

48. **Cross-app communication**

* Q1: Events vs shared state?
* Q2: Message buses?
* Q3: Coupling risks?

49. **Theming systems**

* Q1: CSS variables?
* Q2: Runtime theming?
* Q3: Performance cost?

50. **Feature isolation**

* Q1: Preventing blast radius?
* Q2: Error isolation?
* Q3: Progressive rollout?

51. **Progressive enhancement**

* Q1: Architecture support?
* Q2: No-JS fallbacks?
* Q3: Business impact?

52. **Graceful degradation**

* Q1: Failure modes?
* Q2: Browser support?
* Q3: UX compromise?

53. **SEO architecture**

* Q1: Rendering for crawlers?
* Q2: Metadata management?
* Q3: Tradeoffs?

54. **Authentication flows**

* Q1: OAuth flows?
* Q2: Token storage?
* Q3: Security tradeoffs?

55. **Authorization models**

* Q1: Role-based vs attribute-based?
* Q2: Frontend enforcement?
* Q3: Trust boundaries?

56. **International scaling**

* Q1: Locale routing?
* Q2: Translation loading?
* Q3: Performance impact?

57. **Data consistency**

* Q1: Stale data handling?
* Q2: Revalidation strategies?
* Q3: UX impact?

58. **Dependency injection**

* Q1: Why DI in frontend?
* Q2: Testability?
* Q3: Complexity?

59. **Configuration management**

* Q1: Environment configs?
* Q2: Runtime config?
* Q3: Secrets handling?

60. **Feature ownership**

* Q1: Team boundaries?
* Q2: Lifecycle ownership?
* Q3: Accountability?

61. **Release strategies**

* Q1: Canary releases?
* Q2: Blue/green?
* Q3: Rollback plans?

62. **Backward compatibility**

* Q1: Supporting old clients?
* Q2: API evolution?
* Q3: Cleanup policies?

63. **Deprecation strategies**

* Q1: Communicating deprecations?
* Q2: Timelines?
* Q3: Tooling?

64. **Technical decision records (TDRs)**

* Q1: Why TDRs?
* Q2: What to document?
* Q3: Long-term value?

65. **Architecture reviews**

* Q1: Review criteria?
* Q2: Avoiding bike-shedding?
* Q3: Decision ownership?

66. **Cross-team collaboration**

* Q1: Aligning with backend?
* Q2: Design partnerships?
* Q3: Conflict resolution?

67. **Frontend governance**

* Q1: Standards enforcement?
* Q2: Linting & rules?
* Q3: Autonomy vs consistency?

68. **Tech debt management**

* Q1: Identifying debt?
* Q2: Prioritization?
* Q3: Paying it down?

69. **Incident response**

* Q1: Frontend incidents?
* Q2: Rollback procedures?
* Q3: Postmortems?

70. **Senior design leadership**

* Q1: Leading design discussions?
* Q2: Mentoring?
* Q3: Org influence?

---

## Advanced / Senior-Level Concepts (71–100)

71. **Large-scale frontend architecture**

* Q1: Designing for hundreds of engineers?
* Q2: Dependency boundaries?
* Q3: Governance?

72. **Org-wide design systems**

* Q1: Centralized vs federated?
* Q2: Adoption enforcement?
* Q3: Versioning strategy?

73. **Micro-frontend governance**

* Q1: Preventing chaos?
* Q2: Shared contracts?
* Q3: Runtime safety?

74. **Runtime failure isolation**

* Q1: Error boundaries at scale?
* Q2: Kill switches?
* Q3: Blast radius reduction?

75. **Progressive delivery**

* Q1: Gradual rollouts?
* Q2: Metrics gating?
* Q3: Rollback automation?

76. **Frontend reliability engineering**

* Q1: Reliability metrics?
* Q2: Error budgets?
* Q3: SLOs?

77. **Frontend scalability limits**

* Q1: When frontend becomes bottleneck?
* Q2: Re-architecture signals?
* Q3: Cost considerations?

78. **Edge-first architectures**

* Q1: What runs at the edge?
* Q2: Latency tradeoffs?
* Q3: Debugging complexity?

79. **Distributed frontend systems**

* Q1: Consistency models?
* Q2: Coordination challenges?
* Q3: Failure handling?

80. **Frontend platform teams**

* Q1: Platform vs product teams?
* Q2: Value metrics?
* Q3: Adoption challenges?

81. **Observability by design**

* Q1: Instrumentation strategy?
* Q2: Signal-to-noise?
* Q3: Debug workflows?

82. **Cost-aware frontend design**

* Q1: CDN costs?
* Q2: Third-party costs?
* Q3: Optimization ROI?

83. **Regulated environments**

* Q1: Compliance constraints?
* Q2: Audit readiness?
* Q3: Tooling?

84. **Security-first architecture**

* Q1: Zero-trust frontend?
* Q2: Defense in depth?
* Q3: Threat modeling?

85. **Accessibility at scale**

* Q1: Preventing regressions?
* Q2: Tooling?
* Q3: Culture building?

86. **Long-term maintainability**

* Q1: Designing for 5+ years?
* Q2: Knowledge transfer?
* Q3: Bus factor?

87. **Frontend migrations**

* Q1: Incremental migrations?
* Q2: Risk mitigation?
* Q3: Success metrics?

88. **Sunsetting systems**

* Q1: Decommissioning apps?
* Q2: User migration?
* Q3: Data retention?

89. **Technical vision**

* Q1: Defining frontend vision?
* Q2: Roadmaps?
* Q3: Buy-in?

90. **Decision-making under uncertainty**

* Q1: Incomplete information?
* Q2: Reversible vs irreversible?
* Q3: Bias mitigation?

91. **Frontend KPIs**

* Q1: Choosing KPIs?
* Q2: Avoiding vanity metrics?
* Q3: Exec communication?

92. **Influence without authority**

* Q1: Driving standards?
* Q2: Stakeholder alignment?
* Q3: Conflict handling?

93. **Technical storytelling**

* Q1: Explaining complex systems?
* Q2: Interview narratives?
* Q3: Impact framing?

94. **Staff-level tradeoff articulation**

* Q1: Making tradeoffs explicit?
* Q2: Recording decisions?
* Q3: Accountability?

95. **Frontend innovation**

* Q1: Evaluating new tech?
* Q2: Adoption criteria?
* Q3: Risk management?

96. **Failure-driven design**

* Q1: Designing for failure?
* Q2: Recovery strategies?
* Q3: User trust?

97. **Mentorship at scale**

* Q1: Coaching senior engineers?
* Q2: Knowledge sharing?
* Q3: Career ladders?

98. **Org-wide frontend standards**

* Q1: Defining standards?
* Q2: Enforcement?
* Q3: Evolution?

99. **Staff interview signals**

* Q1: What interviewers look for?
* Q2: Red flags?
* Q3: Strong answers?

100. **Principal-level frontend ownership**

* Q1: Owning frontend outcomes?
* Q2: Strategic alignment?
* Q3: Long-term impact?

---

**STOP**

Continue from:
👉 **Security → Fundamentals → Concept #1**

Say **CONTINUE** to proceed.
