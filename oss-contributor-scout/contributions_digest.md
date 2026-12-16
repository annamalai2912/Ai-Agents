# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-16)

---

### 1. [Console sink: option for UTC timestamps](https://github.com/sebesjoberg/logkit/issues/12) (Repo Stars: 0)

* **Profile Value:** Demonstrates your ability to cleanly extend public APIs with user-requested configuration features while strictly preserving backward compatibility and maintaining rigorous test coverage.
* **The Challenge:** The console sink currently renders timestamps exclusively in local time (`HH:MM:SS.mmm`), and needs an option (`timestamps: "utc"`) to print them in Coordinated Universal Time instead.
* **Technical Plan:**
  1. Extend the console sink options interface (`ConsoleSinkOptions`) to include an optional `timestamps: "local" | "utc"` property.
  2. Locate the internal timestamp formatting helper and conditionally branch between local date methods (`getHours()`, etc.) and UTC date methods (`getUTCHours()`, etc.) with proper zero-padding.
  3. Pass the configured timestamp preference down from the console sink factory.
  4. Update `README.md` to document the new configuration option with usage examples.
  5. Add node and DOM environment unit tests verifying correct UTC rendering against fixed `Date` inputs.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hi @sebesjoberg! I'd love to tackle this feature. 

  My plan is to extend `ConsoleSinkOptions` with a `timestamps?: "local" | "utc"` configuration option, update the timestamp formatting utility to respect this preference using UTC date methods when requested, and add comprehensive unit tests in both `tests/console-sink.node.test.ts` and `tests/console-sink.dom.test.ts`. 

  Could you please assign this issue to me? Thanks!
  ```

---

### 2. [A batching sink's own dispose() discards its queue](https://github.com/sebesjoberg/logkit/issues/11) (Repo Stars: 0)

* **Profile Value:** Showcases advanced lifecycle management and asynchronous resource handling skills, proving you can fix subtle state bugs where buffered data would otherwise be prematurely dropped.
* **The Challenge:** Calling `.dispose()` directly on a batching sink currently drops any pending items remaining in its internal queue instead of gracefully flushing them out first.
* **Technical Plan:**
  1. Inspect the batching sink implementation and base sink interfaces to review the current synchronous teardown logic inside `dispose()`.
  2. Refactor `dispose()` to trigger a final flush of all buffered queue items before clearing internal references and stopping timers.
  3. Ensure proper Promise handling and error catching if the final flush operation encounters issues during teardown.
  4. Update TSDocs to clearly document the new graceful disposal behavior.
  5. Add a dedicated unit test verifying that queued items reach the underlying transport/handler when `dispose()` is called.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hi @sebesjoberg! I would like to take this on. 

  I plan to refactor the batching sink's `dispose()` method so that it cleanly flushes any pending items in the queue prior to tearing down internal state and timers, updating TSDocs accordingly and adding a regression test to verify no buffered logs are dropped.

  Could you please assign this to me? Thanks!
  ```

---

### 3. [Calibrate interaction-check thresholds from collected human runs](https://github.com/blowhorn-ai/tells/issues/124) (Repo Stars: 15)

* **Profile Value:** Highlights your capability to work with security telemetry, data analysis, and heuristic threshold tuning to drastically reduce false positives in a production bot-detection system.
* **The Challenge:** The bot-detection engine's interaction-check thresholds need calibration against real human run datasets to ensure genuine users aren't incorrectly flagged while automated scripts remain blocked.
* **Technical Plan:**
  1. Review collected human run telemetry datasets to analyze statistical distributions (means, standard deviations, and percentiles) for interaction metrics.
  2. Compute stability-guarded threshold constants with robust safety margins based on benign user variance.
  3. Update the configuration/threshold constants in the heuristic evaluation modules.
  4. Verify changes against historical evaluation datasets to ensure a zero false-positive rate for human runs.
  5. Add or update regression tests incorporating benchmark human and bot interaction vectors.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I'd love to contribute and help calibrate the interaction-check thresholds. 

  My plan is to analyze the collected human run telemetry, derive robust safety-guarded thresholds from the data distributions, update the heuristic configuration constants, and verify the changes against our test suites to ensure zero false positives.

  Could you please assign this issue to me? Thank you!
  ```