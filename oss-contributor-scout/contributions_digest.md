# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-18)

---

### 1. [`tisankanj/slop-check` — Issue #217](https://github.com/tisankanj/slop-check/issues/217) (★ 4)
* **Profile Value:** Showcases your ability to craft clean, developer-focused code linting utilities and handle edge-case parsing logic for AI-assisted coding workflows.
* **The Challenge:** The `slop-check-ignore` comment parser currently drops any secondary rule ID if it is separated by a space rather than a comma.
* **Technical Plan:**
  1. Inspect `src/check.js` to locate comment parsing and rule extraction routines (`ignoredRulesFor`).
  2. Update the tokenization/splitting logic from strict comma parsing to a robust regex or fallback split that handles both commas and whitespace (e.g., `.split(/[,\s]+/)`).
  3. Trim whitespace and filter out empty tokens while preserving backward compatibility for comma-delimited rules.
  4. Add a dedicated test case in `test/rules-line.test.js` and execute `npm test`.

* **Ready-to-Post Claim Comment:**
```markdown
Hi @tisankanj! I'd love to pick this up and fix the space-separated rule parsing bug. 

My plan:
1. Update rule tokenization in `src/check.js` to support both commas and whitespace delimiters via `.split(/[,\s]+/)`.
2. Ensure clean trimming and backward compatibility for existing comma-separated ignore lists.
3. Add a test case in `test/rules-line.test.js` verifying space-separated rule comments.

Could you please assign this issue to me? Thanks!
```

---

### 2. [`astral-loom/astral-loom-kit` — Issue #96](https://github.com/astral-loom/astral-loom-kit/issues/96) (★ 7)
* **Profile Value:** Highlights strong backend and TypeScript engineering skills by solving real-world distributed systems challenges like clock drift and network synchronization in fintech toolkits.
* **The Challenge:** Stellar transaction timebounds currently risk rejection from client clock drift because they rely on local system time (`Date.now()`) instead of Horizon network ledger timestamps.
* **Technical Plan:**
  1. Create `src/transactions/timebounds.ts` implementing `computeSafeTimebounds(server: Server, ttlSeconds = 300)`.
  2. Query the latest Horizon ledger via `server.ledgers().order('desc').limit(1).call()`, extracting and converting `closed_at` to Unix epoch seconds.
  3. Calculate safe timebounds (`maxTime = ledgerClosedAtEpoch + ttlSeconds`), wrapping calls with `mapStellarError()`.
  4. Export the new helper publicly in `src/index.ts`, write comprehensive unit tests in `test/transactions/timebounds.test.ts`, and run `npm test && npm run build`.

* **Ready-to-Post Claim Comment:**
```markdown
Hello! I would love to contribute by implementing `computeSafeTimebounds`. 

My plan:
1. Implement `computeSafeTimebounds` in `src/transactions/timebounds.ts` to query the latest Horizon ledger (`closed_at`) and calculate network-synchronized timebounds.
2. Wrap network calls with proper error mapping (`mapStellarError`).
3. Expose the helper in `src/index.ts` and add unit tests mocking Horizon server ledger responses.

Please assign this issue to me when you have a moment. Thank you!
```

---

### 3. [`vib3withsimran/AI-Context-Companion` — Issue #71](https://github.com/vib3withsimran/AI-Context-Companion/issues/71) (★ 10)
* **Profile Value:** Demonstrates production-grade engineering maturity through a strong focus on data migration, backward compatibility, and robust test-driven development for browser extensions.
* **The Challenge:** The extension needs robust test suites verifying that browser storage successfully recovers and gracefully migrates missing (first-time install) or outdated usage storage schemas.
* **Technical Plan:**
  1. Inspect usage storage initialization and schema checking logic in `src/storage/`.
  2. Create `tests/usage-storage.test.ts` utilizing WXT storage testing mocks.
  3. Write test cases covering Scenario A (missing storage schema returns safe defaults) and Scenario B (outdated legacy v1/v2 schema structures successfully migrate to the current version without throwing).
  4. Run the test suite via `npm test` to verify all checks pass successfully.

* **Ready-to-Post Claim Comment:**
```markdown
Hi @vib3withsimran! I'd love to help improve extension robustness by writing these storage schema recovery tests.

My plan:
1. Create `tests/usage-storage.test.ts` using the WXT storage mocking utilities.
2. Add test cases for missing storage schemas (ensuring clean fallback to initial default states on first install).
3. Add test cases for outdated v1/v2 schemas ensuring seamless automatic migration to the latest version.

Could you please assign this issue to me? Thanks!
```