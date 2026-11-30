# 🚀 Open-Source Contribution Opportunities (Generated 2026-11-30)

- ### [desplega-ai/agent-fs — Issue #271: tail returns one line too few when the file ends with a newline](https://github.com/desplega-ai/agent-fs/issues/271) (★ 27)
- **Profile Value:** Demonstrates core algorithmic attention to detail, string manipulation hygiene, and a strong understanding of standard Unix command behaviors.
- **The Challenge:** When reading files ending with a standard trailing newline, splitting by `\n` introduces an empty trailing string element that causes the `tail` utility to return one fewer actual content line than expected.
- **Technical Plan:**
  1. Inspect `src/utils/tail.ts` to locate line-splitting logic (`content.split('\n')`).
  2. Adjust the line-slicing or filtering logic so that trailing empty lines resulting from EOF newlines are handled correctly without affecting intentional blank lines inside the file.
  3. Verify edge cases (empty files, single-line files, files without trailing newlines) against standard Unix `tail -n`.
  4. Add a robust test case using `bun test` to lock in the fix.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I'd love to take a crack at fixing this. 

  My plan is to update the line-handling logic in `src/utils/tail.ts` so that trailing empty elements caused by EOF newlines are correctly accounted for when slicing the last $N$ lines, while preserving internal blank lines. I'll also add a unit test using `bun` to prevent regressions. 

  Could you please assign this issue to me? Thanks!
  ```

---

- ### [desplega-ai/agent-fs — Issue #272: grep with an invalid regex answers 500 Internal server error instead of a 400 validation error](https://github.com/desplega-ai/agent-fs/issues/272) (★ 27)
- **Profile Value:** Highlights full-stack backend reliability thinking by ensuring consumers receive actionable API error codes instead of unhandled 500 crashes.
- **The Challenge:** Malformed regular expressions (e.g., `[unclosed`) passed to `new RegExp()` throw an unhandled `SyntaxError`, bubbling up as an opaque HTTP 500 Internal Server Error instead of a clean 400 Bad Request.
- **Technical Plan:**
  1. Locate the regex instantiation point within the `grep` route/service layer (`src/routes/grep.ts` or related files).
  2. Wrap the `new RegExp()` call in a `try...catch` block targeting `SyntaxError`.
  3. Format and return a structured 400 Bad Request validation error response containing an actionable error message.
  4. Add an integration/API test using `bun test` to verify that invalid regex patterns correctly yield status `400`.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I'd like to pick up this issue. 

  I plan to wrap the `new RegExp()` constructor in a `try...catch` block within the grep execution path, catching any regex `SyntaxError` and returning a proper 400 Bad Request response with a clear validation message. I'll also add a corresponding integration test.

  Could you please assign this to me? Thanks!
  ```

---

- ### [heygen-com/hyperframes — Issue #7279: lint-registry-items.mjs reports missing assets that the item manifest declares](https://github.com/heygen-com/hyperframes/issues/7279) (★ 92,976)
- **Profile Value:** Contributing to a massive ~93k star repository owned by an industry-leading company (`heygen-com`) provides phenomenal portfolio credibility and proves you can navigate large-scale developer tooling pipelines.
- **The Challenge:** The registry lint script (`scripts/lint-registry-items.mjs`) executes validation checks before copying or staging dependencies declared in item manifests, resulting in false-positive `missing_local_asset` errors.
- **Technical Plan:**
  1. Trace the execution flow in `scripts/lint-registry-items.mjs` to pinpoint where registry items are loaded and validated.
  2. Reference other build scripts (like `build-registry.mjs`) to identify how dependencies and assets are prepared and staged.
  3. Ensure asset preparation logic is invoked prior to running asset existence checks in the linter script.
  4. Verify locally by running the linter and confirming it successfully passes valid registry manifests without false positives.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi team! I would love to tackle this linter bug. 

  My plan is to inspect `scripts/lint-registry-items.mjs`, align its setup phase with the asset staging logic used in build scripts (like `build-registry.mjs`), and ensure declared manifest assets are properly resolved before existence checks run. 

  Could you please assign this issue to me? Thanks!
  ```