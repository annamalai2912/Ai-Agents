# 🚀 Open-Source Contribution Opportunities (Generated 2026-12-06)

---

### ### [perf(robotwin): send RoboTwin Policy requests over MessagePack](https://github.com/MINT-SJTU/RoboScope-Kit/issues/146) • ⭐ 105
- **Profile Value:** Showcases high-performance systems engineering and latency reduction on cutting-edge robotics benchmark tools.
- **The Challenge:** The RoboTwin benchmark launcher communicates policy requests using JSON over sockets, causing ~10 ms latency due to high-dimensional observation images. The rest of the codebase already supports fast binary framing (`RSKM` MessagePack).
- **Technical Plan:**
  1. Import MessagePack framing and stream utilities from `roboscope_kit.protocol` into `benchmarks/robotwin/roboscope_robotwin_launcher.py`.
  2. Refactor `PolicySocketClient` to remove manual `json.dumps`/`json.loads`.
  3. Wrap request payloads in the binary `RSKM` frame header and unpack responses efficiently.
  4. Ensure observation NumPy arrays maintain correct dtypes across the wire.
  5. Test performance improvements with a local `PolicyServer` instance.
- **Ready-to-Post Claim Comment:**
```markdown
Hi maintainers! I'd love to tackle this issue and migrate the RoboTwin policy launcher to use MessagePack framing. 

My planned approach:
1. Import binary protocol helpers from `roboscope_kit.protocol` into `benchmarks/robotwin/roboscope_robotwin_launcher.py`.
2. Refactor `PolicySocketClient` to replace JSON serialization with `RSKM` binary framing and MessagePack packing/unpacking.
3. Verify type integrity for observation tensors and validate that round-trip latency drops to sub-millisecond levels (~0.19 ms).

Could you please assign this issue to me? Thanks!
```

---

### ### [Plan in bf16 autocast](https://github.com/HappyFox001/CleanJepa/issues/39) • ⭐ 430
- **Profile Value:** Demonstrates deep learning optimization proficiency, PyTorch autocast mechanics, and GPU performance tuning.
- **The Challenge:** Planning rollouts currently default to `FP32`, limiting throughput and memory efficiency. We need to integrate `torch.autocast` (`bf16`) while ensuring loss computations, costs, and elite weighting remain in stable `FP32`.
- **Technical Plan:**
  1. Update planner configurations to accept autocast options (`use_autocast`, `dtype`).
  2. Wrap world model rollout forward passes in `with torch.autocast(device_type="cuda", dtype=config.dtype):`.
  3. Explicitly isolate distance calculations, reductions, and elite sorting operations in `FP32`.
  4. Create a benchmarking script to measure planning iteration throughput.
  5. Write unit tests checking CPU/GPU numerical equivalence against baseline `FP32`.
- **Ready-to-Post Claim Comment:**
```markdown
Hello! I would love to work on implementing `bf16` autocast for planning rollouts.

My planned approach:
1. Extend planner configuration classes to accept autocast flags and dtypes.
2. Wrap rollout forward passes with `torch.autocast` while ensuring loss calculations, cost aggregations, and elite weighting are explicitly kept in `FP32`.
3. Add a speed-benchmark recipe and write unit tests to verify numerical equivalence against baseline `FP32` within acceptable tolerances.

Please assign this to me when you have a moment. Thank you!
```

---

### ### [sql-node: test commit, the queue after a failure, and a database on disk](https://github.com/DojoCodingLabs/hermit/issues/270) • ⭐ 21
- **Profile Value:** Highlights meticulous testing discipline, boundary testing, and async queue verification for local-first TypeScript agent runtimes.
- **The Challenge:** The `packages/sql-node` SQLite-over-Node implementation needs expanded test coverage for transaction commits, queue recovery after failures, and disk persistence without modifying core production code.
- **Technical Plan:**
  1. Inspect `packages/sql-node/test/index.test.ts`.
  2. Implement test case for atomic transaction commits.
  3. Implement test case ensuring the async queue recovers gracefully after a query failure.
  4. Implement test case for temporary file-backed disk persistence (`fs.mkdtempSync`).
  5. Implement test cases for multi-statement execution, empty queries, and closed-state error handling.
  6. Run `npm test` and ensure proper cleanup of temporary files.
- **Ready-to-Post Claim Comment:**
```markdown
Hi maintainers! I'd love to help expand the test suite for `sql-node`.

My planned approach (leaving `index.ts` strictly untouched):
1. Add the 6 requested integration tests inside `packages/sql-node/test/index.test.ts`.
2. Cover transaction commits, async queue resilience after execution failures, persistent disk databases using temporary directories, multi-statement execution, empty queries, and closed-state error handling.
3. Run the test suite and verify resource cleanup.

Could you please assign this issue to me? Thanks!
```