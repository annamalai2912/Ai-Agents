# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-25)

- ### [pytest JUnit reports have no file attribute, so no maintenance cost is booked](https://github.com/surkuar/testledger/issues/65) &bull; ⭐ 5
- **Profile Value:** Demonstrates advanced backend and tooling competence by fixing data-parsing and repository ingestion logic that directly impacts technical debt calculations.
- **The Challenge:** JUnit XML test report parser fails to extract the `file` attribute from `<testcase>` nodes, preventing maintenance costs from being properly booked against git history.
- **Technical Plan:**
  1. Inspect the reference file-extraction pattern in `src/testledger/ingest/nunit.py`.
  2. Update `src/testledger/ingest/junit.py` to extract `file` or `filepath` attributes from `<testcase>` XML elements.
  3. Implement fallback handling to default safely to `None` if attributes are missing.
  4. Add unit test fixtures and verification tests in `tests/ingest/test_junit.py`.
  5. Update documentation and `CHANGELOG.md`.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I'd love to tackle this issue. 

  My planned approach is to inspect the NUnit parser pattern in `src/testledger/ingest/nunit.py` and implement equivalent attribute extraction (`file`/`filepath`) inside `src/testledger/ingest/junit.py`. I will also add safe fallbacks for missing attributes, create a test fixture with sample JUnit XML containing file attributes, and verify via pytest.

  Could you please assign this issue to me? Thanks!
  ```

---

- ### [False alarm: curl-pipe-shell reports a download that no shell gets](https://github.com/draarivpatel-ui/sentinel-lint/issues/129) &bull; ⭐ 4
- **Profile Value:** Showcases solid understanding of Abstract Syntax Trees (ASTs), regex parsing, and security tooling by eliminating false positives in a static analysis linter.
- **The Challenge:** The `container/curl-pipe-shell` static analysis rule flags entire multi-command `RUN` lines globally instead of scoping checks to individual command pipelines, causing false positives when `wget` or `curl` pipes into verifying utilities like `gpg` prior to a separate shell execution.
- **Technical Plan:**
  1. Locate the `curl-pipe-shell` rule implementation inside the rules directory.
  2. Refine the parsing logic to split `RUN` instructions into individual pipeline segments (by `&&`, `;`, or newlines) rather than running global keyword matching.
  3. Ensure pipe-to-shell patterns (`| sh`, `| bash`) are only flagged when the download tool and shell interpreter belong to the same active pipeline chain.
  4. Add positive and negative test cases (including the user's specific Dockerfile example) and run the test suite.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hello! I would like to resolve this false-positive issue.

  My plan is to update the `curl-pipe-shell` rule logic to split multi-command `RUN` instructions into individual pipeline segments (handling `&&`, `;`, and newlines correctly). This will ensure we only flag downloads that pipe directly into a shell interpreter within the exact same pipeline chain, preventing false alarms when piping into tools like `gpg`. I'll add test cases to lock in the behavior.

  Please assign this issue to me when you have a moment!
  ```

---

- ### [Enforce 1–50 mint limit in prices() before making a failing POST request](https://github.com/blixtrade/memecoin-price/issues/4) &bull; ⭐ 0
- **Profile Value:** Highlights clean test-driven development (TDD) habits and defensive programming practices in a lightweight API integration package.
- **The Challenge:** The `prices()` function attempts an HTTP POST request even when invalid mint arrays or arrays exceeding the 50-mint batch limit are passed, causing unnecessary network overhead.
- **Technical Plan:**
  1. Inspect `MemecoinApiError` in `src/errors.js` to ensure proper parameter support for status codes and messages.
  2. Implement an immediate input validation check at the start of `prices()` (`!Array.isArray(mints) || mints.length === 0 || mints.length > 50`).
  3. Throw a `MemecoinApiError(400, 'bad_mints')` synchronously before any `fetch()` calls are initiated.
  4. Write offline unit tests using mocks/spies to verify validation throws correctly and that `fetch` is never invoked on failure.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers, I'd like to pick up this task.

  I plan to add a synchronous input validation guard at the top of the `prices()` function to verify that the `mints` argument is a valid array containing between 1 and 50 items. If invalid, it will throw a `MemecoinApiError(400, 'bad_mints')` prior to making any `fetch()` network requests. I will also add unit tests to verify behavior and ensure `fetch` isn't called on failure.

  Could you please assign this issue to me? Thank you!
  ```