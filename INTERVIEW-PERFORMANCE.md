Continuing **in strict order**, same **exhaustive, staff-level, wiki-ready format**.

---

# 📘 Performance & Core Web Vitals (Senior / Staff Level)

## Performance & Core Web Vitals

---
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Performance & Core Web Vitals Study Guide</title>

</head>
<body>

  <h1>Performance & Core Web Vitals – Fundamentals to Advanced Concepts</h1>

  <!-- Fundamentals -->
  <h2>88. Core Web Vitals (CWV)</h2>
  <ol>
    <li><div class="question">Q1: Define LCP (Largest Contentful Paint). What is a "good" score?</div></li>
    <li><div class="question">Q2: Define CLS (Cumulative Layout Shift). What causes it?</div></li>
    <li><div class="question">Q3: Define INP (Interaction to Next Paint) - formerly FID. What does it measure?</div></li>
  </ol>

  <h2>89. Measuring Performance</h2>
  <ol>
    <li><div class="question">Q1: What is the Lighthouse score?</div></li>
    <li><div class="question">Q2: How do you open the "Performance" tab in DevTools and record a profile?</div></li>
    <li><div class="question">Q3: Difference between Lab Data (Lighthouse) and Field Data (RUM - Real User Monitoring).</div></li>
  </ol>

  <!-- Intermediate Concepts -->
  <h2>90. Resource Hinting</h2>
  <ol>
    <li><div class="question">Q1: Explain <code>preload</code>, <code>prefetch</code>, <code>preconnect</code>, and <code>dns-prefetch</code>.</div></li>
    <li><div class="question">Q2: When should you use preload for fonts?</div></li>
    <li><div class="question">Q3: What is Lazy Loading? How do you apply it to images and components?</div></li>
  </ol>

  <h2>91. Bundle Optimization</h2>
  <ol>
    <li><div class="question">Q1: What is Code Splitting? How does <code>import()</code> enable it?</div></li>
    <li><div class="question">Q2: What is "Tree Shaking"? What coding patterns prevent tree shaking (side effects)?</div></li>
    <li><div class="question">Q3: How do you analyze a bundle size? (Webpack Bundle Analyzer).</div></li>
  </ol>

  <h2>92. Critical Rendering Path</h2>
  <ol>
    <li><div class="question">Q1: What is "Render Blocking" CSS/JS?</div></li>
    <li><div class="question">Q2: How does inlining Critical CSS improve FCP (First Contentful Paint)?</div></li>
    <li><div class="question">Q3: Explain the <code>defer</code> vs <code>async</code> attributes on script tags.</div></li>
  </ol>

  <!-- Advanced / Senior-Level Concepts -->
  <h2>93. Advanced Runtime Performance</h2>
  <ol>
    <li><div class="question">Q1: Explain "Long Tasks" (over 50ms). How do they affect the main thread?</div></li>
    <li><div class="question">Q2: How do you use the <code>scheduler.postTask</code> API or <code>requestIdleCallback</code> to defer non-critical work?</div></li>
    <li><div class="question">Q3: What is Layout Thrashing (Synchronous Layout)? Give a code example that causes it (read-write-read-write loop).</div></li>
  </ol>

  <h2>94. Networking & Protocols</h2>
  <ol>
    <li><div class="question">Q1: How does HTTP/2 Multiplexing improve performance over HTTP/1.1?</div></li>
    <li><div class="question">Q2: What is HTTP/3 (QUIC)? How does it solve TCP Head-of-Line blocking?</div></li>
    <li><div class="question">Q3: Explain Browser Caching headers (<code>Cache-Control</code>, <code>ETag</code>, <code>Last-Modified</code>). What is <code>stale-while-revalidate</code>?</div></li>
  </ol>

  <h2>95. Image & Media Strategy</h2>
  <ol>
    <li><div class="question">Q1: Explain Next-Gen formats (WebP, AVIF).</div></li>
    <li><div class="question">Q2: What is "Adaptive Bitrate Streaming" for video?</div></li>
    <li><div class="question">Q3: How do <code>srcset</code> and <code>sizes</code> attributes work for responsive images?</div></li>
  </ol>

</body>
</html>

## Fundamentals (1–30)

1. **Why frontend performance matters**

   * Q1: How performance impacts UX and business?
   * Q2: Correlation with conversion?
   * Q3: User perception vs metrics?

