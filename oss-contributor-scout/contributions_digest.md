# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-28)

---

### 1. [TheVicky1/Pact_OS#950 — [Data] Add Generic Bi-Directional Key-Value BiMap Utility](https://github.com/TheVicky1/Pact_OS/issues/950) *(61 stars)*

- **Profile Value:** Showcases advanced data structure design, strict invariant enforcement, and zero-dependency TypeScript expertise directly on your public profile.
- **The Challenge:** Implement a generic `BiMap<K, V>` utility class that maintains two internal maps (`forward` and `inverse`) to guarantee $O(1)$ lookups in both directions while strictly enforcing a 1-to-1 bijection invariant.
- **Technical Plan:**
  1. Create `src/datastructures/bimap.ts` exporting the generic class `BiMap<K, V>`.
  2. Instantiate private internal maps: `forward = new Map<K, V>()` and `inverse = new Map<V, K>()`.
  3. Implement mutation methods (`set`, `delete`, `clear`) with strict bi-directional invariant checks and cleanup.
  4. Implement $O(1)$ query and lookup methods (`get`, `getKey`, `hasKey`, `hasValue`, `size`).
  5. Implement collection iterators (`keys`, `values`, `entries`, `Symbol.iterator`) for native loop compatibility.
  6. Add a comprehensive unit test suite in `tests/bimap.test.ts`.

```markdown
Hi maintainers! I'd love to tackle this issue and contribute the generic Bi-Directional `BiMap` utility to Pact_OS.

My planned approach:
1. Implement a zero-dependency `BiMap<K, V>` class in `src/datastructures/bimap.ts` utilizing dual internal maps (`forward` and `inverse`) to guarantee $O(1)$ lookups in both directions.
2. Ensure strict 1-to-1 bijection invariant enforcement inside mutation methods (`set`, `delete`, `clear`).
3. Support native iteration protocols (`Symbol.iterator`, `entries`, `keys`, `values`).
4. Add robust unit test coverage in `tests/bimap.test.ts` covering CRUD operations, invariants, and edge cases.

Please assign this issue to me so I can open a pull request!
```

---

### 2. [TheVicky1/Pact_OS#949 — [Text] Add Deterministic Markdown Table Generator & Column Aligner](https://github.com/TheVicky1/Pact_OS/issues/949) *(61 stars)*

- **Profile Value:** Demonstrates bulletproof text processing, rigorous edge-case sanitization, and robust error handling in a clean, production-grade utility module.
- **The Challenge:** Build a pure, zero-dependency Markdown table formatting utility that handles column alignment (`left`, `center`, `right`), escapes special characters like pipes (`\|`), computes accurate column padding, and throws precise `TypeError` and `RangeError` exceptions on invalid inputs.
- **Technical Plan:**
  1. Define configuration interfaces and alignment types (`'left' | 'center' | 'right'`) in a new utility module.
  2. Implement input validation checks throwing explicit `TypeError` and `RangeError` for malformed rows or mismatched column lengths.
  3. Implement cell sanitization logic (stringifying cells and escaping unescaped pipe characters `\|`).
  4. Compute maximum column widths and construct the header, delimiter, and data rows with proper alignment padding.
  5. Add a comprehensive unit test suite in `tests/markdown-table.test.ts`.

```markdown
Hi maintainers! I'd love to implement the deterministic Markdown table generator and column aligner for Pact_OS.

My planned approach:
1. Create a pure, zero-dependency text utility that accepts headers, rows, and alignment configurations.
2. Add rigorous input validation throwing precise `TypeError` and `RangeError` exceptions for mismatched lengths or invalid types.
3. Implement robust pipe-escaping (`\|`), column width calculation, and alignment padding (`left`, `center`, `right`).
4. Add a complete test suite in `tests/markdown-table.test.ts` verifying all formatting edge cases.

Please assign this issue to me so I can get started!
```

---

### 3. [tensorpass/aiconnect#322 — WebMCP 1: register a ToolSource's tools through document.modelContext](https://github.com/tensorpass/aiconnect/issues/322) *(1,230 stars)*

- **Profile Value:** Highlights cutting-edge AI tooling infrastructure development, advanced TypeScript proficiency, and hands-on integration with emerging browser APIs on a popular open-source SDK.
- **The Challenge:** Build client-side integration logic to register a `ToolSource`'s tools dynamically via browser model context APIs (`document.modelContext` or `navigator.modelContext`), complete with schema formatting, execution handler wrapping, unregistration cleanups, and graceful environment fallbacks.
- **Technical Plan:**
  1. Define ambient TypeScript typings for WebMCP browser extensions (`document.modelContext` / `navigator.modelContext`).
  2. Implement an environment detection helper ensuring safe execution in both browser and server-side environments.
  3. Create tool source registration logic that transforms tool definitions into required JSON schemas and registers execution handlers.
  4. Implement unregistration and cleanup handlers to prevent stale tool definitions or memory leaks.
  5. Add a robust test suite with environment mocking in `tests/webmcp.test.ts`.

```markdown
Hi maintainers! I would love to contribute to the WebMCP epic by implementing tool registration through `document.modelContext`.

My planned approach:
1. Define ambient TypeScript typings for browser model context APIs (`document.modelContext` / `navigator.modelContext`).
2. Implement robust environment detection and safe graceful degradation for non-browser runtimes.
3. Build the `ToolSource` registration utility to map schemas, wrap execution handlers, and manage cleanup/unregistration.
4. Add comprehensive unit tests with global object mocking in `tests/webmcp.test.ts`.

Please assign this issue to me so I can open a pull request!
```