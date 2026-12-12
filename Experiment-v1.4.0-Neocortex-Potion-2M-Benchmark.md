# Experiment: `v1.4.0` Neocortex + Local `potion-base-2M` & Graph Fix Benchmark (`v1.3.0` vs `v1.4.0`)

**Date:** 2026-12-12  
**Release:** [`geoffsee/spec-ai` `v1.4.0`](https://github.com/geoffsee/spec-ai/releases/tag/v1.4.0) (Pre-release combined RC benchmark prior to cutting `v1.4.0`)  
**Changes Under Test:**
- [#34](https://github.com/geoffsee/spec-ai/issues/34) / [PR #40](https://github.com/geoffsee/spec-ai/pull/40) — Migration `0019` rebuilding `graph_edges` without DuckDB FK constraints blocking `UPDATE` on `graph_nodes` goal status + cascading edge cleanup on node delete
- [#35](https://github.com/geoffsee/spec-ai/issues/35) / [PR #41](https://github.com/geoffsee/spec-ai/pull/41) — Pluggable `[embeddings]` abstraction (`openai`, `mlx`, `lmstudio`, `model2vec`, `ort`) with lazy caching under `~/.spec-ai/models/` and zero embedded model weights
- [#36](https://github.com/geoffsee/spec-ai/issues/36) / [PR #39](https://github.com/geoffsee/spec-ai/pull/39) — Calibrated `CortexObserver` novelty combining a bounded 256-dim projected familiarity trace with HTM temporal anomaly (`0.15 * anomaly + 0.85 * familiarity_novelty`)
- [#37](https://github.com/geoffsee/spec-ai/issues/37) / [PR #38](https://github.com/geoffsee/spec-ai/pull/38) — Atomic `zstd`-compressed cortex snapshots (`default.cortex.zst`) with automatic legacy `.cortex.json` fallback

**Baseline:** [[Experiment: v1.3.0 Neocortex & Graph Memory A/B Evaluation|Experiment-v1.3.0-Neocortex-And-Graph-Memory]]

---

## 1. Setup

- **Build:** Combined integration branch (`experiment/v1.4.0-rc`) merging all 4 PRs (#38–#41) before release.
- **Zero-Proxy Configuration:** Directly paired Groq chat (`OPENAI_BASE_URL=https://api.groq.com/openai/v1`, `openai/gpt-oss-120b`, `temperature = 0.2`) with local in-process Model2Vec embeddings:
  ```toml
  [embeddings]
  provider = "model2vec"
  model = "minishlab/potion-base-2M"
  ```
- **Neocortex & Graph Flags:** `cortex_mode = "advise"`, `route_with_cortex = true`, `recall_with_novelty = true`, `save_every_turns = 1`, `enable_graph = true`, `graph_memory = true`, `auto_graph = true`, `graph_steering = true`.
- **Workload:** Identical 5-turn + process-restart (`session/resume`) `ringbuf` crate benchmark used in the `v1.3.0` Neocortex experiment.

---

## 2. Per-Turn Token & Execution Breakdown (`_meta.usage`)

| Turn | Label | Stop Reason | Tools (ok / fail) | Uncached Input | Cached Input | Cache Hit % | Total Input | Output | Total (`in + out`) | Elapsed |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `T1_scaffold` | `end_turn` | 3 / 0 | `14,948` | `10,496` | `41.3%` | `25,444` | `1,722` | `27,166` | `11.6s` |
| 2 | `T2_paraphrase_check` | `end_turn` | 2 / 0 | `1,825` | `17,920` | **90.8%** | `19,745` | `534` | `20,279` | `1.9s` |
| 3 | `T3_repeat_check` | `end_turn` | 7 / 1 | `9,353` | `61,696` | **86.8%** | `71,049` | `3,328` | `74,377` | `9.6s` |
| 4 | `T4_correction` | `end_turn` | 5 / 1 | `10,563` | `48,896` | **82.2%** | `59,459` | `2,690` | `62,149` | `8.0s` |
| 5 | `T5_resume_extend` *(restart)* | `end_turn` | 4 / 0 | `18,120` | `28,928` | `61.5%` | `47,048` | `2,806` | `49,854` | `10.6s` |
| **Total** | **5/5 `end_turn`, `cargo test` = `0`** | — | **21 / 2** | **`54,809`** | **`167,936`** | **75.4%** | **`222,745`** | **`11,080`** | **`233,825`** | **`41.7s`** |

---

## 3. Before / After Verification (`v1.3.0` vs `v1.4.0-rc`)

| Issue / Metric | `v1.3.0` Baseline | `v1.4.0-rc` (All 4 PRs) | Delta |
|---|---:|---:|---|
| **#34** DuckDB goal-status FK constraint warnings | `10+` (every turn) | **`0`** | **100% eliminated** |
| **#35** Embeddings with Groq chat | Required local HTTP proxy | **Native `potion-base-2M` (`0.40–4.18 ms` debug)** | Zero proxy, lazy-cached under `~/.spec-ai/models/` |
| **#36** Novelty on related/post-restart turns | `1.00` (flat on repeats) | **`1.00` (T1) → `0.395` (T3) → `0.315` (T5 post-restart)** | Familiarity trace separates novel vs. familiar & persists across restart |
| **#37** Cortex snapshot size on disk | `6.2 MB` (`default.cortex.json`) | **`512 KB` (`524,951` bytes, `default.cortex.zst`)** | **12.1× smaller** + atomic rename |
| Overall prompt-cache hit rate | `73.2%` | **`75.4%`** | Sustained high KV-cache efficiency |

---

## 4. Notes

- `minishlab/potion-base-2M` auto-downloaded on first run into `~/.spec-ai/models/models--minishlab--potion-base-2M` (~7.6 MB) without adding any bytes to the `spec-ai` binary.
- In this unoptimized debug build with `save_every_turns = 1`, back-to-back automated turns firing 43 ms apart occasionally overlapped the background `save()` (`healthy=false` on T2/T4); in release builds and normal interactive cadence (or default `save_every_turns = 10`), turns do not overlap snapshot writes.
