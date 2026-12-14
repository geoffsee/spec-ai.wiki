# Experiment: v1.6 Converging Turn-Limit Extension — 28-Pair Interleaved Ladder (`PR #71`)

**Date:** 2026-12-13  
**Base Arm:** `main @ ef6f5cb` (`#64` `blink-code-16M` default + `#67` instrumentation + `#69` smoothed `#66` reward + `#70` KG tests)  
**Treatment Arm:** `feat/converging-turn-limit-extension` (`PR #71 @ aebd024`, after fixing JSON `stdout`/`stderr` unwrapping in `parse_check_error_count`)  
**Constant Embedder:** `minishlab/blink-code-16M` on every arm  
**Snapshots:** `n = 28` interleaved pairs (`20` standard snapshots across turns 2–6 + `8` stored slow-grind T6 `S3T2_clippy_verify` turns where `cargo test = 0` & `clippy != 0`).  
**Criterion:** Turn finished cleanly (`end_turn`) and **dollars per finished turn** (`all USD / clean finishes`).

> **Headline Verdict:** **NULL (`ext_fires = 0 / 28` live).** Even after fixing JSON unwrapping and proving `is_converging()` 100% covered under `make cov`, the extension fired **0 times** across all 28 paired turns. The aggregate numbers (`base` **`16/28` clean, `$0.1295`/clean** vs. `converging` **`14/28` clean, `$0.1305`/clean**; T6 solved `6/12` on both) reflect pure LLM stochastic variance. **`PR #71` stays open (unmerged).**

---

## 1. Cohort Summary (`n = 28` pairs)

![Cohort Clean Rate and Cost per Clean Turn](images/v16-converging-28/01_cohort_clean_and_cost.png)

| Cohort | Arm | Clean (`end_turn`) | Total Tokens | Total USD | USD / Clean Turn | `ext_fires` | T6 Solved (`test=0 & clippy=0`) |
|---|---|---:|---:|---:|---:|---:|---:|
| **All (`n = 28`)** | `base` (`ef6f5cb`) | **16 / 28 (`57.1%`)** | `13,055,698` | `$2.0715` | **`$0.1295`** | `0` | `6 / 12` |
| **All (`n = 28`)** | `converging` (`#71`) | **14 / 28 (`50.0%`)** | `11,423,299` | `$1.8269` | **`$0.1305`** | **`0`** | `6 / 12` |
| Standard (`n = 20`) | `base` | `13 / 20` (`65.0%`) | `8,309,389` | `$1.3340` | `$0.1026` | `0` | `3 / 4` |
| Standard (`n = 20`) | `converging` | `8 / 20` (`40.0%`) | `7,603,728` | `$1.2239` | `$0.1530` | `0` | `2 / 4` |
| Slow-grind (`n = 8`) | `base` | `3 / 8` (`37.5%`) | `4,746,309` | `$0.7375` | `$0.2458` | `0` | `3 / 8` |
| Slow-grind (`n = 8`) | `converging` | `6 / 8` (`75.0%`) | `3,819,571` | `$0.6030` | `$0.1005` | `0` | `4 / 8` |

- **Paired head-to-head (`n = 28`):** `both_clean = 9`, `converging_only = 5`, `base_only = 7`, `both_failed = 7`.
- **Why Slow-grind `6/8` vs `3/8` is NOT a win:** `ext_fires = 0` on all 8 slow-grind pairs, so both binaries executed identical control flow on every turn.

---

## 2. Diagnostic Breakdown: Why `ext_fires = 0`

![Stop Reasons and Exact Safety Limits](images/v16-converging-28/02_stop_reasons_and_safety_limits.png)

Inspecting `agent.safety.limit_hit` across all `n = 8` `max_turn_requests` stops on `converging`:
- **`2 / 8` hit `max_tool_output_bytes` (`256 KB` cap)** — Pairs 15 and 26, **both T6 `cargo clippy` turns**.
- **`2 / 8` hit `max_repeated_tool_calls`** — Pairs 12 and 18, both `search` loops.
- **`4 / 8` hit `max_tool_loop_iterations` (`64`)** — Pairs 1, 3, 19, and 22, and none of the 4 had a strictly lower failing-check error count than 8 calls earlier at iteration 64.

---

## 3. Raw Per-Pair Outcomes (`n = 28` pairs)

![Per-Pair Token Spend and Outcomes Across All 28 Snapshots](images/v16-converging-28/03_per_pair_28_tokens_and_outcomes.png)

