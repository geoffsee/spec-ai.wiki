# Experiment: v1.6 Recovery Nudges — 3-Rung Evidence Ladder (`PR #68`)

**Date:** 2026-12-13  
**Base Arm:** `main @ 3ad350f` (`#64` `minishlab/blink-code-16M` default + `#67` Loop 1–3 instrumentation)  
**Treatment Arm:** `feat/solve-rate-recovery-nudges` (`PR #68 @ 58f0333`, split from `#65` without per-step `20b` routing)  
**Constant Embedder:** `minishlab/blink-code-16M` on every arm  
**Criterion:** Turn finished cleanly / solve rate and **dollars per solved/finished turn** (`all dollars spent / finished`) against `base`. Nothing is called a win unless the paired result in Rung (b) is clear.

> **Headline Verdict:** **Non-win / Regression in Rung (b) (`n = 20` paired turns).** `base` finished cleanly on **`12 / 20` (`60.0%`, `$0.0955` / clean turn)** vs. `nudges` **`8 / 20` (`40.0%`, `$0.1492` / clean turn)** — **`1–5` paired head-to-head** (`both_clean=7, nudges_only=1, base_only=5, both_failed=7`). `EDIT_PROGRESS_HINT` fired **0 times** across all 20 paired turns, and `nudges` hit `max_turn_requests` 7 times vs. 1 on `base`. The `n = 3` Rung (c) confirm (`2/3` vs. `1/3`) is small-sample noise. **`PR #68` stays open (unmerged).**

---

## 1. Per-Nudge Split (Rung (a) Base Rates vs. Rung (b) Paired Results)

![Per-Nudge Split and Rung (b) Stop-Reason Shift](images/v16-recovery-nudges/02_per_nudge_split_and_stops.png)

### 1.1 Tool-List Nudge (`MAX_TOOL_USE_RETRIES = 4` + sorted `tool_registry` names)

| Metric | Rung (a) Stored Base Rate | Rung (b) `base` (`n = 20` turns) | Rung (b) `nudges` (`n = 20` turns) |
|---|---:|---:|---:|
| `tool_use_failed` events observed | `n = 154` (92 logs) | `n = 9` | `n = 4` |
| Immediate next call valid | `141 / 154` (`91.6%`) | `8 / 9` (`88.9%`) | `4 / 4` (`100.0%`) |
| Repeat failure / turn death | `13 / 154` (`8.4%`) | `1 / 9` (`11.1%`) | `0 / 4` (`0.0%`) |
| Paired turn clean finishes on pairs with `tool_use_failed` or `Internal error` (`n = 12` pairs) | — | **`7 / 12` (`58.3%`)** | **`5 / 12` (`41.7%`)** |
| Paired turn clean finishes on the `n = 4` pairs where `nudges` fired `tool_use_failed` (Pairs 8, 11, 14, 17) | — | **`3 / 4` (`75.0%`)** | **`2 / 4` (`50.0%`)** |

*Interpretation:* Retry-level recovery was high in both arms (`8/9` base vs `4/4` nudges, `n` too small to separate), and it did **not** translate into higher paired turn completion (`5/12` vs `7/12`).

### 1.2 Edit Progress Hint (`EDIT_PROGRESS_HINT` after 4 read-only calls post-failed-check)

| Metric | Rung (a) Stored Base Rate | Rung (b) `base` (`n = 20` turns) | Rung (b) `nudges` (`n = 20` turns) |
|---|---:|---:|---:|
| Amnesia trigger occurrences (4 read-only calls after failed `shell`) | `n = 195` (94 DBs / 262 sessions) | `n = 1` (Pair 17) | `n = 0` |
| `EDIT_PROGRESS_HINT` runtime fires | — | `0` | **`0`** |
| Followed by `file_edit` / `file_write` within 3 calls | `54 / 195` (`27.7%`) | `0 / 1` (`0.0%`) | `n/a` (`0 / 0`) |
| Paired turn clean finishes on Pair 17 (`n = 1` pair with amnesia trigger) | — | `0 / 1` (`Internal error`) | `0 / 1` (`max_turn_requests`) |
| Paired turn clean finishes on pairs with neither nudge triggered (`n = 8` pairs) | — | **`5 / 8` (`62.5%`)** | **`3 / 8` (`37.5%`)** |

*Interpretation:* Although `EDIT_PROGRESS_HINT` was proven reachable under `make cov`, it fired **0 times** across the 20 paired turns (`400k` cap), so it contributed zero lift in Rung (b).

---

## 2. Rung (b) Aggregate & Raw Per-Pair Table (`n = 20` pairs, `400k` cap, interleaved)

![Rung (b) Paired Outcomes and Cost vs. Rung (c) Confirm](images/v16-recovery-nudges/01_paired_20_outcomes_and_cost.png)

![Per-Pair Token Spend and Outcomes Across All 20 Snapshots](images/v16-recovery-nudges/03_per_pair_tokens_and_outcomes.png)

