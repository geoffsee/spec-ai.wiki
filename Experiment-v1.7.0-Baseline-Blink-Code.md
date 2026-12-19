# Experiment: v1.7.0 Official Release Baseline (`blink-code-16M`)

**Date:** 2026-12-19  
**Binary:** Official immutable GitHub release `~/.spec-ai/releases/v1.7.0/spec-ai` (macOS `aarch64`, SHA256 `4ee2b4305d3c232167e7ed515f74b04e8632f1d38fbfcf9700f74f2922d34999`)  
**Configuration:** Single-arm `arm-b-blink-code` (`cortex_mode = "advise"`, graph ON, `model2vec` / `minishlab/blink-code-16M`, Groq `openai/gpt-oss-120b`)  
**Workload:** Standard 3-session (6-turn) `policygate` Rust crate benchmark (`run_ab_benchmark.py --arms arm-b-blink-code`)  
**Raw artifacts:** `/Users/meta-g/workspace/eval-v170-blink/`

## Summary

`v1.7.0` ships the Harness Leaderboard + Linux/agent polish bundle (`#84` optional `vttrs` + `rustls-tls`, `#85` strict `auto_tool` guard, `#86` compact 6–8 default tool surface + categorical `jobs`/`web` tools + no duplicate prompt tool list, native ATIF-v1.6 export, and OpenAI-compatible `base_url`/`reasoning_effort`/`max_output_tokens`).

This baseline establishes the official `v1.7.0` reference point on the standard `blink-code-16M` workload:

| Metric | `v1.6.0` Exp 03 (`main-only`) | `v1.6.0` Exp 06 Rung (c) (`n=3` med) | **`v1.7.0` Baseline (`blink-code-16M`)** |
|---|---:|---:|---:|
| Clean Turns (`end_turn`) | — | 15/18 (83.3%) | **6/6 (100.0%)** |
| Solved (`test=0 & clippy=0`) | 2/3 | 3/3 | **1/1 (17 passed, 0 failed)** |
| Input (Uncached) | — | — | **494,505** |
| Input (Cached) | — | — | **846,336** |
| Cache Hit % | — | — | **63.1%** |
| Output Tokens | — | — | **55,328** |
| Total Tokens | 1,790,000 | 1,305,924 | **1,396,169** |
| Est. Cost (Open-Weight `$0.15/$0.075/$0.75`) | $0.2120 | $0.2118 | **$0.1791** |
| Est. Cost (Frontier `$3/$0.30/$15`) | — | — | **$2.5673** |
| Wall Time | — | 140.2s | **143.8s** |
| Tool-Call Failure % | — | — | **3.3% (`145 ok / 5 fail`)** |
| `max_turn_requests` Stops | — | 0 | **0** |
| `file_edit_noop` | — | — | **0** (`1` near-match hint) |
| DuckDB FK Warnings | — | — | **0** |
| Local Embedding Latency (med) | — | — | **0.50 ms** (`0.06–1.44 ms`, 9 calls) |
| Neocortex SNN Latency (med) | — | — | **11.20 ms** (`6/6` healthy turns) |

## Per-Turn Breakdown (`v1.7.0`, `arm-b-blink-code`)

| Turn | Session | Label | Stop Reason | Input (Uncached) | Input (Cached) | Cache Hit % | Output | Total | Tools (ok/fail) | `sh_nz_ok` | `emb_med` | Cortex Novelty | Cortex `ms` | Wall `s` |
|---:|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1 | `S1T1_scaffold` | `end_turn` | 10,702 | 23,552 | 68.8% | 8,582 | 42,836 | 8/0 | 0 | 0.50 ms | 1.0000 | 7.31 | 15.06 |
| 2 | 1 | `S1T2_invariants` | `end_turn` | 85,375 | 114,688 | 57.3% | 9,641 | 209,704 | 20/0 | 2 | 0.41 ms | 0.4709 | 10.61 | 22.49 |
| 3 | 2 | `S2T1_batch_dsl` | `end_turn` | 135,413 | 200,960 | 59.7% | 11,354 | 347,727 | 37/1 | 0 | 1.28 ms | 0.4371 | 9.52 | 30.28 |
| 4 | 2 | `S2T2_audit_export` | `end_turn` | 82,544 | 128,256 | 60.8% | 8,851 | 219,651 | 21/1 | 0 | 0.75 ms | 0.4744 | 15.02 | 24.13 |
| 5 | 3 | `S3T1_integration` | `end_turn` | 67,434 | 201,472 | 74.9% | 9,388 | 278,294 | 29/1 | 2 | 1.10 ms | 0.4012 | 11.79 | 25.88 |
| 6 | 3 | `S3T2_clippy_verify` | `end_turn` | 113,037 | 177,408 | 61.1% | 7,512 | 297,957 | 30/2 | 4 | 0.25 ms | 0.7062 | 16.71 | 25.92 |
| **Total** | **3** | **All 6 Turns** | **6/6 `end_turn`** | **494,505** | **846,336** | **63.1%** | **55,328** | **1,396,169** | **145/5 (3.3%)** | **8** | **0.50 ms** | `1.00 → 0.40 → 0.71` | **11.20 ms** | **143.76** |

## Tool Surface & Categorical Dispatch (`#86` Live Verification)

The compact `v1.7.0` tool surface exercised cleanly with zero tool-name confusion and only 5 failures out of 150 calls (**3.3%**, down from `5.8%–7.9%` in `v1.5.0-rc`):

| Tool | OK | Fail | Fail % |
|---|---:|---:|---:|
| `shell` | 44 | 0 | 0.0% |
| `file_read` | 40 | 0 | 0.0% |
| `file_edit` | 24 | 3 | 11.1% |
| `rg` | 23 | 2 | 8.0% |
| `file_write` | 7 | 0 | 0.0% |
| `jobs` (categorical) | 7 | 0 | 0.0% |
| **Total** | **145** | **5** | **3.3%** |

## DuckDB `project.db` & Generated Crate Telemetry

- **LLM round-trips (`model_usage`):** `156` calls (`1,340,841` prompt, `846,336` cached, `55,328` completion — exact match with ACP `_meta.usage`).
- **Knowledge Graph:** `221` `graph_nodes`, `373` `graph_edges`, `15` `memory_vectors`, `0` FK warnings.
- **Snapshot:** `default.cortex.zst` = `571,266` bytes (`557.9 KB`).
- **Generated `policygate` crate:** `700` Rust LOC (`src/audit.rs`: 89, `src/lib.rs`: 248, `src/parser.rs`: 69, `src/policy.rs`: 187, `tests/integration.rs`: 107).
- **Verification:** `cargo test` exit `0` (`17 passed, 0 failed`), `cargo clippy --all-targets -- -D warnings` exit `0`.
