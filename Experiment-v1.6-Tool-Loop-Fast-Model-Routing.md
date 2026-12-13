# Experiment: v1.6 Tool-Loop Fast-Model Routing (`tinymind` + `gpt-oss-20b` / `120b` + `blink-code-16M`)

**Date:** 2026-12-13  
**Branch / Prototype:** `feat/tool-loop-fast-routing` (branched from `main @ 4549ede`)  
**Models:** Main = `openai/gpt-oss-120b`, Fast = `openai/gpt-oss-20b` (Groq OpenAI-compatible endpoint)  
**Embeddings:** `model2vec` / `minishlab/blink-code-16M`  
**Task:** Standard 3-session, 6-turn `policygate` Rust crate benchmark (`S1T1_scaffold` → `S3T2_clippy_verify`)

---

## 1. Objective & Design

Previous forensic analysis of `v1.5.0`–`v1.6` benchmarks showed that `PR #56` (`TinymindPrototype` routing head) had **0 fast-model calls** across 11,162 `model_usage` rows because `fast_reasoning` was off and the legacy pre-loop `detect_task_type` gate never matched coding prompts.

This experiment connects the `tinymind` router directly inside the tool loop so `openai/gpt-oss-20b` can handle eligible tool-loop steps while `openai/gpt-oss-120b` handles harder steps and recoveries:

1. **Per-step feature encoding:** Before each tool-loop LLM call, encode `step_idx` + previous tool name, success flag, and output/error snippet via `minishlab/blink-code-16M` (`~0.14–0.41 ms`) directly into `TinymindRouteHead` (`predict_route_for_embedding`, zero SNN overhead).
2. **Cold-start exploration:** Until `TinymindPrototype` has seen at least one training example for both classes (`0 = fast`, `1 = main`), send **every 4th call** to `fast` so the router can bootstrap out of its `[0.5, 0.5]` prior.
3. **Asymmetric confidence threshold:** Once both classes are seen, dispatch to `fast` only when `P(fast) >= route_confidence` (`0.65`); otherwise default to `main`.
4. **Model-error-only redo on `main`:**
   - **Pre-execution redo:** If `fast` returns a provider error (`tool_use_failed`), an empty reply, a missing required tool call, an unknown tool name, or invalid/blocked pre-call args, immediately train `label = 1 (main)` and redo that exact call on `main`.
   - **Post-execution feedback:** After `fast` executes valid tool calls, train `label = 1 (main)` if any **non-`shell`** tool fails (e.g. `file_edit` mismatch, bad `rg` regex), and `label = 0 (fast)` otherwise. Legitimate non-zero `shell` exits (`cargo test` / `cargo clippy` failures) are **not** blamed on the fast model.
5. **Per-call model attribution:** Record the actual invoked provider (`openai/gpt-oss-20b` vs. `openai/gpt-oss-120b`) in DuckDB `model_usage`.

**Done criterion:** A live benchmark run shows `openai/gpt-oss-20b` calls recorded in `model_usage`.

---

## 2. Run 1 — Bug Caught Live (`fast_provider` Missing Tools)

During Run 1 (`eval-fast-routing-run1`), `AgentBuilder` constructed `fast_provider` via `create_provider()` instead of `create_provider_with_tools(&fast_app_config, &tool_registry)`. As a result:

- Groq received `tools = None` (`tool_choice = none`) on `fast_provider`.
- `1 / 4` fast calls (final text completion on T1) succeeded (`label = 0`), while `3 / 4` tool-bearing fast calls were rejected by Groq with `"Tool choice is none, but model called a tool"`.
- The redo guard caught all `3 / 3` failures, redid them transparently on `120b`, trained `label = 1`, and the run still **solved** (`cargo test = 0`, `cargo clippy = 0`) in `317.0s` (`2,813,249` total tokens, `66.3%` cache hit).

**Fix applied:** Updated `crates/spec-ai-core/src/agent/builder.rs` to create `fast_provider` with `create_provider_with_tools(&fast_app_config, &tool_registry)` (inheriting `api_key_source` when the provider matches `model.provider`).

---

## 3. Run 2 — Clean Tool-Loop Fast Routing (`eval-fast-routing-run2`)

### 3.1 `model_usage` Breakdown & Online Router Trace

![LLM Call Split and Online Router Trace](images/v16-fast-routing/01_model_split_and_router_phases.png)

| Model | Calls | Call Share | Prompt Tokens | Completion Tokens | Total Tokens |
|---|---:|---:|---:|---:|---:|
| `openai/gpt-oss-120b` (main) | `178` | `86.4%` | `2,294,903` | `59,918` | `2,354,821` |
| `openai/gpt-oss-20b` (fast) | **`28`** | **`13.6%`** | `349,137` | `11,455` | `360,592` |
| **Total (`model_usage`)** | **`206`** | **`100.0%`** | **`2,644,040`** | **`71,373`** | **`2,715,413`** |

