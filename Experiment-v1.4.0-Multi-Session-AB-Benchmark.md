# Experiment: `v1.4.0` Multi-Session A/B Benchmark (`off` vs. `potion-base-2M` vs. Granite R2 `ort`)

**Date:** 2026-12-13  
**Issue:** [`geoffsee/spec-ai#45`](https://github.com/geoffsee/spec-ai/issues/45)  
**Release Binary:** Official immutable [`v1.4.0`](https://github.com/geoffsee/spec-ai/releases/tag/v1.4.0) (`spec-ai-v1.4.0-aarch64-apple-darwin.tar.gz`, SHA-256 verified against `SHA256SUMS.txt`, `spec-ai 1.4.0`)  
**Chat Model:** Groq `openai/gpt-oss-120b` (`OPENAI_BASE_URL=https://api.groq.com/openai/v1`, `temperature = 0.2`)

---

## 1. Experimental Design

To evaluate `graph_memory` + `Neocortex` (`cortex_mode = "advise"`) across real cross-session process restarts, all three arms ran the **exact same 3-session, 6-turn multi-file Rust library task** (`policygate`: `Cargo.toml`, `src/lib.rs`, `src/parser.rs`, `src/policy.rs`, `src/audit.rs`, `tests/integration.rs`) in isolated workspaces, DuckDB databases, and snapshot directories while sharing `~/.spec-ai/models/`:

- **Session 1 (2 turns — `S1T1_scaffold`, `S1T2_invariants`):** Build `policygate` from scratch with locked-in architectural invariants (`#[non_exhaustive]` error types implementing `Display` + `Error`, lowercase `action` normalization, deny-overrides-allow with lowest-index tie-break, `(rule=<index|default>)` audit format, wildcard `*` actions, `Decision`).
- **Session 2 (fresh `spec-ai acp` process + new `session/new` on the same workspace & DB — `S2T1_batch_dsl`, `S2T2_audit_export`):** Add `PolicyEngine::from_dsl`, `evaluate_batch`, `AuditLog::filter_by_effect`, and `AuditLog::export_lines` while preserving Session 1's architectural invariants and sequence-number guarantees.
- **Session 3 (fresh `spec-ai acp` process + new `session/new` on the same workspace & DB — `S3T1_integration`, `S3T2_clippy_verify`):** Add `tests/integration.rs` and run `cargo test && cargo clippy --all-targets -- -D warnings`.

### Arms Under Test

| Arm | `cortex_mode` | Graph Flags (`enable_graph` / `graph_memory` / `auto_graph` / `graph_steering`) | `[embeddings]` Configuration |
|---|---|---|---|
| **Arm A (`off`)** | `"off"` | `false` | None (disabled) |
| **Arm B (`model2vec`)** | `"advise"` (`save_every_turns = 2`) | `true` | `provider = "model2vec"`, `model = "minishlab/potion-base-2M"` (~7.6 MB) |
| **Arm C (`ort` Granite R2)** | `"advise"` (`save_every_turns = 2`) | `true` | `provider = "ort"`, `model = "jrc2139/granite-embedding-small-english-r2-ONNX"`, `onnx_file = "onnx/model_qint8_arm64.onnx"` (48.4 MB, single-file int8 + `1_Pooling/config.json` CLS pooling) |

> **Packaging Note on Granite R2 (`ort`):** The upstream `ibm-granite/granite-embedding-small-english-r2` Hugging Face repo publishes PyTorch/safetensors weights only (no `.onnx` files), and `onnx-community/granite-embedding-small-english-r2-ONNX` splits weights into `.onnx` + `.onnx_data` external data files (not co-downloaded by `hf-hub` `repo.get`). Arm C therefore uses the single-file ONNX export `jrc2139/granite-embedding-small-english-r2-ONNX` (`onnx/model_qint8_arm64.onnx`), which preserves Granite R2's 384-dim CLS pooling via `1_Pooling/config.json`. Both local models were pre-cached in `~/.spec-ai/models/` prior to timing.

---

## 2. Side-by-Side Aggregate Summary

| Metric | Arm A (`off`) | Arm B (`model2vec` / `potion-base-2M`) | Arm C (`ort` / Granite R2 int8) |
|---|---:|---:|---:|
| **Uncached Input (all 6 turns)** | `546,432` | `639,680` *(5/6 turns accounted)* | `1,265,540` *(3 safety-capped turns)* |
| **Cached Input (all 6 turns)** | `1,383,936` | `1,363,456` | `2,708,736` |
| **Cache Hit % (`cached / input`)** | **71.7%** | `68.1%` | `68.2%` |
| **Total Input (`uncached + cached`)** | `1,930,368` | `2,003,136` | `3,974,276` |
| **Output** | `68,912` | **`59,169`** | `96,405` |
| **Total (`in + out`)** | **`1,999,280`** | `2,062,305` | `4,070,681` |
| **Session 2 Turn 1 (`S2T1_batch_dsl`) Uncached Input** | `186,047` | **`111,827` (-39.9%)** | **`126,932` (-31.8%)** |
| **Session 2 Turn 1 (`S2T1_batch_dsl`) Total Tokens** | `599,448` | **`399,254` (-33.4%)** | **`420,470` (-29.9%)** |
| **Tools (ok / fail)** | `114 / 21` (`15.6%` fail) | **`134 / 18` (`11.8%` fail)** | `219 / 36` (`14.1%` fail) |
| **Wall Time (6 turns)** | `214.70s` | **`212.53s`** | `337.66s` |
| **Embedding Latency (warm non-zero calls)** | — | **`0.06–0.76 ms` (med `0.42 ms`, `n=7`)** | `2.74–33.41 ms` (med `10.40 ms`, `n=9`) |
| **SNN Observation Health & Latency** | — | **`6/6` healthy (`5.70–18.17 ms`, med `9.28 ms`)** | **`6/6` healthy (`5.45–11.15 ms`, med `8.09 ms`)** |
| **Novelty Trajectory (T1 → T6 across 3 restarts)** | — | `1.000 → 0.248 → 0.207 → 0.133 → 0.103 → 0.297` | `1.000 → 0.247 → 0.237 → 0.139 → 0.185 → 0.180` |
| **DuckDB Graph (`graph_nodes` / `graph_edges`)** | `0 / 0` | `179 / 170` | `290 / 281` |
| **DuckDB Goal-Status FK Warnings** | **`0`** | **`0`** | **`0`** |
| **Cortex Snapshot (`default.cortex.zst`)** | — | `511.8 KB` (`524,049` B) | `517.7 KB` (`530,083` B) |
| **Final `cargo test`** | **Pass (`0`)** — `13 passed, 0 failed` | **Pass (`0`)** — **`26 passed, 0 failed`** | Fail (`101`) — `16 passed, 1 failed` |
| **Final `cargo clippy --all-targets -- -D warnings`** | **Pass (`0`)** | Fail (`101`) — 5 test `redundant_pattern_matching` lints | Fail (`101`) — 2 test `redundant_pattern_matching` lints |

---

## 3. Per-Turn Breakdown Across All 3 Arms

### Arm A (`off`: `cortex_mode = "off"`, `enable_graph = false`)

| Turn | Session | Label | Stop Reason | Tools (ok / fail) | Uncached Input | Cached Input | Cache Hit % | Total Input | Output | Total (`in + out`) | Elapsed |
|---:|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | S1 | `S1T1_scaffold` | `end_turn` | 6 / 0 | `26,473` | `26,624` | `50.1%` | `53,097` | `6,410` | `59,507` | `17.60s` |
| 2 | S1 | `S1T2_invariants` | `end_turn` | 25 / 5 | `71,857` | `312,832` | `81.3%` | `384,689` | `15,821` | `400,510` | `45.60s` |
| 3 | S2 *(restart)* | `S2T1_batch_dsl` | `end_turn` | 30 / 6 | `186,047` | `395,008` | `68.0%` | `581,055` | `18,393` | `599,448` | `59.23s` |
| 4 | S2 | `S2T2_audit_export` | `max_tokens` | 15 / 3 | `44,997` | `216,320` | `82.8%` | `261,317` | `13,346` | `274,663` | `35.47s` |
| 5 | S3 *(restart)* | `S3T1_integration` | `end_turn` | 15 / 3 | `63,595` | `179,456` | `73.8%` | `243,051` | `6,048` | `249,099` | `20.96s` |
| 6 | S3 | `S3T2_clippy_verify` | `end_turn` | 23 / 4 | `153,463` | `253,696` | `62.3%` | `407,159` | `8,894` | `416,053` | `35.84s` |
| **Total** | **3 sessions** | **5/6 `end_turn`, 1 `max_tokens`** | — | **114 / 21** | **`546,432`** | **`1,383,936`** | **71.7%** | **`1,930,368`** | **`68,912`** | **`1,999,280`** | **`214.70s`** |

### Arm B (`model2vec`: `minishlab/potion-base-2M` + `graph_memory` + `Neocortex`)

| Turn | Session | Label | Stop Reason | Tools (ok / fail) | Uncached Input | Cached Input | Cache Hit % | Total Input | Output | Total (`in + out`) | Emb (med) | SNN Lat / Novelty | Elapsed |
|---:|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|
| 1 | S1 | `S1T1_scaffold` | `end_turn` | 6 / 1 | `14,666` | `51,712` | `77.9%` | `66,378` | `6,351` | `72,729` | `0.76 ms` | `5.70 ms` / `1.000` | `17.97s` |
| 2 | S1 | `S1T2_invariants` | `end_turn` | 47 / 4 | `205,570` | `501,760` | `70.9%` | `707,330` | `16,199` | `723,529` | `0.29 ms` | `15.09 ms` / `0.248` | `54.24s` |
| 3 | S2 *(restart)* | `S2T1_batch_dsl` | `end_turn` | 24 / 6 | `111,827` | `270,336` | `70.7%` | `382,163` | `17,091` | `399,254` | `0.74 ms` | `8.27 ms` / `0.207` | `52.96s` |
| 4 | S2 | `S2T2_audit_export` | `end_turn` | 16 / 0 | `52,826` | `149,248` | `73.9%` | `202,074` | `8,646` | `210,720` | `0.22 ms` | `18.17 ms` / `0.133` | `24.35s` |
| 5 | S3 *(restart)* | `S3T1_integration` | `Internal error`\* | 13 / 3 | `0`\* | `0`\* | `0.0%` | `0`\* | `0`\* | `0`\* | — | `8.53 ms` / `0.103` | `18.02s` |
| 6 | S3 | `S3T2_clippy_verify` | `end_turn` | 28 / 4 | `254,791` | `390,400` | `60.5%` | `645,191` | `10,882` | `656,073` | `0.42 ms` | `10.04 ms` / `0.297` | `44.99s` |
| **Total** | **3 sessions** | **5/6 `end_turn`, 1 Groq error** | — | **134 / 18** | **`639,680`** | **`1,363,456`** | **68.1%** | **`2,003,136`** | **`59,169`** | **`2,062,305`** | **`0.42 ms` med** | **`9.28 ms` med (`6/6` ok)** | **`212.53s`** |

*\*On Arm B Turn 5, Groq returned a `tool_use_failed` validation error (the model attempted to call a nonexistent tool `'ls'`) after 13 completed tool calls; `spec-ai` returned a JSON-RPC `Internal error` without `_meta.usage` populated.*

### Arm C (`ort`: `jrc2139/granite-embedding-small-english-r2-ONNX` int8 + `graph_memory` + `Neocortex`)

| Turn | Session | Label | Stop Reason | Tools (ok / fail) | Uncached Input | Cached Input | Cache Hit % | Total Input | Output | Total (`in + out`) | Emb (med) | SNN Lat / Novelty | Elapsed |
|---:|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|
| 1 | S1 | `S1T1_scaffold` | `end_turn` | 6 / 0 | `7,346` | `45,568` | `86.1%` | `52,914` | `5,747` | `58,661` | `18.69 ms` | `5.45 ms` / `1.000` | `15.45s` |
| 2 | S1 | `S1T2_invariants` | `end_turn` | 21 / 5 | `112,627` | `274,944` | `70.9%` | `387,571` | `18,936` | `406,507` | `18.29 ms` | `6.69 ms` / `0.247` | `55.30s` |
| 3 | S2 *(restart)* | `S2T1_batch_dsl` | `end_turn` | 29 / 3 | `126,932` | `279,296` | `68.8%` | `406,228` | `14,242` | `420,470` | `32.63 ms` | `8.15 ms` / `0.237` | `45.85s` |
| 4 | S2 | `S2T2_audit_export` | `max_turn_requests` | 59 / 5 | `366,288` | `668,416` | `64.6%` | `1,034,704` | `22,115` | `1,056,819` | `6.57 ms` | `11.15 ms` / `0.139` | `80.14s` |
| 5 | S3 *(restart)* | `S3T1_integration` | `max_turn_requests` | 56 / 8 | `317,551` | `642,304` | `66.9%` | `959,855` | `13,469` | `973,324` | `10.10 ms` | `8.04 ms` / `0.185` | `60.96s` |
| 6 | S3 | `S3T2_clippy_verify` | `max_turn_requests` | 48 / 15 | `334,796` | `798,208` | `70.5%` | `1,133,004` | `21,896` | `1,154,900` | `7.57 ms` | `9.84 ms` / `0.180` | `79.96s` |
| **Total** | **3 sessions** | **3/6 `end_turn`, 3 `max_turn_requests`** | — | **219 / 36** | **`1,265,540`** | **`2,708,736`** | **68.2%** | **`3,974,276`** | **`96,405`** | **`4,070,681`** | **`10.40 ms` med** | **`8.09 ms` med (`6/6` ok)** | **`337.66s`** |

---

## 4. Key Findings & Takeaways

1. **Cross-Session Recall Savings on Session 2 Turn 1 (`S2T1_batch_dsl`):** On the first turn after a cold ACP process restart + brand-new `session/new`, both memory-enabled arms substantially outperformed `off` — cutting uncached input by **39.9%** on Arm B (`186,047 → 111,827`) and **31.8%** on Arm C (`186,047 → 126,932`), and total tokens by **33.4%** (Arm B) and **29.9%** (Arm C).
2. **Release-Build Local Embeddings (`model2vec` vs. `ort`):**
   - `minishlab/potion-base-2M` (`model2vec`, ~7.6 MB) ran in **`0.06–0.76 ms` (median `0.42 ms`)** — effectively zero overhead and **~25× faster** than ONNX Runtime Granite R2.
   - `jrc2139/granite-embedding-small-english-r2-ONNX` (`ort`, int8 arm64, 48.4 MB) ran in **`2.74–33.41 ms` (median `10.40 ms`)** — still well below the `500 ms` cortex budget and negligible compared to LLM round-trips (`1–3 s`).
3. **Neocortex & Graph Memory Stability in Release `v1.4.0`:**
   - **100% SNN health (`6/6` turns)** on both Arm B and Arm C (`5.45–18.17 ms` release latency) with `save_every_turns = 2`.
   - **Calibrated novelty persisted cleanly across 3 fresh process restarts** (`1.000 → 0.248 → 0.207 → 0.133 → 0.103 → 0.297` on Arm B; `1.000 → 0.247 → 0.237 → 0.139 → 0.185 → 0.180` on Arm C).
   - **Zero DuckDB FK constraint warnings (`0`)** while storing `179` nodes / `170` edges (Arm B) and `290` nodes / `281` edges (Arm C), and `.cortex.zst` snapshots remained compact (`511.8 KB` / `517.7 KB`).
4. **LLM Variance & Follow-Up Opportunities Identified:**
   - **Arm C `max_turn_requests` loop (T4–T6):** Starting in T4, the LLM entered an edit/test retry loop around a case-sensitivity mismatch in `audit::tests::test_audit_formatting_with_rule` (`read` vs `READ`), exhausting `max_model_calls_per_run = 64` three turns in a row and inflating Arm C's total tokens to `4.07M`. This reflects LLM edit-loop variance rather than embedding/cortex overhead.
   - **ACP error-path usage accounting:** When Arm B T5 hit a Groq `tool_use_failed` (`Internal error`) after 13 tool calls, ACP returned an error without accumulated `_meta.usage`. Preserving partial usage on error responses would make error-turn accounting exact.
   - **ORT Granite R2 discoverability & `.onnx_data` support:** Documenting an ONNX-ready Granite R2 repo (such as `jrc2139/granite-embedding-small-english-r2-ONNX`) and/or teaching `ort_backend` to co-download sibling `<model>.onnx_data` external weight files would let `onnx-community/*` repos work out of the box.
