Continuing **exactly where we stopped**, same **exhaustive, wiki-ready, inventory style**.

---

# 📘 HTML & CSS Interview Preparation (Senior / Staff Level)

## HTML & CSS

---
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HTML & CSS Study Guide</title>
 
</head>
<body>

  <h1>HTML & CSS – Fundamentals to Advanced Concepts</h1>

  <!-- Fundamentals -->
  <h2>68. Semantic HTML</h2>
  <ol>
    <li><div class="question">Q1: Why use <code>&lt;button&gt;</code> over <code>&lt;div onClick&gt;</code>? (Keyboard focus, screen readers, implicit behaviors).</div></li>
    <li><div class="question">Q2: Difference between <code>&lt;section&gt;</code>, <code>&lt;article&gt;</code>, and <code>&lt;aside&gt;</code>.</div></li>
    <li><div class="question">Q3: How do headings (h1-h6) create the document outline? Why is skipping levels bad?</div></li>
  </ol>

  <h2>69. The Box Model</h2>
  <ol>
    <li><div class="question">Q1: Explain <code>box-sizing: border-box</code> vs <code>content-box</code>. Which is preferred for layouts and why?</div></li>
    <li><div class="question">Q2: How does Margin Collapse work? When does it happen (siblings vs parent/child)?</div></li>
    <li><div class="question">Q3: What is the difference between <code>display: none</code>, <code>visibility: hidden</code>, and <code>opacity: 0</code> regarding the render tree and accessibility?</div></li>
  </ol>

  <h2>70. Selectors & Specificity</h2>
  <ol>
    <li><div class="question">Q1: Calculate the specificity of <code>#nav .list &gt; li a:hover</code> vs <code>body #nav li a</code>.</div></li>
    <li><div class="question">Q2: What is the universal selector <code>*</code>? Does it affect performance?</div></li>
    <li><div class="question">Q3: Explain the descendant combinator (space) vs child combinator (<code>&gt;</code>).</div></li>
  </ol>

  <h2>71. Position & Layout</h2>
  <ol>
    <li><div class="question">Q1: Explain <code>position: sticky</code>. What constraints typically break it (e.g., overflow on parent)?</div></li>
    <li><div class="question">Q2: How does <code>position: absolute</code> determine its containing block?</div></li>
    <li><div class="question">Q3: What is a Float? Why do we need "clearfix"?</div></li>
  </ol>

  <!-- Intermediate Concepts -->
  <h2>72. Flexbox & Grid</h2>
  <ol>
    <li><div class="question">Q1: Difference between <code>justify-content</code> and <code>align-items</code>.</div></li>
    <li><div class="question">Q2: In CSS Grid, what is <code>minmax()</code>? How do you create a responsive grid without media queries (<code>auto-fill</code> / <code>auto-fit</code>)?</div></li>
    <li><div class="question">Q3: What is <code>flex-grow</code>, <code>flex-shrink</code>, and <code>flex-basis</code>? What does <code>flex: 1</code> expand to?</div></li>
  </ol>

  <h2>73. Responsive Design</h2>
  <ol>
    <li><div class="question">Q1: Difference between <code>em</code>, <code>rem</code>, <code>vh</code>, <code>vw</code>, and %. When to use <code>rem</code> vs <code>em</code>?</div></li>
    <li><div class="question">Q2: What is the <code>&lt;meta name="viewport"&gt;</code> tag? Why is it critical for mobile?</div></li>
    <li><div class="question">Q3: How do Media Queries work? What is "Mobile-First" syntax?</div></li>
  </ol>

  <h2>74. Stacking Contexts (Z-Index)</h2>
  <ol>
    <li><div class="question">Q1: Why does <code>z-index: 9999</code> not always work?</div></li>
    <li><div class="question">Q2: List three properties that create a new Stacking Context (besides z-index + position). (e.g., opacity, transform, filter).</div></li>
    <li><div class="question">Q3: How do stacking contexts affect the rendering order of children vs. elements outside the context?</div></li>
  </ol>

  <h2>75. Web Accessibility (a11y)</h2>
  <ol>
    <li><div class="question">Q1: What is the Accessibility Tree?</div></li>
    <li><div class="question">Q2: Explain <code>aria-label</code> vs <code>aria-labelledby</code> vs <code>aria-describedby</code>.</div></li>
    <li><div class="question">Q3: How do you hide content visually but keep it available for screen readers? (The <code>.sr-only</code> pattern).</div></li>
  </ol>

  <!-- Advanced / Senior-Level Concepts -->
  <h2>76. The Rendering Pipeline</h2>
  <ol>
    <li><div class="question">Q1: Explain the stages: Parse HTML/CSS → DOM/CSSOM → Render Tree → Layout → Paint → Composite.</div></li>
    <li><div class="question">Q2: What triggers a "Reflow" (Layout) vs a "Repaint"? Give examples of properties that trigger each.</div></li>
    <li><div class="question">Q3: Why is <code>transform</code> and <code>opacity</code> efficient for animations? (Compositor-only properties).</div></li>
  </ol>

  <h2>77. Modern CSS Features</h2>
  <ol>
    <li><div class="question">Q1: Explain CSS Variables (Custom Properties). How do they differ from SASS variables regarding scope and runtime?</div></li>
    <li><div class="question">Q2: What is <code>contain: content</code> or <code>contain: strict</code>? How does it help performance?</div></li>
    <li><div class="question">Q3: What is the <code>:has()</code> selector (Parent Selector)? Give a practical use case.</div></li>
  </ol>

  <h2>78. CSS Architecture</h2>
  <ol>
    <li><div class="question">Q1: Compare BEM (Block Element Modifier), CSS Modules, and CSS-in-JS (Styled Components).</div></li>
    <li><div class="question">Q2: What are the runtime performance costs of CSS-in-JS (generating classes vs static extraction)?</div></li>
    <li><div class="question">Q3: How do you handle "Flash of Unstyled Content" (FOUC)?</div></li>
  </ol>

  <h2>79. Advanced Layout</h2>
  <ol>
    <li><div class="question">Q1: Explain CSS Subgrid. How does it differ from nested grids?</div></li>
    <li><div class="question">Q2: What is the CSS <code>clamp()</code> function? Usage for fluid typography?</div></li>
    <li><div class="question">Q3: Explain Container Queries (<code>@container</code>). How does this shift thinking from viewport-based to component-based design?</div></li>
  </ol>

