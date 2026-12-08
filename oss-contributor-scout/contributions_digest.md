# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-08)

---

### [A limit passed in the model settings never reaches the model: query2doc, HyDE and the other enhancers run with no limit](https://github.com/dolev31/lasagna/issues/120) — `dolev31/lasagna` (⭐ 38)
- **Profile Value:** Enhances your portfolio by showcasing advanced backend debugging and parameter propagation skills within a specialized RAG compositionality testing framework.
- **The Challenge:** Model configuration settings (such as limits or `max_tokens`) specified by users do not propagate down to underlying LLM provider APIs in enhancers like HyDE, query2doc, CRAG grading, and agentic refinement.
- **Technical Plan:**
  1. Trace data flow from `resolve_model_settings` to LLM instantiation wrappers.
  2. Locate model builder methods (e.g., `_build_chat_model`) within the affected enhancer modules (`hyde.py`, `query2doc.py`, etc.).
  3. Update initialization signatures to explicitly unpack and forward model settings and limits.
  4. Write a reproducible failing `pytest` test case to verify the fix and run the test suite.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi @dolev31! I would love to tackle this issue. 

  I've reviewed the codebase and identified that while `resolve_model_settings` collects configurations, the underlying enhancers (like HyDE and query2doc) currently omit forwarding these parameters during chat model instantiation. 

  **Planned Approach:**
  1. Trace and update the `_build_chat_model` / instantiation flow across the affected enhancers to properly unpack settings dictionaries and keyword arguments.
  2. Write a regression test in `tests/test_enhancers.py` to ensure generation limits and parameters correctly reach the model client.
  3. Validate everything with `pytest`.

  Could you please assign this issue to me?
  ```

---

### [[ENH] Performance improvements to onboard algorithms](https://github.com/sktime/sktime/issues/11375) — `sktime/sktime` (⭐ 10,117)
- **Profile Value:** Adds a high-impact performance optimization badge from a globally recognized 10k+ star machine learning repository to your professional profile.
- **The Challenge:** Selected time-series estimators contain algorithmic or implementation bottlenecks (such as unvectorized loops or redundant pandas index lookups) that degrade runtime performance and increase memory usage.
- **Technical Plan:**
  1. Select an onboard estimator and establish a baseline performance benchmark using profiling tools (`cProfile`, `timeit`, or `pytest-benchmark`).
  2. Identify computational bottlenecks (e.g., nested loops over DataFrames).
  3. Optimize implementation by leveraging vectorized NumPy/SciPy operations or pre-allocating arrays.
  4. Run existing test suites and verify performance gains without regression in numerical accuracy.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hello maintainers! I'd love to contribute to `sktime` by working on performance optimizations for one of the onboard algorithms.

  **Planned Approach:**
  1. Profile a target estimator to isolate current bottlenecks (e.g., redundant indexing or unvectorized loops).
  2. Refactor the hotspot logic using vectorized NumPy operations and efficient memory allocations.
  3. Run comprehensive before/after benchmarks and ensure all existing unit tests in `sktime/.../tests/` pass successfully.

  Please let me know if there's a specific estimator you'd prefer I focus on, and feel free to assign this issue to me!
  ```

---

### [Add `DELETE /contracts/:id`](https://github.com/cyfer-codes/stellarlens/issues/7) — `cyfer-codes/stellarlens` (⭐ 3)
- **Profile Value:** Demonstrates robust enterprise-grade backend CRUD design, proper HTTP status code management, and relational database integrity handling in NestJS/TypeScript.
- **The Challenge:** The API lacks an endpoint to delete a smart contract record by its ID, requiring both a new controller route and supporting service-layer deletion logic with proper `204`/`404` error handling.
- **Technical Plan:**
  1. Implement a `@Delete(':id')` route with `@HttpCode(HttpStatus.NO_CONTENT)` in `contracts.controller.ts`.
  2. Add a `remove(id: string)` method in `contracts.service.ts` to check existence and throw `NotFoundException` if missing before executing deletion.
  3. Handle relational integrity and cascade constraints appropriately.
  4. Write unit and integration test cases covering successful deletions and 404 error scenarios.
- **Ready-to-Post Claim Comment:**
  ```markdown
  Hi @cyfer-codes! I would love to pick up this feature implementation.

  **Planned Approach:**
  1. Add the `@Delete(':id')` endpoint with proper HTTP status decorators (`204 No Content`) in `contracts.controller.ts`.
  2. Implement the corresponding `remove(id)` business logic in `contracts.service.ts`, ensuring proper `NotFoundException` handling and clean database record removal.
  3. Add unit/integration tests to verify both success and error response cases.

  Could you please assign this issue to me?
  ```