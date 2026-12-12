# Experiment Progression (`v1.1.1` → `v1.4.0`)

A longitudinal summary of how `spec-ai` evolved across four consecutive releases of dogfooding, A/B benchmarking, and live Neocortex + Knowledge Graph evaluation on Groq (`openai/gpt-oss-120b`).

```mermaid
flowchart LR
    V111["v1.1.1 Baseline<br/>No cache split<br/>52.6k tok/tool resume<br/>23.4% tool fail"] --> V120["v1.2.0 Optimization<br/>52.5% cache hit<br/>16.2k tok/tool resume<br/>0 tool_use_failed"]
    V120 --> V130["v1.3.0 Cache & Dedup<br/>71.4% cache hit<br/>4.4k uncached/tool<br/>12 file_read dedups"]
    V130 --> V130N["v1.3.0 Neocortex Audit<br/>5.7-7.4 ms SNN<br/>6.2 MB JSON snap<br/>10+ DuckDB FK warns"]
    V130N --> V140["v1.4.0 Neocortex & Local Emb<br/>75.4% cache hit<br/>512 KB zst snap (12.1x)<br/>0 FK warns, potion-2M"]
```

---

## 1. ACP Coding Loop & Token Efficiency (`v1.1.1` → `v1.3.0`)

| Metric | [`v1.1.1`](Experiment-v1.1.1-ACP-Dogfood-acpspy) | [`v1.2.0`](Experiment-v1.2.0-ACP-Optimization-Benchmark) | [`v1.3.0`](Experiment-v1.3.0-ACP-Cache-Checkpoint-Benchmark) | Net Change (`v1.1.1` → `v1.3.0`) |
|---|---:|---:|---:|---|
| Exact per-turn token visibility | 5 / 11 turns (no `cached` split) | **3 / 3 turns + DuckDB** | **100% + DuckDB** | Full `Input` (`Uncached` + `Cached`) / `Output` / `Total` accounting |
| Prompt-cache hit rate (`cached / input`) | Not tracked | `52.5%` (`67.0% → 48.8% → 39.8%`) | **`71.4%`** (`70.3% → 72.2%`) | **+18.9 pts** over `v1.2.0`; mid-prompt cache busting eliminated |
| `session/resume` total tokens / tool call | `52,622` | `16,169` | **`16,590`** (`4,401` uncached in/tool) | **3.2× fewer total tokens/tool** |
| `session/resume` uncached input / tool call | Not tracked | `9,540` | **`4,401`** | **2.17× further reduction** on top of `v1.2.0` |
| Overall uncached input / tool call | Not tracked | `7,873` | **`4,378`** | **44.4% reduction** (`v1.2.0` → `v1.3.0`) |
| Redundant `file_read` short-circuits | `0` | `0` | **`12`** (`4` T1, `8` T3) | Eliminated redundant full-file reads |
| `tool_use_failed` JSON-RPC `-32603` errors | `3` | **`0`** | `0` (tool loop) | Bounded retry + built-in `rg` fallback + edit diagnostics |
| Tool-call failure rate | `23.4%` (`47/201`) | **`12.4%`** (`15/121`) | `18.1%` (`19/105`) | Cut roughly in half from baseline |
| Cache-discounted safety budget | Raw 1:1 stop | Raw 1:1 stop (`800k`) | **Weighted `0.25`** (ran to `962k` raw / `465k` weighted) | Unblocked high-cache turns |

---

## 2. Neocortex, Knowledge Graph & Local Embeddings (`v1.3.0` → `v1.4.0`)