| Arm (`n = 20`) | Clean (`end_turn`) | Total Tokens | Total USD | USD / Clean Turn | Stop Breakdown |
|---|---:|---:|---:|---:|---|
| `base` (`3ad350f`) | **12 / 20 (`60.0%`)** | `7,083,049` | `$1.1458` | **`$0.0955`** | `end_turn: 12`, `Internal error: 4`, `max_tokens: 3`, `max_turn_requests: 1` |
| `nudges` (`#68`) | **8 / 20 (`40.0%`)** | `7,471,395` | `$1.1934` | **`$0.1492`** | `end_turn: 8`, `max_turn_requests: 7`, `Internal error: 3`, `max_tokens: 2` |

### Raw Per-Pair Outcomes (`n = 20` pairs)

| Pair | Snapshot | Order | `base` Clean | `base` Stop | `base` Tokens | `base` USD | `base` TUF/Amn | `nudges` Clean | `nudges` Stop | `nudges` Tokens | `nudges` USD | `nudges` TUF/Amn/Hint | Winner |
|---:|---|---|:---:|---|---:|---:|---|:---:|---|---:|---:|---|---|
| 01 | `r1_t2_S1T2_invariants` | `base→nudges` | No | `max_tokens` | `801,942` | `$0.1289` | `0 / 0/0` | YES | `end_turn` | `706,813` | `$0.1160` | `0 / 0/0 / 0` | **nudges** |
| 02 | `r1_t3_S2T1_batch_dsl` | `nudges→base` | No | `max_tokens` | `277,694` | `$0.0450` | `1 / 0/0` | No | `max_turn_requests` | `327,669` | `$0.0510` | `0 / 0/0 / 0` | Neither |
| 03 | `r1_t4_S2T2_audit_export` | `base→nudges` | No | `Internal error` | `155,820` | `$0.0243` | `0 / 0/0` | No | `max_turn_requests` | `485,083` | `$0.0750` | `0 / 0/0 / 0` | Neither |
| 04 | `r1_t5_S3T1_integration` | `nudges→base` | No | `Internal error` | `79,730` | `$0.0126` | `1 / 0/0` | No | `max_turn_requests` | `804,458` | `$0.1296` | `0 / 0/0 / 0` | Neither |
| 05 | `r1_t6_S3T2_clippy_verify` | `base→nudges` | YES | `end_turn` | `111,821` | `$0.0178` | `1 / 0/0` | YES | `end_turn` | `59,580` | `$0.0094` | `0 / 0/0 / 0` | Both |
| 06 | `r2_t2_S1T2_invariants` | `nudges→base` | YES | `end_turn` | `185,487` | `$0.0312` | `2 / 0/0` | YES | `end_turn` | `496,950` | `$0.0809` | `0 / 0/0 / 0` | Both |
| 07 | `r2_t3_S2T1_batch_dsl` | `base→nudges` | YES | `end_turn` | `306,850` | `$0.0517` | `0 / 0/0` | No | `max_turn_requests` | `383,290` | `$0.0633` | `0 / 0/0 / 0` | **base** |
| 08 | `r2_t4_S2T2_audit_export` | `nudges→base` | YES | `end_turn` | `313,220` | `$0.0500` | `0 / 0/0` | No | `Internal error` | `182,931` | `$0.0307` | `1 / 0/0 / 0` | **base** |
| 09 | `r2_t5_S3T1_integration` | `base→nudges` | YES | `end_turn` | `142,683` | `$0.0230` | `0 / 0/0` | YES | `end_turn` | `265,535` | `$0.0411` | `0 / 0/0 / 0` | Both |
| 10 | `r2_t6_S3T2_clippy_verify` | `nudges→base` | YES | `end_turn` | `264,280` | `$0.0414` | `0 / 0/0` | No | `max_tokens` | `776,810` | `$0.1221` | `0 / 0/0 / 0` | **base** |
| 11 | `r3_t2_S1T2_invariants` | `base→nudges` | YES | `end_turn` | `365,527` | `$0.0623` | `1 / 0/0` | YES | `end_turn` | `414,054` | `$0.0681` | `1 / 0/0 / 0` | Both |
| 12 | `r3_t3_S2T1_batch_dsl` | `nudges→base` | YES | `end_turn` | `672,514` | `$0.1105` | `0 / 0/0` | No | `Internal error` | `196,187` | `$0.0330` | `0 / 0/0 / 0` | **base** |
| 13 | `r3_t4_S2T2_audit_export` | `base→nudges` | YES | `end_turn` | `480,294` | `$0.0775` | `1 / 0/0` | YES | `end_turn` | `395,353` | `$0.0635` | `0 / 0/0 / 0` | Both |
| 14 | `r3_t5_S3T1_integration` | `nudges→base` | YES | `end_turn` | `199,683` | `$0.0323` | `0 / 0/0` | YES | `end_turn` | `230,110` | `$0.0368` | `1 / 0/0 / 0` | Both |
| 15 | `r3_t6_S3T2_clippy_verify` | `base→nudges` | YES | `end_turn` | `478,671` | `$0.0768` | `0 / 0/0` | No | `max_tokens` | `629,450` | `$0.0989` | `0 / 0/0 / 0` | **base** |
| 16 | `r4_t2_S1T2_invariants` | `nudges→base` | No | `Internal error` | `200,979` | `$0.0338` | `0 / 0/0` | No | `Internal error` | `0` | `$0.0000` | `0 / 0/0 / 0` | Neither |
| 17 | `r4_t3_S2T1_batch_dsl` | `base→nudges` | No | `Internal error` | `685,543` | `$0.1118` | `2 / 0/1` | No | `max_turn_requests` | `617,690` | `$0.0963` | `1 / 0/0 / 0` | Neither |
| 18 | `r4_t4_S2T2_audit_export` | `nudges→base` | No | `max_turn_requests` | `761,456` | `$0.1191` | `0 / 0/0` | No | `max_turn_requests` | `198,973` | `$0.0309` | `0 / 0/0 / 0` | Neither |
| 19 | `r4_t5_S3T1_integration` | `base→nudges` | No | `max_tokens` | `579,995` | `$0.0931` | `0 / 0/0` | No | `max_turn_requests` | `281,425` | `$0.0439` | `0 / 0/0 / 0` | Neither |
| 20 | `r4_t6_S3T2_clippy_verify` | `nudges→base` | YES | `end_turn` | `18,860` | `$0.0029` | `0 / 0/0` | YES | `end_turn` | `19,034` | `$0.0030` | `0 / 0/0 / 0` | Both |

