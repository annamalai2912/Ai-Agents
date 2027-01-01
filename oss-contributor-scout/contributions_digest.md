# 🚀 Open-Source Contribution Opportunities (Generated 2027-01-01)

- ### [Control the replay with the keyboard](https://github.com/Viranshul-P/arena/issues/15) (Viranshul-P/arena)
  - **Profile Value:** Showcases advanced frontend event-scoping and robust end-to-end testing practices (`vitest`/Playwright).
  - **The Challenge:** Users cannot control game replays using keyboard shortcuts (Space, Left/Right arrows), causing poor UI/UX during match analysis.
  - **Technical Plan:**
    1. Open `apps/web/src/components/ReplayPlayer.tsx` and ensure the container div has `tabIndex={0}` for focus handling.
    2. Attach an `onKeyDown` event listener (or a `useEffect` hook) mapping `Space` to play/pause and arrow keys to turn stepping.
    3. Call `e.preventDefault()` on handled keys to prevent global window hijacking.
    4. Implement an E2E test in `apps/web/e2e/arena.spec.ts` loading a match, focusing the container, and asserting playback changes via keystrokes.
  - **Ready-to-Post Claim Comment:**
    ```markdown
    Hi maintainers! I'd love to tackle this issue. 

    My planned approach is to make the replay container focusable in `apps/web/src/components/ReplayPlayer.tsx`, bind `Space` and arrow keys to the player state handlers while calling `e.preventDefault()` to avoid global scroll/navigation hijacking, and add a corresponding Playwright E2E test in `apps/web/e2e/arena.spec.ts`. 

    Please assign this to me if you're happy with this direction!
    ```

- ### [feat(doctor): verify configured MCP JSON syntax and flag corrupt tool configs](https://github.com/GreatJack12/slim-ctx/issues/85) (GreatJack12/slim-ctx)
  - **Profile Value:** Highlights your capability in AI-adjacent tooling (Model Context Protocol) and secure, defensive error handling.
  - **The Challenge:** The CLI `doctor` command fails to gracefully identify malformed JSON configuration files (like Cursor or Claude Desktop `mcp.json`).
  - **Technical Plan:**
    1. Inspect `src/doctor.js` to locate where MCP settings files are loaded and parsed.
    2. Wrap file parsing blocks in `try...catch` statements to catch `SyntaxError` exceptions from `JSON.parse()`.
    3. Construct a safe diagnostic check failure message that flags the file without leaking raw file contents or sensitive user tokens.
    4. Add a unit test in `src/__tests__/doctor.test.js` using a temporary malformed JSON file to verify proper reporting and fix hints.
  - **Ready-to-Post Claim Comment:**
    ```markdown
    Hello! I would like to pick up this issue. 

    I plan to update `runDoctor()` in `src/doctor.js` with a `try...catch` around JSON parsing to safely flag malformed config files without leaking sensitive tokens. I will also add a comprehensive unit test using a temporary corrupt config file in `src/__tests__/doctor.test.js`. 

    Could you please assign this issue to me?
    ```

- ### [Break very long words in footers](https://github.com/JpCurada/exploralytics/issues/6) (JpCurada/exploralytics)
  - **Profile Value:** Demonstrates strong string-parsing algorithms and meticulous data-visualization library maintenance in Python.
  - **The Challenge:** Chart footers generated via `add_footer` overflow small layouts when containing long unbroken strings/URLs because wrapping currently splits exclusively on whitespace.
  - **Technical Plan:**
    1. Review `_wrap_html` inside `exploralytics/utils.py`.
    2. Update the wrapping logic to check word lengths against line limits and hard-break excessively long unbroken words.
    3. Ensure string parsing distinguishes between visible text and HTML tags/attributes to avoid corrupting markup.
    4. Add robust unit tests in `tests/test_utils.py` covering standard strings, extremely long unbroken URLs, and HTML-tagged strings.
  - **Ready-to-Post Claim Comment:**
    ```markdown
    Hi maintainers, I'm interested in contributing a fix for this bug. 

    I plan to refine `_wrap_html` in `exploralytics/utils.py` to handle word-length constraints on unbroken strings while safely preserving underlying HTML markup tags. I will also add corresponding unit tests in `tests/test_utils.py` covering tagged and untagged long strings. 

    May I please be assigned to this issue?
    ```