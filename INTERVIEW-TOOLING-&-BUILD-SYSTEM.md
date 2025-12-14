Continuing with the next topic:

---

# 🛠 Tooling & Build Systems

<!DOCTYPE html>
<html lang="en">

<body>

  <h1>Tooling & Build Systems – Fundamentals to Advanced Concepts</h1>

  <!-- Fundamentals -->
  <h2>112. Bundlers (Webpack/Vite)</h2>
  <ol>
    <li><div class="question">Q1: What is the primary role of a Module Bundler?</div></li>
    <li><div class="question">Q2: Explain the difference between an asset (image, CSS) and a module (JS file) in a bundler context.</div></li>
    <li><div class="question">Q3: How does Vite leverage native ES Modules (ESM) to provide fast development server startup?</div></li>
  </ol>

  <h2>113. Transpilation & Polyfills</h2>
  <ol>
    <li><div class="question">Q1: Why is Babel or SWC needed for modern JavaScript development?</div></li>
    <li><div class="question">Q2: Difference between Transpilation and Polyfilling. Give an example of each.</div></li>
    <li><div class="question">Q3: How do you configure a bundler to only include polyfills for target browsers?</div></li>
  </ol>

  <h2>114. Package Management</h2>
  <ol>
    <li><div class="question">Q1: Compare npm, yarn, and pnpm regarding dependency structure and disk usage.</div></li>
    <li><div class="question">Q2: What is a "Lockfile" (e.g., package-lock.json)? Why is it crucial?</div></li>
    <li><div class="question">Q3: Explain dependency hell. How do npm audit or security scanners help?</div></li>
  </ol>

  <!-- Intermediate Concepts -->
  <h2>115. Webpack Internals</h2>
  <ol>
    <li><div class="question">Q1: Explain the relationship between Entry, Output, Loaders, and Plugins in Webpack.</div></li>
    <li><div class="question">Q2: How do you configure a Webpack Loader to process assets (e.g., loading an SVG as a React component)?</div></li>
    <li><div class="question">Q3: How does Webpack handle CSS processing (loaders, minification, extraction)?</div></li>
  </ol>

  <h2>116. Code Splitting & Chunking</h2>
  <ol>
    <li><div class="question">Q1: What is "Vendor Chunking"? How does it leverage browser caching?</div></li>
    <li><div class="question">Q2: Explain the concept of the "Manifest" or "Runtime" chunk in bundlers.</div></li>
    <li><div class="question">Q3: How do you achieve dynamic imports (code splitting) based on application routes?</div></li>
  </ol>

  <h2>117. CI/CD Pipelines (Frontend Focus)</h2>
  <ol>
    <li><div class="question">Q1: What is Continuous Integration (CI)? (e.g., running tests, linting, code analysis).</div></li>
    <li><div class="question">Q2: What is Continuous Deployment (CD)? (e.g., deploying to production).</div></li>
    <li><div class="question">Q3: Explain the concept of "Artifacts" in a build pipeline.</div></li>
  </ol>

  <!-- Advanced / Senior-Level Concepts -->
  <h2>118. Advanced Tooling Performance</h2>
  <ol>
    <li><div class="question">Q1: Compare the speed difference between Rust-based bundlers/transpilers (SWC, Esbuild) and Babel/Webpack.</div></li>
    <li><div class="question">Q2: What is the critical path in your build process? How would you identify bottlenecks?</div></li>
    <li><div class="question">Q3: How does source map generation impact build time?</div></li>
  </ol>

  <h2>119. Docker & Containerization</h2>
  <ol>
    <li><div class="question">Q1: Why containerize a static frontend application? (Consistent environment).</div></li>
    <li><div class="question">Q2: What is a "Multi-stage Docker Build"? How does it reduce image size for production?</div></li>
    <li><div class="question">Q3: How do you handle environment variables (secrets) in a Dockerized build pipeline?</div></li>
  </ol>

  <h2>120. Module Resolution</h2>
  <ol>
    <li><div class="question">Q1: How does Node.js resolve modules (the search path algorithm)?</div></li>
    <li><div class="question">Q2: Explain "Path Aliases" (e.g., @/components). How do you configure both TypeScript and the bundler for this?</div></li>
    <li><div class="question">Q3: What is the purpose of the exports field in package.json?</div></li>
  </ol>

</body>
</html>

## Fundamentals (1–30)

1. **Module Bundlers**

   * Q1: What is a module bundler?
   * Q2: Differences between Webpack, Rollup, and Vite?
   * Q3: When do you need a bundler?

2. **Transpilation**

   * Q1: What is transpilation?
   * Q2: Babel vs TypeScript transpilation?
   * Q3: Why transpile for older browsers?

3. **Polyfills**

   * Q1: What are polyfills?
   * Q2: How to load them conditionally?
   * Q3: Tradeoffs in bundle size vs browser support?

4. **Tree Shaking**

   * Q1: What is tree shaking?
   * Q2: How does it reduce bundle size?
   * Q3: Common pitfalls?

5. **Code Splitting**

   * Q1: What is code splitting?
   * Q2: Static vs dynamic imports?
   * Q3: Performance benefits?

6. **Caching & Hashing**

   * Q1: What is content hashing?
   * Q2: How does it help caching?
   * Q3: When to invalidate caches?

7. **Dev vs Prod builds**

   * Q1: Differences in builds?
   * Q2: Minification & optimization steps?
   * Q3: Debugging in production builds?

8. **Source Maps**

   * Q1: What are source maps?
   * Q2: How do they aid debugging?
   * Q3: Security considerations?

9. **Hot Module Replacement (HMR)**

   * Q1: What is HMR?
   * Q2: How does it work with React?
   * Q3: Limitations of HMR?

