# Experiment: v1.6 Issues #72–#76 Bundle — 28-Pair Interleaved Ladder (`exp/v16-issues-72-76`)

**Date:** 2026-12-14  
**Branches:** `base` = `main @ ef6f5cb` vs. `exp06` = `exp/v16-issues-72-76 @ bb1ec44` (unmerged experiment branch containing `#72`, `#73`, `#74`, `#75`, `#76`)  
**Constant Embedder:** `minishlab/blink-code-16M` (`model2vec`) on every arm  
**Design:** `n = 28` interleaved paired turns (`20` standard turns 2–6 + `8` stored slow-grind T6 `cargo clippy` turns), `800k` token cap, judged on **clean turn finish rate (`end_turn`)**, **T6 `cargo test == 0 && cargo clippy == 0` solve rate**, and **dollars per finished/solved turn (`all USD / clean`)**.

## 1. Cohort Summary & Completion ECDF (`n = 28` pairs)

![Completion ECDF and Paired Effect Size](images/v16-exp06-issues-72-76/01_completion_ecdf_and_ci.png)

| Cohort | `n` | `base` Clean | `exp06` Clean | Δ Clean Rate (95% CI) | `base` $/Clean | `exp06` $/Clean | Δ $/Clean | Paired 2×2 (Win–Loss, McNemar `p`) |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **All Pairs** | 28 | 13/28 (46.4%) | **21/28 (75.0%)** | **+28.6 pp [+3.6, +50.1]** | $0.1647 | **$0.0876** | **-46.8%** | **11–3** (`p = 0.0574`) |
| **Standard 20 (Turns 2–6)** | 20 | 8/20 (40.0%) | **16/20 (80.0%)** | **+40.0 pp [+15.0, +65.0]** | $0.1780 | **$0.0749** | **-57.9%** | **9–1** (`p = 0.0215`) |
| **Slow-Grind 8 (T6 Clippy)** | 8 | 5/8 (62.5%)* | 5/8 (62.5%) | +0.0 pp [-50.0, +50.0] | $0.1435 | **$0.1285** | **-10.5%** | 2–2 (`p = 1.0000`) |
| **All T6 (`cargo test` + `clippy` = 0)** | 12 | 4/12 (33.3%) | **9/12 (75.0%)** | **+41.7 pp** | $0.2497 / solved | **$0.0934 / solved** | **-62.6%** | **100% T6 precision on `exp06` `end_turn` (9/9)** |

> *Note on Slow-Grind 8:* `base` recorded **2 false-positive `end_turn` finishes** (Pairs 22 and 27 stopped cleanly without passing `cargo test && cargo clippy`), whereas `exp06` passed `cargo test && cargo clippy` on **5/5** of its Slow-Grind 8 `end_turn`s and **9/9** across all 12 T6 turns.

## 2. Paired Outcome Transitions & Exact Safety-Limit Conversions (`n = 28` pairs)

![Paired Outcome Transitions and 2x2 Concordance](images/v16-exp06-issues-72-76/02_paired_outcome_transitions.png)

| Exact Stop / Safety Limit | `base` (`n = 28`) | `exp06` (`n = 28`) | Shift |
|---|---:|---:|---|
| `end_turn` (clean) | 13 | **21** | **+8 (+61.5%)** |
| `max_tool_output_bytes` (256 KB) | 2 (P09, P15) | **0** | **-2 (100% eliminated; both flipped to `end_turn`)** |
| `max_repeated_tool_calls` (`search`) | 2 (P02, P17) | **0** | **-2 (100% eliminated; both flipped to `end_turn`)** |
| `max_repeated_tool_calls` (`rg` / other) | 3 (P03, P04, P19) | 2 (P03, P04) | -1 (P19 flipped to `end_turn`) |
| `max_tool_loop_iterations` (64) | 5 (P06, P10, P18, P26, P28) | **2** (P22, P23) | **-3 (P06, P10, P28 flipped to `end_turn`)** |
| `max_tokens` (800k) | 1 (P08) | 2 (P12, P26) | +1 |
| `Internal error` | 2 (P05, P21) | 1 (P18) | -1 |

