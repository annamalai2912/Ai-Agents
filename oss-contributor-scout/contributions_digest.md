# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-10)

---

### [desplega-ai/agent-fs #289](https://github.com/desplega-ai/agent-fs/issues/289) — fts with an invalid FTS5 pattern answers 500 Internal server error instead of a 400 validation error (⭐ 28)

* **Profile Value:** Fixing this unhandled database exception demonstrates robust backend API design, defensive programming, and the ability to map low-level database errors to clean HTTP 400 validation responses.
* **The Challenge:** When a user passes an invalid FTS5 full-text search pattern, the underlying SQLite driver throws an exception that bubbles up unhandled, resulting in a generic 500 Internal Server Error instead of a proper 400 Bad Request.
* **Technical Plan:**
  1. Identify the specific error signature or exception thrown by the SQLite driver on invalid FTS5 syntax.
  2. Create or utilize a custom `BadRequestError` application error class mapping to HTTP 400.
  3. Wrap the database query execution in the search service inside a `try/catch` block to intercept the SQLite error and throw the `BadRequestError`.
  4. Update global error-handling middleware to ensure `BadRequestError` correctly returns an HTTP 400 response with error details.
  5. Add an automated test case verifying that invalid FTS5 syntax properly returns a 400 status.
* **Ready-to-Post Claim Comment:**
```markdown
Hi maintainers! I'd love to pick this up. I plan to catch the SQLite FTS5 syntax exception in the search service layer, map it to a custom `BadRequestError`, and ensure the global error middleware translates it into a clean HTTP 400 validation response. I'll also add a test case to prevent regressions. Please assign this to me!
```

---

### [answerLoops/answerLoops #852](https://github.com/answerLoops/answerLoops/issues/852) — Rename "Automatic Deflections" to "Auto replies" in the product and docs (⭐ 31)

* **Profile Value:** High-visibility UI/UX terminology changes showcase careful attention to product language, cross-stack refactoring, and end-to-end documentation management without breaking backwards compatibility.
* **The Challenge:** Core features, UI toggle labels, notification text, modals, and markdown documentation currently refer to "Automatic Deflections" and need to be cleanly rebranded to "Auto replies" while intentionally leaving database schemas and API payload fields untouched.
* **Technical Plan:**
  1. Perform a case-insensitive global search for legacy deflection terms to audit all target files.
  2. Filter out backend schemas and API properties to strictly adhere to boundary constraints.
  3. Update user-facing frontend components (headings, toggles, modals, and notifications).
  4. Update markdown documentation files under `content/docs/`.
  5. Run component tests and perform a visual smoke test to confirm the new terminology appears correctly.
* **Ready-to-Post Claim Comment:**
```markdown
Hi maintainers! I'd like to take on this refactor. I'll carefully update all user-facing UI labels, modals, and markdown docs under `content/docs/` to "Auto replies" while strictly preserving internal API keys and database schema fields. Please assign this issue to me!
```