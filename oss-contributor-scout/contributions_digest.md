# 🚀 Open-Source Contribution Opportunities (Generated 2027-01-02)

---

### 1. [Invalid number settings in `.env` are accepted silently](https://github.com/ac12644/langgraph-starter-kit/issues/63) • ⭐ 28

* **Profile Value:** Building robust production-readiness, configuration parsing, and error-handling features into an AI agent starter kit showcases strong full-stack and backend engineering practices on your portfolio.
* **The Challenge:** The application parses environment variables directly via `process.env` without strict type validation, causing malformed strings (e.g., `RUN_TIMEOUT_MS=2m`) to fail silently or behave unpredictably.
* **Technical Plan:**
  1. Inspect `src/config/env.ts` and `create-langgraph-app/create.ts` to locate configuration loading logic.
  2. Implement a strict integer parser helper (`parseEnvInt`) that rejects invalid suffixes/formats while safely handling defaults and preserving explicit `0` overrides.
  3. Apply the parser across numeric configuration fields.
  4. Create comprehensive unit tests in `tests/config/env.test.ts` to verify valid inputs, fallback defaults, and thrown errors on malformed data.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I'd love to tackle this issue. 

  My plan is to implement a strict parsing helper in `src/config/env.ts` that validates numeric environment variables (handling edge cases like explicit `0` overrides while throwing clear startup errors on malformed strings like `2m`). I will also add comprehensive unit tests in `tests/config/env.test.ts` to prevent regressions.

  Please assign this to me when you have a moment, and I'll get a PR up shortly!
  ```

---

### 2. [Chat message field has no accessible name](https://github.com/nextcloud/spreed/issues/20397) • ⭐ 2,249

* **Profile Value:** Contributing accessibility (a11y) fixes to a massive enterprise-grade communication ecosystem like Nextcloud Talk proves your commitment to web standards and ability to navigate large production codebases.
* **The Challenge:** The main chat message input textarea lacks an accessible name (`aria-label` or associated label), preventing screen readers from identifying its purpose.
* **Technical Plan:**
  1. Locate the chat message input component (e.g., `ChatInput.vue` or equivalent single-file components under `src/components/`).
  2. Add a localization-ready `aria-label` attribute utilizing Nextcloud's translation pipeline (`t('spreed', '...')`).
  3. Verify the fix using local tests or accessibility auditing tools/Playwright selectors.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hello! I would like to pick up this accessibility issue. 

  I plan to locate the chat input component, add an appropriate localization-ready `aria-label` attribute using the Nextcloud translation pipeline, and verify the element's accessibility tree. 

  Could you please assign this issue to me? Thank you!
  ```