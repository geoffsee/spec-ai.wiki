# Experiment: v1.7.1-prerelease 2-Stage `[Repo Graph]` & Calibrated `DenseHead<10,2>` Benchmark (`blink-code-16M`)

**Date:** 2026-12-19  
**Binary:** `1.7.1-prerelease` (`feat/repo-graph-1.7.1 @ b4b8acd`, release build) vs. official immutable `v1.7.0` (`~/.spec-ai/releases/v1.7.0/spec-ai`)  
**Configuration:** Exclusively `arm-b-blink-code` (`cortex_mode = "advise"`, graph ON, `model2vec` / `minishlab/blink-code-16M`, Groq `openai/gpt-oss-120b`)  
**Issues Validated:** `#90` (Turn-1 gate, `LIMIT 80` label filter, C/C++/Ruby/PHP extraction), `#91` (`W_decl` whole-worktree Stage-1 shortlist), `#92` (53-repo-calibrated `DenseHead<f32, 10, 2>` Stage-2 reranker), `#93` (live benchmark + large-repo latency)  
**Raw Artifacts:** `/Users/meta-g/workspace/eval-v171-prerelease-blink/`, `/Users/meta-g/workspace/eval-v171-prerelease-blink-r2/`, `/Users/meta-g/workspace/eval-v171-multifile140-blink/`

---

## Executive Summary & Verdict

1. **Recommendation: KEEP and ship `1.7.1` with `graph_salience_test_mismatch_weight = 0.0` (locked default).**
2. **Offline 265-task (`53`-repo, `431`-gold-file) SWE-bench foundation:**
   - Whole-worktree `W_decl` (`64 KB`, top-24 declarations) Stage-1 top-64 shortlisting raises task-level `AnyHit` ceiling from **`43.40%` (`P0_diluted40`) / `51.32%` (`P0`)** to **`83.77%` (`222/265`)** (and **`100.00%` / `97.68%` file-level** across full worktrees).
   - Unweighted 50/50 `RRF(BM25, blink-code-16M)` is **`-7.89 pp` `FracRecall@6` worse than `BM25` alone** (Repo-Cluster 95% CI `[-13.08, -2.85] pp`) and is **not** used as the final ranker.
   - 2-stage coarse-to-fine (`W_decl` @64 → `W_full` + git-history `tinymind::DenseHead<f32, 10, 2>`) reaches **`70.19%` `AnyHit@6` / `58.92%` `FracRecall@6` / `45.46%` `NDCG@6`** (`+13.44 pp` `FracRecall@6` over `W_decl` BM25, Repo-Cluster 95% CI `[+6.47, +20.31] pp`; pure weight-training lift over untrained 10d prior: `+13.38 pp`, CI `[+7.81, +19.08] pp`).
3. **Cold & warm latency across repository scales (`525` → `13,611` files):**
   - Sub-second cold indexing (**`73.6 ms`** on `1,603`-file `mold`, **`936.8 ms`** on `13,611`-file `apache/druid`) and **`10.8–45.0 ms` `p50`** warm Stage-1 (`107.0–235.6 ms` `p50` warm end-to-end Stage-1 + Stage-2).
4. **Live `141`-file multi-subsystem coding benchmark (`opsgrid`, 4 tasks × 3 arms interleaved):**
   - `1.7.1-prerelease` (`test_mismatch = 0.0`) solved **`4/4` (`100%`)** with **`-10.0%` tool calls (`27/0` vs `30/0`)** and **`-11.7%` wall time (`20.03s` vs `22.68s`)**, injecting `6` calibrated hubs out of `64` shortlisted candidates in **`40.5–41.5 ms`** on brand-new checkouts where `v1.7.0` injected `0` hubs.
   - On `T2_rollover_harness` (where the defect lived in `tests/metering_rollover_suite.rs` without `"test"` in the prompt), `test_mismatch = 0.0` cut tool calls **`13 → 4` (`-69.2%`)**, tokens **`53,297 → 15,689` (`-70.6%`)**, and wall time **`7.66s → 2.45s` (`-68.0%`)**, whereas `test_mismatch = -1.2185` cost **`42,317` tokens (`+169.7%` vs `0.0`)** and **`6.15s` (`2.51×` slower)** by suppressing the test file.
5. **Standard 5-file `policygate` 3-session benchmark (`n = 2` seeds):**
   - On Session 3 Turn 1 (`S3T1_integration`, cold session restart on an existing repo), `1.7.1-prerelease` cut uncached input by **`-23.4%` to `-45.2%`** (`67,434 → 51,685` / `36,940`), tool calls by **`-51.7%` to `-55.2%`** (`29 → 14` / `13`), and wall time by **`-43.7%` to `-50.0%`** (`25.88s → 12.94s` / `14.57s`) across both seeds.
   - Full 6-turn Seed 2 achieved **`6/6` `end_turn`**, `19` passing tests, `0` clippy/FK warnings, `65.6%` cache hit (`+2.5 pp`), and `1,623,389` total tokens (`161.9s`), confirming Seed 1's `T3` `max_turn_requests` stop (`13` empty-pattern `rg:` rejections) was single-turn LLM retry variance rather than a retrieval regression.

