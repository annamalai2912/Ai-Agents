# 🚀 Open-Source Contribution Opportunities (Generated 2026-11-29)

- ### [Pyrite Wiki: `orient` marks a field required exactly when create refuses it empty](https://github.com/pyrite-wiki/pyrite/issues/1962) (19 stars)
- **Profile Value:** Demonstrates advanced backend data-modeling skills by synchronizing Pydantic schema introspection with runtime YAML/database creation rules.
- **The Challenge:** The schema inspection command (`orient`) marks fields as required even when the creation pipeline treats them as optional (or vice versa), causing client integration errors.
- **Technical Plan:**
  1. Locate the schema introspection handler in `pyrite/cli/orient.py` or equivalent command modules.
  2. Audit Pydantic model field extractors to check for default values and optional wrappers.
  3. Align the metadata inspector so `required` evaluates to `True` only if omission fails during `kb create`.
  4. Ensure any custom `kb.yaml` runtime overrides are correctly factored into the introspection layer.
  5. Add regression tests in `tests/test_orient.py` verifying schema requirements against creation outcomes.
- **Ready-to-Post Claim Comment:**
```markdown
Hi maintainers! I'd love to take on this issue. 

My planned approach is to audit the schema introspection logic in `orient` to ensure it correctly evaluates field defaults and optional flags rather than relying on static class metadata alone. I will synchronize the `orient` metadata extractor with the runtime Pydantic/`kb.yaml` creation validation rules and add a unit test in `tests/test_orient.py` to prevent future regressions. 

Could you please assign this issue to me? Thanks!
```

---

- ### [Qikly: Grow the bad-input catalog: add families for a kind of data you know](https://github.com/gal-a/qikly/issues/28) (25 stars)
- **Profile Value:** Showcases an eye for robust quality assurance and fuzzing engineering by expanding automated test suites with structured bad-input datasets.
- **The Challenge:** The testing engine needs an extended declarative bad-input catalog (e.g., path traversal payloads or injection sequences) to fuzz target applications more thoroughly.
- **Technical Plan:**
  1. Select a robust category of bad inputs (e.g., directory traversal strings: `../../etc/passwd`, `..\..\windows\win.ini`).
  2. Open the declarative YAML catalog (`bad_inputs.yaml`) and add a new family block containing payload arrays and regex matchers.
  3. Verify the YAML parser ingests the new entries successfully without raising schema errors.
  4. Register any necessary behavior tags or regex matchers in the fuzzing engine.
  5. Add a unit test in `tests/test_catalog.py` to confirm the new bad-input family loads and generates inputs correctly.
- **Ready-to-Post Claim Comment:**
```markdown
Hi team! I would love to help expand the bad-input catalog. 

My plan is to add a new `path_traversal` family block to `bad_inputs.yaml` complete with representative directory traversal payloads and regex patterns, then add corresponding unit tests in `tests/test_catalog.py` to verify proper loading and pattern matching. 

Please assign this to me when you have a moment. Thank you!
```

---

- ### [Aghaz Claude Mods: `protectedPaths`: also check shell commands](https://github.com/arsalankhan786777/aghaz-claude-mods/issues/5) (0 stars)
- **Profile Value:** Highlights security-conscious engineering and systems-level TypeScript design by building guardrails against AI agent file-system bypasses.
- **The Challenge:** High-level `protectedPaths` file checks can be circumvented if the AI agent uses shell redirects (`>`, `>>`) or file-modifying commands (`cp`, `mv`, `rm`, `tee`) targeting protected directories.
- **Technical Plan:**
  1. Locate the tool execution hooks where shell/bash commands are intercepted.
  2. Implement a lightweight shell argument and redirection parser in TypeScript to extract target destination paths from commands (`>`, `>>`, `cp`, `mv`, `rm`, `tee`).
  3. Pass each extracted target path through the existing `isProtectedPath()` security validation function.
  4. Block tool execution and throw a clear security violation error if any path matches a protected rule.
  5. Write comprehensive test cases in `tests/protectedPaths.test.ts` covering both blocked malicious shell commands and allowed safe commands.
- **Ready-to-Post Claim Comment:**
```markdown
Hi maintainers! I would love to contribute a fix for this security bypass. 

I plan to implement a shell argument and redirection parser in TypeScript that inspects bash tool calls for file-modifying commands and output redirects (`>`, `>>`, `cp`, `mv`, `rm`, `tee`), validating any target paths against `protectedPaths` before execution. I will also add unit tests in `tests/protectedPaths.test.ts` to ensure robust coverage. 

Could you please assign this issue to me? Thanks!
```