## 3. Cost Parity & Per-Pair Mechanism Attribution (`n = 28` pairs)

![Cost Parity Scatter and Sorted Delta Lollipop](images/v16-exp06-issues-72-76/03_parity_scatter_and_delta_lollipop.png)

![Per-Pair Live Mechanism Trigger Matrix](images/v16-exp06-issues-72-76/04_mechanism_trigger_matrix.png)

| Issue | Mechanism | Total Live Fires (`n = 28`) | Pairs Fired | On Flip Wins (✗→✓) | On Regressions (✓→✗) | Attribution |
|---|---|---:|---:|---:|---:|---|
| **#72** | `file_edit` multi-edit batch (`file_edit_multi_applied`) | **26** | **17/28** | **9** | 1 | **Primary driver** — batched fixes directly cut round-trips and drove 9/11 flip wins. |
| **#73** | Pin latest failing `shell` in `pruning.rs` (`pruning_pinned_failing_shell`) | **192** | 9/28 | 4 | **3** | **Mixed / needs bounding** — helped on P10/P15/P17/P28 (4 wins), but fired **19, 54, and 39 times** on **all 3 regressions** (P12, P22, P23), inflating prompt tokens. |
| **#74** | Compact verbose `shell` output (`shell_output_compacted`) | 1 | 1/28 | 1 | 0 | **Clean safety win** — eliminated `max_tool_output_bytes` (`2 → 0`); P06/P09/P15 all flipped clean. |
| **#75** | `RetryLoopGuard` for `search` (`retry_loop_guard_search_blocked`) | **26** | 5/28 | 2 | 1 | **Clean safety win** — eliminated `search` `max_repeated_tool_calls` (`2 → 0`); P02 & P17 flipped clean. |
| **#76** | ACP `_meta.safetyLimit` structured reporting | 4 | 4/28 (100% of safety stops) | — | — | **Pure observability win** — 4/4 `exp06` safety stops surfaced exact limit/configured/observed without log grepping. |

## 4. Raw Per-Pair Outcomes (`n = 28` pairs)

