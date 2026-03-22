# 1. Component design patterns (Compound components, Render props vs. Hooks), Monorepos/Micro-frontends, Testing strategies.


## 🏗️ Architecture & Component Design: Scaling React Apps

As applications grow from simple sites to enterprise platforms, the focus shifts from "how to build" to "how to maintain and scale." These are the three pillars of modern React architecture.

---

### ## 1. Component Design Patterns

While **Hooks** replaced most use cases for **Render Props**, both have their place in 2026. **Compound Components** remain the gold standard for building flexible, reusable UI libraries.

| Pattern | Best For... | Example |
| :--- | :--- | :--- |
| **Hooks** | Sharing logic (state, fetch, listeners). | `useAuth`, `useWindowSize`. |
| **Compound Components** | Complex UI with shared state. | `Tabs`, `Select`, `Accordion`. |
| **Render Props** | Highly dynamic UI rendering. | `List` (passing a custom item renderer). |

### ### The Compound Component Example
Instead of a single `<Select options={...} />` with 20 props, use sub-components to give consumers full control over the layout.

```javascript
// ✅ Flexible and readable
<Select defaultValue="blue">
  <Select.Trigger />
  <Select.List>
    <Select.Option value="red">Red</Select.Option>
    <Select.Option value="blue">Blue</Select.Option>
  </Select.List>
</Select>
```

---

### ## 2. Monorepos vs. Micro-frontends

Modern enterprise apps rarely live in a single "repo." The choice between a **Monorepo** and **Micro-frontends (MFE)** depends on your team structure.

#### 📦 Monorepos (The Industry Standard)
Using tools like **Turborepo** or **Nx**, you manage multiple apps and shared packages (UI Kit, Utils, Configs) in one repository.
* **Why:** You can update a button in your `ui-library` and immediately see the impact across all 5 apps in the repo. 
* **The Benefit:** Shared TypeScript types and consistent linting across the whole company.

#### 🧩 Micro-frontends (MFE)
Splitting a massive app into completely independent deployments (e.g., the "Checkout" team and the "Product Search" team deploy separately).
* **When to use:** Only when teams are so large (>100 devs) that they are blocking each other's release cycles.
* **The Tech:** **Module Federation** (Webpack/Rspack) allows one app to "import" a component from a different URL at runtime.

---

### ## 3. Modern Testing Strategy (The "Trophy" Model)

In 2026, we have moved away from "100% Code Coverage" and toward **User-Centric Testing**.

1. **Static (TypeScript/Linting):** Catch typos and type errors while you type. (80% of bugs).
2. **Integration (React Testing Library):** The most important layer. Test that your component *behaves* correctly for a user (clicking, typing).
    * **Rule:** Don't test internal state; test what the user sees.
3. **E2E (Playwright):** Test critical "Golden Paths" (e.g., Login -> Add to Cart -> Checkout).
4. **Unit (Vitest):** Only for complex logic (math, data parsing, date manipulation).

```javascript
// ✅ Integration Test (User-centric)
test('it updates the count when clicked', async () => {
  render(<Counter />);
  const button = screen.getByRole('button', { name: /increment/i });
  await userEvent.click(button);
  expect(screen.getByText(/count is 1/i)).toBeInTheDocument();
});
```

---

### ## 🏁 Scaling Checklist
- [ ] **Components:** Am I passing too many props? → Use **Compound Components**.
- [ ] **Infrastructure:** Are we copy-pasting code between apps? → Move to a **Monorepo**.
- [ ] **Testing:** Am I testing "how it works" or "what it does"? → Focus on **RTL/Playwright**.
- [ ] **Types:** Are we using `any`? → Fix your **TypeScript** interfaces for better scalability.

**Would you like me to create a "Next.js Image Optimization" guide to help you hit those LCP (Largest Contentful Paint) targets?**

# 2. "How would you design the folder structure and architecture for a massive, multi-team React application?"

## 🏛️ Enterprise React Architecture: The "Feature-First" Blueprint

When scaling to dozens of teams and hundreds of components, the traditional `components/`, `hooks/`, and `pages/` structure collapses. In 2026, the industry standard is **Feature-Based Colocation** within a **Monorepo**.

---

### ## 1. The High-Level Monorepo Structure (Turborepo/Nx)

Instead of one giant app, split your codebase into **Apps** (deployable targets) and **Packages** (shared code).

```text
/my-enterprise-repo
  ├── apps/
  │   ├── customer-portal/       # Next.js App
  │   └── admin-dashboard/       # Next.js App
  ├── packages/
  │   ├── ui-kit/               # Shared Design System (Tailwind/Radix)
  │   ├── utils/                # Shared logic (date-fns, formatting)
  │   ├── config/               # Shared ESLint, TSConfig, Prettier
  │   └── api-client/           # Shared TanStack Query hooks/Axios
  └── package.json
```

---

### ## 2. The "Feature-First" Internal App Structure

Inside each app, organize code by **Domain/Feature** rather than by file type. This allows teams to "own" a specific folder without stepping on each other.

```text
/apps/customer-portal/src
  ├── assets/                   # Global static files
  ├── components/               # Cross-feature components (Layout, Navbar)
  ├── features/                 # THE CORE: Domain-specific logic
  │   ├── authentication/
  │   │   ├── api/              # Feature-specific hooks (useLogin)
  │   │   ├── components/       # LoginForm, SocialButtons
  │   │   ├── types/            # Auth-specific TS interfaces
  │   │   └── index.ts          # THE PUBLIC API for this feature
  │   ├── shopping-cart/
  │   └── user-profile/
  ├── hooks/                    # Truly global hooks (useLocalStorage)
  ├── providers/                # Global Context providers
  └── store/                    # Global UI state (Zustand)
```

