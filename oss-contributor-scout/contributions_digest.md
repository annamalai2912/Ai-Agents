# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-12)

---

### [Fix `AuthService` `STELLAR_NETWORK` case mismatch silently falling back to `Networks.TESTNET`](https://github.com/legend-esc/carbonchain/issues/1520) (⭐ 19)

- **Profile Value:** Demonstrates backend maturity and precision handling cryptographic/blockchain network configurations in a production-grade climate-tech web3 platform.
- **The Challenge:** `STELLAR_NETWORK` configuration inputs suffer from case-sensitivity variations (e.g. `"testnet"` vs `"TESTNET"`), causing unhandled values to silently fall back to `Networks.TESTNET` instead of normalizing or throwing explicit configuration errors.
- **Technical Plan:**
  1. Inspect `api/src/config/env-validation.ts`, `auth.service.ts`, and `stellar.service.ts`.
  2. Implement a robust string normalization helper converting inputs via `val?.trim().toUpperCase()`.
  3. Replace silent fallbacks with explicit mapping to `Networks.PUBLIC` / `Networks.TESTNET` and throw an error for unrecognized strings.
  4. Add comprehensive unit tests verifying valid and invalid network strings.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi maintainers! I would love to tackle this issue. I plan to add proper case normalization for `STELLAR_NETWORK` across the environment validation and Stellar services, replace the silent fallback with explicit error throwing on invalid network strings, and add unit test coverage. Could you please assign this issue to me?
  ```

---

### [Add `class-validator` DTOs and return HTTP 400 (not 500) on `/auth/refresh`, `/auth/introspect`, and `/auth/unlock`](https://github.com/legend-esc/carbonchain/issues/1519) (⭐ 19)

- **Profile Value:** Showcases advanced NestJS enterprise architecture skills, robust API validation design, and correct HTTP status code handling (`400 Bad Request` vs `500`).
- **The Challenge:** Endpoints `/auth/refresh`, `/auth/introspect`, and `/auth/unlock` lack `class-validator` DTOs, causing malformed payloads to crash deeper in service logic and return unhandled `500 Internal Server Errors`.
- **Technical Plan:**
  1. Create explicit DTO classes (`RefreshAuthDto`, `IntrospectAuthDto`, `UnlockAuthDto`) in `api/src/auth/dto/`.
  2. Decorate the corresponding endpoints in `api/src/auth/auth.controller.ts` with these DTOs.
  3. Verify global validation pipe configuration in `main.ts` with `whitelist: true` and `transform: true`.
  4. Add E2E tests verifying that invalid payloads correctly return `400 Bad Request`.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi there! I'd like to pick up this issue. I will implement the missing `class-validator` DTOs for the auth refresh, introspect, and unlock endpoints, ensure proper global validation pipe handling to return HTTP 400 on bad requests, and add corresponding E2E tests. Please assign this to me when you have a moment!
  ```

---

### [[Bug]: Extra padding to the left in consent page](https://github.com/devopness/devopness/issues/3940) (⭐ 587)

- **Profile Value:** Contributes a polished UI/UX bug fix directly to an active, high-star infrastructure and AI DevOps platform used by real developers during onboarding.
- **The Challenge:** The consent prompt page during onboarding features an unintended extra left padding or margin misalignment, throwing off standard visual card centering.
- **Technical Plan:**
  1. Reproduce the UI flaw locally by navigating to the consent page during onboarding.
  2. Use browser DevTools to isolate the container wrapping the consent card and identify offending margin/padding utility classes or flex alignment rules.
  3. Clean up the template or CSS rules in the Vue component to properly center the card and preserve responsive breakpoints.
  4. Run component/E2E test suites to check for visual or layout regressions.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi team! I'd love to resolve this UI layout bug. I'll inspect the consent view component to fix the asymmetrical left padding, verify responsiveness across viewports, and run the test suite. Could you please assign this issue to me?
  ```