# Experiment: `v1.3.0` ACP Cache-Checkpoint & Dedup Benchmark (`v1.2.0` vs `v1.3.0`)

**Date:** 2026-12-12  
**Release:** [`geoffsee/spec-ai` `v1.3.0`](https://github.com/geoffsee/spec-ai/releases/tag/v1.3.0) (Pre-release combined RC benchmark prior to cutting `v1.3.0`)  
**Changes Under Test:**
- [#23](https://github.com/geoffsee/spec-ai/issues/23) / [PR #32](https://github.com/geoffsee/spec-ai/pull/32) — Checkpoint-batched tool-output pruning (`prune_watermark`, `prune_checkpoint_interval`, `prune_checkpoint_max_unpruned_chars`) to preserve byte-identical prefixes between checkpoints
- [#24](https://github.com/geoffsee/spec-ai/issues/24) / [PR #28](https://github.com/geoffsee/spec-ai/pull/28) — Checkpoint-gated pruning of stale and superseded `file_write` / `file_edit` tool arguments
- [#25](https://github.com/geoffsee/spec-ai/issues/25) / [PR #29](https://github.com/geoffsee/spec-ai/pull/29) — Optional `max_uncached_tokens_per_run` and `cached_token_budget_weight` in `SafetyConfig` with separated `input`/`cached`/`uncached`/`output`/`total` safety-limit messages
- [#26](https://github.com/geoffsee/spec-ai/issues/26) / [PR #30](https://github.com/geoffsee/spec-ai/pull/30) — Explicit Anthropic `cache_control: {"type": "ephemeral"}` breakpoints on system, final tool, and stable per-turn history blocks (plus normalized Anthropic `TokenUsage`)
- [#27](https://github.com/geoffsee/spec-ai/issues/27) / [PR #31](https://github.com/geoffsee/spec-ai/pull/31) — Per-turn `FileReadLedger` detecting redundant consecutive `file_read` calls on unchanged unpruned files

**Baseline:** [[Experiment: v1.2.0 ACP Optimization Benchmark|Experiment-v1.2.0-ACP-Optimization-Benchmark]]

---

## 1. Setup

- **Build:** Combined integration branch (`experiment/v1.3.0-rc`) merging all 5 PRs (#28–#32) before release.
- **Model & Config:** Same backend as `v1.1.1` and `v1.2.0` — Groq (`openai/gpt-oss-120b`), `temperature = 0.2`, `approval.mode = "ask"`, `max_total_tokens_per_run = 800000`, `cached_token_budget_weight = 0.25`, isolated DuckDB catalog (`~/.spec-ai/acpspy-v130-rc-sessions.duckdb`).
- **Workload (3 turns, 2 `spec-ai acp` processes):**
  1. **Turn 1 (`session/new`):** Scaffold `acpspy` from scratch (`Cargo.toml`, `parser.rs`, `analyzer.rs`, `diagram.rs`, `lib.rs`, `main.rs`, tests).
  2. **Turn 2 (same session):** Invoke `rg` on `src/`, write `README.md`, and run `cargo test && cargo clippy`.
  3. **Turn 3 (fresh `spec-ai acp` process → `session/resume`):** Resume session `01a26bdf-5271-7304-a790-417abecb7292`, add `--markdown` summary output + test, then verify `session/list` and `session/close`.

---

## 2. Exact Per-Turn Token Breakdown (`_meta.usage`)

| Turn | Mode | Tool Calls (ok / fail / dedup) | Stop Reason | Uncached Input | Cached Input | Cache Hit % | Total Input | Output | Total (`in + out`) |
|---:|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `session/new` | 47 (34 / 13 / **4 dedup**) | `max_turn_requests` | `204,418` | `483,072` | **70.3%** | `687,490` | `23,498` | `710,988` |
| 2 | same session | 15 (11 / 4 / 0) | `Internal error` (`tool_use_failed` ×3 on hallucinated `repo_browser.open_file`) | — | — | — | — | — | — |
| 3 | `session/resume` | 58 (52 / 6 / **8 dedup**) | `max_tokens` | `255,239` | `663,040` | **72.2%** | `918,279` | `43,917` | `962,196` |
| **Total (T1+T3)** | **1 session, 2 procs** | **105 (86 / 19 / 12 dedup)** | — | **`459,657`** | **`1,146,112`** | **71.4%** | **`1,605,769`** | **`67,415`** | **`1,673,184`** |

---

## 3. Progression Across Releases (`v1.1.1` → `v1.2.0` → `v1.3.0`)

| Metric | `v1.1.1` Baseline | `v1.2.0` | `v1.3.0` (Pre-release RC) | Delta (`v1.2.0` → `v1.3.0`) |
|---|---:|---:|---:|---|
| Overall prompt-cache hit rate (`cached / input`) | Not tracked | `52.5%` | **`71.4%`** | **+18.9 percentage points** |
| Cache hit trend across turns | Not tracked | `67.0% → 48.8% → 39.8%` (degrading) | **`70.3% → 72.2%` (sustained/improving)** | Mid-prompt cache busting eliminated |
| `session/resume` uncached input / tool call | ~`52,622` total/tool | `9,540` (`391,154` / 41 tools) | **`4,401`** (`255,239` / 58 tools) | **2.17× further reduction** |
| Overall uncached input / tool call | Not tracked | `7,873` (`952,596` / 121 tools) | **`4,378`** (`459,657` / 105 tools) | **44.4% reduction** |
| Redundant `file_read` short-circuits | `0` | `0` | **`12`** (`4` in T1, `8` in T3) | Eliminated 12 redundant full-file reads |
| Cache-discounted budget (`0.25` weight) | Not supported | Raw 1:1 stop at `800k` | **Passed `962k` raw (`465k` weighted)** | Unblocked long cached turns |

---

## 4. Adjustments Applied Before Merging PRs

Running this benchmark before merging caught two actionable improvements that were folded into the PRs prior to cutting `v1.3.0`:
1. **Explicit parameter names in `file_read` dedup hint ([PR #31](https://github.com/geoffsee/spec-ai/pull/31)):** During Turn 3, `openai/gpt-oss-120b` passed non-existent `line_start`/`line_end` fields to `file_read`; updated the dedup hint to explicitly cite `(head/tail/offset/limit)`.
2. **CodeRabbit cross-provider & child-budget findings ([PR #28](https://github.com/geoffsee/spec-ai/pull/28), [PR #29](https://github.com/geoffsee/spec-ai/pull/29), [PR #30](https://github.com/geoffsee/spec-ai/pull/30)):**
   - Normalized Anthropic `prompt_tokens` and `total_tokens` to include `cache_creation_input_tokens` and `cache_read_input_tokens` (matching OpenAI/Groq semantics for `SafetyTracker`), and split single-prompt history into per-turn stable blocks.
   - Capped per-record discountable cached tokens at `input_tokens` and forwarded `ChildBudget` token breakdowns to the parent without double-counting raw `total_tokens`.
   - Gated superseded `file_write` / `file_edit` argument pruning strictly at checkpoint boundaries (`idx < prune_watermark`) and preserved Unix backslash paths in `normalize_file_path`.