---

## 3. Rung (c) — 3 Full Interleaved Confirm Runs (`n = 3` per arm, end-to-end check only)

| Round | Arm | Solved (`test=0` & `clippy=0`) | `cargo test` | `clippy` | Total Tokens | Est. USD |
|---:|---|:---:|---:|---:|---:|---:|
| R1 | `base` | No | `0` | `101` | `3,600,334` | `$0.5771` |
| R1 | `nudges` | **YES** | `0` | `0` | `2,329,137` | `$0.3776` |
| R2 | `nudges` | **YES** | `0` | `0` | `2,519,153` | `$0.4056` |
| R2 | `base` | No | `101` | `101` | `4,071,477` | `$0.6605` |
| R3 | `base` | **YES** | `0` | `0` | `1,667,274` | `$0.2745` |
| R3 | `nudges` | No | `101` | `101` | `3,073,036` | `$0.4987` |

- **`base` (`n = 3`):** `1 / 3` solved, `$1.5121` total, **`$1.5121` / solved task** (`9,339,085` tokens).
- **`nudges` (`n = 3`):** `2 / 3` solved, `$1.2818` total, **`$0.6409` / solved task** (`7,921,326` tokens).
- **Why this is NOT a win:** With `n = 3`, identical builds range from `0/3` to `3/3`. Because Rung (b) (`n = 20` paired turns) showed `nudges` finishing fewer turns (`8/20` vs `12/20`) at higher cost per clean turn (`$0.1492` vs `$0.0955`), **`PR #68` is NOT merged.**

---

## Conclusion

- **Verdict:** **Non-win / regression in Rung (b) (`n = 20` paired turns, `blink-code-16M` constant).**
- **Key Evidence:** `base` finished cleanly on `12/20` turns (`60.0%`, `$0.0955`/clean turn) vs `nudges` `8/20` (`40.0%`, `$0.1492`/clean turn) — `1–5` paired head-to-head. The `n = 3` Rung (c) confirm (`2/3` vs `1/3`) was small-sample noise.
- **Gaps Exposed:**
  1. **Dead trigger in live turns:** `EDIT_PROGRESS_HINT` fired **0 times** across all 20 paired turns (`n = 0` amnesia streaks on `nudges`), despite occurring `n = 195` times in longer uncapped historical runs—meaning post-failure read thrashing is a late-turn symptom rather than the primary cause of `400k`-capped failures.
  2. **Retry cap is not the bottleneck:** `tool_use_failed` already recovered on `91.6%` (`141/154`) of Rung (a) calls; raising `MAX_TOOL_USE_RETRIES` `2 → 4` did not improve paired turn completion (`5/12` vs `7/12` on TUF/error pairs) and coincided with `max_turn_requests` stops jumping `1 → 7`.
  3. **Pruning truncates failing checks (verified via `spec-ai-lldb-mcp`):** `ToolLoopTranscript::render` (`pruning.rs:313`) truncates any `Success` output `> 1,200` chars behind `prune_watermark`—including failing `cargo test`/`clippy` outputs (recorded as `Success` since `#43`).
- **Targeted Improvements:**
  1. Keep `PR #68` unmerged (do not ship nudges that fail paired Rung (b) evaluation).
  2. Target the actual dominant failure modes directly on an expanded 28-snapshot paired ladder (`20` standard + `8` stored slow-grind T6 turns):
     - **Pin the latest failing `shell` check output** in `ToolLoopTranscript::render` so pruning never erases active compiler/clippy diagnostics.
     - **Multi-edit tool call** so several lint/compile fixes land in one model step (cutting round-trips, `max_tool_output_bytes`, and uncached prompt replay).
     - Audit `max_tool_output_bytes` (`256 KB`) and `max_repeated_tool_calls` (`search`) cutoffs, which accounted for half of `max_turn_requests` stops on long turns.