2. **Web performance lifecycle**

   * Q1: Build-time vs runtime performance?
   * Q2: Lab vs field data?
   * Q3: Continuous monitoring?

3. **Core Web Vitals overview**

   * Q1: What are CWV?
   * Q2: Why Google prioritizes them?
   * Q3: CWV thresholds?

4. **Largest Contentful Paint (LCP)**

   * Q1: What LCP measures?
   * Q2: Common LCP elements?
   * Q3: Bad LCP causes?

5. **Cumulative Layout Shift (CLS)**

   * Q1: What CLS measures?
   * Q2: Real-world CLS issues?
   * Q3: CLS thresholds?

6. **Interaction to Next Paint (INP)**

   * Q1: What INP replaced?
   * Q2: Why responsiveness matters?
   * Q3: Long task causes?

7. **First Contentful Paint (FCP)**

   * Q1: FCP vs LCP?
   * Q2: Perceived speed?
   * Q3: Optimization levers?

8. **Time to Interactive (TTI)**

   * Q1: Why TTI is deprecated?
   * Q2: Modern alternatives?
   * Q3: JS cost?

9. **Total Blocking Time (TBT)**

   * Q1: What TBT measures?
   * Q2: Long tasks impact?
   * Q3: Lab-only metric?

10. **Speed Index**

    * Q1: What Speed Index measures?
    * Q2: Visual completeness?
    * Q3: Interpretation issues?

11. **Critical rendering path**

    * Q1: What blocks rendering?
    * Q2: CSS vs JS blocking?
    * Q3: Optimization priorities?

12. **Browser rendering pipeline**

    * Q1: Parse → Layout → Paint → Composite?
    * Q2: Reflow vs repaint?
    * Q3: Performance costs?

13. **Network waterfall**

    * Q1: How to read a waterfall?
    * Q2: Blocking requests?
    * Q3: Optimization clues?

14. **HTTP basics**

    * Q1: HTTP/1.1 vs HTTP/2 vs HTTP/3?
    * Q2: Head-of-line blocking?
    * Q3: Connection reuse?

15. **Resource prioritization**

    * Q1: How browsers prioritize resources?
    * Q2: Priority hints?
    * Q3: Misuse consequences?

16. **Render-blocking CSS**

    * Q1: Why CSS blocks rendering?
    * Q2: Inline vs external CSS?
    * Q3: Tradeoffs?

17. **JavaScript execution cost**

    * Q1: Parse vs compile vs execute?
    * Q2: Main-thread blocking?
    * Q3: Framework overhead?

18. **Main thread saturation**

    * Q1: What blocks the main thread?
    * Q2: Long tasks?
    * Q3: User impact?

19. **Memory usage**

    * Q1: Memory leaks?
    * Q2: Impact on performance?
    * Q3: Mobile constraints?

20. **Garbage collection**

    * Q1: How GC impacts performance?
    * Q2: Allocation patterns?
    * Q3: GC pauses?

21. **CPU vs GPU work**

    * Q1: What runs on GPU?
    * Q2: Offloading work?
    * Q3: Compositing layers?

22. **Lazy loading**

    * Q1: Images vs components?
    * Q2: Native lazy loading?
    * Q3: Over-lazy pitfalls?

23. **Code splitting**

    * Q1: Why split code?
    * Q2: Entry points?
    * Q3: Over-splitting risks?

24. **Tree shaking**

    * Q1: How tree shaking works?
    * Q2: ES modules requirement?
    * Q3: Side effects?

25. **Minification**

    * Q1: What minification does?
    * Q2: Gzip vs Brotli?
    * Q3: Diminishing returns?

26. **Compression**

    * Q1: Brotli vs gzip?
    * Q2: Server configuration?
    * Q3: CPU tradeoffs?

27. **Caching basics**

    * Q1: Browser cache behavior?
    * Q2: Cache headers?
    * Q3: Cache invalidation?

28. **Cache busting**

    * Q1: Why hashes?
    * Q2: Long-term caching?
    * Q3: CDN interaction?

29. **CDNs**

    * Q1: Why use a CDN?
    * Q2: Edge caching?
    * Q3: Tradeoffs?

30. **Senior performance mindset**

    * Q1: What to optimize first?
    * Q2: Measuring ROI?
    * Q3: Avoiding premature optimization?

---

## Intermediate Concepts (31–70)

31. **Lighthouse**

* Q1: What Lighthouse measures?
* Q2: Lab vs real users?
* Q3: Score gaming?

