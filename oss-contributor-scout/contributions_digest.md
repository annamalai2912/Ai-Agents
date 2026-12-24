# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-24)

- ### [Feature]: Flag when the agent runs a script it wrote earlier in the session (#824)](https://github.com/Siddhant-K-code/agent-trace/issues/824) (⭐ 308)
- **Profile Value:** Demonstrates deep alignment with cutting-edge AI security, auditability, and behavioral monitoring for coding agents.
- **The Challenge:** AI coding agents frequently write helper or cleanup scripts to disk and execute them later in the session without correlation, creating a significant audit and security blind spot.
- **Technical Plan:**
  1. Inspect session tracker and security rule analyzers in `agent_trace/core/tracker.py` and `agent_trace/analyzers/`.
  2. Maintain a session-scoped registry (`written_files: Set[str]`) tracking paths created or modified via edit tools or shell redirects.
  3. Parse shell execution tool calls (`bash x.sh`, `python x.py`, etc.) to check if the target script matches an entry in `written_files`.
  4. Emit a security finding object of type `executed_own_script` upon a match.
  5. Add a comprehensive regression test in `tests/test_security_rules.py` using pytest.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I'd love to tackle this issue. I've reviewed the codebase and plan to extend session state tracking to register agent-created files and correlate them with subsequent shell execution tool calls, raising an `executed_own_script` finding. I will also include a robust regression test. Please assign this to me!
  ```

---

- ### [Bug]: WebUI drops local Markdown images when the model adds a sandbox: prefix (#7575)](https://github.com/HKUDS/nanobot/issues/7575) (⭐ 50,963)
- **Profile Value:** Directly contributes to a massive open-source agent infrastructure repository (~51k stars), showcasing your ability to handle data normalization and WebUI rendering edge cases.
- **The Challenge:** Models prefix absolute file paths inside Markdown image tags with `sandbox:` (e.g., `![image](sandbox:/workspace/images/plot.png)`), causing the WebUI gateway to fail when attempting to serve signed `/api/media/` URLs.
- **Technical Plan:**
  1. Inspect `nanobot/webui/transcript.py` (specifically lines 138-152) where Markdown image parsing and content sanitization occur.
  2. Update the regex/string replacement logic to detect and strip the `sandbox:` scheme prefix from local Markdown image paths while preserving standard external URLs.
  3. Ensure the stripped path maps correctly to the container/workspace volume directory expected by the media router endpoint.
  4. Add a regression test in `tests/webui/test_transcript.py` and verify using `pytest`.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hello! This looks like a great bug to resolve. I've pinpointed the Markdown parsing logic in `nanobot/webui/transcript.py` and would like to implement a fix to strip the `sandbox:` prefix from local image links so they correctly resolve against the media route. Could you please assign this issue to me?
  ```

---

- ### [BUG]: Delete rule doesn't remove all occurrences of a response header with same name (#402)](https://github.com/FirefoxBar/HeaderEditor/issues/402) (⭐ 1,353)
- **Profile Value:** Highlights your proficiency with browser extension architectures (WebExtensions) and complex network request/response header manipulation logic.
- **The Challenge:** When an HTTP response contains multiple headers sharing the same name (such as duplicate `Set-Cookie` lines), a "Delete" rule currently drops only the first occurrence due to fragile iteration or single-match filtering.
- **Technical Plan:**
  1. Locate the header rule evaluation and modification logic under `src/background/` or the request interception modules.
  2. Replace single-match removal strategies with a robust case-insensitive filter over the response header array: `headers = headers.filter(h => h.name.toLowerCase() !== targetHeaderName.toLowerCase())`.
  3. Verify that untouched headers remain unaffected and runtime errors are avoided for missing headers.
  4. Add a dedicated unit test in the test suite covering duplicate headers and verify using `npm test`.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I'd like to work on this bug. I plan to update the header modification engine to use robust array filtering rather than single-match removal, ensuring all duplicate response headers matching the target name are correctly cleaned up. I'll also add a unit test for this case. Please assign this to me!
  ```