</body>
</html>

## Fundamentals (1–30)

1. **HTML semantics**

   * Q1: Why semantic HTML matters?
   * Q2: `<div>` vs semantic elements?
   * Q3: SEO & accessibility impact?

2. **Document structure**

   * Q1: Proper HTML document structure?
   * Q2: `<head>` responsibilities?
   * Q3: Common structural mistakes?

3. **Block vs inline elements**

   * Q1: Differences?
   * Q2: Layout implications?
   * Q3: Inline-block use cases?

4. **HTML forms**

   * Q1: Native form behaviors?
   * Q2: Accessibility benefits?
   * Q3: When to avoid custom forms?

5. **Form controls**

   * Q1: Input types?
   * Q2: Built-in validation?
   * Q3: Mobile UX considerations?

6. **Labels & fieldsets**

   * Q1: Why labels are critical?
   * Q2: Fieldset/legend usage?
   * Q3: Screen reader behavior?

7. **Buttons vs links**

   * Q1: Semantic differences?
   * Q2: Keyboard behavior?
   * Q3: Common misuse?

8. **Images**

   * Q1: `alt` attribute importance?
   * Q2: Decorative vs informative images?
   * Q3: Performance considerations?

9. **Media elements**

   * Q1: `<video>` and `<audio>` usage?
   * Q2: Accessibility concerns?
   * Q3: Autoplay restrictions?

10. **Tables**

    * Q1: Proper table semantics?
    * Q2: `<th>` and scope?
    * Q3: When NOT to use tables?

11. **CSS selectors**

    * Q1: Selector specificity?
    * Q2: Attribute selectors?
    * Q3: Performance implications?

12. **Cascade**

    * Q1: How CSS cascade works?
    * Q2: Importance vs specificity?
    * Q3: Debugging conflicts?

