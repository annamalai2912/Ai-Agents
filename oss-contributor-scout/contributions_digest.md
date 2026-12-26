# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-26)

---

### Issue 1: `RakTikoo/tonight` — Add a `--horizon-deg` option for sites with an obstructed horizon
* **URL:** [https://github.com/RakTikoo/tonight/issues/3](https://github.com/RakTikoo/tonight/issues/3)
* **Repo Stars:** 0

- **Profile Value:** Demonstrating the ability to extend core domain logic and CLI validation in a Python astronomical tool showcases clean architectural design and robust error handling.
- **The Challenge:** The utility currently assumes a standard flat horizon ($0^\circ$). Sites with natural or architectural obstructions need a custom minimum altitude threshold configurable via a new `--horizon-deg` CLI flag, complete with input range validation ($-90^\circ$ to $+90^\circ$, exiting with code 2 on invalid entries), test updates, and documentation changes.
- **Technical Plan:**
  1. Update `tonight/cli.py` to parse `--horizon-deg` as a float and validate range bounds, exiting with code 2 on failure.
  2. Modify `tonight/core.py` calculation signatures to accept and apply the custom `horizon_deg` constraint.
  3. Update `README.md` and any agent skill configuration files with documentation for the new flag.
  4. Implement unit tests in `tests/` covering input validation and target filtering.
- **Ready-to-Post Claim Comment:**
```markdown
Hi @RakTikoo! I'd love to tackle this issue. 

My plan is to:
1. Add the `--horizon-deg` argument in `tonight/cli.py` with validation ensuring values fall within `[-90.0, 90.0]`, exiting with code `2` on invalid input.
2. Update the target filtering logic in `tonight/core.py` to accept and enforce the custom horizon altitude threshold.
3. Update `README.md` and tests to cover the new option.

Could you please assign this issue to me?
```

---

### Issue 2: `Raj-Purohith-Arjun/askback` — A reset or protocol error is reported as 'unreachable'
* **URL:** [https://github.com/Raj-Purohith-Arjun/askback/issues/15](https://github.com/Raj-Purohith-Arjun/askback/issues/15)
* **Repo Stars:** 1

- **Profile Value:** Fixing network-level error categorization in a conversational agent testing framework highlights professional backend engineering and rigorous debugging skills.
- **The Challenge:** Connection resets and protocol errors are currently lumped into a generic `'unreachable'` connection failure, obscuring the root cause during flaky agent test runs. We need to distinguish true network unreachability from socket resets or protocol breaks.
- **Technical Plan:**
  1. Inspect network transport and exception-handling modules where HTTP/socket exceptions are caught.
  2. Differentiate connection refusals/DNS failures from connection resets (`ECONNRESET`) and mid-stream stream drops.
  3. Map reset/protocol errors to a distinct status or error hint without breaking downstream consumers or `scripts/verdict_moves.py`.
  4. Add a mock server test case simulating mid-reply socket closures to verify the correct status reporting.
- **Ready-to-Post Claim Comment:**
```markdown
Hi @Raj-Purohith-Arjun! I am interested in fixing this error classification issue.

My proposed approach:
1. Locate where network and connection exceptions are handled in the transport layer.
2. Refine the exception parsing to separate true unreachability (e.g., connection refused, DNS failure) from socket resets and protocol breaks (`ECONNRESET`, broken pipes).
3. Update error hints/verdicts accordingly and add a mock server regression test to verify correct status reporting.

Please assign this issue to me when you have a moment!
```

---

### Issue 3: `version-fox/vfox-golang` — `vfox link --detect golang` runs shell code found in directory names
* **URL:** [https://github.com/version-fox/vfox-golang/issues/31](https://github.com/version-fox/vfox-golang/issues/31)
* **Repo Stars:** 6

- **Profile Value:** Patching a security vulnerability (command injection) in an ecosystem plugin demonstrates sharp security awareness and safe handling of untrusted inputs.
- **The Challenge:** The detection hook (`hooks/detect.lua`) interpolates directory paths into commands executed via `io.popen` wrapped in double quotes, allowing command injection via malicious directory names containing shell metacharacters.
- **Technical Plan:**
  1. Audit `hooks/detect.lua` for all occurrences of `io.popen` or shell command string formatting involving paths.
  2. Refactor directory traversal to use native Lua I/O or safe file-system iteration APIs instead of passing raw path strings into shell commands.
  3. Implement strict path sanitization if string handling is necessary.
  4. Add a test case with shell substitution canaries to verify the hook safely handles untrusted directory names.
- **Ready-to-Post Claim Comment:**
```markdown
Hi @version-fox/maintainers! I'd like to help resolve this command injection vulnerability.

My planned fix:
1. Audit `hooks/detect.lua` to identify unsafe shell interpolation via `io.popen`.
2. Refactor the detection logic to rely on native Lua file-system traversal APIs rather than passing raw directory paths into shell commands.
3. Add a test case verifying that directories containing shell metacharacters are safely handled without executing embedded commands.

Could you please assign this issue to me?
```