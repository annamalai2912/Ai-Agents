# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-05)

---

### 1. [Show model output speed in the footer](https://github.com/prapaa-ai/agav/issues/1188) (205 ⭐ TypeScript)

* **Profile Value:** Demonstrates advanced full-stack terminal UI development (React/Ink) and real-time performance metrics tracking for LLM streams.
* **The Challenge:** Users need visibility into inference performance. The feature requires tracking time from the first token to stream completion, calculating tokens per second (t/s), rendering it in the terminal footer, and adding a user toggle in `/customize`.
* **Technical Plan:**
  1. Extend stream lifecycle tracking to capture `startTime` (upon first token) and `endTime` (upon completion).
  2. Implement a `calculateTokensPerSecond` utility function with guards against division by zero.
  3. Update `source/config/status-bar-layout.ts` to add a `model-speed` segment and corresponding user toggle in the settings schema.
  4. Render the formatted metric (e.g., `42.5 t/s`) conditionally inside `source/components/status-bar.tsx`.
  5. Verify via unit tests (`jest`/`vitest` + `ink-testing-library`) and manual CLI testing.

```markdown
Hi maintainers! I’d love to tackle this issue. 

Calculating and displaying real-time token generation speed is a fantastic addition for LLM power users. My planned approach is to track stream timestamps from the first token arrival to completion, introduce a clean `calculateTokensPerSecond` helper, register a new `model-speed` segment in `status-bar-layout.ts` with a toggle in `/customize`, and update `status-bar.tsx` to render it seamlessly using Ink. 

Please assign this to me so I can get started on a PR!
```

---

### 2. [Attach an image when its file path is dropped into the composer](https://github.com/prapaa-ai/agav/issues/1186) (205 ⭐ TypeScript)

* **Profile Value:** Showcases practical developer experience (DX) engineering by fixing frustrating terminal emulator input quirks and wiring up existing internal helpers.
* **The Challenge:** Dropping image paths into the chat composer pastes raw strings (often containing quotes, escaped spaces, or `file://` prefixes) instead of attaching the image. The pre-existing `createImageAttachment(filePath)` helper needs to be connected to path-drop events.
* **Technical Plan:**
  1. Locate and review the existing `createImageAttachment(filePath)` helper and input handling in `source/components/composer.tsx`.
  2. Implement path normalization utilities to strip leading/trailing quotes, remove `file://` URI prefixes, and unescape backslashes/spaces.
  3. Validate normalized paths against supported image MIME types.
  4. Intercept drop/paste events: if valid, invoke `createImageAttachment` and push to attachment state; otherwise, fall back to plain text insertion.
  5. Add unit tests covering path edge cases and verify via manual drag-and-drop testing.

```markdown
Hi maintainers! I would like to pick up this issue to streamline the image attachment workflow.

My plan is to intercept drop and paste events in the composer, normalize paths by stripping quotes, `file://` schemas, and escaped spaces, validate the file type, and wire up the existing `createImageAttachment` utility so dropped images immediately render as UI attachments rather than raw text paths.

Could you please assign this issue to me?
```

---

### 3. [CI on Windows: run the unit tests and list what breaks](https://github.com/finwitz/topo/issues/8) (3 ⭐ Python)

* **Profile Value:** Proves strong systems-level debugging skills and proficiency in cross-platform Python development and GitHub Actions CI matrix configuration.
* **The Challenge:** The repository lacks Windows CI coverage, risking platform-specific regressions related to path separators (`/` vs `\`), line endings (`CRLF` vs `LF`), and file handle locking.
* **Technical Plan:**
  1. Update GitHub Actions workflow configuration to add a test matrix spanning `ubuntu-latest` and `windows-latest`.
  2. Push the workflow change and analyze initial Windows test failures in GitHub Actions.
  3. Fix path-handling issues across the codebase and test suite by enforcing Python's `pathlib.Path` or `os.path` methods.
  4. Ensure proper file cleanup using context managers (`with` blocks) to prevent file locking issues on Windows.
  5. Validate that all unit tests pass cleanly across both Linux and Windows runners.

```markdown
Hi maintainers! I'd love to help improve cross-platform support by tackling this `good first issue`.

I plan to add a Windows job to the GitHub Actions workflow matrix, run the test suite, and resolve any platform-specific failures (such as path separator mismatches or file handle locking) by standardizing on `pathlib` and robust context managers. 

Please assign this issue to me so I can get a PR opened!
```