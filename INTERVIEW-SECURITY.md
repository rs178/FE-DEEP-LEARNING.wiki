Continuing with the next topic as requested:

---

# 🔒 Security (Frontend)

## Fundamentals (1–30)

1. **XSS (Cross-Site Scripting)**

   * Q1: What is XSS?
   * Q2: Types of XSS (Reflected, Stored, DOM-based)?
   * Q3: How to prevent XSS in React?

2. **CSRF (Cross-Site Request Forgery)**

   * Q1: How does CSRF work?
   * Q2: How to prevent CSRF?
   * Q3: When CSRF tokens are required?

3. **Content Security Policy (CSP)**

   * Q1: What is CSP?
   * Q2: How does it mitigate XSS?
   * Q3: Challenges in implementing CSP?

4. **Authentication vs Authorization**

   * Q1: Difference between authn and authz?
   * Q2: Frontend role in enforcing auth?
   * Q3: Token storage best practices?

5. **JWT (JSON Web Tokens)**

   * Q1: How does JWT work?
   * Q2: Risks of storing JWT in localStorage?
   * Q3: Refresh token strategies?

6. **OAuth2 & OpenID Connect**

   * Q1: Differences between OAuth2 flows?
   * Q2: When to use implicit vs authorization code?
   * Q3: Frontend security implications?

7. **Password storage and handling**

   * Q1: Should frontend hash passwords?
   * Q2: Safe password transmission?
   * Q3: Avoiding exposure in logs?

8. **Session management**

   * Q1: Cookie vs token-based sessions?
   * Q2: Secure cookie flags?
   * Q3: Session expiration strategies?

9. **CORS (Cross-Origin Resource Sharing)**

   * Q1: How CORS works?
   * Q2: Risks of wildcard origins?
   * Q3: Preflight requests and caching?

10. **Clickjacking**

    * Q1: What is clickjacking?
    * Q2: How to mitigate using X-Frame-Options or CSP?
    * Q3: React considerations?

11. **HTTPS & Secure transport**

    * Q1: Why HTTPS is required?
    * Q2: Mixed content risks?
    * Q3: Certificate pinning on frontend?

12. **Input validation & sanitization**

    * Q1: Difference between validation & sanitization?
    * Q2: Libraries for safe input handling?
    * Q3: Preventing HTML injection?

13. **Output encoding**

    * Q1: What is output encoding?
    * Q2: When is it needed?
    * Q3: Common pitfalls?

14. **Security headers**

    * Q1: Important HTTP headers (CSP, HSTS, X-Content-Type-Options)?
    * Q2: Frontend role in headers?
    * Q3: Browser enforcement?

15. **Third-party script risks**

    * Q1: How third-party scripts can compromise security?
    * Q2: Subresource Integrity (SRI)?
    * Q3: Runtime monitoring?

16. **DOM-based vulnerabilities**

    * Q1: How DOM XSS happens?
    * Q2: Safe DOM manipulation in React?
    * Q3: Avoiding innerHTML pitfalls?

17. **Secure local storage**

    * Q1: Risks of localStorage/sessionStorage?
    * Q2: Alternatives for sensitive data?
    * Q3: Encryption strategies?

18. **Referrer leakage**

    * Q1: What is referrer leakage?
    * Q2: How to prevent via meta/referrer-policy?
    * Q3: Cross-origin concerns?

19. **Browser APIs & security**

    * Q1: Risks of FileReader, IndexedDB?
    * Q2: Permissions API considerations?
    * Q3: Safe usage patterns?

20. **Click and pointer events security**

    * Q1: Event delegation risks?
    * Q2: Preventing malicious handlers?
    * Q3: Safe event propagation?

21. **Rate limiting & brute-force protection**

    * Q1: Frontend role in throttling?
    * Q2: User experience considerations?
    * Q3: Detecting automated attacks?

22. **Error handling & leakage**

    * Q1: How errors can leak sensitive info?
    * Q2: Sanitizing error messages?
    * Q3: Reporting errors safely?