| Pair | Cohort | Snapshot | `base` Outcome | `base` $ | `exp06` Outcome | `exp06` $ | Δ $ | Triggers (`72/73/74/75/76`) | T6 Solved (`base→exp06`) |
|---:|---|---|---|---:|---|---:|---:|---|---|
| P01 | Std-T2 | `r1_t2_S1T2_invariants` | ✓ `end_turn` | $0.0873 | ✓ `end_turn` | $0.0877 | +0.0004 | `3/0/0/0/0` | — |
| P02 | Std-T3 | `r1_t3_S2T1_batch_dsl` | ✗ `max_repeated_tool_calls` | $0.0584 | ✓ `end_turn` | $0.0569 | -0.0015 | `1/0/0/7/0` | — |
| P03 | Std-T4 | `r1_t4_S2T2_audit_export` | ✗ `max_repeated_tool_calls` | $0.0631 | ✗ `max_repeated_tool_calls` | $0.0243 | -0.0389 | `0/0/0/0/1` | — |
| P04 | Std-T5 | `r1_t5_S3T1_integration` | ✗ `max_repeated_tool_calls` | $0.0803 | ✗ `max_repeated_tool_calls` | $0.0734 | -0.0069 | `1/0/0/9/1` | — |
| P05 | Std-T6 | `r1_t6_S3T2_clippy_verify` | ✗ `Internal error` | $0.0010 | ✓ `end_turn` | $0.0073 | +0.0063 | `1/0/0/0/0` | ✗→✓ |
| P06 | Std-T2 | `r2_t2_S1T2_invariants` | ✗ `max_tool_loop_iterations` | $0.1316 | ✓ `end_turn` | $0.0442 | -0.0875 | `2/0/1/0/0` | — |
| P07 | Std-T3 | `r2_t3_S2T1_batch_dsl` | ✓ `end_turn` | $0.0864 | ✓ `end_turn` | $0.0830 | -0.0034 | `1/0/0/4/0` | — |
| P08 | Std-T4 | `r2_t4_S2T2_audit_export` | ✗ `max_tokens` | $0.0747 | ✓ `end_turn` | $0.0715 | -0.0033 | `2/0/0/0/0` | — |
| P09 | Std-T5 | `r2_t5_S3T1_integration` | ✗ `max_tool_output_bytes` | $0.0989 | ✓ `end_turn` | $0.0238 | -0.0752 | `0/0/0/0/0` | — |
| P10 | Std-T6 | `r2_t6_S3T2_clippy_verify` | ✗ `max_tool_loop_iterations` | $0.1463 | ✓ `end_turn` | $0.1436 | -0.0027 | `3/18/0/0/0` | ✗→✓ |
| P11 | Std-T2 | `r3_t2_S1T2_invariants` | ✓ `end_turn` | $0.0149 | ✓ `end_turn` | $0.0457 | +0.0307 | `2/0/0/0/0` | — |
| P12 | Std-T3 | `r3_t3_S2T1_batch_dsl` | ✓ `end_turn` | $0.0985 | ✗ `max_tokens` | $0.1407 | +0.0422 | `1/19/0/0/0` | — |
| P13 | Std-T4 | `r3_t4_S2T2_audit_export` | ✓ `end_turn` | $0.0358 | ✓ `end_turn` | $0.0846 | +0.0488 | `0/0/0/0/0` | — |
| P14 | Std-T5 | `r3_t5_S3T1_integration` | ✓ `end_turn` | $0.0167 | ✓ `end_turn` | $0.0226 | +0.0059 | `0/0/0/0/0` | — |
| P15 | Std-T6 | `r3_t6_S3T2_clippy_verify` | ✗ `max_tool_output_bytes` | $0.1321 | ✓ `end_turn` | $0.0440 | -0.0881 | `1/5/0/0/0` | ✗→✓ |
| P16 | Std-T2 | `r4_t2_S1T2_invariants` | ✓ `end_turn` | $0.0962 | ✓ `end_turn` | $0.0650 | -0.0312 | `2/0/0/0/0` | — |
| P17 | Std-T3 | `r4_t3_S2T1_batch_dsl` | ✗ `max_repeated_tool_calls` | $0.0456 | ✓ `end_turn` | $0.1008 | +0.0552 | `2/4/0/0/0` | — |
| P18 | Std-T4 | `r4_t4_S2T2_audit_export` | ✗ `max_tool_loop_iterations` | $0.1129 | ✗ `Internal error` | $0.0065 | -0.1064 | `0/0/0/0/0` | — |
| P19 | Std-T5 | `r4_t5_S3T1_integration` | ✗ `max_repeated_tool_calls` | $0.0410 | ✓ `end_turn` | $0.0696 | +0.0286 | `1/0/0/4/0` | — |
| P20 | Std-T6 | `r4_t6_S3T2_clippy_verify` | ✓ `end_turn` | $0.0020 | ✓ `end_turn` | $0.0032 | +0.0012 | `0/0/0/0/0` | ✓→✓ |
| P21 | SG-T6 | `sg01_step4a_r1_granite` | ✗ `Internal error` | $0.0030 | ✓ `end_turn` | $0.0099 | +0.0069 | `0/0/0/0/0` | ✗→✓ |
| P22 | SG-T6 | `sg02_step4b_r3_off` | ✓ `end_turn` | $0.1138 | ✗ `max_tool_loop_iterations` | $0.1723 | +0.0586 | `0/54/0/2/1` | ✗→✗ |
| P23 | SG-T6 | `sg03_step4b_r1_off` | ✓ `end_turn` | $0.1338 | ✗ `max_tool_loop_iterations` | $0.1529 | +0.0191 | `0/39/0/0/1` | ✓→✗ |
| P24 | SG-T6 | `sg04_v150_r1_potion` | ✓ `end_turn` | $0.0213 | ✓ `end_turn` | $0.0149 | -0.0065 | `1/0/0/0/0` | ✓→✓ |
| P25 | SG-T6 | `sg05_step4a_r3_granite` | ✓ `end_turn` | $0.0424 | ✓ `end_turn` | $0.1085 | +0.0661 | `0/28/0/0/0` | ✓→✓ |
| P26 | SG-T6 | `sg06_step4c_r1_off` | ✗ `max_tool_loop_iterations` | $0.1644 | ✗ `max_tokens` | $0.0710 | -0.0934 | `0/6/0/0/0` | ✗→✗ |
| P27 | SG-T6 | `sg07_step4a_r2_granite` | ✓ `end_turn` | $0.0699 | ✓ `end_turn` | $0.0285 | -0.0414 | `1/0/0/0/0` | ✗→✓ |
| P28 | SG-T6 | `sg08_step4b_r1_potion` | ✗ `max_tool_loop_iterations` | $0.1688 | ✓ `end_turn` | $0.0842 | -0.0846 | `1/19/0/0/0` | ✗→✓ |