> Note: ACP session totals (`summary.json`) report `2,672,797` total tokens (`878,544` uncached input + `1,722,880` cached input [`66.2%` hit] + `71,373` output) across `300.0s` wall time and `184 / 14` tool calls (`7.1%` fail rate).

### 3.2 Per-Turn Token & Cache Hit Rate Summary (Run 2)

![Per-Turn Token Breakdown and Cache Hit Rate](images/v16-fast-routing/02_per_turn_tokens_and_cache.png)

| Turn | Stop Reason | Uncached Input | Cached Input | Cache Hit % | Output | Total Tokens | Tools (OK/Fail) | Wall Time |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| `T1 S1T1_scaffold` | `end_turn` | `33,425` | `26,368` | `44.1%` | `7,255` | `67,048` | `6 / 1` | `24.1s` |
| `T2 S1T2_invariants` | `Internal error`* | `36,474` | `48,896` | `57.3%` | `7,926` | `93,296` | `8 / 1` | `21.1s` |
| `T3 S2T1_batch_dsl` | `Internal error`* | `257,645` | `431,616` | `62.6%` | `18,052` | `707,313` | `54 / 2` | `83.0s` |
| `T4 S2T2_audit_export` | `end_turn` | `282,642` | `619,520` | `68.7%` | `17,070` | `919,232` | `54 / 6` | `75.3s` |
| `T5 S3T1_integration` | `Internal error`* | `1,326` | `11,264` | `89.5%` | `950` | `13,540` | `2 / 0` | `2.8s` |
| `T6 S3T2_clippy_verify` | `max_turn_requests` | `267,032` | `585,216` | `68.7%` | `20,120` | `872,368` | `60 / 4` | `93.8s` |
| **Total** | **FAIL (`test=101, clippy=101`)** | **`878,544`** | **`1,722,880`** | **`66.2%`** | **`71,373`** | **`2,672,797`** | **`184 / 14` (`7.1%`)** | **`300.0s`** |

\*All three `Internal error` stops (T2, T3, T5) were caused by **`openai/gpt-oss-120b` (main)** hitting Groq `tool_use_failed` (hallucinating non-existent tools `print_tree`, `container.exec`, `repo_browser.open_file` or malformed JSON past `MAX_TOOL_USE_RETRIES`). **`openai/gpt-oss-20b` had zero provider errors and zero pre-call redos.**

### 3.3 Per-Call Inference Latency & Router Telemetry (`acp.stderr.log`)

![Per-Call Inference Latency and Fast-Model Outcomes](images/v16-fast-routing/03_latency_and_tool_outcomes.png)

| Metric | Value | Notes |
|---|---:|---|
| Total tool-loop router decisions | `206` | `100%` of tool-loop LLM calls |
| Cold-start probe decisions | `82` | `20` fast, `62` main (first `19` fast calls all succeeded before the 20th produced the first `label = 1`) |
| Learned decisions (`has_both_classes = true`) | `124` | `8` fast (`P(fast) >= 0.65`), `116` main |
| Pre-execution fast redos on `main` | **`0`** | `0` provider errors, `0` unknown tools, `0` empty/invalid args on `20b` |
| Post-execution fast tool-call outcomes | `27` | **`22 / 27` (`81.5%`) succeeded (`label = 0`)**, `5 / 27` (`18.5%`) non-`shell` tool failure (`label = 1`), plus `1` clean text completion (`label = 0`) |

---

## 4. Key Findings & Next Steps

1. **Done criterion verified:** `openai/gpt-oss-20b` is now reachable inside the tool loop and recorded cleanly in `model_usage` (`28` calls, `13.6%` of volume, `0` pre-call redos, `81.5%` tool-execution success rate).
2. **Groq prompt cache did not collapse — though `20b` was slightly slower per call (`1.13s` med vs `0.89s` for `120b`):** Overall prompt-cache hit rate held at **`66.2%`** in Run 2 (vs. `66.3%` in Run 1), while `20b` averaged more completion tokens per call (`409` vs. `337` on `120b`) and hit colder per-model prefixes.
3. **Why learned routing stayed conservative (`8` fast / `116` main):**
   - Only `fast` calls generate training labels (`22` `label = 0` vs. `5` `label = 1`), and `TinymindPrototype` with `prototype_temperature = 0.25` + `route_confidence = 0.65` defaults to `main` whenever a step is near the boundary.
   - Because `20b` succeeded on `19` consecutive cold-start probes before hitting a single failure, cold-start exploration lasted 82 calls (`~40%` of the run).
4. **Not a multi-run win claim:** This is a single-run validation (`n = 1`, `FAIL` due to `120b` `tool_use_failed`). Multi-run (`>= 3` runs/arm) cost, latency, and solve-rate benchmarking is required before changing defaults or claiming a win against the `v1.5.0` noise floor.
