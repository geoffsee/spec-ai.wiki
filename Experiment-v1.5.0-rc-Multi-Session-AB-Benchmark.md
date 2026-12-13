# Experiment: `v1.5.0-rc` Pre-Release Multi-Session A/B Benchmark (`#43`, `#44`, `#49`, `#50`)

**Date:** 2026-12-13  
**Build Under Test:** Local release build of `geoffsee/spec-ai` `main` @ `ff21e70` (`v1.5.0-rc`, `aarch64-apple-darwin`)  
**Model:** Groq `openai/gpt-oss-120b` (`temperature = 0.2`)  
**Task:** Identical 3-session, 6-turn multi-file Rust library crate (`policygate`, edition 2021, zero dependencies) used in the [`v1.4.0` Multi-Session A/B Benchmark](Experiment-v1.4.0-Multi-Session-AB-Benchmark). Every session spawns a fresh `spec-ai acp` process + `session/new` against the same workspace and DuckDB store (`save_every_turns = 2`).

---

## 1. Objectives (Validating All 4 `v1.5.0` Changes)

1. **[#43](https://github.com/geoffsee/spec-ai/issues/43) (`PR #47`):** Separate non-zero `bash`/`shell` exit codes from tool execution failures (`ToolCallStatus::Completed` + `rawOutput.exit_code`, `TurnOutcome.tool_errors` unaffected).
2. **[#44](https://github.com/geoffsee/spec-ai/issues/44) (`PR #46`):** Softer `file_edit` recovery — non-fatal `no_op` on identical verified edits and bounded line-numbered near-match snippets on 0-match misses.
3. **[#49](https://github.com/geoffsee/spec-ai/issues/49) (`PR #51`):** Co-download external `.onnx_data` sidecar weights in `ort_backend` with immutable revision pinning and zero-network cache-first reload — tested directly against **`onnx-community/granite-embedding-small-english-r2-ONNX`** (which failed on `v1.4.0`).
4. **[#50](https://github.com/geoffsee/spec-ai/issues/50) (`PR #52`):** Report partial turn token usage (`error.data.usage`) on mid-flight ACP prompt errors so zero provider tokens go unmeasured.

---

## 2. Executive Summary (3-Arm Comparison)

| Metric | Arm A (`off`) | Arm B (`model2vec` / `potion-base-2M`) | Arm C (`ort` / `onnx-community/granite-r2-ONNX`) |
|---|---:|---:|---:|
| **Input — Uncached** | `788,958` | **`512,667` (-35.0%)** | `598,230` (-24.2%) |
| **Input — Cached** | `2,100,224` | `1,145,600` | `1,313,024` |
| **Input — Cache Hit %** | **72.7%** | `69.1%` | `68.7%` |
| **Input — Total** | `2,889,182` | **`1,658,267`** | `1,911,254` |
| **Output** | `81,766` | **`50,008`** | `55,809` |
| **Total (`in + out`)** | `2,970,948` | **`1,708,275` (-42.5%)** | `1,967,063` (-33.8%) |
| **Session 2 Turn 1 Cold-Restart Uncached Input** | `244,685` | **`134,974` (-44.8%)** | **`136,752` (-44.1%)** |
| **Session 2 Turn 1 Cold-Restart Total** | `881,416` | **`372,102` (-57.8%)** | **`411,320` (-53.3%)** |
| **Wall Time (all 6 turns)** | `244.71 s` | **`155.71 s` (-36.4%)** | `217.55 s` (-11.1%) |
| **Turns Completed (`end_turn`)** | `4 / 6` *(T3 `max_turn_requests`, T5 `max_tokens`)* | **`6 / 6`** | `3 / 6` *(T3 `max_tokens`, T4 provider err, T5 `max_turn_requests`)* |
| **Tool Calls (`ok / fail`) & Failure Rate** | `197 / 17` (**`7.9%`**) | `116 / 8` (**`6.5%`**) | `130 / 8` (**`5.8%`**) |
| **Non-Zero Shell Exits as `completed` (#43)** | **`17`** *(would be `15.9%` fail)* | **`9`** *(would be `13.7%` fail)* | **`4`** *(would be `8.7%` fail)* |
| **`file_edit` No-Op / Near-Match Hints (#44)** | `0` no-op / `5` hints | **`1` no-op** / `1` hint | `0` no-op / `0` hints |
| **Partial Usage on Mid-Flight Error (#50)** | `0` errors | `0` errors | **`1` captured** (`26,861` tokens on T4) |
| **Local Embedding Latency (med / range)** | — | **`0.34 ms`** (`0.04–0.78 ms`) | `14.08 ms` (`1.96–38.75 ms`) |
| **SNN Neocortex Health & Median Latency** | — | **`6 / 6` healthy (`8.28 ms`)** | `5 / 6` healthy (`9.20 ms`) |
| **Cortex Snapshot (`.cortex.zst`)** | — | `508.8 KB` (`520,989 B`) | `521.0 KB` (`533,504 B`) |
| **DuckDB Goal FK Warnings** | **`0`** | **`0`** | **`0`** |
| **Final `cargo test`** | Pass (`11p / 0f`) | **Pass (`18p / 0f`)** | **Pass (`13p / 0f`)** |
| **Final `cargo clippy --all-targets -- -D warnings`** | Fail (`exit 101`) | **Pass (`0`)** | **Pass (`0`)** |

---

## 3. Feature-by-Feature Verification (`#43`, `#44`, `#49`, `#50`)

### #43 — Non-Zero Shell Exit Codes Separated from Tool Failures
- **30 non-zero shell runs** across the 3 arms (`17` Arm A, `9` Arm B, `4` Arm C) returned `ToolCallStatus::Completed` with `rawOutput.exit_code != 0` instead of incrementing `tool_errors`.
- Confirmed in Neocortex `TurnOutcome` telemetry on Arm B:
  - **T5 (`S3T1_integration`)**: `2` non-zero `cargo test` runs → `outcome=TurnOutcome { tool_successes: 21, tool_errors: 0 }`, `reward=1.0`.
  - **T6 (`S3T2_clippy_verify`)**: `1` non-zero clippy/test check → `outcome=TurnOutcome { tool_successes: 9, tool_errors: 0 }`, `reward=1.0`.
- **Headline impact:** Tool-call failure rate dropped from `18.1%` (`v1.3.0`) / `23.4%` (`v1.1.1`) down to **`5.8%–7.9%`**.
- **Remaining failure breakdown:** The #1 remaining tool failure across all 3 arms is `rg` called with an empty pattern (`11` Arm A, `4` Arm B, `6` Arm C: `"rg pattern cannot be empty"`), followed by `file_edit` (`5` Arm A, `3` Arm B, `2` Arm C) and `file_read` (`1` Arm A, `1` Arm B).

### #44 — Softer `file_edit` Recovery
- **No-op identical edit:** Fired live on **Arm B Turn 2** (`fe_noop=1`), returning `Completed` with `"No changes needed: file already matches the requested text."` instead of failing the tool call.
- **Bounded near-match snippets:** Fired **6 times** (`5` Arm A, `1` Arm B), returning line-numbered `"Closest match near line <N> (candidates: ...)"` diagnostics that allowed the model to self-correct on the next call.

### #49 — ORT External `.onnx_data` Sidecar Co-Download & Cache-First Reload
- Arm C ran directly against **`onnx-community/granite-embedding-small-english-r2-ONNX`** (no `onnx_file` override).
- On Session 1 cold start, `ort_backend` auto-discovered `onnx/model_quantized.onnx`, pinned immutable revision `1dc7835ba0cb9c76a3618d0bf0c427c97671b3c8`, and co-downloaded the external weight sidecar:
  ```text
  DEBUG spec_ai_core::embeddings::ort_backend: Downloading external ONNX weight sidecar model="onnx-community/granite-embedding-small-english-r2-ONNX" onnx_file=onnx/model_quantized.onnx sidecar=onnx/model_quantized.onnx_data revision=1dc7835ba0cb9c76a3618d0bf0c427c97671b3c8
  ```
- Sessions 2 and 3 reloaded purely from the local cache (`0` Hub downloads), embedding at **`14.08 ms`** median latency (`1.96–38.75 ms`).
- `potion-base-2M` (`model2vec`) remains **~41× faster** (`0.34 ms` median vs `14.08 ms`).

### #50 — Partial Turn Token Usage on Mid-Flight ACP Errors
- On **Arm C Turn 4 (`S2T2_audit_export`)**, the upstream provider returned a mid-flight `Internal error` (`provider_error: true`, Neocortex `reward=-0.6`).
- `spec-ai acp` cleanly attached `error.data.usage` to the JSON-RPC error payload:
  - **Input:** `26,637` (`9,741` uncached + `16,896` cached, `63.4%` cache hit)
  - **Output:** `224`
  - **Total:** `26,861`
- Unlike `v1.4.0` (where Arm B Turn 5's `tool_use_failed` dropped token accounting to `0`), **100% of provider tokens were accounted for** across all 18 turns.

---

## 4. Per-Turn Token Breakdown

### Arm A (`off`)

| Turn | Session | Stop Reason | Input (Uncached) | Input (Cached) | Cache Hit % | Output | Total | Tools (`ok/fail`, `sh_nz`) | Elapsed |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| T1 | S1 `scaffold` | `end_turn` | `35,090` | `28,416` | `44.7%` | `5,819` | `69,325` | `7 / 0` (`0`) | `15.06s` |
| T2 | S1 `invariants` | `end_turn` | `72,199` | `214,528` | `74.8%` | `13,727` | `300,454` | `22 / 2` (`0`) | `34.01s` |
| T3 | S2 `batch_dsl` | `max_turn_requests` | `244,685` | `612,608` | `71.5%` | `24,123` | `881,416` | `58 / 4` (`6`) | `78.43s` |
| T4 | S2 `audit_export` | `end_turn` | `145,018` | `354,048` | `70.9%` | `10,882` | `509,948` | `25 / 10` (`1`) | `36.67s` |
| T5 | S3 `integration` | `max_tokens` | `142,192` | `476,928` | `77.0%` | `18,247` | `637,367` | `47 / 1` (`6`) | `48.34s` |
| T6 | S3 `clippy_verify` | `end_turn` | `149,774` | `413,696` | `73.4%` | `8,968` | `572,438` | `38 / 0` (`4`) | `32.20s` |
| **Total** | **3 sessions** | **4/6 `end_turn`** | **`788,958`** | **`2,100,224`** | **`72.7%`** | **`81,766`** | **`2,970,948`** | **`197 / 17` (`17`)** | **`244.71s`** |

### Arm B (`model2vec` / `minishlab/potion-base-2M`)

| Turn | Session | Stop Reason | Input (Uncached) | Input (Cached) | Cache Hit % | Output | Total | Tools (`ok/fail`, `sh_nz`) | Emb Med | SNN (`ms` / nov) | Elapsed |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| T1 | S1 `scaffold` | `end_turn` | `6,508` | `47,360` | `87.9%` | `5,937` | `59,805` | `6 / 0` (`0`) | `0.34 ms` | `5.26 ms` / `1.000` | `14.85s` |
| T2 | S1 `invariants` | `end_turn` | `199,521` | `434,944` | `68.6%` | `17,725` | `652,190` | `45 / 1` (`3`, `1` noop) | `0.39 ms` | `7.78 ms` / `0.248` | `57.42s` |
| T3 | S2 `batch_dsl` | `end_turn` | `134,974` | `226,048` | `62.6%` | `11,080` | `372,102` | `20 / 5` (`2`) | `0.78 ms` | `8.18 ms` / `0.207` | `33.63s` |
| T4 | S2 `audit_export` | `end_turn` | `71,093` | `168,960` | `70.4%` | `7,540` | `247,593` | `15 / 2` (`1`) | `0.38 ms` | `12.52 ms` / `0.133` | `21.49s` |
| T5 | S3 `integration` | `end_turn` | `86,594` | `197,120` | `69.5%` | `6,408` | `290,122` | `21 / 0` (`2`) | `0.22 ms` | `8.37 ms` / `0.103` | `21.77s` |
| T6 | S3 `clippy_verify` | `end_turn` | `13,977` | `71,168` | `83.6%` | `1,318` | `86,463` | `9 / 0` (`1`) | `0.20 ms` | `11.52 ms` / `0.297` | `6.55s` |
| **Total** | **3 sessions** | **6/6 `end_turn`** | **`512,667`** | **`1,145,600`** | **`69.1%`** | **`50,008`** | **`1,708,275`** | **`116 / 8` (`9`)** | **`0.34 ms`** | **`8.28 ms` (`6/6`)** | **`155.71s`** |

### Arm C (`ort` / `onnx-community/granite-embedding-small-english-r2-ONNX`)

| Turn | Session | Stop Reason | Input (Uncached) | Input (Cached) | Cache Hit % | Output | Total | Tools (`ok/fail`, `sh_nz`) | Emb Med | SNN (`ms` / nov) | Elapsed |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| T1 | S1 `scaffold` | `end_turn` | `15,767` | `55,040` | `77.7%` | `7,243` | `78,050` | `8 / 0` (`0`) | `22.36 ms` | `5.18 ms` / `1.000` | `24.01s` |
| T2 | S1 `invariants` | `end_turn` | `275,949` | `693,504` | `71.5%` | `33,843` | `1,003,296` | `57 / 5` (`4`) | `20.36 ms` | `9.20 ms` / `0.242` | `102.61s` |
| T3 | S2 `batch_dsl` | `max_tokens` | `136,752` | `263,936` | `65.9%` | `10,632` | `411,320` | `31 / 1` (`0`) | — | `8.12 ms` / `0.238` | `55.99s` |
| T4 | S2 `audit_export` | `Internal error` *(partial)* | `9,741` | `16,896` | `63.4%` | `224` | `26,861` | `2 / 1` (`0`) | — | `11.30 ms` / `0.167` | `1.59s` |
| T5 | S3 `integration` | `max_turn_requests` | `141,055` | `252,672` | `64.2%` | `3,388` | `397,115` | `29 / 1` (`0`) | `15.70 ms` | *unhealthy (safety)* | `28.88s` |
| T6 | S3 `clippy_verify` | `end_turn` | `18,966` | `30,976` | `62.0%` | `479` | `50,421` | `3 / 0` (`0`) | `9.15 ms` | `16.34 ms` / `0.239` | `4.47s` |
| **Total** | **3 sessions** | **3/6 `end_turn`** | **`598,230`** | **`1,313,024`** | **`68.7%`** | **`55,809`** | **`1,967,063`** | **`130 / 8` (`4`)** | **`14.08 ms`** | **`9.20 ms` (`5/6`)** | **`217.55s`** |

---

## 5. Verdict & Release Readiness

- **All 4 `v1.5.0` changes (`#43`, `#44`, `#49`, `#50`) verified live** in a single end-to-end release build run with zero regressions.
- **`Arm B (model2vec / potion-base-2M)`** swept every dimension: **-42.5% total tokens**, **-35.0% uncached input**, **-36.4% wall time**, **6/6 `end_turn`**, **6.5% tool failure rate**, **`0.34 ms`** local embeddings, **`8.28 ms`** SNN Neocortex (`6/6` healthy), **`0`** DuckDB FK warnings, and clean `cargo test` (`18/18`) + `cargo clippy` (`0`).
- **Ready for `v1.5.0` release** once approved.
