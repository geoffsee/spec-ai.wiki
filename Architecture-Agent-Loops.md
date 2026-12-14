# Architecture: Agent Execution Loops Across Configurations

This page documents the four `spec-ai` agent execution loop configurations as implemented on `main` (`4549ede`) and unmerged [PR #65](https://github.com/geoffsee/spec-ai/pull/65), along with the empirical status of each mode.

---

## Configuration Matrix

| Mode | Config Flags | Status | Empirical Summary |
|---|---|---|---|
| **1. Baseline** | `cortex_mode = "off"`, `enable_graph = false`, `fast_reasoning = false` | Active | Leanest loop; `v1.5.0` noise-floor baseline (`1.73M` med tokens). |
| **2. Memory + Compact Repo Graph** | `cortex_mode = "advise"`, `enable_graph = true`, `graph_salience_enabled = false` | Active (default) | Zero-LLM `File → Symbol` KG extraction + fixed-prior top-6 `[Repo Graph]` recall. |
| **3. Online Salience Reranking** | `graph_salience_enabled = true` (`PR #63`) | **OFF by default** | Degraded recall offline and at 20 turns (`+47%` tokens, `0p` vs `31p`). |
| **4. Tool-Loop Fast Routing** | `fast_reasoning = true`, `route_with_cortex = true` (`PR #65`) | **Unmerged / OFF** | Per-step `20b` delegation doubled calls (`137 → 286`) & USD cost (`2.00×`). |

---

## 1. Baseline (`cortex_mode = "off"`, `enable_graph = false`, `fast_reasoning = false`)

*Source:* `crates/spec-ai-core/src/agent/core/execution.rs`, `crates/spec-ai-core/src/agent/core/pruning.rs`

```mermaid
flowchart TD
    U["User Turn Input"] --> BP["Build base_prompt (system + history)"]
    BP --> LOOP{"Tool Loop Iteration (safety budget)"}
    LOOP -->|"Limit hit"| STOP["Return Safety Stop"]
    LOOP -->|"OK"| PRUNE["Render ToolLoopTranscript (checkpoint watermark pruning)"]
    PRUNE --> LLM["Main Provider LLM Call (e.g. gpt-oss-120b)"]
    LLM -->|"tool_use_failed (<= MAX_RETRIES)"| NUDGE["Push TOOL_USE_FAILED_NUDGE"] --> LOOP
    LLM -->|"No tool calls + complete"| DONE["Store Assistant Message & Return"]
    LLM -->|"SDK tool calls"| GUARD["RetryLoopGuard (block empty rg / 3rd identical fail)"]
    GUARD -->|"Blocked"| FAIL["Synthetic ToolResult::failure"] --> TRANS["Append to Transcript"]
    GUARD -->|"Allowed"| DEDUP{"file_read unchanged in FileReadLedger?"}
    DEDUP -->|"Yes"| SHORT["Short-circuit: reference prior call"] --> TRANS
    DEDUP -->|"No"| EXEC["Execute Tool (shell / file_read / file_edit / rg / ...)"] --> TRANS
    TRANS --> LOOP
```

---

## 2. Memory + Neocortex + Compact Repo Graph (`cortex_mode = "advise"`, `enable_graph = true`, `graph_salience_enabled = false`)

*Source:* `crates/spec-ai-core/src/agent/core/memory.rs`, `crates/spec-ai-core/src/agent/core/graph_extract.rs`, `crates/spec-ai-core/src/agent/core/cortex.rs`

```mermaid
flowchart TD
    U["User Turn Input"] --> EMB["Local Embedding (blink-code-16M / Granite)"]
    EMB --> SNN["CortexSidecar::observe (SNN + HTM novelty + familiarity trace)"]
    SNN --> LIM{"novelty >= novelty_high?"}
    LIM -->|"Yes"| EXP["Expand recall_limits (2x k, depth + 1)"]
    LIM -->|"No"| STD["Standard recall_limits (k, depth)"]
    EXP --> REC["Semantic Recall + Load Canonical KG Hubs (<= 80)"]
    STD --> REC
    REC --> SCORE["Score Hubs via Fixed-Prior heuristic_hub_score"]
    SCORE --> PACK["Top-6 Filter -> Single '[Repo Graph]' System Message"]
    PACK --> BP["Build base_prompt (system + '[Repo Graph]' + history)"]
    BP --> LOOP["Tool Loop (same core loop as Baseline)"]
    LOOP -->|"On every tool result"| EXT["Zero-LLM Entity Extract (File -> Symbols + line_count) -> DuckDB KG"]
    EXT --> LOOP
    LOOP -->|"Turn finishes"| OUT["score_outcome -> SNN reward() + save .cortex.zst"]
```

---

## 3. Online Salience Reranking (`graph_salience_enabled = true`, `PR #63` — OFF by default)

*Source:* `crates/spec-ai-core/src/agent/core/memory.rs`, `crates/spec-ai-core/src/agent/core/goals.rs`, `crates/spec-ai-neocortex/src/graph_salience.rs`

```mermaid
flowchart TD
    START["Turn Start: Recall KG Hubs"] --> NEG["Untouched Hubs from Previous Turn -> GraphSalienceHead::train(feats, 0)"]
    NEG --> FEAT["Build 12d Salience Features (semantic, hop, weight, touch_count, cross_session, novelty)"]
    FEAT --> HEAD["Score via tinymind DenseHead<12, 2> (GraphSalienceHead)"]
    HEAD --> TOP6["Inject Top-6 '[Repo Graph]' + Cache Keys in recalled_graph_hubs"]
    TOP6 --> LOOP["Tool Loop Execution"]
    LOOP -->|"Tool touches recalled File key"| POS["Remove from recalled_graph_hubs -> GraphSalienceHead::train(feats, 1)"]
    POS --> LOOP
    LOOP -->|"Turn ends"| SNAP["Persist GraphSalienceHead Weights in .cortex.zst"]
    SNAP -->|"Remaining untouched keys stay for next turn"| START
```

---

## 4. Tool-Loop Fast-Model Routing + Recovery Nudges (`fast_reasoning = true`, `route_with_cortex = true`, `PR #65` — unmerged)

*Source:* `crates/spec-ai-core/src/agent/core/execution.rs`, `crates/spec-ai-core/src/agent/core/cortex.rs`, `crates/spec-ai-core/src/agent/builder.rs`

```mermaid
flowchart TD
    STEP["Tool-Loop Step N"] --> SEMB["Embed Step State (step_idx + prev_tool + ok + snippet via blink-code-16M)"]
    SEMB --> ROUTE["TinymindPrototype::decide_tool_loop_route(step_emb)"]
    ROUTE --> COLD{"Both classes seen?"}
    COLD -->|"No, fast_ok >= 8 & main == 0"| FAST["Dispatch to Fast Model (gpt-oss-20b + tools)"]
    COLD -->|"No, else"| PROBE{"call % 4 == 0?"}
    PROBE -->|"Yes"| FAST
    PROBE -->|"No"| MAIN["Dispatch to Main Model (gpt-oss-120b + tools)"]
    COLD -->|"Yes"| CONF{"P(fast) >= route_confidence (0.65)?"}
    CONF -->|"Yes"| FAST
    CONF -->|"No"| MAIN

    FAST --> CHK{"Provider err / unknown tool / empty / invalid args?"}
    CHK -->|"Yes"| T1A["Train router: label = main (1)"] --> MAIN
    CHK -->|"No"| EXECF["Record model_usage (20b) & Execute Tools"]
    EXECF --> POST{"Any non-shell tool failed?"}
    POST -->|"Yes (e.g. file_edit/rg err)"| T1B["Train router: label = main (1)"] --> THRASH
    POST -->|"No (shell non-zero allowed)"| T0["Train router: label = fast (0)"] --> THRASH

    MAIN --> MERR{"tool_use_failed (<= 4 retries)?"}
    MERR -->|"Yes"| NUDGE["Push TOOL_USE_FAILED_NUDGE + sorted tool_registry names"] --> STEP
    MERR -->|"No"| EXECM["Record model_usage (120b) & Execute Tools"] --> THRASH

    THRASH{"4 consecutive read-only calls after failed shell check?"}
    THRASH -->|"Yes"| HINT["Push EDIT_PROGRESS_HINT"] --> STEP
    THRASH -->|"No"| DONE{"Complete or Safety Stop?"}
    DONE -->|"No"| STEP
    DONE -->|"Yes"| END["Return AgentOutput"]
```
