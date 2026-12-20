# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-20)

---

### 1. [URL Validation Bug Fix](https://github.com/aniru-dh21/snap-validate/issues/155) — Repo Stars: ⭐️ 2
- **Profile Value:** Contributing to a zero-dependency security and validation library proves your command over strict edge-case handling, robust parsing logic, and defensive programming against vulnerabilities like ReDoS.
- **The Challenge:** The `hasValidHost` validation function in `src/validators/url.js` incorrectly permits hostnames with empty or consecutive labels (such as `a..b.com` or `example.com..`) because it lacks a check for zero-length tokenized host segments.
- **Technical Plan:**
  1. Inspect `src/validators/url.js` to locate the `hasValidHost` helper function and its hostname splitting logic.
  2. Implement an empty-label check across the tokenized segments (ensuring no segment has a `.length` of `0`).
  3. Ensure standard valid inputs (such as subdomains and valid TLDs) continue to pass successfully without introducing heavy regular expressions.
  4. Add comprehensive unit test cases in `tests/validators/url.test.js` covering edge cases like consecutive dots (`..`) and leading/trailing dots.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I’d love to tackle this URL validation bug. 

  My planned approach is to inspect `src/validators/url.js`, update `hasValidHost` to check for empty or zero-length host labels resulting from dot-splitting, and add targeted test cases in `tests/validators/url.test.js` to prevent regressions for patterns like `a..b.com` and `example.com..`. 

  Could you please assign this issue to me?
  ```

---

### 2. [C++ Algorithm & Library Checker Verification](https://github.com/Dash10107/dsa-cheatsheet/issues/292) — Repo Stars: ⭐️ 40
- **Profile Value:** Implementing production-grade C++20 algorithm verifications against official competitive programming judges (Library Checker) showcases elite systems-level correctness, algorithmic rigor, and optimization discipline for your backend or algorithms portfolio.
- **The Challenge:** We need to verify our 2D Convex Hull template (Andrew's Monotone Chain) by creating an automated test harness that maps precisely to the official *Library Checker* judge problem (`static_convex_hull`), ensuring proper handling of collinear points, duplicates, and minimal sets.
- **Technical Plan:**
  1. Locate the 2D Convex Hull C++20 template source file under the geometry module directory.
  2. Create a dedicated test runner file (e.g., `cpp/tests/static_convex_hull_test.cpp`) structured to consume the official Library Checker `static_convex_hull` input/output format.
  3. Wire up standard input/output parsing to execute the algorithm template and format the resulting hull vertices canonically.
  4. Integrate the test harness with local sample test cases (`.in` / `.ans`) and verify correctness using diff utilities.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hello! I would like to contribute by implementing the verification test for the 2D Convex Hull against Library Checker (`static_convex_hull`).

  My plan is to create a test harness in `cpp/tests/` matching the official Yosupo Judge spec, validate our C++20 Convex Hull template against sample I/O data, and ensure all edge cases like collinearity and duplicate points are correctly handled. 

  Please assign this issue to me when you have a moment!
  ```

---

### 3. [Soroban State Explorer Feature Enhancement](https://github.com/Vynix-Labs/Soroban-state-lens/issues/905) — Repo Stars: ⭐️ 2
- **Profile Value:** Building features for Web3 developer tooling and state visualizers highlights your proficiency with modern React/TypeScript frontends, clean UI/UX state management, and decentralized application ecosystems.
- **The Challenge:** Users tracking smart contract variables need an in-memory watchlist search filter to quickly locate saved pins by typing either their user-friendly label or raw ledger key case-insensitively.
- **Technical Plan:**
  1. Open `src/components/watchlist.tsx` to review the existing saved pins list state and rendering logic.
  2. Introduce local React state for the search input query.
  3. Implement case-insensitive filtering on the pins array so items match if the query is a substring of either `pin.label` OR `pin.key`.
  4. Add a clean search input UI component with responsive styling and handle empty search results gracefully.
  5. Add component unit tests using React Testing Library to verify filtering behavior.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi team! I'd love to implement the search filter feature for saved pins.

  My proposed approach is to add a search input state in `src/components/watchlist.tsx`, apply a case-insensitive substring filter across both pin labels and raw keys, update the UI with an appropriate empty state, and add corresponding tests. 

  Could you please assign this issue to me?
  ```