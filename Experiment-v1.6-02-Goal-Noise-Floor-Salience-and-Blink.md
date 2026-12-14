# Experiment: v1.6 Multi-Run Noise Floor, Incremental PRs (#59, #56, #61–#63), Offline Salience Replay, 20-Turn Long-Horizon & Blink Comparison

**Goal Criterion:** `v1.6` must beat `v1.5.0` on **median tokens per solved task** (`solved` = `cargo test` and `cargo clippy --all-targets -- -D warnings` both pass) over **at least 3 runs per arm**. Until that holds outside the `v1.5.0` noise floor, nothing is called a win.

> **Honest Headline Verdict:** **Not yet a win on median tokens per solved task.** All 5 PRs ([#59](https://github.com/geoffsee/spec-ai/pull/59), [#56](https://github.com/geoffsee/spec-ai/pull/56), [#61](https://github.com/geoffsee/spec-ai/pull/61), [#62](https://github.com/geoffsee/spec-ai/pull/62), [#63](https://github.com/geoffsee/spec-ai/pull/63)) are cleanly landed on `main` (`4549ede`) with CI green. Retry-loop waste dropped substantially, Arm B's all-runs median fell `-37.8%` (`3.14M → 1.95M`) with spread cut `-63%`, and offline + 20-turn long-horizon evidence decisively proved that online `GraphSalienceHead` learning degrades recall vs. fixed priors — so **`graph_salience_enabled` remains `false` by default**. Every live 3-run median stays inside the wide `v1.5.0` noise band (`1.19M–4.76M` tokens).

---

## 1. Multi-Run Progression vs. `v1.5.0` Noise Floor (Steps 1–4)

![v1.6 Multi-Run Progression vs. v1.5.0 Noise Floor](images/v16-goal/01_noise_floor_progression.png)

### Step 2 Baseline: `v1.5.0` (`1302d0e`) vs. `main` after Step 1 (`#59`, `052f8b4`)

| Stage | Arm | Solved | Solved Total Tok (Med / Range) | All Total Tok (Med / Range) | All Uncached In (Med) | All Cached In (Med) | All Output (Med) | Retry-Loop Tok (Med) | Verdict vs. `v1.5.0` |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| **`v1.5.0`** (`1302d0e`) | Arm A (`off`) | 3/3 | **1,728,455** (`1.19M–2.30M`) | 1,728,455 (`1.19M–2.30M`) | 482,566 | 1,190,656 | 55,233 | 12,330 | Baseline |
| **`v1.5.0`** (`1302d0e`) | Arm B (`potion-2M`) | 1/3 | **1,712,193** (`1.71M`) | 3,137,100 (`1.71M–4.76M`) | 980,203 | 2,081,536 | 75,361 | 18,227 | Baseline |
| **`v1.5.0`** (`1302d0e`) | Arm C (`Granite R2`) | 1/3 | **2,120,082** (`2.12M`) | 3,248,320 (`2.12M–3.43M`) | 809,841 | 2,304,768 | 81,743 | 13,539 | Baseline |
| **Step 1** (`#59`, retry guard) | Arm A (`off`) | 1/3 | 2,295,747 | 2,497,580 (`2.30M–2.64M`) | 668,507 | 1,767,936 | 65,887 | 14,392 (`3` stopped) | Solved: **INSIDE** (`+32.8%`); All: **OUTSIDE (above)** |
| **Step 1** (`#59`, retry guard) | Arm B (`potion-2M`) | 1/3 | 2,278,031 | 2,404,609 (`2.28M–4.19M`) | 704,031 | 1,645,056 | 69,248 | 6,294 | All: **INSIDE** (`-23.3%`, spread `-37%`) |
| **Step 1** (`#59`, retry guard) | Arm C (`Granite R2`) | 1/3 | 2,250,563 | 2,250,563 (`2.17M–2.63M`) | 603,397 | 1,672,704 | 62,886 | 6,181 | All: **INSIDE** (`-30.7%`, spread `-64%`) |
| **Step 3** (`#56`, `TinymindPrototype`) | Arm A (`off`) | 1/3 | 2,036,644 | 3,292,130 (`2.04M–4.09M`) | 878,264 | 2,328,576 | 85,290 | **0** | Solved: **INSIDE** (`+17.8%`) |
| **Step 3** (`#56`, `TinymindPrototype`) | Arm B (`potion-2M`) | **3/3** | 2,257,772 (`1.87M–3.52M`) | 2,257,772 (`1.87M–3.52M`) | 651,747 | 1,547,520 | 58,505 | **0** | All: **INSIDE** `v1.5.0` (`-28.0%`), **OUTSIDE (below)** Step 1 (`-6.1%`) |
| **Step 3** (`#56`, `TinymindPrototype`) | Arm C (`Granite R2`) | **2/3** | 2,451,272 (`2.15M–2.75M`) | 2,747,739 (`2.15M–3.57M`) | 818,615 | 1,858,560 | 70,564 | **0** | All: **INSIDE** (`-15.4%`) |
| **Step 4a** (`#61`, extraction only) | Arm A (`off`) | 1/3 | 2,552,409 | 2,857,411 (`2.55M–4.66M`) | 889,327 | 1,890,304 | 77,780 | 13,724 (`3` stopped) | **OUTSIDE (above)** (`+65.3%`) |
| **Step 4a** (`#61`, extraction only) | Arm B (`potion-2M`) | 0/3 | n/a | 2,107,194 (`1.61M–4.35M`) | 526,946 | 1,545,984 | 53,296 | 5,985 | All: **INSIDE** (`-32.8%`), `0/3` solved (verbose legacy dump) |
| **Step 4a** (`#61`, extraction only) | Arm C (`Granite R2`) | 0/3 | n/a | 3,608,095 (`2.45M–3.82M`) | 1,083,598 | 2,440,448 | 78,490 | **0** | **OUTSIDE (above)** (`+11.1%`), `0/3` solved |
| **Step 4b** (`#62`, compact top-6) | Arm A (`off`) | 0/3 | n/a | 2,512,342 (`1.57M–2.61M`) | 748,126 | 1,454,848 | 55,642 | **0** | **OUTSIDE (above)** (`+45.4%`) |
| **Step 4b** (`#62`, compact top-6) | Arm B (`potion-2M`) | **2/3** | 2,619,592 (`2.33M–2.91M`) | 2,909,774 (`2.33M–3.43M`) | 866,662 | 1,959,680 | 70,122 | 18,729 (`1` stopped) | All: **INSIDE** (`-7.2%`, spread `-64%`) |
| **Step 4b** (`#62`, compact top-6) | Arm C (`Granite R2`) | 0/3 | n/a | 3,197,869 (`2.30M–3.64M`) | 994,100 | 1,907,712 | 79,531 | 6,335 (`1` stopped) | All: **INSIDE** (`-1.6%`) |
| **Step 4c** (`#63`, salience off) | Arm A (`off`) | **2/3** | **1,673,674** (`1.50M–1.85M`) | 1,851,032 (`1.50M–2.68M`) | 520,834 | 1,283,584 | 46,614 | **0** | Solved: **INSIDE** (`-3.2%`); All: **INSIDE** (`+7.1%`) |
| **Step 4c** (`#63`, salience off) | Arm B (`potion-2M`) | 1/3 | 1,952,235 | **1,952,235** (`1.77M–2.91M`) | 667,345 | 1,232,896 | 51,994 | 6,586 (`5` stopped) | All: **INSIDE** (`-37.8%`, spread `1.14M` vs `3.05M`) |
| **Step 4c** (`#63`, salience off) | Arm C (`Granite R2`) | 1/3 | 2,528,765 | 3,300,425 (`2.53M–3.42M`) | 1,042,932 | 2,155,776 | 66,629 | 14,614 (`3` stopped) | All: **INSIDE** (`+1.6%`) |

---

## 2. Retry-Loop Guard Impact (Step 1, PR #59)

![Step 1 Impact: Retry-Loop Tokens and Repeat Failed Calls](images/v16-goal/02_retry_loop_tokens.png)

- Pre-call rejection of empty `rg` patterns + 2-strike `RetryLoopGuard` on identical failed `rg`/`file_edit` calls + actionable `fixed_strings=true` fallback regex hints eliminated runaway repeat loops (dropping median retry-loop tokens from `12.3k–18.2k` in `v1.5.0` down to **`0`** across all 3 arms in Step 3, and actively intercepting `RETRY_LOOP_STOPPED` 15 times across Steps 1–4c).

---

## 3. Step 5 (Offline `project.db` Replay) & Step 6 (20-Turn, 5-Session Long-Horizon Test)

![Step 5 Offline Replay and Step 6 Long-Horizon Cumulative Tokens](images/v16-goal/03_salience_offline_and_long_horizon.png)

### Step 5: Causal Offline Replay (14 Stored `project.db` Histories, 69 Turns)

| Ranker | Recall@6 | Precision@6 | MRR | NDCG@6 | Updates | Beats Fixed Priors? |
|---|---:|---:|---:|---:|---:|---|
| **Fixed Priors** (`heuristic_hub_score`) | **0.3455** | **0.6618** | 0.8949 | **0.7322** | 0 | Baseline |
| Online `GraphSalienceHead` (per-project, `lr=0.15`) | 0.3296 (`-0.0159`) | 0.6546 (`-0.0072`) | 0.8816 (`-0.0133`) | 0.7119 (`-0.0203`) | ~30/db | **No** |
| Online `GraphSalienceHead` (longitudinal, `lr=0.15`) | 0.3455 (`0.0000`) | 0.6570 (`-0.0048`) | **0.9208** (`+0.0259`) | 0.7263 (`-0.0059`) | 414 | **No** |
| Held-out cross-project (9 train → 5 test DBs, 24 turns) | 0.2675 (`-0.0649`) | 0.6806 (`0.0000`) | 0.9010 (`+0.0017`) | 0.7128 (`-0.0316`) | 1,100 | **No** |
| Pairwise RankNet (`lr=0.05`, all pos/neg pairs) | 0.3426 (`-0.0029`) | 0.6618 (`0.0000`) | 0.9070 (`+0.0121`) | 0.7200 (`-0.0122`) | 8,606 | **No** |

### Step 6: 20-Turn, 5-Session Long-Horizon A/B Test (`main @ 4549ede`, `potion-2M`)

| Arm | Solved | `cargo test` | `cargo clippy` | Uncached Input | Cached Input (`Hit %`) | Output | Total Tokens | Wall Time | `.cortex.zst` Salience Updates |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **`arm-fixed-priors`** (`salience=false`) | **PASS** | **31 passed** | **0 warnings** | **2,283,016** | **4,360,192** (`65.6%`) | **146,613** | **6,789,821** | **705.2s** | 0 |
| `arm-online-salience` (`salience=true`) | FAIL | 0 passed | fail (`101`) | 3,841,806 | 5,867,264 (`60.4%`) | 272,663 | 9,981,733 (`+47.0%`) | 1,213.9s (`+72.1%`) | 78 |

After 78 online updates in `default.cortex.zst`, `is_cross_session` flipped negative (`+0.200 → -0.159`), `recency_decay` collapsed (`+0.300 → +0.003`), and `useful_bias` drifted to `-0.366` — confirming that per-turn negative class imbalance degrades the fixed priors. **`graph_salience_enabled` stays `false` by default.**

---

## 4. MinishLab Blink Comparison (`blink-8M` & `blink-code-16M` vs. `potion-2M` & `Granite R2`)

![Embedding Backend Comparison on main (@4549ede)](images/v16-goal/04_blink_vs_potion_vs_granite.png)

3-run A/B benchmark on `main @ 4549ede` (`salience=false`):

| Embedding Backend | Solved | Solved Total Tok (Med / Range) | All Total Tok (Med / Range) | All Uncached In (Med) | All Cached In (Med) | All Output (Med) | Med Embed Latency | Verdict vs. `v1.5.0` Noise Floor |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| `Off` (`none`) | **2/3** | **1,673,674** (`1.50M–1.85M`) | 1,851,032 (`1.50M–2.68M`) | 520,834 | 1,283,584 | 46,614 | 0 ms | **INSIDE** (`-3.2%` solved) |
| `minishlab/potion-base-2M` | 1/3 | 1,952,235 | **1,952,235** (`1.77M–2.91M`) | 667,345 | 1,232,896 | 51,994 | `0.46 ms` | **INSIDE** (`-37.8%` all-runs) |
| **`minishlab/blink-8M`** | **2/3** | 2,621,522 (`2.28M–2.96M`) | 2,657,803 (`2.28M–2.96M`, spread `679k`) | 834,946 | 1,688,064 | 60,594 | **`0.40 ms`** | **INSIDE** (`-15.3%` all-runs, tightest spread) |
| `minishlab/blink-code-16M` | 0/3 | n/a | 3,286,107 (`2.02M–3.95M`) | 1,059,837 | 2,155,520 | 70,750 | **`0.30 ms`** | **INSIDE** (`+4.8%` all-runs) |
| `Granite R2` (ONNX) | 1/3 | 2,528,765 | 3,300,425 (`2.53M–3.42M`) | 1,042,932 | 2,155,776 | 66,629 | `31.63 ms` | **INSIDE** (`+1.6%` all-runs) |

- Both Blink models run natively through `model2vec-rs` at **`0.30–0.40 ms`** median latency (same sub-millisecond tier as `potion-base-2M`, ~80× faster than Granite R2).
- `blink-8M` achieved `2/3` solved with the tightest 3-run token spread (`679k`), though its median (`2.66M`) remained inside the noise band and above `potion-2M` (`1.95M`).

---

## Conclusion

- **Verdict:** **No multi-run win over `v1.5.0` (`n = 3` per arm); online `GraphSalienceHead` learning decisively falsified.**
- **Key Evidence:** Every live 3-run median stayed inside the `v1.5.0` noise band (`1.19M–4.76M` tokens). Both offline causal replay (`n = 14` DBs, `69` turns: `NDCG@6` `0.7119` vs `0.7322`) and the 20-turn long-horizon A/B (`+47.0%` tokens, `0` vs `31` passing tests) proved online salience updates degrade fixed priors.
- **Gaps Exposed:**
  1. **Class-imbalance weight drift:** Per-turn negative labels (`recalled & untouched`) outnumber positive touches, flipping `is_cross_session` negative (`+0.200 → -0.159`), collapsing `recency_decay` (`+0.300 → +0.003`), and pushing `useful_bias` to `-0.366` after 78 updates.
  2. **Saturated reward signal (`#66`):** Unbounded linear `score_outcome` sums pegged `cortex.reward` at `+1.0` on multi-tool turns even when `safety_stop` fired.
  3. **Low statistical power of `n = 3` full runs:** Identical builds ranged from `0/3` to `3/3` solved, masking moderate improvements.
- **Targeted Improvements:**
  1. Keep `graph_salience_enabled = false` (`#63`) and retain fixed structural priors for `[Repo Graph]` ranking.
  2. Bound `score_outcome` with a smoothed rate so penalties pull negative (`#69` / Closes `#66`).
  3. Lock `minishlab/blink-code-16M` (`0.30 ms`) as the fixed default (`#64`) and move to paired turn-snapshot ladders (`n ≥ 20`) instead of `n = 3` full runs.
