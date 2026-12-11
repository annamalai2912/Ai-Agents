# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-11)

---

### 1. [NVIDIA/cudaq-pulse#896](https://github.com/NVIDIA/cudaq-pulse/issues/896) — Add an Example to classical.random_index (⭐ 24)

- **Profile Value:** Contributing documentation and tests to an official NVIDIA repository in quantum computing (MLIR-backed pulse control) demonstrates your ability to work within advanced, specialized technical stacks.
- **The Challenge:** The `classical.random_index` function lacks a standard, runnable code example in its docstring and needs a corresponding regression unit test to verify bounds and return types.
- **Technical Plan:**
  1. Locate `random_index` in `cudaq_pulse/classical/frontend.py`.
  2. Review adjacent functions to match the established docstring style (adding an `Examples:` block).
  3. Draft the docstring example demonstrating usage within a classical pulse-level context.
  4. Implement a regression unit test in `tests/classical/test_frontend.py` to validate return type and bounds.
  5. Run tests via `pytest tests/classical/test_frontend.py -k "random_index"` and verify doctests.

- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I'd love to tackle this issue. 

  My plan is to add a clear, runnable docstring example to `classical.random_index` matching the repository's convention and add a corresponding unit test in `tests/classical/test_frontend.py` to ensure proper bounds and return type verification. 

  Could you please assign this to me? Thanks!
  ```

---

### 2. [onlyreadai/onlyread#83](https://github.com/onlyreadai/onlyread/issues/83) — Settings: add a keyboard shortcut link to skip the sidebar (⭐ 104)

- **Profile Value:** Implementing web accessibility (a11y) improvements and keyboard focus management in a TypeScript browser extension showcases professional frontend engineering and attention to real-world user needs.
- **The Challenge:** Keyboard-only and screen-reader users lack a quick mechanism to bypass repetitive sidebar navigation on the options page. We need to add an accessible skip link and update E2E tests.
- **Technical Plan:**
  1. Update `extension/options.html` to include a visually hidden skip link as the first focusable element in the `<body>` pointing to `#main-content`.
  2. Ensure the main content landmark wrapper has `id="main-content"`.
  3. Verify focus behavior when the skip link is activated.
  4. Update `e2e/phase4.spec.ts` with a Playwright test verifying tab order and focus-shifting to `#main-content`.
  5. Run validation via `npm run test:e2e -- e2e/phase4.spec.ts`.

- **Ready-to-Post Claim Comment:**
  ```markdown
  Hello! I would like to pick up this issue. 

  My proposed approach is to add a focus-accessible skip link to `extension/options.html` pointing to the main content container, and update `e2e/phase4.spec.ts` with a Playwright test to verify keyboard tab order and correct focus management. 

  Please let me know if this sounds good and assign me to the issue. Thank you!
  ```

---

### 3. [chadsr/opencode-plugin-limit-retry#7](https://github.com/chadsr/opencode-plugin-limit-retry/issues/7) — feature: Handle misclassified 400 limit errors (⭐ 1)

- **Profile Value:** Solving algorithmic/logic edge cases in rate-limit retry handlers showcases robust error-handling capabilities and practical problem-solving for LLM developer tooling.
- **The Challenge:** Some API providers return rate-limit errors inside HTTP `400 Bad Request` responses rather than `429 Too Many Requests`. The plugin currently bypasses these, failing to retry. We need to parse error bodies for rate-limit keywords when a `400` status is received.
- **Technical Plan:**
  1. Locate the request interceptor / error handling logic in `src/index.ts`.
  2. Implement an error classification helper (`isRateLimitError`) that checks for status `429`, or status `400` where the error body contains rate-limit signatures (e.g., "rate limit", "quota", "exceeded").
  3. Integrate the helper into the retry/backoff decision tree.
  4. Add unit test scenarios in `src/index.test.ts` covering standard 429s, clean 400s (no retry), and misclassified 400 rate limits (trigger retry).
  5. Run tests via `npm test`.

- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi! I'd like to contribute a fix for this. 

  I plan to update the error interception logic in `src/index.ts` to inspect HTTP 400 response bodies for rate-limit and quota keywords, treating them as retryable errors alongside standard 429 responses. I will also add comprehensive unit test coverage in `src/index.test.ts` to prevent regressions.

  Could you please assign this issue to me? Thanks!
  ```