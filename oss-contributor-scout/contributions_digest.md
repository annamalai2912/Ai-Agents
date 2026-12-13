# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-13)

---

### 1. [Filter the trace page by kind of event](https://github.com/FarukValjevac/Harness-Lab/issues/147) • ⭐ *Not specified*
- **Profile Value:** Showcasing a merged PR that builds intuitive developer tooling for inspecting LLM agent traces demonstrates high-demand frontend and debugging UX skills to prospective employers.
- **The Challenge:** The generated HTML trace page currently renders all agent events (model calls, tool calls, reviews) in a continuous log without any filtering controls.
- **Technical Plan:**
  1. Inspect how trace event objects are serialized and ensure each container has a `data-kind` attribute.
  2. Inject a clean UI filter toolbar at the top of the generated HTML template.
  3. Implement lightweight vanilla JavaScript to toggle element visibility based on selected filter buttons.
  4. Style the active and hover states using inline CSS.
  5. Run `uv run pytest tests/test_trace.py` and add a new test asserting the presence of filter elements and data attributes.
- **Ready-to-Post Claim Comment:**
```markdown
Hi maintainers! I'd love to tackle this issue. 

My planned approach is to inject a lightweight filter toolbar into the HTML trace generator template and add vanilla JavaScript to dynamically show/hide `.event-card` elements based on their `data-kind` attribute. I'll also add a unit test in `tests/test_trace.py` to ensure the correct filter buttons and data attributes are rendered.

Please assign this to me when you get a chance!
```

---

### 2. [French: missing space before the colon in titles](https://github.com/opalehq/S.O.K/issues/241) • ⭐ *Not specified*
- **Profile Value:** Contributing internationalization fixes demonstrates meticulous attention to detail and a commitment to polished, professional user experiences across global markets.
- **The Challenge:** French localization strings and UI templates display colons without the required preceding non-breaking space (e.g., `Titre: Sous-titre` instead of `Titre : Sous-titre`), violating typographical standards.
- **Technical Plan:**
  1. Locate French localization files (`.json`, `.yaml`) or template strings containing colons.
  2. Audit all relevant keys and values where titles or metadata use colons.
  3. Update strings to incorporate proper French spacing (` :`).
  4. Inspect any Python/JS string formatting helpers that dynamically append colons and fix them accordingly.
  5. Run test suites and verify changes via `git diff`.
- **Ready-to-Post Claim Comment:**
```markdown
Hello! I would love to pick this up and clean up the French typographical spacing.

My plan is to audit the French localization and template files, locate strings where colons lack the correct preceding space, and update them to follow proper French typographic standards. I'll also verify everything passes the project's test suite.

Could you please assign this issue to me? Thanks!
```

---

### 3. [[operations] The alert canary's self-heal comment block still teaches the falsified "409/404 count as done" reading](https://github.com/kubestellar/docs/issues/7957) • ⭐ *Not specified*
- **Profile Value:** Contributing to CNCF-adjacent infrastructure projects and cleaning up CI/CD pipeline documentation highlights strong engineering rigor and operational awareness.
- **The Challenge:** The GitHub Actions workflow file (`.github/workflows/alert-canary.yml`) contains an outdated comment block that inaccurately claims HTTP status codes `409` and `404` count as "done", contradicting recent bug-fix logic.
- **Technical Plan:**
  1. Review `.github/workflows/alert-canary.yml` to understand how `409` and `404` status codes are handled in the actual step logic.
  2. Rewrite the stale comment block to accurately document the current error-handling or retry behavior.
  3. Check for any supporting markdown docs referencing this canary behavior and update them for consistency.
  4. Validate YAML syntax and submit the PR with a clear reference to issue `#7957`.
- **Ready-to-Post Claim Comment:**
```markdown
Hi team, I'd like to help resolve this documentation discrepancy.

I plan to inspect `.github/workflows/alert-canary.yml`, update the outdated self-heal comment block to accurately reflect how `409`/`404` status codes are evaluated, and ensure any related markdown docs are aligned. 

Please assign this issue to me and I'll get a PR up shortly!
```