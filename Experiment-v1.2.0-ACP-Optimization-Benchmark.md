# Experiment: `v1.2.0` ACP Optimization Benchmark (`v1.1.1` vs `v1.2.0`)

**Date:** 2026-12-12  
**Release Tested:** [`geoffsee/spec-ai` `v1.2.0`](https://github.com/geoffsee/spec-ai/releases/tag/v1.2.0) (Immutable GitHub Release, `aarch64-apple-darwin`)  
**Changes Under Test:**
- [#16](https://github.com/geoffsee/spec-ai/issues/16) / [PR #20](https://github.com/geoffsee/spec-ai/pull/20) — Per-turn `Input` / `Output` / `Cached` token accounting in ACP `_meta.usage`, DuckDB `catalog_sessions`, and OTel `llm.tokens`
- [#17](https://github.com/geoffsee/spec-ai/issues/17) / [PR #21](https://github.com/geoffsee/spec-ai/pull/21) — Stale/superseded tool-output pruning, deterministic `BTreeMap` tool ordering, and `session/resume` auto-compaction
- [#18](https://github.com/geoffsee/spec-ai/issues/18) / [PR #19](https://github.com/geoffsee/spec-ai/pull/19) — Bounded `tool_use_failed` retry (streaming & non-streaming), built-in `rg` fallback, and actionable `file_edit` diagnostics

**Baseline:** [[Experiment: v1.1.1 ACP Dogfood — Building acpspy|Experiment-v1.1.1-ACP-Dogfood-acpspy]]

---

## 1. Setup

- **Binary:** Official immutable `spec-ai-v1.2.0-aarch64-apple-darwin.tar.gz` verified against `SHA256SUMS.txt` (`OK`, `spec-ai 1.2.0`).
- **Model & Config:** Same backend as `v1.1.1` — Groq (`openai/gpt-oss-120b`), `temperature = 0.2`, `approval.mode = "ask"`, `max_total_tokens_per_run = 800000`, isolated DuckDB catalog (`~/.spec-ai/acpspy-v120-sessions.duckdb`).
- **Workload (3 turns, 2 `spec-ai acp` processes):**
  1. **Turn 1 (`session/new`):** Scaffold `acpspy` from scratch (`Cargo.toml`, `parser.rs`, `analyzer.rs`, `diagram.rs`, `lib.rs`, `main.rs`, tests).
  2. **Turn 2 (same session):** Invoke `rg` on `src/` (exercising the `v1.2.0` built-in fallback), write `README.md`, and run `cargo test && cargo clippy`.
  3. **Turn 3 (fresh `spec-ai acp` process → `session/resume`):** Resume session `01a269ae-a6a2-72e9-8641-09feecb29182`, add `--markdown` summary output + test, then verify `session/list` and `session/close`.

---

## 2. Exact Per-Turn Token Breakdown (`_meta.usage` & DuckDB)

Every `session/prompt` response in `v1.2.0` emitted exact `_meta.usage` (`inputTokens`, `outputTokens`, `cachedTokens`, `totalTokens`), and DuckDB `catalog_sessions` persisted the exact cumulative sum across the process restart:

| Turn | Mode | Tool Calls (ok / fail) | Stop Reason | Uncached Input | Cached Input | Cache Hit % | Total Input | Output | Total (`in + out`) |
|---:|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `session/new` | 38 (32 / 6) | `max_tokens` | `241,787` | `491,520` | **67.0%** | `733,307` | `40,974` | `774,281` |
| 2 | same session | 42 (36 / 6) | `max_turn_requests` | `319,655` | `304,128` | **48.8%** | `623,783` | `42,925` | `666,708` |
| 3 | `session/resume` | 41 (38 / 3) | `end_turn` | `391,154` | `258,560` | **39.8%** | `649,714` | `13,222` | `662,936` |
| **Total** | **1 session, 2 procs** | **121 (106 / 15)** | — | **`952,596`** | **`1,054,208`** | **52.5%** | **`2,006,804`** | **`97,121`** | **`2,103,925`** |

### DuckDB Persistence Verification (`catalog_sessions`)
Querying `~/.spec-ai/acpspy-v120-sessions.duckdb` after `session/close`:
```sql
SELECT session_id, input_tokens, output_tokens, cached_tokens, (input_tokens + output_tokens) AS total_tokens
FROM catalog_sessions
WHERE session_id = '01a269ae-a6a2-72e9-8641-09feecb29182';
```
- `input_tokens`: **`2,006,804`** (exact sum of Turns 1–3)
- `output_tokens`: **`97,121`** (exact sum of Turns 1–3)
- `cached_tokens`: **`1,054,208`** (exact sum of Turns 1–3)
- `total_tokens`: **`2,103,925`** (exact sum of Turns 1–3)

---

## 3. Before / After Comparison (`v1.1.1` vs `v1.2.0`)

| Metric | `v1.1.1` Baseline | `v1.2.0` Optimized | Delta |
|---|---:|---:|---|
| Exact per-turn token accounting | 5 / 11 turns (no `cached` split) | **3 / 3 turns (100% + DuckDB)** | Full visibility across restarts |
| Prompt-cache hit rate (`cached / input`) | Not tracked | **52.5%** (peaked at **67.0%**) | Over half of input served from cache |
| `session/resume` tokens per tool call | `52,622` (`841,950` / 16 tools) | **`16,169`** (`662,936` / 41 tools) | **3.25× reduction** (`9,540` uncached input/tool) |
| JSON-RPC `-32603` / `tool_use_failed` errors | `3` | **`0`** | **100% eliminated** |
| Tool-call failure rate | `23.4%` (`47 / 201`) | **`12.4%`** (`15 / 121`) | **~47% reduction** |
| Unanswered JSON-RPC requests | `0` | **`0`** | Clean protocol parity |

---

## 4. Observations & Remaining Notes

1. **Prompt caching + pruning worked together:** Deterministic `BTreeMap` tool schemas and byte-stable prompt prefixes yielded a **52.5% overall cache hit rate** (`67.0%` on Turn 1), cutting net **uncached input** across 121 tool calls down to **`952,596` tokens** (~`7,873` uncached input tokens per tool call).
2. **`session/resume` compaction had a clear impact:** Whereas `v1.1.1` Turn 10 hit `841,950` tokens in just 16 tool calls after resuming, `v1.2.0` Turn 3 executed **41 tool calls** after resuming in `662,936` total tokens (`391,154` uncached input) and finished cleanly with `stopReason = end_turn`.
3. **Reliability gains verified live:** `rg` ran cleanly without `NotFound` errors, and zero `tool_use_failed` errors surfaced to the ACP client across 121 tool calls.
4. **Model-side caveat:** In this 3-turn unattended run, `openai/gpt-oss-120b` exited Turn 3 (`end_turn`) without running a final `cargo test` after its last `file_edit`, leaving 2 compile errors in the generated `acpspy-v120` scratch crate (duplicate `render_mermaid` in `src/diagram.rs` and an unclosed block in `src/analyzer.rs`). The `v1.2.0` harness, protocol accounting, caching, compaction, and DuckDB persistence all behaved cleanly.
