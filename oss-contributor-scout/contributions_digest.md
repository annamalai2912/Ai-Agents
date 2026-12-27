# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-27)

---

### ### [pigontech/inkvoice #139: The invoice list forgets its page and filters](https://github.com/pigontech/inkvoice/issues/139) (164 stars)

* **Profile Value:** Contributing to a production-grade full-stack business application demonstrates competence in handling complex frontend state management, query parameter synchronization, and routing.
* **The Challenge:** When users navigate away from the Invoice list page and return, the list resets its pagination index, sorting state, and search/filter parameters because it fails to synchronize with URL search parameters like adjacent modules (`Products.tsx` and `Quotes.tsx`) do.
* **Technical Plan:**
  1. Inspect reference implementations in `Products.tsx` and `Quotes.tsx` to understand how they use `lib/list-address.ts`.
  2. Audit `lib/list-address.ts` to ensure all invoice filter keys (`status`, `customerId`, `page`, `limit`, `search`) are supported.
  3. Refactor `Invoices.tsx` to replace volatile local `useState` with the URL state-sync hook.
  4. Add comprehensive unit tests in `lib/list-address.test.ts`.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I'd love to help tackle this issue. I've reviewed how `Products.tsx` and `Quotes.tsx` synchronize state using `lib/list-address.ts`, and I plan to apply the same robust URL query parameter persistence pattern to `Invoices.tsx` along with unit tests. 

  Could you please assign this issue to me? Thanks!
  ```

---

### ### [nazarli-shabnam/clevis #2311: feat(api): the digest reports score movement since the last digest, not only since the previous scan](https://github.com/nazarli-shabnam/clevis/issues/2311) (144 stars)

* **Profile Value:** Working on backend analytics and reporting logic involves solid algorithmic thinking around time-series or periodic snapshot data within a robust FastAPI and PostgreSQL architecture.
* **The Challenge:** Digest reports currently calculate score movements by comparing the latest scan against the immediately preceding scan rather than anchoring the baseline to the timestamp of the last generated digest report.
* **Technical Plan:**
  1. Locate the digest generation and score calculation functions in `api/services/digest.py`.
  2. Update the baseline scan query to retrieve the newest comparable scan timestamped at or before the previous digest creation time (with a fallback for the initial digest).
  3. Adjust the delta arithmetic to accurately compute net score movement over the entire cadence interval.
  4. Add a test scenario in `api/tests/test_digest.py` and verify using `pytest`.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hello! I'd like to pick up this issue. I plan to update the digest service query logic in `api/services/digest.py` to anchor score delta comparisons against the timestamp of the last digest report rather than just the previous scan, accompanied by a new unit test in `api/tests/test_digest.py`.

  Please assign this to me when you have a moment. Thank you!
  ```

---

### ### [sahil0x01/prefill #63: Drive: Duplicate scans can report no matches when files could not be checked](https://github.com/sahil0x01/prefill/issues/63) (6 stars)

* **Profile Value:** Fixing edge cases where file read/digest failures silently swallow candidate matches teaches valuable lessons about error propagation, resilient async loops, and robust UI feedback loops.
* **The Challenge:** During a duplicate file scan, encountering unreadable files or read errors can cause the scanning routine to abort or falsely report "no matches found," masking both the partial failure and successful duplicate groups.
* **Technical Plan:**
  1. Examine the file hashing and traversal loop in the drive scanner service.
  2. Wrap per-file operations in `try/catch` blocks to capture uncheckable files into a dedicated error/warning collection instead of throwing/failing the entire pipeline.
  3. Update scanner state management to track verified duplicate groups alongside uncheckable files.
  4. Enhance `Suite.tsx` to display partial scan warnings and maintain valid duplicate rendering.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hi there! I am interested in fixing this issue. I will isolate per-file read/hash failures within the scanner routine so that partial errors populate a warning state rather than masking valid duplicate groups or throwing false "no matches" results, and update the UI accordingly.

  Could you please assign this to me? Thanks!
  ```