| Metric | [`v1.3.0` Neocortex Eval](Experiment-v1.3.0-Neocortex-And-Graph-Memory) | [`v1.4.0` Neocortex + `potion-2M`](Experiment-v1.4.0-Neocortex-Potion-2M-Benchmark) | Net Change |
|---|---:|---:|---|
| Chat + Embeddings pairing (Groq) | Required external local HTTP proxy | **Native `[embeddings]` (`model2vec` / `minishlab/potion-base-2M`)** | Zero proxy, lazy-cached (~7.6 MB) in `~/.spec-ai/models/`, zero binary bloat |
| Local embedding latency | ~2 ms (proxy hash) | **`0.40–4.18 ms`** (unoptimized debug build) | Sub-millisecond in release builds |
| DuckDB `auto_graph` goal-status FK warnings | `10+` (`Constraint Error` every turn) | **`0`** | **100% eliminated** (migration `0019` + endpoint validation + sync tombstones) |
| Novelty calibration across turns | Flat `1.00` on exact repeats | **`1.00` (T1) → `0.395` (T3) → `0.315` (T5 post-restart)** | Familiarity trace separates novel vs. familiar & persists across restart |
| Cortex snapshot size on disk | `6.2 MB` (`default.cortex.json`) | **`512 KB`** (`default.cortex.zst`) | **12.1× smaller** + atomic temp-file rename |
| Prompt-cache hit rate (with Neocortex + Graph on) | `73.2%` | **`75.4%`** (`90.8%` peak on T2) | Cache efficiency preserved even with full memory + graph enabled |
| Generated crate `cargo test` | Pass (`0`) | **Pass (`0`)** | 5/5 `end_turn`, `0` errors in `41.7s` |

---

## 3. Release-by-Release Feedback Loop

1. **[`v1.1.1` Baseline](Experiment-v1.1.1-ACP-Dogfood-acpspy):** Proved end-to-end ACP dogfooding (`acpspy`, 7/7 tests, 0 clippy warnings, 1,986 OTel events), but exposed missing per-turn `cached` token accounting, `52.6k` tokens/tool on `session/resume`, and `tool_use_failed` / missing-`rg` failures → filed **#16, #17, #18**.
2. **[`v1.2.0` Optimization](Experiment-v1.2.0-ACP-Optimization-Benchmark):** Delivered exact `Input`/`Output`/`Cached` accounting in ACP + DuckDB, deterministic `BTreeMap` tools, tool-output pruning, and `session/resume` compaction (`3.25×` reduction). Revealed sliding-window mid-prompt cache busting (`67% → 49% → 40%`), unpruned `file_write` arguments, 1:1 cached-token safety stops, and repeated unchanged `file_read` loops → filed **#23–#27**.
3. **[`v1.3.0` Cache Checkpoints & Dedup](Experiment-v1.3.0-ACP-Cache-Checkpoint-Benchmark):** Batched checkpoint pruning (`prune_watermark`) lifted cache hits from `52.5% → 71.4%` (and sustained `72.2%` on `session/resume`), cut `session/resume` uncached input/tool by another `2.17×`, added Anthropic `cache_control` breakpoints, and short-circuited 12 redundant `file_read` calls.
4. **[`v1.3.0` Neocortex & Graph Evaluation](Experiment-v1.3.0-Neocortex-And-Graph-Memory):** Turned on `cortex_mode = "advise"` + `enable_graph` / `graph_memory` / `auto_graph`. Confirmed `5.7–7.4 ms` SNN observations and cross-restart persistence, while uncovering DuckDB goal-status FK errors, chat/embeddings URL coupling, flat `1.0` repeat novelty, and `6.2 MB` uncompressed snapshots → filed **#34–#37**.
5. **[`v1.4.0` Neocortex + Local `potion-base-2M`](Experiment-v1.4.0-Neocortex-Potion-2M-Benchmark):** Eliminated all DuckDB FK warnings (`0`), added pluggable `[embeddings]` (`model2vec` / `ort` / decoupled HTTP) running `minishlab/potion-base-2M` natively with Groq, calibrated novelty with a persistent familiarity trace, and shrank snapshots `12.1×` (`6.2 MB → 512 KB`) while sustaining a **`75.4%`** prompt-cache hit rate.
