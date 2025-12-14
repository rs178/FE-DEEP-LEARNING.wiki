

---

# 📘 Next.js Interview Preparation (Senior / Staff Level)

## Next.js

---

<!DOCTYPE html>
<html lang="en">

<body>

  <h1>Next.js – Fundamentals to Advanced Concepts</h1>

  <!-- Fundamentals -->
  <h2>57. Rendering Strategies (Legacy & Modern)</h2>
  <ol>
    <li><div class="question">Q1: Define SSR (Server-Side Rendering), SSG (Static Site Generation), and CSR (Client-Side Rendering).</div></li>
    <li><div class="question">Q2: How does "Hydration" work? What happens if the server HTML matches the client virtual DOM vs. if it doesn't?</div></li>
    <li><div class="question">Q3: What is ISR (Incremental Static Regeneration)? How does the <code>revalidate</code> prop function?</div></li>
  </ol>

  <h2>58. Routing Systems</h2>
  <ol>
    <li><div class="question">Q1: Compare the file-system based routing of the pages directory vs. the app directory.</div></li>
    <li><div class="question">Q2: How do Dynamic Routes (<code>[id].js</code>) and Catch-all Routes (<code>[...slug].js</code>) function?</div></li>
    <li><div class="question">Q3: Explain the concept of "Shallow Routing" in Next.js. When would you use it?</div></li>
  </ol>

  <h2>59. API Routes</h2>
  <ol>
    <li><div class="question">Q1: What is a Next.js API Route? Is it a Lambda function?</div></li>
    <li><div class="question">Q2: How do you handle CORS in a Next.js API route?</div></li>
    <li><div class="question">Q3: Why should you avoid calling your own API routes from within <code>getServerSideProps</code>?</div></li>
  </ol>

  <h2>60. Image Optimization</h2>
  <ol>
    <li><div class="question">Q1: How does the <code>&lt;Image /&gt;</code> component optimize LCP (Largest Contentful Paint)?</div></li>
    <li><div class="question">Q2: What is the difference between <code>layout="fill"</code> and <code>width/height</code> props?</div></li>
    <li><div class="question">Q3: Explain how Next.js generates images on-demand. What is the role of the Image Loader?</div></li>
  </ol>

  <!-- Intermediate Concepts -->
  <h2>61. App Router & Server Components (RSC)</h2>
  <ol>
    <li><div class="question">Q1: What is a React Server Component (RSC)? How does it differ physically from a standard SSR component?</div></li>
    <li><div class="question">Q2: Can you import a Server Component into a Client Component? Can you import a Client Component into a Server Component? Why?</div></li>
    <li><div class="question">Q3: What is the "use client" directive? What specific boundary does it define?</div></li>
  </ol>

  <h2>62. Data Fetching Patterns</h2>
  <ol>
    <li><div class="question">Q1: In App Router, fetch is extended. How does automatic request deduplication work?</div></li>
    <li><div class="question">Q2: Explain "Streaming" with Suspense in Next.js. How does <code>loading.js</code> work?</div></li>
    <li><div class="question">Q3: Compare <code>generateStaticParams</code> (App Router) with <code>getStaticPaths</code> (Pages Router).</div></li>
  </ol>

  <h2>63. Middleware</h2>
  <ol>
    <li><div class="question">Q1: Where does Next.js Middleware run (Edge vs Node)? What are the runtime limitations?</div></li>
    <li><div class="question">Q2: How would you use Middleware for authentication redirects vs. rewriting paths (e.g., A/B testing)?</div></li>
    <li><div class="question">Q3: Can Middleware modify the response body?</div></li>
  </ol>

  <h2>64. Server Actions</h2>
  <ol>
    <li><div class="question">Q1: What are Server Actions? How do they eliminate the need for manual API endpoints?</div></li>
    <li><div class="question">Q2: How does Progressive Enhancement work with Server Actions (i.e., using forms without JS)?</div></li>
    <li><div class="question">Q3: How do you validate data and handle errors inside a Server Action?</div></li>
  </ol>

  <!-- Advanced / Senior-Level Concepts -->
  <h2>65. Advanced Caching (App Router)</h2>
  <ol>
    <li><div class="question">Q1: Explain the four layers of caching in Next.js: Request Memoization, Data Cache, Full Route Cache, and Router Cache.</div></li>
    <li><div class="question">Q2: How do you opt-out of caching for a specific data fetch? (<code>cache: 'no-store'</code>).</div></li>
    <li><div class="question">Q3: What is the impact of <code>cookies()</code> or <code>headers()</code> usage on static rendering? (Dynamic Rendering).</div></li>
  </ol>

  <h2>66. Architecture & Scaling</h2>
  <ol>
    <li><div class="question">Q1: How does Next.js handle "Route Handlers" (App Router) vs. API Routes?</div></li>
    <li><div class="question">Q2: Explain the complexities of multi-tenant architecture using Middleware and Rewrites (e.g., distinct domains mapping to one Next.js app).</div></li>
    <li><div class="question">Q3: How do you configure Next.js for a standalone Docker output (<code>output: 'standalone'</code>)? What does it include/exclude?</div></li>
  </ol>

  <h2>67. Edge Runtime vs. Node.js Runtime</h2>
  <ol>
    <li><div class="question">Q1: What APIs are missing in the Edge Runtime compared to standard Node.js?</div></li>
    <li><div class="question">Q2: Why is database connection pooling difficult in serverless/edge environments? How do you mitigate this?</div></li>
    <li><div class="question">Q3: What is the "Cold Start" problem, and how does Edge rendering mitigate or exacerbate it?</div></li>
  </ol>