10. **Linting**

    * Q1: Why linting is important?
    * Q2: ESLint vs Prettier roles?
    * Q3: Integrating lint in CI/CD?

11. **Type Checking**

    * Q1: TypeScript vs PropTypes?
    * Q2: When to enable strict mode?
    * Q3: Build-time vs runtime checking?

12. **Package Managers**

    * Q1: NPM vs Yarn vs PNPM?
    * Q2: Lockfiles and reproducibility?
    * Q3: Workspace management?

13. **Dependency Graph**

    * Q1: What is a dependency graph?
    * Q2: How bundlers use it?
    * Q3: Risks of circular dependencies?

14. **Asset Management**

    * Q1: Handling images, fonts, and CSS?
    * Q2: File-loader vs asset modules?
    * Q3: Performance considerations?

15. **Environment Variables**

    * Q1: Frontend env vars best practices?
    * Q2: Avoiding secrets in client bundles?
    * Q3: Differentiate dev vs prod configs?

16. **Build Optimization**

    * Q1: Minification, compression, dead code elimination?
    * Q2: Impact on performance?
    * Q3: Tradeoffs in debugging?

17. **Bundle Analysis**

    * Q1: Tools to analyze bundle size?
    * Q2: Interpreting the reports?
    * Q3: Strategies to reduce bundle size?

18. **Monorepo Builds**

    * Q1: Benefits of monorepos?
    * Q2: Tooling (Nx, Lerna)?
    * Q3: Build orchestration challenges?

19. **Watch Mode**

    * Q1: Purpose of watch mode in dev?
    * Q2: Memory implications?
    * Q3: Integration with HMR?

20. **Build Pipelines**

    * Q1: Typical frontend build pipeline?
    * Q2: CI/CD integration?
    * Q3: Rollback strategies?

21. **Custom Webpack Plugins**

    * Q1: When to write a plugin?
    * Q2: Examples of common use cases?
    * Q3: Maintenance considerations?

22. **Frontend CI/CD**

    * Q1: Steps to automate build & deploy?
    * Q2: Common pitfalls in frontend pipelines?
    * Q3: Canary/blue-green deployment role?

23. **Caching strategies in build**

    * Q1: Persistent caching?
    * Q2: File-level vs module-level caching?
    * Q3: Tradeoffs?

24. **Build-time environment injection**

    * Q1: Injecting API endpoints?
    * Q2: Feature flags at build-time?
    * Q3: Risks of leaking secrets?

25. **Frontend build performance**

    * Q1: Causes of slow builds?
    * Q2: Optimizing build speed?
    * Q3: Parallelization strategies?

26. **Babel plugins & presets**

    * Q1: What are Babel plugins?
    * Q2: Differences between presets and plugins?
    * Q3: Custom plugin scenarios?

27. **Code minification & uglification**

    * Q1: Terser vs UglifyJS?
    * Q2: Caveats with ES6+ code?
    * Q3: Performance vs readability?

28. **Dev Server vs Prod Server**

    * Q1: Differences in handling static assets?
    * Q2: Middleware & proxy usage?
    * Q3: Hot reload limitations?

29. **Module formats**

    * Q1: CommonJS vs ESM vs UMD?
    * Q2: When to use each?
    * Q3: Compatibility considerations?

30. **Frontend build security**

    * Q1: Supply chain attacks in NPM?
    * Q2: Auditing dependencies?
    * Q3: Secure build pipelines?

---

## Intermediate Concepts (31–70)

31. Incremental builds
32. Differential loading
33. Dynamic imports & lazy loading
34. Preloading & prefetching assets
35. Build-time code splitting
36. Vendor vs app bundle separation
37. Environment-specific config overrides
38. Frontend feature flags
39. Module federation
40. Rollup vs Webpack tradeoffs
41. Vite build optimization
42. Hot reload in large apps
43. Babel caching
44. Source map strategies for prod
45. Build-time tree shaking edge cases
46. Handling large monorepo dependencies
47. Frontend build profiling
48. CSS extraction & optimization
49. Sass/LESS compilation
50. PostCSS & autoprefixing
51. Bundle size budgets
52. Dependency deduplication
53. Build artifact versioning
54. CI/CD pipeline caching
55. Parallel test execution in CI
56. Frontend release tagging
57. Automated rollback on failed build
58. Deployment verification
59. Build artifact signing
60. Handling private npm registries
61. Yarn Berry / PnP in CI
62. Build-time lint enforcement
63. Bundler plugin ecosystems
64. Webpack devtool options
65. Lazy hydration builds
66. ESM in modern browsers
67. Legacy browser support
68. Build-time environment validation
69. CI/CD for multiple apps
70. Canary builds & A/B testing

---

## Advanced / Senior-Level Concepts (71–100)

71. Advanced module federation
72. Runtime plugin architecture
73. Dynamic remote loading
74. Multi-bundle orchestration
75. Build-time analytics & metrics
76. Build-time code instrumentation
77. Tree shaking of side effects
78. Dead code elimination strategies
79. Frontend build security at scale
80. Dependency integrity verification
81. Secure signing of JS bundles
82. Continuous performance regression testing
83. Incremental CI/CD pipelines
84. Optimizing build memory usage
85. Parallelized builds for large repos
86. Advanced caching strategies
87. Build-time feature flag evaluation
88. Differential serving strategies
89. Rollup plugin architecture
90. Vite plugin architecture
91. Build-time SSR vs CSR bundling
92. Multi-framework build orchestration
93. Large-scale monorepo build optimization
94. Build-time i18n integration
95. Build-time CSS-in-JS extraction
96. Codegen during builds
97. Automated security scanning in CI
98. Canary build monitoring
99. Continuous bundle size monitoring
100. Staff-level build & tooling architecture ownership

---