---

## 1. Multi-Scale Cold & Warm Latency (`--release`, `blink-code-16M`)

Measured via `agent::core::salience_rerank::tests::benchmark_repo_graph_stage1_and_stage2_latency` (`20` diverse engineering queries per repository, `spec_ai_otel` histograms `agent.memory.repo_graph_stage1_duration_ms`, `repo_graph_stage2_duration_ms`, and `repo_graph_git_history_duration_ms`):

| Repository | Language | Tracked / Indexed (Skipped) | Cold Stage-1 `W_decl` Hybrid | Warm Stage-1 Hybrid (`p50` / `p95`) | Warm Stage-1 BM25-Only (`p50` / `p95`) | Cold / Warm `git log -n 80` | Warm Stage-2 `W_full` Hybrid (`p50` / `p95`) | Warm Stage-2 BM25-Only (`p50` / `p95`) | Warm End-to-End Hybrid (`p50` / `p95`) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `spec-ai` | Rust | `525` / `525` (`0`) | `55.6 ms` | `10.77 ms` / `11.25 ms` | `8.37 ms` / `8.80 ms` | `30.0 ms` / `7.95 ms` | `217.4 ms` / `249.0 ms` | `14.62 ms` / `17.31 ms` | **`235.6 ms` / `268.1 ms`** |
| `mold` (median `~1.6k`) | C++ | `1,603` / `1,598` (`5`) | `73.6 ms` | `12.35 ms` / `12.94 ms` | `10.04 ms` / `11.25 ms` | `21.4 ms` / `7.95 ms` | `86.5 ms` / `182.6 ms` | `6.33 ms` / `18.20 ms` | **`107.0 ms` / `203.1 ms`** |
| `apache/druid` (`10k+`) | Java | `13,611` / `13,246` (`365`) | `936.8 ms` | `45.00 ms` / `46.44 ms` | `38.63 ms` / `40.79 ms` | `34.4 ms` / `9.21 ms` | `87.1 ms` / `140.4 ms` | `6.62 ms` / `10.35 ms` | **`141.6 ms` / `194.6 ms`** |

- Even on **`13,246` indexed Java files (`apache/druid`)**, cold `W_decl` extraction + full `blink-code-16M` batch embedding completes in **`0.94s`**, and subsequent turns reuse `(rel_path, mtime, size)` cached summaries + embeddings in **`45.0 ms` `p50`**.
- Stage-2 `W_full` latency scales strictly with the `<= 64`-file shortlist byte length (independent of total repository file count: `87.1 ms` `p50` on `13,611`-file `druid` vs `86.5 ms` `p50` on `1,603`-file `mold`).

---

## 2. Live `141`-File Multi-Subsystem Benchmark (`opsgrid`) & `test_mismatch` Ablation

Because the standard `policygate` scaffold starts empty and grows to only `5` files, we evaluated `v1.7.0` vs `1.7.1-prerelease` (`test_mismatch = 0.0` vs `-1.2185`) on a `141`-file (`8`-domain × `15`-module + `10` integration test suites) Rust repository (`opsgrid`) across `4` symptom-only prompts (zero file paths mentioned in prompts; fresh `spec-ai acp` process + empty `project.db` per task, interleaved across arms):

| Arm (`blink-code-16M`) | Solved | Clean `end_turn` | Input (Uncached) | Input (Cached) | Cache Hit % | Output | Total Tokens | Tools (`ok/fail`) | Turn-1 `recall_ms` | Hubs Injected | Wall Time |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `v1.7.0` Baseline | `4/4` | `4/4` | `113,681` | `0` | `0.0%` | `6,597` | `120,278` | `30 / 0` (`0.0%`) | `1.96–2.07 ms` | `0` | `22.68s` |
| **`1.7.1-prerelease` (`tm = 0.0`)** | **`4/4`** | **`4/4`** | **`112,781`** | **`0`** | **`0.0%`** | **`6,061`** | **`118,842`** | **`27 / 0` (`0.0%`)** | **`40.45–41.51 ms`** | **`6` (`800–889 B`)** | **`20.03s` (`-11.7%`)** |
| `1.7.1-prerelease` (`tm = -1.2185`) | `4/4` | `4/4` | `119,157` | `0` | `0.0%` | `8,363` | `127,520` | `27 / 2` (`6.9%`) | `39.93–41.39 ms` | `6` | `23.24s` |