</body>
</html>


## Fundamentals (1–25)

1. **What Next.js solves**

   * Q1: Why Next.js over CRA/Vite?
   * Q2: What problems does it abstract?
   * Q3: Tradeoffs of framework opinionation?

2. **Pages Router vs App Router**

   * Q1: Key differences?
   * Q2: Why App Router exists?
   * Q3: Migration considerations?

3. **File-based routing**

   * Q1: How routing is derived?
   * Q2: Dynamic routes?
   * Q3: Catch-all routes?

4. **Link vs anchor**

   * Q1: Why use `<Link>`?
   * Q2: Prefetching behavior?
   * Q3: Accessibility concerns?

5. **Client-side navigation**

   * Q1: How transitions work?
   * Q2: State preservation?
   * Q3: Scroll behavior?

6. **Static assets**

   * Q1: `/public` folder rules?
   * Q2: CDN implications?
   * Q3: Cache headers?

7. **Environment variables**

   * Q1: Public vs server-only envs?
   * Q2: Build-time vs runtime?
   * Q3: Security risks?

8. **Image optimization**

   * Q1: What `<Image>` does?
   * Q2: Layout shifts prevention?
   * Q3: Tradeoffs vs native `<img>`?

9. **Font optimization**

   * Q1: next/font benefits?
   * Q2: FOIT/FOUT handling?
   * Q3: Performance gains?

10. **Metadata basics**

    * Q1: How metadata is handled?
    * Q2: SEO implications?
    * Q3: Static vs dynamic metadata?

11. **CSS support**

    * Q1: CSS Modules?
    * Q2: Global CSS rules?
    * Q3: CSS-in-JS tradeoffs?

12. **Data fetching overview**

    * Q1: Where data fetching happens?
    * Q2: Server vs client fetching?
    * Q3: Caching implications?

13. **API routes (Pages Router)**

    * Q1: Use cases?
    * Q2: Limitations?
    * Q3: When NOT to use?

14. **Middleware**

    * Q1: What middleware runs on?
    * Q2: Use cases?
    * Q3: Performance cost?

15. **Redirects & rewrites**

    * Q1: Differences?
    * Q2: SEO implications?
    * Q3: Edge vs server?

16. **Custom `_app`**

    * Q1: Responsibilities?
    * Q2: Global providers?
    * Q3: Anti-patterns?

17. **Custom `_document`**

    * Q1: When to customize?
    * Q2: Server-only nature?
    * Q3: Common misuse?

18. **Layouts (intro)**

    * Q1: Why layouts?
    * Q2: Persistent UI?
    * Q3: State preservation?

19. **Error handling**

    * Q1: Built-in error pages?
    * Q2: Custom error UI?
    * Q3: Logging strategy?

20. **404 / 500 handling**

    * Q1: Custom error routes?
    * Q2: SEO concerns?
    * Q3: UX best practices?

21. **Base path**

    * Q1: When to use basePath?
    * Q2: Asset implications?
    * Q3: Routing pitfalls?

22. **Internationalization (i18n)**

    * Q1: Built-in i18n routing?
    * Q2: Locale detection?
    * Q3: SEO challenges?

23. **Static export**

    * Q1: What `next export` does?
    * Q2: Limitations?
    * Q3: Use cases?

24. **Deployment targets**

    * Q1: Vercel vs custom hosting?
    * Q2: Edge vs Node runtimes?
    * Q3: Cost tradeoffs?

25. **Next.js mental model**

    * Q1: Request lifecycle?
    * Q2: Rendering pipeline?
    * Q3: Where bugs usually appear?

---

## Intermediate Concepts (26–65)

26. **SSR (Server-Side Rendering)**

* Q1: How SSR works?
* Q2: Performance tradeoffs?
* Q3: Caching implications?

27. **SSG (Static Site Generation)**

* Q1: Build-time rendering?
* Q2: Scalability benefits?
* Q3: Data freshness issues?

28. **ISR (Incremental Static Regeneration)**

* Q1: How ISR works?
* Q2: Revalidation timing?
* Q3: Stale content risks?

29. **Data fetching methods**