23. **Frontend security auditing**

    * Q1: Tools for scanning JS apps?
    * Q2: Integration in CI/CD?
    * Q3: Reporting & remediation workflow?

24. **Security in SPAs**

    * Q1: SPA-specific risks?
    * Q2: Token handling?
    * Q3: Route-level protections?

25. **Dependency security**

    * Q1: NPM package risks?
    * Q2: Tools for audit (npm audit, Snyk)?
    * Q3: Upgrade policies?

26. **Event security**

    * Q1: Event origin verification?
    * Q2: PostMessage risks?
    * Q3: Secure messaging patterns?

27. **Frontend secrets management**

    * Q1: Can secrets live in frontend code?
    * Q2: Environment variable handling?
    * Q3: Runtime injection strategies?

28. **Clickjacking & UI redress**

    * Q1: UI redress attack explanation?
    * Q2: Mitigation in React apps?
    * Q3: Policy enforcement?

29. **Phishing & social engineering awareness**

    * Q1: Frontend UX risks?
    * Q2: Warning users?
    * Q3: Secure link patterns?

30. **Security mindset for senior engineers**

    * Q1: How to incorporate security in design?
    * Q2: Proactive threat modeling?
    * Q3: Balancing usability & security?

---

## Intermediate Concepts (31–70)

31. **Secure authentication flows**
32. **Token expiration & rotation**
33. **Refresh token storage**
34. **SPA logout strategies**
35. **Frontend role in multi-factor auth**
36. **OAuth2 PKCE implementation**
37. **SSO integrations & pitfalls**
38. **Session hijacking mitigation**
39. **JWT revocation strategies**
40. **Frontend security logging**
41. **Runtime CSP violations**
42. **Subresource Integrity (SRI) at scale**
43. **Trusted Types API**
44. **Service Worker security**
45. **Caching sensitive responses**
46. **Local & session storage encryption**
47. **Passwordless authentication**
48. **WebAuthn & FIDO2**
49. **OAuth scopes & minimal privileges**
50. **Frontend security testing (manual & automated)**
51. **Threat modeling for frontend**
52. **Dependency pinning & supply chain security**
53. **Content spoofing prevention**
54. **Click-jacking detection**
55. **Secure redirects & open redirect risks**
56. **CSRF mitigation in SPAs**
57. **Cookie flags (HttpOnly, Secure, SameSite)**
58. **Header CSP nonce/sha256 strategies**
59. **Sensitive data exposure in logs**
60. **Replay attacks in frontend**
61. **Frontend sandboxing (iframes)**
62. **Input validation libraries**
63. **Secure data binding**
64. **Frontend cryptography considerations**
65. **Certificate validation awareness**
66. **CSP reporting & monitoring**
67. **Security in micro-frontends**
68. **Safe third-party widget integration**
69. **Browser extension risks**
70. **Security incident response in frontend**

---

## Advanced / Senior-Level Concepts (71–100)

71. **Zero-trust frontend**
72. **Defense-in-depth strategies**
73. **Security-first architecture**
74. **End-to-end encryption considerations**
75. **Frontend SLOs & security metrics**
76. **Security champion program**
77. **Secure design patterns**
78. **Supply chain risk at scale**
79. **Continuous security reviews**
80. **Incident postmortems & learnings**
81. **Security tradeoff decision-making**
82. **Cross-team security alignment**
83. **Secure component library design**
84. **Observability of attacks**
85. **Runtime anomaly detection**
86. **Frontend threat intelligence**
87. **Frontend for regulated industries**
88. **Secure micro-frontend communication**
89. **Dependency tree audit & remediation**
90. **Secure CI/CD pipelines**
91. **Sensitive configuration management**
92. **Penetration testing in SPAs**
93. **Security in SSR frameworks**
94. **Browser API attack surface minimization**
95. **Automated security testing coverage**
96. **Security in Progressive Web Apps**
97. **Security-first feature rollout**
98. **Staff-level security decision artifacts**
99. **Frontend security mentoring**
100. **Principal-level ownership of frontend security**

---