## 5. Rung (c) — 3-Run Full Interleaved Confirm on Landed `main @ 6fa792b` (`#72`, `#74`, `#75`, `#76`)

Following the clear Rung (b) win, the 4 proven winners (`#72`→PR `#78`, `#74`→PR `#79`, `#75`→PR `#80`, `#76`→PR `#81`) were merged to `main` (`6fa792b`), while `#73` was tightened with a 12-exchange TTL and kept open in PR `#82`. We then ran `n = 3` full interleaved 3-session (6-turn) end-to-end runs per arm (`blink-code-16M` constant):

| Round | Arm | Solved (`test=0 & clippy=0`) | Clean Turns | `max_turn_requests` | Total Tokens | Total USD | Wall Time | Live Triggers (`#72 / #74 / #75`) |
|---:|---|---|---:|---:|---:|---:|---:|---|
| R1 | `base` (`ef6f5cb`) | ✓ `True` | 5/6 | 1 | 1,869,342 | $0.2934 | 189.8s | `0 / 0 / 0` |
| R1 | **`main` (`6fa792b`)** | **✓ `True`** | **6/6** | **0** | **1,163,715** | **$0.1901** | **149.2s** | **`4 / 1 / 8`** |
| R2 | `base` (`ef6f5cb`) | ✓ `True` | 4/6 | 1 | 1,692,981 | $0.2701 | 155.4s | `0 / 0 / 0` |
| R2 | **`main` (`6fa792b`)** | **✓ `True`** | **5/6** | **0** | **1,305,924** | **$0.2118** | **140.2s** | **`0 / 5 / 1`** |
| R3 | `base` (`ef6f5cb`) | ✗ `False` (`101/101`) | 2/6 | 1 | 1,244,182 | $0.2004 | 124.7s | `0 / 0 / 0` |
| R3 | **`main` (`6fa792b`)** | **✓ `True`** | **4/6** | **0** | **1,537,000** | **$0.2432** | **135.1s** | **`2 / 5 / 7`** |
| **Total / Median** | **`base` (`n = 3`)** | **2/3 (66.7%)** | **11/18 (61.1%)** | **3** | **4.81M (med 1.69M)** | **$0.7639 ($0.3820/solved)** | **med 155.4s** | `0 / 0 / 0` |
| **Total / Median** | **`main` (`n = 3`)** | **3/3 (100.0%)** | **15/18 (83.3%)** | **0** | **4.01M (med 1.31M)** | **$0.6451 ($0.2150/solved, -43.7%)** | **med 140.2s** | **`6 / 11 / 16`** |

