# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-07)

---

### 1. Show generation time in `distill eval`
* **Repo & Issue:** [`modelpath-dev/Distill` #2](https://github.com/modelpath-dev/Distill/issues/2) (1 star)
* **Profile Value:** Contributing to an emerging AI developer-tooling project demonstrates competency in modern local LLM workflows, custom evaluation metrics, and CLI performance optimization.
* **The Challenge:** The `distill eval` command currently outputs match, format, and code-parse scores, but lacks visibility into performance costs—specifically, how fast generation is occurring per sample.
* **Technical Plan:**
  1. **Instrument Evaluation Loop (`src/distill/evals.py`):** Import `time` or `time.perf_counter` to wrap generation calls and record execution times in a list.
  2. **Calculate Median:** Use `statistics.median()` once the loop finishes and include `median_generation_time` in the returned evaluation metrics.
  3. **Update CLI Renderer (`src/distill/cli.py`):** Format and display the new generation time metric alongside existing evaluation scores.
  4. **Handle Edge Cases:** Ensure empty evaluation datasets gracefully default to `0.0` or `N/A`.
* **Ready-to-Post Claim Comment:**
```markdown
Hi maintainers! I would love to tackle this issue to help bring performance visibility to `distill eval`. 

My planned approach:
1. Instrument the generation loop in `src/distill/evals.py` using `time.perf_counter` to capture per-sample generation durations.
2. Calculate the median generation time and append it to the metrics dictionary.
3. Update the CLI output formatter in `src/distill/cli.py` to neatly display the median time alongside current scores.
4. Add unit tests with mocked delays to verify metric calculation accuracy.

Please assign this to me if this sounds good, and I'll have a PR ready shortly!
```

---

### 2. Train on Linux with an NVIDIA GPU
* **Repo & Issue:** [`modelpath-dev/Distill` #3](https://github.com/modelpath-dev/Distill/issues/3) (1 star)
* **Profile Value:** Successfully abstracting a machine learning backend from Apple Silicon (`mlx-lm`) to the Hugging Face ecosystem (`transformers`, `peft`, `torch`) is an exceptional portfolio piece proving deep architecture design and cross-platform systems engineering skills.
* **The Challenge:** The core engine (`src/distill/engine.py`) is tightly coupled to Apple Silicon via `mlx-lm`. Linux users with NVIDIA hardware cannot run training, fine-tuning, or generation tasks.
* **Technical Plan:**
  1. **Define Backend Abstraction:** Review `src/distill/engine.py` methods (`train`, `fuse`, `generate`) and design a modular dispatcher or strategy pattern based on hardware availability.
  2. **Implement HF/PEFT Backend:** Create a secondary backend module (`src/distill/backends/hf_backend.py`) implementing the same contract using `transformers.AutoModelForCausalLM` and `peft`.
  3. **Manage Dependencies:** Update `pyproject.toml` to safely add conditional or optional Linux/NVIDIA dependencies (`torch`, `transformers`, `peft`, `accelerate`) without breaking Apple Silicon installs.
  4. **Wire Device Detection:** Auto-detect hardware or allow manual overrides via config/CLI, falling back appropriately.
* **Ready-to-Post Claim Comment:**
```markdown
Hello! I'm interested in helping expand Distill's hardware support to Linux and NVIDIA GPUs. 

My planned approach:
1. Design a clean backend abstraction interface in `src/distill/engine.py` to cleanly separate execution flows.
2. Implement a secondary Hugging Face / PEFT-based backend (`transformers`, `peft`, `torch`) mirroring the existing MLX contract.
3. Update `pyproject.toml` to cleanly manage optional CUDA dependencies.
4. Add unit tests and verify integration logic against non-Apple Silicon environments.

I'd be thrilled to take this on—please let me know if I can get assigned!
```

---

### 3. Improve note creation
* **Repo & Issue:** [`atomic-junky/antra-workspace` #1](https://github.com/atomic-junky/antra-workspace/issues/1) (0 stars)
* **Profile Value:** Perfect entry point into Obsidian plugin development and TypeScript state/UI handling, showcasing clean event-driven UI updates and direct value delivery to end users.
* **The Challenge:** Currently, note creation blindly dumps newly created notes at the root of the vault. Users need an interactive dialog box for immediate editing and structured destination selection.
* **Technical Plan:**
  1. **Create Interactive Modal (`src/modals/NoteCreationModal.ts`):** Extend Obsidian's built-in `Modal` class to build a clean form UI with title and destination folder inputs.
  2. **Hook into Commands (`main.ts`):** Update the note creation command handler to open `NoteCreationModal` instead of instantly dumping a raw root note.
  3. **Handle Submission & Vault Interaction:** Validate title input on submit, create the note in the chosen directory via Obsidian's `vault.create()`, and automatically open it in the active workspace leaf.
  4. **UX Polish:** Add key listeners (e.g., `Enter` to submit).
* **Ready-to-Post Claim Comment:**
```markdown
Hi there! I would love to improve the note creation workflow by introducing an interactive creation dialog.

My planned approach:
1. Implement an extension of Obsidian's `Modal` class (`src/modals/NoteCreationModal.ts`) featuring title and folder selection fields.
2. Bind the command registry in `main.ts` to trigger this modal instead of dumping notes directly at the root.
3. Use Obsidian's vault and workspace APIs to create the note in the user-specified directory and immediately open it in the editor.
4. Test locally inside an Obsidian test vault.

Please assign this issue to me if you're happy with this plan!
```