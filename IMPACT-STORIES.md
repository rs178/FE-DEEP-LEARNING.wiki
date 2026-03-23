# 1. PERFORMANCE

One of the most impactful performance initiatives I led was around frontend bundle optimization at scale.

We had around 2 million monthly users, and I noticed that even very small increases in bundle size were having a massive downstream effect — roughly, every 1KB increase translated to about 2GB of additional bandwidth. This became critical when we saw a sudden 5x spike in bandwidth usage, from about 0.3TB to 1.8TB, even though traffic remained flat.

I started by investigating CDN and backend metrics, comparing edge hits versus bandwidth. Since request volume was stable, I narrowed the issue down to payload size and compression. I discovered that our CDN had a misconfiguration where gzip/Brotli compression was not being applied correctly, causing uncompressed assets to be served to users. Fixing that alone brought bandwidth back down by over 80%.

After stabilizing production, I used that opportunity to drive a broader frontend performance initiative.

I led a migration from Webpack 4 to Webpack 5, which gave us better tree-shaking and persistent caching. I also audited our dependencies and found that libraries like Lodash and core-js were being imported inefficiently. We were pulling in entire modules instead of only what we needed. I refactored imports and configured Babel with useBuiltIns: 'usage' to ensure we only shipped necessary polyfills.

Additionally, I removed legacy dependencies like jQuery and broke apart a large global vendor.css into more modular, component-level styles. I also implemented code splitting for heavy features like calculators, so they were only loaded when needed instead of being part of the initial bundle.

Overall, this reduced our asset footprint significantly, improved load times — especially for users on slower networks — and lowered CDN costs. It also set up a more scalable and maintainable build pipeline going forward.

Reducing Lodash import cost is a super common optimization target—because importing it the wrong way can easily bloat your bundle by tens of KB.

Here are the key gotchas and the best ways to handle it 👇

🚫 The Big Gotcha (what NOT to do)
`import _ from 'lodash';`

or

`import { debounce, cloneDeep } from 'lodash';`

👉 Problem:
Even with named imports, many bundlers (depending on config) may still pull in the entire library, not just what you use.

✅ Best Ways to Import Lodash
1. Per-method imports (safest & simplest)
`import debounce from 'lodash/debounce';`
`import cloneDeep from 'lodash/cloneDeep';`

✔ Only includes what you import
✔ Works reliably across all bundlers
✔ No config needed

👉 This is the most foolproof approach

2. Use lodash-es (tree-shakable version)
`import { debounce, cloneDeep } from 'lodash-es';`

✔ Fully supports tree-shaking
✔ Works great with modern bundlers (Webpack, Vite, Rollup, ESBuild)

⚠️ Gotcha:

Must be using ES modules
Doesn’t work well in some older Node/CommonJS setups

***

Here’s a tight 5-line version you can deliver in interviews:

1. I led a frontend performance initiative at ~2M users where a 1KB increase translated to ~2GB extra bandwidth.
1. During a 5x spike, I debugged CDN metrics and identified a gzip/Brotli compression misconfiguration, reducing bandwidth by 80%+.
1. I then migrated from Webpack 4 to 5 to leverage better tree-shaking and caching.
1. I optimized dependencies by refactoring Lodash and core-js imports and removing jQuery and unused global CSS.
1. I also added code splitting for heavy features, significantly improving load time and reducing overall bundle size.