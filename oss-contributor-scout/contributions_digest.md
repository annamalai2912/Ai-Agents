# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-23)

---

### 1. Add a test file for the `stripe-webhook-unverified` check
* **Repo & Issue:** [`erdellll/preflight` #198](https://github.com/erdellll/preflight/issues/198) ⭐ 4 stars
* **Profile Value:** Demonstrates strong attention to detail in security engineering and unit testing, proving you know how to validate and prevent regressions in pre-launch web security checks.
* **The Challenge:** The codebase includes a security rule to catch unverified Stripe webhooks in Node.js applications, but lacks its corresponding test suite file (`tests/rules/stripe-webhook-unverified.test.js`).
* **Technical Plan:**
  1. Inspect `src/rules/stripe-webhook-unverified.js` to understand the exact AST patterns and heuristics the rule flags.
  2. Review existing rule tests in `tests/rules/` to follow the project's testing framework conventions.
  3. Draft failing (vulnerable) test cases containing Express routes that parse request bodies without raw body middleware or signature checks.
  4. Draft passing (secure) test cases containing proper `stripe.webhooks.constructEvent` validation flows.
  5. Create `tests/rules/stripe-webhook-unverified.test.js` and run the local test runner to verify everything passes.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hi @erdellll! I'd love to pick up this issue and add the missing test file for the `stripe-webhook-unverified` rule. 

  My plan is to review the rule logic in `src/rules/stripe-webhook-unverified.js`, model the test cases after your existing rule tests in `tests/rules/`, and cover both negative fixtures (unverified `req.body` usage) and positive fixtures (`stripe.webhooks.constructEvent` implementations). 

  Could you please assign this issue to me? Thanks!
  ```

---

### 2. Scanner: unlimited uploads in Python (Extend rule DUR009)
* **Repo & Issue:** [`Chouchoula/kit-vibe-agentique` #4](https://github.com/Chouchoula/kit-vibe-agentique/issues/4) ⭐ 0 stars
* **Profile Value:** Showcases advanced language comprehension and secure coding awareness by writing custom static analysis detection rules for popular Python web frameworks.
* **The Challenge:** Rule `DUR009` currently flags unconstrained file uploads in Node.js, but needs to be extended to detect Flask apps missing `MAX_CONTENT_LENGTH` and FastAPI endpoints using `UploadFile` without size checks.
* **Technical Plan:**
  1. Locate the definition of rule `DUR009` within the scanner package structure.
  2. Implement detection logic for Flask to identify initializations lacking `app.config['MAX_CONTENT_LENGTH']`.
  3. Implement detection logic for FastAPI to flag route handlers accepting `UploadFile` or raw bytes without explicit size validation limits.
  4. Add corresponding "bad" and "good" Python test fixtures for both Flask and FastAPI.
  5. Run the scanner against the new test fixtures to verify accurate rule triggering and zero false positives.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hi @Chouchoula! I would like to tackle this issue and extend rule `DUR009` to support Python web frameworks.

  My proposed approach:
  1. Locate the `DUR009` rule module and review existing pattern-matching patterns.
  2. Implement checks for Flask (`MAX_CONTENT_LENGTH` configuration check) and FastAPI (`UploadFile` body size validation check).
  3. Add robust positive and negative test fixtures for both frameworks.
  4. Run the local test suite to ensure clean detection.

  Please assign this to me when you have a moment. Thanks!
  ```

---

### 3. Erase/recover for nRF52, nRF53 and nRF91, not only nRF54L
* **Repo & Issue:** [`jizzzzz/swd-flasher` #3](https://github.com/jizzzzz/swd-flasher/issues/3) ⭐ 1 star
* **Profile Value:** Highlights low-level systems programming competence, microcontrollers hardware flashing via GPIO, and embedded register-level tooling experience.
* **The Challenge:** The `swd-flasher` tool currently handles chip erase and recovery sequences exclusively for the Nordic nRF54L series, lacking support for the register maps and AP configurations of nRF52, nRF53, and nRF91 series.
* **Technical Plan:**
  1. Research and map out differences in CTRL-AP base addresses and command codes across nRF52, nRF53, and nRF91 families.
  2. Refactor the chip flasher class/module to support family-agnostic or parameterized target selection (`--family`).
  3. Implement family-specific OpenOCD command sequences and register write logic for the new chips.
  4. Update the `--dry-run` CLI mode to correctly print out the generated OpenOCD scripts for each chip family.
  5. Add corresponding validation test cases inside `test_swd_flasher.py`.
* **Ready-to-Post Claim Comment:**
  ```markdown
  Hi @jizzzzz! I'm interested in implementing chip erase and recovery support for the nRF52, nRF53, and nRF91 series.

  My planned approach:
  1. Structure a family parameter in the CLI (`--family`) to handle distinct Nordic CTRL-AP register maps and AP indices.
  2. Implement the specific OpenOCD command sequences for nRF52, nRF53, and nRF91.
  3. Extend `--dry-run` support to output and verify the correct script commands for each family.
  4. Add unit test coverage in `test_swd_flasher.py`.

  I'd love it if you could assign this issue to me. Thank you!
  ```