# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-04)

---

### 1. [Replace native browser error alerts with in-app notifications](https://github.com/Renanuya/buymeatokens-oss/issues/159) • ⭐ 13 stars

* **Profile Value:** Contributing to a production-grade web app with real-world payment and auth utility demonstrates your frontend craftsmanship, UI/UX polish, and commitment to accessible user design.
* **The Challenge:** The application currently relies on jarring, blocking `window.alert()` browser popups for error handling and user feedback. These native dialogs lack styling consistency, block the main thread, and fail mobile accessibility standards.
* **Technical Plan:**
  1. Audit the codebase via `git grep -n "alert("` to map all native alert occurrences.
  2. Integrate or establish a lightweight toast notification context/provider with Tailwind CSS styling and auto-dismissal.
  3. Refactor catch blocks and event handlers to dispatch `toast.error()` with safe error message extraction.
  4. Ensure ARIA attributes (`role="alert"`, `aria-live="polite"`) and responsive layout scaling are correctly applied.
  5. Add unit tests for notification rendering and auto-dismissal using Vitest and React Testing Library.

```markdown
Hi maintainers! I’d love to tackle this issue and clean up the error handling UX. 

My planned approach:
1. Audit all instances of `window.alert()` across the codebase.
2. Leverage/implement an accessible toast notification provider using Tailwind CSS (with proper ARIA live regions and auto-dismissal).
3. Refactor existing error handlers and async flows to replace native popups with smooth in-app toasts.
4. Add unit test coverage for the notification triggers.

Please assign this issue to me so I can get started on a PR!
```

---

### 2. [Command session C ABI and Rust engine foundation](https://github.com/ContributionRich/Narwhal3D/issues/203) • ⭐ 41 stars

* **Profile Value:** Working on a project bridging Python and high-performance Rust via a C ABI demonstrates advanced systems programming, cross-language interop, and robust architectural design.
* **The Challenge:** Establish the core foundational architecture for porting command session logic from Python to Rust, including typed command IDs, opaque session handles, and a versioned, memory-safe C ABI.
* **Technical Plan:**
  1. Define the core Rust `CommandSession` struct and design opaque pointer types (`*mut CommandSession`) for FFI boundaries.
  2. Implement exported C ABI functions (`#[no_mangle]` and `extern "C"`) for session lifecycle management (`narwhal_session_new`, `narwhal_session_free`, etc.).
  3. Create a safe status/result representation (`FfiStatus`) to prevent Rust panics from unwinding across the FFI boundary.
  4. Set up Python `ctypes` loader bindings to verify interoperability with the compiled shared library.
  5. Write rigorous Rust unit tests and Python pytest validation suites checking for clean memory allocation and zero leaks.

```markdown
Hello! I would love to contribute to Narwhal3D by building this foundational C ABI and Rust session architecture.

My planned approach:
1. Implement the opaque `CommandSession` struct in Rust with safe memory allocation/free handlers.
2. Expose versioned C ABI endpoints (`extern "C"`) with guarded error enums to prevent FFI panic unwinding.
3. Wire up Python `ctypes` declarations to load and interact with the dynamic library safely.
4. Add robust Rust unit tests and a pytest integration suite to verify memory safety and lifecycle correctness.

I'd be thrilled to take this on—please assign it to me!
```

---

### 3. [Rust base command protocol with one activated pilot](https://github.com/ContributionRich/Narwhal3D/issues/205) • ⭐ 41 stars

* **Profile Value:** Combining heavy CAD domain logic with a hybrid Python-Rust architecture showcases top-tier algorithmic problem-solving and rigorous engineering competence.
* **The Challenge:** Port the command feed progression logic (input parsing, step progression, cancel/error flows) from Python into Rust and activate a bounded concrete pilot command via minimal host glue.
* **Technical Plan:**
  1. Design a state machine in Rust representing command lifecycles (`Idle`, `WaitingForInput`, `Executing`, `Completed`, `Cancelled`).
  2. Implement progressive input parsing logic for a selected concrete pilot command (e.g., `CreateLine`).
  3. Expose feed interaction functions (`narwhal_feed_input`, `narwhal_get_prompt`) across the C ABI layer.
  4. Update the Python host command loop to pass user inputs directly into the Rust session feed and render prompts.
  5. Write Red-Green Rust unit tests and Python end-to-end integration tests simulating full user interaction sequences.

```markdown
Hi maintainers! Following up on the C ABI groundwork, I'd love to implement the Rust base command protocol and activate the first pilot command here.

My planned approach:
1. Design the command state machine and feed protocol logic in Rust.
2. Implement step-by-step input handling and prompt generation for a pilot command (e.g., `CreateLine`).
3. Expose feed progression methods through the C ABI layer.
4. Hook up the Python host glue to route terminal inputs directly into the Rust engine.
5. Add comprehensive unit and integration tests covering successful execution and error/cancel flows.

Please assign this issue to me, and I'll get started!
```