13. **Specificity**

    * Q1: Specificity rules?
    * Q2: Inline styles impact?
    * Q3: Avoiding specificity wars?

14. **Box model**

    * Q1: Content-box vs border-box?
    * Q2: Why `box-sizing` matters?
    * Q3: Layout bugs?

15. **Display property**

    * Q1: Block, inline, inline-block?
    * Q2: `display: none` vs `visibility`?
    * Q3: Accessibility impact?

16. **Positioning**

    * Q1: Static, relative, absolute, fixed?
    * Q2: Stacking context?
    * Q3: Common layout pitfalls?

17. **Z-index**

    * Q1: How stacking contexts work?
    * Q2: Why z-index “doesn’t work”?
    * Q3: Debug strategies?

18. **Overflow**

    * Q1: Overflow behaviors?
    * Q2: Scroll containers?
    * Q3: Hidden content risks?

19. **Units**

    * Q1: px vs em vs rem?
    * Q2: Viewport units?
    * Q3: Responsive tradeoffs?

20. **Colors**

    * Q1: RGB vs HEX vs HSL?
    * Q2: Accessibility contrast?
    * Q3: Dark mode considerations?

21. **Typography basics**

    * Q1: Font-family fallback?
    * Q2: Line-height best practices?
    * Q3: Readability concerns?

22. **Web fonts**

    * Q1: Font loading strategies?
    * Q2: FOIT vs FOUT?
    * Q3: Performance costs?

23. **CSS resets**

    * Q1: Why resets exist?
    * Q2: Normalize.css?
    * Q3: Tradeoffs?

24. **CSS variables**

    * Q1: Runtime vs build-time?
    * Q2: Theming use cases?
    * Q3: Browser support?

25. **Media queries**

    * Q1: Breakpoint strategies?
    * Q2: Mobile-first vs desktop-first?
    * Q3: Overuse pitfalls?

26. **Responsive images**

    * Q1: `srcset` and `sizes`?
    * Q2: Art direction?
    * Q3: Performance benefits?

27. **Accessibility basics**

    * Q1: What is accessibility?
    * Q2: Who benefits?
    * Q3: Legal implications?

28. **Keyboard navigation**

    * Q1: Tab order?
    * Q2: Focus management?
    * Q3: Common failures?

29. **Focus styles**

    * Q1: Why focus styles matter?
    * Q2: Removing outlines?
    * Q3: Custom focus indicators?

30. **ARIA basics**

    * Q1: What ARIA is?
    * Q2: When NOT to use ARIA?
    * Q3: Common misuse?

---

## Intermediate Concepts (31–70)

31. **Flexbox**

* Q1: Main vs cross axis?
* Q2: Flex-grow/shrink?
* Q3: Common bugs?

32. **Flexbox alignment**

* Q1: align-items vs align-content?
* Q2: Centering patterns?
* Q3: Overflow issues?

33. **CSS Grid**

* Q1: Grid vs Flexbox?
* Q2: Explicit vs implicit grid?
* Q3: Use cases?

34. **Grid areas**

* Q1: Named grid areas?
* Q2: Responsive layouts?
* Q3: Readability benefits?

35. **Auto layout**

* Q1: Auto-fit vs auto-fill?
* Q2: Minmax usage?
* Q3: Fluid grids?

36. **Responsive design**

* Q1: Fluid vs adaptive layouts?
* Q2: Content-driven breakpoints?
* Q3: Design pitfalls?

37. **Intrinsic sizing**

* Q1: Min-content/max-content?
* Q2: Fit-content?
* Q3: Browser differences?

38. **Aspect-ratio**

* Q1: Why aspect-ratio exists?
* Q2: Replacing padding hacks?
* Q3: Media layouts?

39. **CSS animations**

* Q1: Keyframes vs transitions?
* Q2: Performance implications?
* Q3: Accessibility concerns?

40. **Transforms**

* Q1: GPU acceleration?
* Q2: Transform vs top/left?
* Q3: Stacking contexts?

41. **Will-change**

* Q1: What it does?
* Q2: Performance misuse?
* Q3: Memory costs?

42. **CSS containment**

* Q1: What containment solves?
* Q2: Layout/style/paint containment?
* Q3: Performance benefits?

