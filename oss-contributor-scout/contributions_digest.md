# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-29)

- ### [Nested block comments in Swift and Dart end too early](https://github.com/tisankanj/slop-check/issues/618) (`tisankanj/slop-check` • 8 ⭐)
- **Profile Value:** Demonstrates strong low-level text processing and language mechanics skills by fixing AST-like comment-parsing bugs in a modern AI code linter.
- **The Challenge:** Languages like Swift and Dart support nested block comments, but current regex/flat scanners treat the first closing token (`*/`) as the end of the entire block, causing syntax errors.
- **Technical Plan:**
  1. Inspect `src/comments.js` and verify `.swift` and `.dart` are in `NESTED_COMMENT_EXTENSIONS`.
  2. Refactor the flat comment-stripping parser into a stateful token scanner tracking a depth counter (`depth++` on `/*`, `depth--` on `*/`).
  3. Ensure comment tokens inside string literals or line comments are ignored by the state machine.
  4. Add multi-level nested comment test cases and run the test suite to verify correct parsing.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi @tisankanj, I'd love to tackle this issue. I plan to refactor the comment parsing logic in `src/comments.js` to use a stateful depth-tracking scanner for Swift and Dart so nested block comments (`/* ... /* ... */ ... */`) terminate correctly. I'll also add robust unit tests to prevent regressions. Could you please assign this to me?
  ```

---

- ### [ACP adapter only creates a checkout session; add the rest of the session lifecycle](https://github.com/HarshDubey23/SELLABLE/issues/142) (`HarshDubey23/SELLABLE` • 10 ⭐)
- **Profile Value:** Showcases elite backend engineering expertise in building production-grade API adapters and maintaining complex stateful protocol lifecycles.
- **The Challenge:** The Agentic Commerce Protocol (ACP) adapter only handles session creation, missing the update, complete, and cancel actions required for real-world agentic transactions.
- **Technical Plan:**
  1. Inspect the ACP adapter module and session schema definitions in `src/adapters/acp/` and route files.
  2. Implement request/response schemas and adapter methods for `updateSession`, `completeSession`, and `cancelSession`.
  3. Expose these capabilities via corresponding API endpoints with proper authentication, validation, and state transition guards.
  4. Write integration and unit tests covering the full session lifecycle sequence and error handling.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hello @HarshDubey23, I would like to pick this up. I plan to extend the ACP adapter and routing layer to support the remaining session lifecycle actions (Update, Complete, Cancel) with proper state validation and comprehensive integration tests. Please assign this issue to me when you have a moment!
  ```

---

- ### [Show 999,500 stars as "1m", not "1000k"](https://github.com/Renanuya/buymeatokens-oss/issues/464) (`Renanuya/buymeatokens-oss` • 17 ⭐)
- **Profile Value:** Highlights your attention to detail in UI formatting logic and clean full-stack TypeScript utility development for developer-focused platforms.
- **The Challenge:** Large number formatting for repository stats incorrectly rolls over numbers starting at 999,500 to `"1000k"` instead of cleanly displaying `"1m"`.
- **Technical Plan:**
  1. Open `src/lib/format.ts` and locate the compact number/stat formatting utility function.
  2. Adjust threshold and rounding conditions so values $\ge 999,500$ correctly format to `"1m"` instead of hitting the thousands threshold branch.
  3. Add explicit unit tests in the test suite covering edge cases (`999499`, `999500`, `999999`).
  4. Run the project's test suite to ensure all formatter checks pass cleanly.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi @Renanuya, I'd love to resolve this formatting bug. I will update the rounding and threshold logic in `src/lib/format.ts` so numbers crossing 999,500 display as "1m" instead of "1000k", along with adding precise unit test coverage. Could you assign this to me?
  ```