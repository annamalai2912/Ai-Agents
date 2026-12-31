# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-31)

---

### 1. [`zabuton-app/meguri` — Issue #1041](https://github.com/zabuton-app/meguri/issues/1041) (19 ⭐)

- **Profile Value:** Contributing to a modern, local-first TypeScript/React application demonstrates strong frontend engineering fundamentals and attention to UI text rendering edge cases.
- **The Challenge:** Workspace initials calculations currently split UTF-16 surrogate pairs when encountering multi-byte characters like emojis, causing visual mojibake.
- **Technical Plan:**
  1. Inspect `src/lib/initials.ts` to locate string slicing/splitting logic.
  2. Replace naive string parsing with JavaScript's native `Intl.Segmenter` API configured with `granularity: 'grapheme'`.
  3. Extract initials safely so emojis remain as single atomic grapheme clusters.
  4. Add unit tests in `src/lib/__tests__/initials.test.ts` to verify correct emoji rendering.
  5. Run `npm test` to validate the fix.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I'd love to tackle this issue. I plan to use `Intl.Segmenter` with `granularity: 'grapheme'` in `src/lib/initials.ts` to ensure multi-byte emojis remain intact as atomic clusters during initials generation, and add test coverage in `src/lib/__tests__/initials.test.ts`. Please assign this to me if you're open to this approach!
  ```

---

### 2. [`shoaibyazdani/leo-agent` — Issue #556](https://github.com/shoaibyazdani/leo-agent/issues/556) (6 ⭐)

- **Profile Value:** Working on an AI agent platform showcases familiarity with modern LLM tooling, configuration management, and robust credential rotation workflows.
- **The Challenge:** Key rotation silently fails or corrupts the `.env` file when duplicate entries exist for the target configuration key.
- **Technical Plan:**
  1. Locate the configuration environment file parser and modification utility.
  2. Refactor the line-by-line file update logic to safely handle duplicate keys (updating or cleaning up duplicates while preserving comments and formatting).
  3. Ensure file permissions and modes (e.g., `0600`) are strictly preserved during atomic writes.
  4. Write a unit test simulating a `.env` file with duplicate keys and verify correct rotation behavior.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hello! I would like to work on fixing this key rotation bug. My plan is to refactor the `.env` file parser/updater logic to safely handle duplicate keys without corrupting file structure or leaving stale values, while preserving file permissions and adding a regression test. Could you please assign this issue to me?
  ```

---

### 3. [`necoz-oss/is-kit` — Issue #692](https://github.com/necoz-oss/is-kit/issues/692) (372 ⭐)

- **Profile Value:** Contributing to a well-starred, zero-dependency TypeScript type-guard toolkit signals high proficiency in strict static typing and core library reliability.
- **The Challenge:** `discriminatedUnionWithFallback` needs its test suite hardened to verify that custom factory or validator exceptions are propagated unchanged rather than being swallowed or miscategorized.
- **Technical Plan:**
  1. Examine `discriminatedUnionWithFallback` implementation in `src/` to review error handling and catch blocks.
  2. Ensure standard `Error` instances and non-Error thrown values (like strings or custom objects) are explicitly rethrown without altering their identity or stack traces.
  3. Add comprehensive test cases in the test suite covering both `Error` instances and non-Error thrown values.
  4. Run `npm test` to confirm all tests pass successfully.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I'd love to contribute by hardening the test suite for `discriminatedUnionWithFallback`. I will add tests verifying that both standard `Error` instances and non-Error thrown values from factory functions are propagated unchanged. Please assign this to me if this sounds good!
  ```