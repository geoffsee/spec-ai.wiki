# Experiment: `v1.3.0` Neocortex (`CortexSidecar`) & Graph Memory A/B Evaluation

**Date:** 2026-12-12  
**Release Tested:** [`geoffsee/spec-ai` `v1.3.0`](https://github.com/geoffsee/spec-ai/releases/tag/v1.3.0) (Official Immutable GitHub Release, `aarch64-apple-darwin`, SHA-256 verified `OK`)  
**Scope:** Exercising `spec-ai-neocortex` (`CortexSidecar` in `cortex_mode = "advise"` with `route_with_cortex = true`, `recall_with_novelty = true`, `save_every_turns = 1`) + `enable_graph` / `graph_memory` / `auto_graph` / `graph_steering` against a `cortex_mode = "off"` baseline across 5 ACP turns and a process restart (`session/resume`).

---

## 1. Setup

- **Binary:** Official immutable `~/.spec-ai/releases/v1.3.0/spec-ai` (`spec-ai 1.3.0`).
- **Backend:** Groq (`openai/gpt-oss-120b`, `temperature = 0.2`) via a local OpenAI-compatible proxy that forwarded `/v1/chat/completions` to Groq and served deterministic unit-normalized 384-dim semantic char-trigram + word-hash `/v1/embeddings` locally (required because Groq does not expose `/v1/embeddings` and `spec-ai` currently couples chat and embeddings base URLs).
- **Arms:**
  - **Arm A (`off`):** `cortex_mode = "off"`, `enable_graph = false`, `graph_memory = false`, `auto_graph = false`, `graph_steering = false`, no `embeddings_model`.
  - **Arm B (`advise`):** `cortex_mode = "advise"`, `route_with_cortex = true` (`route_confidence = 0.65`), `recall_with_novelty = true` (`novelty_high = 0.5`), `timeout_ms = 500`, `save_every_turns = 1`, `embeddings_model = "local-384"`, `enable_graph = true`, `graph_memory = true`, `auto_graph = true`, `graph_steering = true`.
- **5-Turn Workload (2 `spec-ai acp` processes per arm):**
  1. `T1_scaffold`: Scaffold a `ringbuf` Rust crate (`RingBuffer<T>` + 3 tests) and run `cargo test`.
  2. `T2_paraphrase_check`: Summarize public methods of `RingBuffer<T>` and confirm tests pass.
  3. `T3_repeat_check`: **Byte-identical repeat of T2** (probing HTM novelty & repeat-correction detection).
  4. `T4_correction`: Explicit user correction (`"No, that's wrong — also add peek(&self) -> Option<&T>..."`) probing negative reward & supervised route labeling.
  5. `T5_resume_extend`: Fresh `spec-ai acp` process → `session/resume` (probing `.cortex.json` snapshot reload + persistence), add `clear(&mut self)` + test.

---

## 2. Live Neocortex Biophysical Telemetry (Arm B: `cortex_mode = "advise"`)

All 5 turns ran healthy (`healthy = true`, 0 timeouts, `14` `/v1/embeddings` calls) with sub-8 ms SNN observation latency:

| Turn | Label | Healthy | Novelty | Route Probs `[fast, main]` | Pop Rate (Hz) | Active Frac | SNN Latency | Reward | Late Correction |
|---:|---|---:|---:|---|---:|---:|---:|---:|---|
| 1 | `T1_scaffold` | `true` | `1.00` | `[0.521, 0.479]` | `141.8` | `62.0%` | `5.96 ms` | `+0.60` (`5 ok, 1 err`) | — |
| 2 | `T2_paraphrase_check` | `true` | `1.00` | `[0.492, 0.508]` | `139.4` | `62.8%` | `6.23 ms` | `+0.40` (`2 ok`) | — |
| 3 | `T3_repeat_check` *(exact repeat)* | `true` | `1.00` | `[0.415, 0.585]` | `145.0` | `64.3%` | `5.66 ms` | `+0.40` (`4 ok, 1 err`) | **Fired** (`correction=true`, `reward=-0.10` on T2) |
| 4 | `T4_correction` (`"No, that's wrong"`) | `true` | `0.60` | `[0.443, 0.557]` | `159.2` | `63.5%` | `5.90 ms` | `+1.00` (`26 ok, 6 err`, clamped) | **Fired** (`correction=true`, `reward=-0.10` on T3) |
| 5 | `T5_resume_extend` *(after restart)* | `true` | `0.80` | `[0.453, 0.547]` | `219.6` | `75.0%` | `7.38 ms` | `+1.00` (`5 ok`) | Snapshot reloaded (`observations: 5`) |

- **Snapshot Persistence Verified:** `default.cortex.json` (`6.2 MB`, `version: 2`, containing `network`, `discrete`, `readout_weights`, `readout_bias`, `dopamine: 1.0`, `observations: 5`) was written in Process 1 and cleanly reloaded + updated in Process 2 across `session/resume`.

---

## 3. Token & Execution Comparison (`off` vs `advise` + Graph Memory)

| Arm | Turns Completed | Tool Calls (ok / fail) | `cargo test` | Uncached Input | Cached Input | Cache Hit % | Total Input | Output | Total (`in + out`) | Wall Time |
|---|---:|---:|---|---:|---:|---:|---:|---:|---:|---:|
| **Arm A (`off`)** | 4 / 5 *(T3 hit transient TLS error)* | 17 / 1 | pass (`0`) | `46,226` | `114,944` | **71.3%** | `161,170` | `8,503` | `169,673` | `32.1s` |
| **Arm B (`advise` + Graph)** | **5 / 5 (`0` errors)** | 42 / 8 | **pass (`0`)** | `149,738` | `408,832` | **73.2%** | `558,570` | `19,264` | `577,834` | `70.6s` |

*(Note: Arm B's higher token/tool volume came from Turn 4 where the model spent 32 tool calls iterating on `RingBuffer::peek` + tests, not from cortex overhead; `v1.3.0`'s checkpoint pruning held prompt-cache hits at **73.2%** even with graph recall + cortex active.)*

---

## 4. Key Findings & Follow-Up Opportunities

1. **Neocortex execution & persistence are fast and stable:** SNN observation took **`5.66–7.38 ms`** per turn (`0` timeouts), `Late cortex outcome correction` accurately caught both the exact-repeat turn (T3) and the `"No, that's wrong"` turn (T4), nudging `route_probs[main]` upward (`0.479 → 0.585`), and `default.cortex.json` survived process restart cleanly.
2. **DuckDB Foreign-Key Bug in `auto_graph` / Goal Status Updates (Actionable Bug):** Every turn with `enable_graph = true` / `auto_graph = true` emitted:
   ```text
   WARN spec_ai_core::agent::core::execution: Failed to update goal status: Constraint Error: Violates foreign key constraint because key "target_id: 4" is still referenced by a foreign key in a different table.
   ```
   DuckDB rejects `UPDATE` on primary-key rows referenced by a foreign key (internally executing delete+insert), preventing goal status updates from persisting when graph edges reference the goal node.
3. **Embeddings Base URL Coupling:** `spec-ai` currently couples chat and embeddings endpoints when `model.provider = "openai"`, so `cortex_mode = "observe"`/`"advise"` cannot run out-of-the-box against chat-only providers like Groq without a proxy. A dedicated `[embeddings]` section (separate `provider`/`base_url` or local in-process embeddings) would unlock zero-friction neocortex usage.
4. **HTM Novelty on Exact Repeats:** Even on a byte-identical repeat prompt (T3, cosine `1.0` identical embedding to T2), `cortex.novelty` remained `1.0` before dipping to `0.60` on T4 — matching the offline calibration note in `CortexConfig` (`recall_with_novelty` should remain opt-in until sequence/novelty calibration improves).
5. **Snapshot Size (`6.2 MB` uncompressed JSON):** With `save_every_turns = 1`, `default.cortex.json` rewrites `6.2 MB` of JSON per turn; switching to compressed binary (e.g., `zstd`-compressed `bincode`/`json`) would cut disk footprint and write latency by ~10×.
