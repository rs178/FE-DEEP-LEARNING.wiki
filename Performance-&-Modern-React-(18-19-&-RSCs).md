# 1."Explain React Server Components (RSCs). How do they differ from traditional Server-Side Rendering (SSR)?"
# 🚀 React Server Components (RSC) vs. Traditional SSR

React Server Components are a paradigm shift in how we build web apps. They allow you to run your components **only** on the server, significantly reducing the JavaScript bundle sent to the client.

---

### 1. The Traditional Way: Server-Side Rendering (SSR)
In traditional SSR (like classic Next.js `pages` directory), the server generates an HTML string and sends it to the browser.

* **How it works:** The Server generates HTML -> Client downloads HTML -> Client downloads **all** the JavaScript for those components -> Client "Hydrates" (makes it interactive).
* **The Problem:** Even if a component is just displaying static text from a database, the user still has to download the JavaScript code for that component.
* **The Result:** "Hydration" is expensive and can make the page feel sluggish while the JS loads.

---

### 2. The New Way: Server Components (RSC)
Server Components never ship their JavaScript to the client. They stay on the server.

* **How it works:** The Server runs the component -> It fetches data directly (SQL/APIs) -> It sends a "description" of the UI to the client.
* **The Magic:** The client gets the rendered UI, but **zero** JavaScript for that component.
* **The Result:** Smaller bundles, faster page loads, and no "Hydration" needed for server-only parts.

---

### 3. Key Differences: SSR vs. RSC

| Feature | Traditional SSR | Server Components (RSC) |
| :--- | :--- | :--- |
| **JS Bundle** | Includes JS for every component. | **Zero** JS for Server Components. |
| **Data Fetching** | Usually via `getServerSideProps`. | Use `async/await` directly in the component. |
| **Interactivity** | Always interactive (after hydration).| **Not interactive** (No `useState`, `useEffect`). |
| **Re-rendering** | Re-renders the whole page. | Can "refetch" just the server part without losing client state. |

---

### 4. 🛠️ How to use them together (The "Client Boundary")
In a modern app (like Next.js App Router), you use a mix of both. You mark interactive parts with `"use client"`.

```javascript
// ✅ SERVER COMPONENT (Default)
// Runs only on the server. No JS sent to client.
async function UserList() {
  const users = await db.users.findMany(); // Direct DB access!
  
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>
          {user.name} 
          <FollowButton id={user.id} /> {/* Client component inside! */}
        </li>
      ))}
    </ul>
  );
}

// ---------------------------------------------------------

// ✅ CLIENT COMPONENT
"use client"; // Required for interactivity
import { useState } from 'react';

function FollowButton({ id }) {
  const [followed, setFollowed] = useState(false);
  return (
    <button onClick={() => setFollowed(!followed)}>
      {followed ? 'Unfollow' : 'Follow'}
    </button>
  );
}

```
### 🏁 When to use which?
1. Use Server Components (Default) for: Fetching data, static layouts, headers/footers, SEO-heavy content.

1. Use Client Components ("use client") for: Forms, Buttons with onClick, Search bars with useState, anything that needs a useEffect.