43. **Object-fit**

* Q1: Image cropping strategies?
* Q2: Accessibility implications?
* Q3: Fallbacks?

44. **Sticky positioning**

* Q1: How sticky works?
* Q2: Scroll containers?
* Q3: Common bugs?

45. **CSS architecture**

* Q1: BEM vs OOCSS vs SMACSS?
* Q2: Tradeoffs?
* Q3: Scaling concerns?

46. **CSS Modules**

* Q1: Local scoping?
* Q2: Build-time behavior?
* Q3: DX tradeoffs?

47. **CSS-in-JS**

* Q1: Runtime vs compile-time?
* Q2: Theming benefits?
* Q3: Performance costs?

48. **Styled-components**

* Q1: How styles are generated?
* Q2: SSR concerns?
* Q3: Bundle impact?

49. **Tailwind CSS**

* Q1: Utility-first philosophy?
* Q2: Scaling pros/cons?
* Q3: Readability debates?

50. **PostCSS**

* Q1: Role in build pipeline?
* Q2: Autoprefixing?
* Q3: Plugin risks?

51. **Vendor prefixes**

* Q1: When still needed?
* Q2: Autoprefixer role?
* Q3: Maintenance cost?

52. **Accessibility testing**

* Q1: Automated vs manual?
* Q2: Axe limitations?
* Q3: Screen reader testing?

53. **ARIA roles**

* Q1: Landmark roles?
* Q2: Custom widgets?
* Q3: Role misuse?

54. **ARIA states**

* Q1: aria-expanded?
* Q2: aria-live?
* Q3: Dynamic updates?

55. **Focus trapping**

* Q1: Modal focus management?
* Q2: Keyboard-only users?
* Q3: Common bugs?

56. **Color contrast**

* Q1: WCAG ratios?
* Q2: Dynamic themes?
* Q3: Tooling?

57. **Reduced motion**

* Q1: prefers-reduced-motion?
* Q2: UX implications?
* Q3: Accessibility requirements?

58. **Dark mode**

* Q1: prefers-color-scheme?
* Q2: Theming strategies?
* Q3: Contrast issues?

59. **Print styles**

* Q1: Print media queries?
* Q2: Layout adjustments?
* Q3: Use cases?

60. **CSS debugging**

* Q1: DevTools layout tools?
* Q2: Box model debugging?
* Q3: Common mistakes?

61. **Overflow scrolling**

* Q1: Scroll performance?
* Q2: Momentum scrolling?
* Q3: iOS quirks?

62. **Viewport units issues**

* Q1: Mobile viewport bugs?
* Q2: `dvh`/`svh` units?
* Q3: Safe area insets?

63. **Safe areas**

* Q1: Notch handling?
* Q2: env(safe-area-inset)?
* Q3: Device compatibility?

64. **Content visibility**

* Q1: content-visibility property?
* Q2: Rendering performance?
* Q3: SEO considerations?

65. **CSS performance**

* Q1: Selector performance?
* Q2: Layout thrashing?
* Q3: Repaint triggers?

66. **Critical CSS**

* Q1: What is critical CSS?
* Q2: Extraction strategies?
* Q3: Maintenance cost?

67. **Above-the-fold rendering**

* Q1: Identifying critical content?
* Q2: Blocking CSS?
* Q3: Performance tradeoffs?

68. **Progressive enhancement**

* Q1: Core principles?
* Q2: JS optionality?
* Q3: Accessibility gains?

69. **Graceful degradation**

* Q1: Difference vs progressive enhancement?
* Q2: Legacy browser support?
* Q3: Cost considerations?

70. **Senior-level HTML/CSS judgment**

* Q1: When to favor simplicity?
* Q2: Balancing design vs accessibility?
* Q3: Scaling CSS across teams?

---

**STOP**

Continue from:
👉 **Testing & Quality → Fundamentals → Concept #1**

When ready, I’ll proceed with:

* Testing & Quality
* Performance & Core Web Vitals
* Frontend System Design
* Security
* Tooling & Build Systems
* Monitoring & Observability

You are now past **half of a full staff-level frontend interview curriculum**.