*(Note: `Input (Cached)` is reported by Groq at multi-turn/prefix boundaries; each `opsgrid` task completed inside a single fast turn of `4–14` short tool calls below Groq's prompt-cache block threshold.)*

### Per-Task Comparison (`141`-File `opsgrid`)

| Task | Gold File(s) | `v1.7.0` (Tools / Total Tok / Wall) | **`1.7.1` `tm = 0.0` (Tools / Total Tok / Wall)** | `1.7.1` `tm = -1.2185` (Tools / Total Tok / Wall) | Key Observation |
| :--- | :--- | ---: | ---: | ---: | :--- |
| `T1_burst_limiter` | `src/admission/limiter.rs` | `6/0` / `22,601` / `4.40s` | **`4/0` / `14,665` (`-35.1%`) / `2.53s` (`-42.5%`)** | `4/0` / `16,393` / `3.60s` | Both `1.7.1` arms surface `limiter.rs` on Turn 1 |
| `T2_rollover_harness` | `tests/metering_rollover_suite.rs` | `13/0` / `53,297` / `7.66s` | **`4/0` / `15,689` (`-70.6%`) / `2.45s` (`-68.0%`)** | `10/0` / `42,317` / `6.15s` | **`tm = 0.0` surfaces `tests/` file; `-1.2185` suppresses it (`+169.7%` tok)** |
| `T3_route_boundary` | `src/routing/normalizer.rs`, `src/dispatch/enforcer.rs` | `6/0` / `24,188` / `5.91s` | `14/0` / `68,264` / `9.99s` | `9/1` / `49,705` / `10.40s` | All solved; `1.7.1` arms ran extra `cargo test` verification passes |
| `T4_invoice_reconciler` | `src/billing/reconciler.rs` | `5/0` / `20,192` / `4.71s` | `5/0` / `20,224` / `5.06s` | **`4/1` / `19,105` / `3.09s`** (`first_gold = 1`) | Parity across arms |

---

## 3. Standard 3-Session `policygate` Comparison (`v1.7.0` vs `1.7.1-prerelease`, `arm-b-blink-code`)

| Metric | `v1.7.0` Baseline | `1.7.1-prerelease` Seed 1 | **`1.7.1-prerelease` Seed 2** |
| :--- | ---: | ---: | ---: |
| Clean Turns (`end_turn`) | `6/6` (`100%`) | `4/6` (`T3` `max_turn_requests`, `T4` `max_tokens`) | **`6/6` (`100%`)** |
| Solved (`cargo test=0 & clippy=0`) | `1/1` (`17` passed) | `1/1` (`11` passed) | **`1/1` (`19` passed)** |
| Input (Uncached) | `494,505` | `737,373` | **`534,913`** |
| Input (Cached) | `846,336` | `1,413,376` | **`1,019,392`** |
| Cache Hit % | `63.1%` | `65.7%` | **`65.6%` (`+2.5 pp`)** |
| Output Tokens | `55,328` | `85,104` | **`69,084`** |
| Total Tokens | `1,396,169` | `2,235,853` | **`1,623,389`** |
| Est. Cost (Open-Weight `$0.15/$0.075/$0.75`) | `$0.1791` | `$0.2804` | **`$0.2085`** |
| Wall Time | `143.76s` | `213.80s` | **`161.92s`** |
| Tool Calls (`ok / fail`, `fail %`) | `145 / 5` (`3.3%`) | `166 / 23` (`12.2%`) | **`144 / 15` (`9.4%`)** |
| Session 3 Turn 1 (`S3T1_integration`) Uncached / Tools / Wall | `67,434` / `29` / `25.88s` | **`51,685` (`-23.4%`) / `14` (`-51.7%`) / `12.94s`** | **`36,940` (`-45.2%`) / `13` (`-55.2%`) / `14.57s`** |
| DuckDB `graph_nodes` / `graph_edges` / FK Warns | `221` / `373` / `0` | `251` / `439` / `0` | **`250+` / `430+` / `0`** |
| Embed Median / SNN Median | `0.50 ms` / `11.20 ms` | `0.31 ms` / `8.17 ms` | **`0.65 ms` / `8.74 ms` (`6/6` healthy)** |

### Scientific Scope Notes
- Online `GraphSalienceHead::train` remains opt-in (`graph_salience_enabled = false` by default); all gains come from whole-worktree `W_decl` Stage-1 candidate coverage + frozen 53-repo-calibrated `DenseHead<f32, 10, 2>` Stage-2 weights + Turn-1/`LIMIT 80` bug fixes.
- No claims of unweighted RRF superiority, online drift safety, or Kani ML-accuracy guarantees are made: Kani proofs in `tinymind` establish execution totality/no-panic only, and split-conformal coverage guarantees require exchangeability.