32. **CrUX**

* Q1: What CrUX provides?
* Q2: Data sampling?
* Q3: Limitations?

33. **RUM**

* Q1: What is RUM?
* Q2: Why RUM matters?
* Q3: Sampling strategies?

34. **Synthetic monitoring**

* Q1: Synthetic vs RUM?
* Q2: Alerting?
* Q3: False positives?

35. **Performance budgets**

* Q1: What is a performance budget?
* Q2: Enforcing budgets?
* Q3: Team adoption?

36. **Critical CSS**

* Q1: Identifying critical styles?
* Q2: Inline vs async?
* Q3: Maintenance overhead?

37. **Preload**

* Q1: preload vs prefetch?
* Q2: Misuse consequences?
* Q3: LCP impact?

38. **Prefetch**

* Q1: When to prefetch?
* Q2: Bandwidth tradeoffs?
* Q3: User intent prediction?

39. **DNS prefetch**

* Q1: When it helps?
* Q2: Overuse issues?
* Q3: Measurable gains?

40. **Resource hints**

* Q1: Types of resource hints?
* Q2: Priority interactions?
* Q3: Browser support?

41. **Image optimization**

* Q1: Responsive images?
* Q2: Modern formats?
* Q3: CDN optimization?

42. **Image formats**

* Q1: WebP vs AVIF?
* Q2: Browser support?
* Q3: Encoding cost?

43. **Font optimization**

* Q1: Subsetting fonts?
* Q2: Preload fonts?
* Q3: CLS impact?

44. **Font-display**

* Q1: auto vs swap vs optional?
* Q2: UX tradeoffs?
* Q3: CLS implications?

45. **Layout stability**

* Q1: Preventing CLS?
* Q2: Reserving space?
* Q3: Ads & embeds?

46. **Third-party scripts**

* Q1: Performance risks?
* Q2: Governance?
* Q3: Async loading?

47. **Tag managers**

* Q1: Performance cost?
* Q2: Governance model?
* Q3: Debugging issues?

48. **Long tasks**

* Q1: Identifying long tasks?
* Q2: Splitting work?
* Q3: User input delay?

49. **Idle callbacks**

* Q1: requestIdleCallback?
* Q2: When to use?
* Q3: Reliability issues?

50. **Web Workers**

* Q1: Offloading work?
* Q2: Communication cost?
* Q3: Use cases?

51. **Service Workers**

* Q1: Performance benefits?
* Q2: Caching strategies?
* Q3: Complexity cost?

52. **Prefetching data**

* Q1: Predictive fetching?
* Q2: Cache warming?
* Q3: Wasted work?

53. **Streaming**

* Q1: Streaming HTML?
* Q2: Progressive rendering?
* Q3: Server support?

54. **Hydration**

* Q1: What hydration does?
* Q2: Cost of hydration?
* Q3: Partial hydration?

55. **Islands architecture**

* Q1: What are islands?
* Q2: Performance gains?
* Q3: Complexity tradeoff?

56. **Client-side routing**

* Q1: SPA navigation cost?
* Q2: Prefetch routes?
* Q3: Perceived speed?

57. **Memory profiling**

* Q1: Heap snapshots?
* Q2: Detecting leaks?
* Q3: Retained objects?

58. **CPU profiling**

* Q1: Performance tab usage?
* Q2: Flame charts?
* Q3: Bottleneck detection?

59. **Network throttling**

* Q1: Why test slow networks?
* Q2: Mobile-first?
* Q3: Realism?

60. **Mobile performance**

* Q1: CPU constraints?
* Q2: Network variability?
* Q3: Battery impact?

61. **Rendering performance**

* Q1: Layout thrashing?
* Q2: Read/write batching?
* Q3: RAF usage?

62. **Animation performance**

* Q1: Which properties animate cheaply?
* Q2: JS vs CSS animations?
* Q3: Frame drops?

63. **Scroll performance**

* Q1: Passive listeners?
* Q2: Scroll jank causes?
* Q3: Virtualization?

64. **Virtualization**

* Q1: Windowing lists?
* Q2: Tradeoffs?
* Q3: UX considerations?

65. **Bundle analysis**

* Q1: Analyzing bundles?
* Q2: Identifying bloat?
* Q3: Actionable outcomes?

66. **Performance regressions**

* Q1: Detecting regressions?
* Q2: CI integration?
* Q3: Ownership?

67. **Feature flags**

