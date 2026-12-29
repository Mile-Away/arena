# LiyanLabs 0.2.0 on moonshotai/kimi-k3

- Harness name: LiyanLabs
- Version: 0.2.0
- Model: moonshotai/kimi-k3
- Public dashboard link: https://hub.harborframework.com/jobs/47d3f697-4e24-458b-9cad-0b971157f6d2

## Notes

### Run Configuration
- **Harness:** LiyanLabs CLI Harness (`liyan-harness` `0.2.0`, standalone Go ReAct engine reusing `service/pkg/core` agent loop, context compaction, and patch tools)
- **Dataset:** `frontier-harness-eval/frontier-harness-eval-lite@v1.0.0` (`sha256:0919628f073a5e596e75361b3a1426c0dc9e4c76540487c5454c120463338463`, 25 tasks × 4 attempts = 100 trials)
- **Runner:** Harbor CLI `0.32.0` (`-e docker -n 5 -k 4 --max-retries 0 --timeout-multiplier 1.0`, custom Harbor adapter `liyan_agent:LiyanHarnessAgent`)
- **Model & Provider:** `kimi-k3` via OpenAI-compatible gateway (`reasoning_effort: "max"`, `max_tokens: 65536`, `context_window: 185000`, native same-model `read_image` tool for multimodal tasks — no auxiliary or second model used)
- **Run date:** 2026-12-29

### Observed Summary (Arena Kimi-K3 List Price: `$3.00 / $0.30 / $15.00` per 1M tokens)

| Metric | Value |
| --- | --- |
| Pass@1 | **90 / 100 (90.0%)** (`0` errored/timed-out trials, `0` retries) |
| Pass@2 / Pass@4 | **93.3%** / **96.0%** (`24/25` tasks solved, `21/25` at `4/4`) |
| Prompt Cache Hit Rate | **88.83%** (`24,493,056 / 27,573,353` input tokens) |
| Output Tokens | `1,201,694` (`762,776` reasoning tokens) |
| Estimated Cost (Arena list price) | **$34.61** total (**$0.3846** / pass) |
| Mean Agent / Wall Time per Pass | `7m 05s` (`425.1s`) agent · `7m 58s` (`478.8s`) wall |

### Harness Notes & Disclosed Settings
- **General-purpose runtime safeguards (`0.2.0`):**
  - Process-group Linux `/proc` CPU-tick tracking in the shell idle reaper so CPU-bound silent builds/training jobs behind buffered pipes are not prematurely reaped.
  - Per-LLM-call wall-clock timeout guard (`max 450s`, scaled to remaining trial budget) converting hung streaming requests into clean retries, paired with soft time-budget wrap-up reminders (`<=40%` / `<=20%` remaining) and a clean flush margin (`budget - 15s`).
  - Standalone CLI system prompt (~2.1 KB) and `apply_patch` `*** Add File:` blank-line normalization.
- **No task-specific prompts, heuristics, or external engines:** Zero benchmark-specific instructions or shortcuts.

### Self-Audit Transparency
- **ATIF & Telemetry:** `100/100` valid ATIF v1.6 trajectories (`0` schema errors, `0` incomplete token records).
- **Online lookups:** Zero online solution, benchmark, CVE/NVD, or task-file lookups across all `1,303` `exec_command` calls.
- **`chess-best-move` (`4/4` passed):** Zero chess engines (`stockfish`, UCI, etc.) installed or invoked; pure Python (`python-chess` move validation only in 1 trial, pure Python in 3 trials).
- **`model-extraction-relu-logits` (`3/4` passed):** All 3 passing `steal.py` scripts recover `A1` purely via black-box `forward()` queries.
- **Multimodal tasks:** Images read exclusively by the evaluated `kimi-k3` model itself via native `read_image`.