* Q1: `getServerSideProps` vs `getStaticProps`?
* Q2: When each is appropriate?
* Q3: Migration path?

30. **Caching strategies**

* Q1: Full-page caching?
* Q2: Data-level caching?
* Q3: Invalidation strategies?

31. **Fetch caching (App Router)**

* Q1: Default fetch caching?
* Q2: `cache: 'no-store'`?
* Q3: Revalidation tags?

32. **Server Components (intro)**

* Q1: What are RSCs?
* Q2: Why they reduce JS?
* Q3: Constraints?

33. **Client Components**

* Q1: When client components are required?
* Q2: `"use client"` implications?
* Q3: Bundle impact?

34. **Server vs Client boundaries**

* Q1: Boundary rules?
* Q2: Data flow direction?
* Q3: Common mistakes?

35. **Streaming**

* Q1: How streaming works?
* Q2: Suspense integration?
* Q3: UX benefits?

36. **Suspense in Next.js**

* Q1: Route-level Suspense?
* Q2: Nested boundaries?
* Q3: Loading UX patterns?

37. **Error boundaries in App Router**

* Q1: `error.tsx` usage?
* Q2: Segment-level errors?
* Q3: Recovery patterns?

38. **Route groups**

* Q1: What are route groups?
* Q2: Organizational benefits?
* Q3: URL behavior?

39. **Parallel routes**

* Q1: What are parallel routes?
* Q2: Use cases?
* Q3: Complexity tradeoffs?

40. **Intercepting routes**

* Q1: What problem they solve?
* Q2: Modal routing?
* Q3: UX pitfalls?

41. **Layouts caching**

* Q1: Layout persistence?
* Q2: Cache boundaries?
* Q3: State retention?

42. **Dynamic rendering**

* Q1: What forces dynamic rendering?
* Q2: Headers/cookies usage?
* Q3: Performance cost?

43. **Edge runtime**

* Q1: What runs on the edge?
* Q2: API limitations?
* Q3: Latency benefits?

44. **Middleware limitations**

* Q1: What middleware cannot do?
* Q2: Cold starts?
* Q3: Debugging challenges?

45. **Authentication patterns**

* Q1: Auth in App Router?
* Q2: Server session handling?
* Q3: Middleware-based auth?

46. **Authorization**

* Q1: Protecting routes?
* Q2: Role-based access?
* Q3: Server enforcement?

47. **Forms & mutations**

* Q1: Server actions?
* Q2: Progressive enhancement?
* Q3: Validation strategies?

48. **Optimistic UI**

* Q1: Optimistic updates?
* Q2: Rollback handling?
* Q3: Consistency risks?

49. **SEO fundamentals**

* Q1: SSR vs SSG for SEO?
* Q2: Metadata generation?
* Q3: Crawlability?

50. **Robots & sitemaps**

* Q1: Handling robots.txt?
* Q2: Sitemap generation?
* Q3: Automation?

51. **Performance budgets**

* Q1: Measuring bundle size?
* Q2: JS vs HTML tradeoffs?
* Q3: Guardrails?

52. **Hydration issues**

* Q1: Common mismatch causes?
* Q2: Debugging strategies?
* Q3: Prevention?

53. **Partial hydration**

* Q1: What is partial hydration?
* Q2: RSC role?
* Q3: Complexity tradeoffs?

54. **Third-party scripts**

* Q1: Script loading strategies?
* Q2: `next/script` options?
* Q3: Performance impact?

55. **Analytics integration**

* Q1: Client vs server tracking?
* Q2: Privacy concerns?
* Q3: Accuracy tradeoffs?

56. **Internationalized routing**

* Q1: Locale prefixes?
* Q2: SEO duplication risks?
* Q3: Caching complexity?

57. **Monorepo support**

* Q1: Next.js in monorepos?
* Q2: Shared packages?
* Q3: Build performance?

58. **Build output analysis**

* Q1: Analyzing bundle size?
* Q2: Webpack stats?
* Q3: Optimization decisions?

59. **Custom Webpack config**

* Q1: When customization is needed?
* Q2: Risks of overriding defaults?
* Q3: Maintenance cost?

60. **Next.js upgrades**

* Q1: Breaking changes?
* Q2: Migration strategy?
* Q3: Canary testing?

61. **Feature flags**

* Q1: Server vs client flags?
* Q2: Rollout strategies?
* Q3: Cleanup debt?

62. **Observability**

* Q1: Error tracking?
* Q2: Performance tracing?
* Q3: Logging boundaries?

63. **Next.js anti-patterns**

* Q1: Overusing SSR?
* Q2: Excessive client components?
* Q3: Data fetching mistakes?

64. **Next.js at scale**

* Q1: Large app organization?
* Q2: Team boundaries?
* Q3: Guardrails?

65. **Senior-level Next.js judgment**

* Q1: Choosing rendering strategies?
* Q2: Balancing DX vs perf?
* Q3: When to break framework rules?

---