* Q1: Performance impact?
* Q2: Cleanup strategy?
* Q3: Runtime cost?

68. **A/B testing impact**

* Q1: Performance vs experimentation?
* Q2: Measurement bias?
* Q3: Governance?

69. **Third-party governance**

* Q1: Approval processes?
* Q2: Monitoring drift?
* Q3: Kill switches?

70. **Senior performance leadership**

* Q1: Driving org-wide improvements?
* Q2: Educating teams?
* Q3: Setting standards?

---

## Advanced / Senior-Level Concepts (71–100)

71. **Performance architecture**

* Q1: Designing for performance?
* Q2: Budget enforcement?
* Q3: Org alignment?

72. **Performance SLAs**

* Q1: Defining SLAs?
* Q2: Error budgets?
* Q3: Enforcement?

73. **Edge rendering**

* Q1: What runs at the edge?
* Q2: Latency benefits?
* Q3: Limitations?

74. **Edge caching**

* Q1: Cache strategies?
* Q2: Invalidation?
* Q3: Consistency tradeoffs?

75. **Server-side streaming**

* Q1: React streaming?
* Q2: Backpressure?
* Q3: Failure handling?

76. **Partial hydration**

* Q1: What is hydrated?
* Q2: Tooling?
* Q3: Debug complexity?

77. **Progressive hydration**

* Q1: Ordering hydration?
* Q2: User priority?
* Q3: Framework support?

78. **Rendering waterfalls**

* Q1: Identifying waterfalls?
* Q2: Collapsing waterfalls?
* Q3: Server coordination?

79. **CPU-bound apps**

* Q1: Detecting CPU bottlenecks?
* Q2: Web Workers strategy?
* Q3: Algorithmic improvements?

80. **Memory-constrained devices**

* Q1: Low-end Android constraints?
* Q2: Crash avoidance?
* Q3: Testing strategies?

81. **Hydration mismatch**

* Q1: Causes?
* Q2: Detection?
* Q3: Recovery?

82. **Third-party performance contracts**

* Q1: Enforcing limits?
* Q2: Monitoring?
* Q3: Kill switches?

83. **Performance governance**

* Q1: Org-wide standards?
* Q2: Review processes?
* Q3: Cultural buy-in?

84. **Performance observability**

* Q1: Dashboards?
* Q2: Alerting thresholds?
* Q3: Noise reduction?

85. **Performance experiments**

* Q1: Measuring improvements?
* Q2: Statistical significance?
* Q3: Rollback plans?

86. **Browser internals**

* Q1: Event loop interaction?
* Q2: Rendering internals?
* Q3: Scheduling?

87. **Spec-driven optimization**

* Q1: Using web standards?
* Q2: Anticipating browser changes?
* Q3: Risk management?

88. **Long-term performance debt**

* Q1: How it accumulates?
* Q2: Paying it down?
* Q3: Tracking?

89. **Performance during incidents**

* Q1: Graceful degradation?
* Q2: Feature shedding?
* Q3: User communication?

90. **Performance reviews**

* Q1: Performance PR reviews?
* Q2: Guardrails?
* Q3: Coaching?

91. **Framework upgrades**

* Q1: Performance regression risk?
* Q2: Measurement strategy?
* Q3: Rollout plan?

92. **Real-user prioritization**

* Q1: Segmenting users?
* Q2: Low-end focus?
* Q3: Business alignment?

93. **Performance-driven design**

* Q1: Design constraints?
* Q2: Design collaboration?
* Q3: Tradeoffs?

94. **Global performance**

* Q1: Geo latency?
* Q2: CDN strategy?
* Q3: Regional tradeoffs?

95. **Performance KPIs**

* Q1: Choosing KPIs?
* Q2: Avoiding vanity metrics?
* Q3: Executive reporting?

96. **Performance as culture**

* Q1: Evangelizing performance?
* Q2: Training?
* Q3: Accountability?

97. **Frontend SLOs**

* Q1: Defining SLOs?
* Q2: Error budgets?
* Q3: Enforcement?

98. **Future performance trends**

* Q1: Emerging browser features?
* Q2: Framework evolution?
* Q3: Staying current?

99. **Performance leadership signals**

* Q1: What interviewers look for?
* Q2: War stories?
* Q3: Impact measurement?

100. **Staff-level performance ownership**

* Q1: Owning performance outcomes?
* Q2: Cross-team influence?
* Q3: Strategic prioritization?

---