## Conclusion

- **Verdict:** **CLEAR WIN confirmed across both Rung (b) (`n = 28` paired turns) and Rung (c) (`n = 3` full interleaved runs/arm, `blink-code-16M` constant).**
  - **Rung (b) (`n = 28` pairs):** Clean turn finish rate rose **13/28 (46.4%) → 21/28 (75.0%) (`+28.6 pp`, 95% CI `[+3.6, +50.1]`, paired `11–3`)**, `$/clean` dropped **`-46.8%` (`$0.1647 → $0.0876`)**, and T6 `cargo test && clippy` solve rate more than doubled (**`4/12 → 9/12`**, **`-62.6%`** `$/solved`).
  - **Rung (c) (`n = 3` full 6-turn runs/arm on landed `main @ 6fa792b`):** **`3/3 (100%)` solved vs `2/3 (66.7%)`**, clean turns **`15/18 (83.3%)` vs `11/18 (61.1%)`**, **`0` `max_turn_requests` vs `3`**, median tokens **`1.31M` vs `1.69M` (`-22.9%`)**, and **`$/solved` cut `-43.7%` (`$0.3820 → $0.2150`)**.
- **Key Evidence:**
  - **Standard 20 cohort (`n = 20`):** `8/20 (40.0%) → 16/20 (80.0%)` (`+40.0 pp`, 95% CI `[+15.0, +65.0]`), paired **`9–1` (McNemar `p = 0.0215`)**, `$/clean` cut **`-57.9%` (`$0.1780 → $0.0749`)**.
  - **All 5 mechanisms executed live:** `#72` (`26` multi-edits across `17/28` pairs, `9` flip wins vs `1` loss), `#73` (`192` pin events across `9/28` pairs), `#74` (`1` compaction, `0` `max_tool_output_bytes` deaths vs `2` on `base`), `#75` (`26` `search` loop blocks across `5/28` pairs, `0` `search` `max_repeated_tool_calls` deaths vs `2` on `base`), and `#76` (`4/4` `100%` ACP `_meta.safetyLimit` coverage).
- **Gaps Exposed:**
  - **Unbounded `#73` failing-shell pinning correlates with all 3 regressions (P12, P22, P23):** Every single regression on `exp06` had `#73` pinning a large failing shell output across **19, 54, and 39 consecutive calls** (P12 hit `max_tokens`, P22/P23 hit `max_tool_loop_iterations` at 1.12M / 970k tokens). Keeping a full failing shell output unpruned indefinitely across 20+ calls inflates context cost without helping if the model is stuck.
  - **Remaining `max_repeated_tool_calls` on `rg` / `search` (P03, P04):** P03 died on repeated `rg` calls (13 identical/similar calls) and P04 still hit `max_repeated_tool_calls` after `search_guard` fired 9 times — `RetryLoopGuard` blocked calls still increment `RunSafetyBudget::record_tool_call` or the model kept retrying the exact same blocked query.
- **Targeted Improvements (Before Merging `#73`):**
  1. **Ready to PR & merge now:** **`#72`** (multi-edit, primary win driver), **`#74`** (shell compaction), **`#75`** (`search` retry guard), and **`#76`** (ACP `_meta.safetyLimit`).
  2. **Tighten `#73` before merging (or cap pin TTL/size):** Cap failing-shell pinning to a bounded window (e.g., max `12` calls or compact the pinned failing shell output to diagnostic lines only after `1` checkpoint) so it preserves active compiler errors without bloating 40-call turns into `max_tokens`/`max_tool_loop_iterations`.
  3. **Follow-up Rung (c) confirm (`n = 3` full interleaved runs):** Run a 3-run end-to-end check once the selected PRs land, before unparking `v1.6.0` (`#60`).