---

### ## 3. The "Public API" Rule (index.ts)

To prevent "spaghetti code," each feature folder should have an `index.ts`. Other features can **only** import from that file. 

```javascript
// ✅ GOOD: Importing from the feature's public API
import { UserAvatar } from '@/features/user-profile';

// ❌ BAD: Reaching deep into another feature's internals
import { UserAvatar } from '@/features/user-profile/components/UserAvatar';
```
* **Why:** This allows you to refactor the internals of a feature (move files, rename components) without breaking the rest of the app, as long as the `index.ts` export stays the same.

---

### ## 4. Managing Global vs. Feature State

| State Type | Management Tool | Strategy |
| :--- | :--- | :--- |
| **Server Data** | **TanStack Query** | Keep hooks inside `features/[name]/api/`. |
| **Global UI** | **Zustand** | One store in `src/store/` for truly global flags. |
| **Feature UI** | **Local State** | Keep `useState` or `useReducer` inside the feature. |

---

### ## 5. Dependency Rules for Teams

In a massive app, you must enforce boundaries to prevent circular dependencies:
1. **Features cannot import from other Features.** If `Feature A` and `Feature B` both need a component, move that component to the global `src/components/` or a shared package.
2. **Apps cannot import from other Apps.** All shared code must live in the `packages/` directory.

---

### ## 🏁 Architectural Checklist
- [ ] **Colocation:** Are my styles, tests, and hooks inside the feature folder?
- [ ] **Barrel Files:** Does every feature have an `index.ts` entry point?
- [ ] **Monorepo:** Are we sharing our Design System as a separate package?
- [ ] **Bounded Contexts:** Can I delete a feature folder without the whole app crashing?

# 3. "What is your philosophy on testing React apps? (Unit vs. Integration vs. E2E, React Testing Library vs. Cypress/Playwright)."

## 🧪 The "Testing Trophy" Philosophy (2026)

My philosophy on testing centers on **Return on Investment (ROI)**. In a massive enterprise app, 100% code coverage is a vanity metric that often slows down development. Instead, we should prioritize **Confidence** and **Maintainability**.

---

### ## 1. The Testing Hierarchy (The Trophy Model)

Moving away from the traditional "Testing Pyramid," the **Testing Trophy** (pioneered by Kent C. Dodds) emphasizes Integration tests because they provide the best balance of speed and confidence.

| Test Type | Tooling | Focus | ROI |
| :--- | :--- | :--- | :--- |
| **Static** | TypeScript / ESLint | Type safety, syntax, linting. | **Highest** (Catches 80% of bugs). |
| **Unit** | Vitest / Jest | Isolated logic (math, helpers). | **High** for logic, **Low** for UI. |
| **Integration**| **React Testing Library** | Component behavior & interactions. | **Extreme** (The "Sweet Spot"). |
| **E2E** | **Playwright** / Cypress | Critical user "Golden Paths." | **High** for reliability, **Low** for speed. |

---

### ## 2. Integration Testing: The Gold Standard

**The Rule:** Test software the way users use it. 
Users don't care about `internalState` or `props`. They care that when they click "Submit," a message appears.

* **Tool:** **React Testing Library (RTL)**.
* **Why:** It forces you to query the DOM via accessibility markers (Roles, Labels, Text) rather than implementation details (Test IDs, Class names).
* **The Benefit:** Your tests don't break when you refactor your component's internal logic, as long as the UI remains functional.

```javascript
// ✅ GOOD: Testing user behavior
test('should add item to cart', async () => {
  render(<ProductPage />);
  const button = screen.getByRole('button', { name: /add to cart/i });
  await userEvent.click(button);
  
  expect(screen.getByText(/1 item in cart/i)).toBeInTheDocument();
});

// ❌ BAD: Testing internal state (Implementation Detail)
test('should update count state', () => {
  const { result } = renderHook(() => useCounter());
  act(() => result.current.increment());
  expect(result.current.count).toBe(1); // Fragile!
});
```

---

### ## 3. E2E: Playwright vs. Cypress

For 2026 enterprise apps, **Playwright** has largely overtaken Cypress due to its superior speed, native multi-browser support, and "Auto-wait" capabilities.

* **Strategy:** Only use E2E for the "Top 5" critical paths (e.g., Login, Checkout, Onboarding).
* **Why:** E2E tests are expensive to maintain and slow to run. If an E2E test fails, it should mean the app is truly broken for the user.

---

### ## 4. The "No-Brainer" Testing Rules

1. **Don't test Third-Party Libraries:** Don't write a test to see if a Radix UI Modal opens. Assume the library authors tested it. Test **your** logic inside the modal.
2. **Mocking APIs:** Use **MSW (Mock Service Worker)**. It mocks at the network level, allowing your React components to make "real" fetch calls without knowing they are being intercepted.
3. **Snapshot Testing:** Avoid it for UI. It creates "noise" in PRs and developers eventually just hit "update" without looking. Only use it for small, stable data structures (like error messages).

---

### ## 🏁 Testing Strategy Checklist
- [ ] **Static:** Is TypeScript strictly enforced?
- [ ] **Integration:** Do I have coverage for the core interaction of every feature?
- [ ] **E2E:** Can a user successfully finish the "Golden Path" (e.g., Checkout)?
- [ ] **Refactor-ability:** If I rename a variable inside my component, will my tests still pass?

**Would you like me to create a "Next.js Image Optimization" guide to help you hit those LCP (Largest Contentful Paint) targets?**