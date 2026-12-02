# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-02)

---

### ### 1. bug(api): concurrent planned-attendance sign-ups fail with duplicate-key error ([F3-Nation/f3-nation #1719](https://github.com/F3-Nation/f3-nation/issues/1719)) — 212 stars
* **Profile Value:** Demonstrates advanced backend engineering capability by resolving a complex database concurrency race condition (`PostgresError 23505`) in an active production monorepo.
* **The Challenge:** Parallel sign-up requests trigger a "check-then-insert" race condition where multiple requests simultaneously attempt to insert a record, resulting in an unhandled 500 error due to unique constraint violations.
* **Technical Plan:**
  1. Inspect `apps/api/src/modules/attendance/` and database schema definitions to locate the attendance table unique index on `(user_id, workout_id)`.
  2. Refactor the sign-up transaction to use an atomic database upsert (`ON CONFLICT DO NOTHING`) or wrap the insert inside an idempotent try/catch handler for PostgreSQL error code `23505`.
  3. Ensure surrounding multi-step business logic executes within appropriate transaction isolation boundaries.
  4. Write an integration test using `Promise.allSettled` to simulate concurrent double-clicks and verify zero 500 errors and single-record integrity.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I’d love to tackle this concurrency bug. 

  My planned approach is to inspect the attendance module transaction logic and refactor the sign-up mechanism to be fully idempotent—either via native upsert/`ON CONFLICT DO NOTHING` handling or by gracefully intercepting PostgreSQL unique constraint errors (`23505`) so concurrent requests resolve successfully without 500 crashes. I'll also add a concurrent integration test to prevent regressions.

  Could you please assign this issue to me? Thanks!
  ```

---

### ### 2. [New Skill]: defi/gas_estimator — EIP-1559 fee preview for agent transactions ([ARPAHLS/skillware #474](https://github.com/ARPAHLS/skillware/issues/474)) — 196 stars
* **Profile Value:** Showcases modern Web3 integration skills, JSON-RPC handling, and clean modular architecture design within an agentic execution framework.
* **The Challenge:** Autonomous LLM agents require a reliable, self-contained Python skill (`defi/gas_estimator`) to query EVM providers, compute EIP-1559 fee tiers (`low`, `medium`, `high`), and return structured JSON for execution.
* **Technical Plan:**
  1. Create `skillware/skills/defi/gas_estimator/manifest.json` following Manifest v2 taxonomy to define inputs (`rpc_url`) and structured outputs.
  2. Implement `estimator.py` to query the latest block base fee and historical fee percentiles (`eth_feeHistory`) using `web3.py` or HTTP requests.
  3. Calculate EIP-1559 parameters (`MaxFeePerGas` and `MaxPriorityFeePerGas`) across low, medium, and high percentiles.
  4. Write comprehensive pytest unit tests with mocked RPC responses to validate deterministic JSON outputs.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hello! I'd like to contribute by building the `defi/gas_estimator` skill.

  My implementation plan is to structure the skill following Manifest v2 taxonomy, implement the EIP-1559 fee tier calculation logic utilizing recent block base fees and historical fee percentiles, and add robust unit tests with mocked RPC responses to ensure reliability.

  Please assign this issue to me when you have a moment. Excited to help expand skillware's DeFi capabilities!
  ```

---

### ### 3. [Feature Request]: Migrate acceptance tests for logged-out-user from Puppeteer to Playwright ([oppia/oppia #26833](https://github.com/oppia/oppia/issues/26833)) — 7,019 stars
* **Profile Value:** Highlights deep familiarity with large-scale TypeScript/Python testing ecosystems and modern end-to-end testing frameworks in a world-class open-source codebase.
* **The Challenge:** Migrating legacy Puppeteer end-to-end acceptance tests covering logged-out user workflows (browsing exploration galleries, reading static pages) to clean, stable Playwright specs.
* **Technical Plan:**
  1. Identify the target legacy Puppeteer spec file within `core/tests/puppeteer/` for logged-out user interactions.
  2. Inspect existing page object models or create clean, async/await Page Objects in the Playwright test directory (`core/tests/playwright/page-objects/`).
  3. Rewrite the test spec using Playwright's native test hooks (`test`, `expect`, `page`) and auto-waiting assertions.
  4. Remove the legacy Puppeteer file and verify execution using local Playwright test runners across browsers.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hi team! I would love to contribute to Oppia's ongoing test migration initiative by tackling the logged-out-user acceptance tests.

  My plan is to map out the legacy Puppeteer specs for logged-out workflows, rewrite them using Playwright's native idioms and auto-waiting assertions, verify that proper page object models are utilized, and test locally to ensure clean execution before opening a PR.

  Could you please assign this issue to me? Thank you!
  ```