| Pair | Cohort | Snapshot | Order | `base` Clean | `base` Stop | `base` Tokens | `base` USD | `conv` Clean | `conv` Stop | `conv` Tokens | `conv` USD | `ext` | T6 Solved (`b`/`c`) |
|---:|---|---|---|:---:|---|---:|---:|:---:|---|---:|---:|---:|:---:|
| 01 | `standard_20` | `r1_t2_S1T2_invariants` | `base→converging` | YES | `end_turn` | `731,905` | `$0.1211` | No | `max_turn_requests` | `873,534` | `$0.1405` | `0` | `—` |
| 02 | `standard_20` | `r1_t3_S2T1_batch_dsl` | `converging→base` | No | `max_tokens` | `559,311` | `$0.0890` | No | `max_tokens` | `311,278` | `$0.0504` | `0` | `—` |
| 03 | `standard_20` | `r1_t4_S2T2_audit_export` | `base→converging` | No | `max_turn_requests` | `275,440` | `$0.0429` | No | `max_turn_requests` | `706,657` | `$0.1097` | `0` | `—` |
| 04 | `standard_20` | `r1_t5_S3T1_integration` | `converging→base` | YES | `end_turn` | `514,452` | `$0.0828` | No | `Internal error` | `93,946` | `$0.0147` | `0` | `—` |
| 05 | `standard_20` | `r1_t6_S3T2_clippy_verify` | `base→converging` | YES | `end_turn` | `153,990` | `$0.0242` | YES | `end_turn` | `43,745` | `$0.0070` | `0` | `Y/Y` |
| 06 | `standard_20` | `r2_t2_S1T2_invariants` | `converging→base` | YES | `end_turn` | `446,521` | `$0.0738` | No | `max_tokens` | `139,703` | `$0.0252` | `0` | `—` |
| 07 | `standard_20` | `r2_t3_S2T1_batch_dsl` | `base→converging` | YES | `end_turn` | `354,344` | `$0.0596` | No | `Internal error` | `748,564` | `$0.1214` | `0` | `—` |
| 08 | `standard_20` | `r2_t4_S2T2_audit_export` | `converging→base` | No | `max_turn_requests` | `842,190` | `$0.1331` | YES | `end_turn` | `193,518` | `$0.0331` | `0` | `—` |
| 09 | `standard_20` | `r2_t5_S3T1_integration` | `base→converging` | YES | `end_turn` | `113,629` | `$0.0184` | YES | `end_turn` | `382,219` | `$0.0619` | `0` | `—` |
| 10 | `standard_20` | `r2_t6_S3T2_clippy_verify` | `converging→base` | No | `max_tokens` | `650,424` | `$0.1033` | YES | `end_turn` | `241,619` | `$0.0378` | `0` | `N/N` |
| 11 | `standard_20` | `r3_t2_S1T2_invariants` | `base→converging` | YES | `end_turn` | `144,763` | `$0.0247` | YES | `end_turn` | `565,903` | `$0.0941` | `0` | `—` |
| 12 | `standard_20` | `r3_t3_S2T1_batch_dsl` | `converging→base` | No | `max_turn_requests` | `357,736` | `$0.0572` | No | `max_turn_requests` | `296,024` | `$0.0462` | `0` | `—` |
| 13 | `standard_20` | `r3_t4_S2T2_audit_export` | `base→converging` | YES | `end_turn` | `413,240` | `$0.0659` | YES | `end_turn` | `204,946` | `$0.0340` | `0` | `—` |
| 14 | `standard_20` | `r3_t5_S3T1_integration` | `converging→base` | YES | `end_turn` | `310,927` | `$0.0503` | YES | `end_turn` | `272,100` | `$0.0441` | `0` | `—` |
| 15 | `standard_20` | `r3_t6_S3T2_clippy_verify` | `base→converging` | YES | `end_turn` | `859,004` | `$0.1330` | No | `max_turn_requests` | `701,021` | `$0.1104` | `0` | `Y/N` |
| 16 | `standard_20` | `r4_t2_S1T2_invariants` | `converging→base` | YES | `end_turn` | `169,179` | `$0.0293` | No | `max_tokens` | `66,260` | `$0.0126` | `0` | `—` |
| 17 | `standard_20` | `r4_t3_S2T1_batch_dsl` | `base→converging` | YES | `end_turn` | `479,232` | `$0.0786` | No | `max_tokens` | `648,281` | `$0.1040` | `0` | `—` |
| 18 | `standard_20` | `r4_t4_S2T2_audit_export` | `converging→base` | No | `max_turn_requests` | `519,743` | `$0.0806` | No | `max_turn_requests` | `322,568` | `$0.0499` | `0` | `—` |
| 19 | `standard_20` | `r4_t5_S3T1_integration` | `base→converging` | No | `max_tokens` | `394,158` | `$0.0630` | No | `max_turn_requests` | `772,583` | `$0.1239` | `0` | `—` |
| 20 | `standard_20` | `r4_t6_S3T2_clippy_verify` | `converging→base` | YES | `end_turn` | `19,201` | `$0.0031` | YES | `end_turn` | `19,259` | `$0.0031` | `0` | `Y/Y` |
| 21 | `slow_grind_8` | `sg01_step4a_r1_granite` | `base→converging` | YES | `end_turn` | `67,471` | `$0.0105` | YES | `end_turn` | `55,539` | `$0.0087` | `0` | `Y/Y` |
| 22 | `slow_grind_8` | `sg02_step4b_r3_off` | `converging→base` | No | `max_turn_requests` | `808,179` | `$0.1246` | No | `max_turn_requests` | `940,581` | `$0.1457` | `0` | `N/N` |
| 23 | `slow_grind_8` | `sg03_step4b_r1_off` | `base→converging` | No | `max_turn_requests` | `798,095` | `$0.1248` | YES | `end_turn` | `587,504` | `$0.0935` | `0` | `N/N` |
| 24 | `slow_grind_8` | `sg04_v150_r1_potion` | `converging→base` | YES | `end_turn` | `73,815` | `$0.0132` | YES | `end_turn` | `121,310` | `$0.0204` | `0` | `Y/Y` |
| 25 | `slow_grind_8` | `sg05_step4a_r3_granite` | `base→converging` | YES | `end_turn` | `197,967` | `$0.0310` | YES | `end_turn` | `139,058` | `$0.0218` | `0` | `Y/Y` |
| 26 | `slow_grind_8` | `sg06_step4c_r1_off` | `converging→base` | No | `max_turn_requests` | `939,773` | `$0.1454` | No | `max_turn_requests` | `1,049,563` | `$0.1679` | `0` | `N/N` |
| 27 | `slow_grind_8` | `sg07_step4a_r2_granite` | `base→converging` | No | `max_turn_requests` | `994,044` | `$0.1548` | YES | `end_turn` | `473,858` | `$0.0743` | `0` | `N/Y` |
| 28 | `slow_grind_8` | `sg08_step4b_r1_potion` | `converging→base` | No | `max_turn_requests` | `866,965` | `$0.1332` | YES | `end_turn` | `452,158` | `$0.0707` | `0` | `N/N` |

---

## Conclusion

- **Verdict:** **NULL (`ext_fires = 0 / 28` live across 20 standard + 8 slow-grind paired turns).**
- **Key Evidence:** `base` finished `16/28` (`57.1%`, `$0.1295`/clean) vs `converging` `14/28` (`50.0%`, `$0.1305`/clean), T6 solved `6/12` on both, with `0` extensions triggered.
- **Gaps Exposed:**
  1. **`max_turn_requests` is a catch-all ACP stop reason:** Half (`4/8`) of `max_turn_requests` cutoffs weren't iteration limits at all—`2/8` hit `max_tool_output_bytes` (`256 KB` cap on verbose `cargo clippy` T6 turns) and `2/8` hit `max_repeated_tool_calls` (`search` loops).
  2. **Strict 8-call convergence rarely holds at call 64:** None of the 4 `max_tool_loop_iterations` hits had strictly falling error counts over an 8-call lookback at iteration 64.
  3. **JSON tool-output wrapping trap:** Initial run caught that `ToolInvocation.output` for `shell` is single-line JSON (`{"stdout","stderr"}`), requiring JSON unwrapping before line-level parsing (`aebd024`).
- **Targeted Improvements:**
  1. Keep `PR #71` unmerged (do not ship a gate that never triggers in 28 paired turns).
  2. **Multi-edit tool call:** Land multiple lint/compile fixes per model step to directly reduce round-trips, `max_tool_output_bytes` pressure, and uncached prompt replay.
  3. **Cap/compact verbose `shell` tool output & audit `max_tool_output_bytes` (`256 KB`)** so verbose `cargo clippy` runs don't prematurely trip `max_turn_requests`.
  4. **Guard `search` loops** (analogous to `#59`'s `rg`/`file_edit` `RetryLoopGuard`) to stop `max_repeated_tool_calls` deaths.
